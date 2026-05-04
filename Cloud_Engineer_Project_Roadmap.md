# The Cloud Engineer Project Roadmap

### A 9-Project Portfolio Mapping the TechCrush Bootcamp to Real AWS Cloud Engineer Jobs

*Inspired by Forrest Brazeal's #CloudResumeChallenge — extended for a multi-cloud, container-and-IaC era.*

---

## Why this guide exists

Forrest's Cloud Resume Challenge is brilliant, but it was written in 2020 and is intentionally narrow. It covers static hosting, a serverless API, IaC, and CI/CD on AWS — roughly 40% of what the 10 remote AWS Cloud Engineer job descriptions you shared actually ask for.

The other 60% is what your TechCrush bootcamp covers and what those job postings repeat over and over again:

- **Linux administration** (5 of 10 jobs list it explicitly)
- **Docker / containerization** (8 of 10)
- **Kubernetes** (7 of 10)
- **Terraform / CloudFormation IaC** (9 of 10)
- **CI/CD pipelines** (8 of 10)
- **Multi-cloud — Azure alongside AWS** (3 of 10)
- **Networking, IAM, monitoring, security** (all 10)
- **Scripting in Python or Bash** (9 of 10)

This guide gives you **one project per TechCrush module, in the same order as your training**, so each week of class produces a portfolio piece. By the end, you'll have nine artifacts on GitHub that you can point any of those 10 hiring managers at and say "I have done this."

The rule, like Forrest's: **no clicking around in consoles for the final state**. Every project must be reproducible — code in Git, infrastructure as code, deployment automated. That is the actual job.

---

## How to use this guide

1. Do the projects in order. Each one builds on the last.
2. For every project, create a **public GitHub repo** with a clear README.
3. After every project, write a **short blog post on Dev.to or Hashnode** about what broke and how you fixed it. (Hiring managers read these. The "I learned X the hard way" post is more convincing than any certificate.)
4. Keep one **portfolio site** (you'll build it in Module 9) that links to every repo and every blog post.
5. Put the live URL of that portfolio site at the top of your CV.

---

## Module 1 — Cloud Foundations & Service Models

### Project 1: The Cloud Decision Document

**What you'll build:** A written technical document, published as a GitHub repo with a rendered web version, that takes a fictional small company ("a 30-person logistics startup in Lagos") and maps their workloads to IaaS, PaaS, and SaaS — explaining the cost, control, and responsibility trade-offs for each.

**Why this isn't "just writing":** Job 7 (ECS / DHS contract) explicitly asks for *"expertise in enterprise solution design… IaaS, PaaS, and SaaS"* and *"lead solution architecting sessions evaluating tradeoffs between design, risk, and cost"*. Job 6 wants *"deep understanding of cloud service models (IaaS, PaaS, SaaS)"*. This is the deliverable that proves you can think before you build.

**Concrete steps:**

1. Pick three workloads for your fictional company: a customer-facing website, an internal HR system, and a data analytics pipeline.
2. For each workload, write up an IaaS, PaaS, and SaaS option. Give a real product name for each (e.g., EC2 vs. Elastic Beanstalk vs. a SaaS like Shopify).
3. Build a comparison table: cost, time-to-deploy, who patches the OS, who handles scaling, vendor lock-in risk.
4. Make a recommendation for each workload and justify it in two paragraphs.
5. Render the document as a simple HTML page (you'll reuse this skill in later modules) and commit it to a public repo.

**Resume line:** *"Authored a cloud service model decision framework comparing IaaS / PaaS / SaaS trade-offs for three production workloads — published as an open-source reference document on GitHub."*

---

## Module 2 — Azure Core Services, Resource Groups & CLI Automation

### Project 2: Multi-Region Azure Web App, Deployed from the CLI

**What you'll build:** A small web application (a static site is fine; even better, a "Hello, [your name]" Flask app) deployed into Azure App Service in two regions, behind a Resource Group you provisioned entirely from the Azure CLI — no portal clicks for the deployment itself.

**Why this matters:** Job 6 (Houston Skilled Consultancy) and Job 8 (Progressive Technology) require **AWS *and* Azure** — they will not look at you without Azure exposure. Job 10 (OpenFn DevOps) lists Azure as "occasional" but expected. Most TechCrush graduates will skip the Azure module and rush to AWS. The ones who don't, win these dual-cloud roles.

**Concrete steps:**

1. Install the Azure CLI. Authenticate with `az login`.
2. Write a Bash script (`deploy.sh`) that creates a Resource Group, an App Service Plan, and an App Service in two regions (e.g., `westeurope` and `eastus`).
3. Deploy your app via `az webapp up` or a zip deploy command inside the script.
4. Add a teardown script (`destroy.sh`) so you can spin it down to control costs. **This is the habit that saves you money for the rest of your career.**
5. README must show the CLI commands, not screenshots. Anyone should be able to clone your repo, run `./deploy.sh`, and have the same thing running in their account in under five minutes.

**Resume line:** *"Deployed a multi-region web application on Microsoft Azure using App Service and Resource Groups, fully provisioned via Azure CLI scripts."*

---

## Module 3 — Cloud Networking & Storage Architecture

### Project 3: A Custom VPC with Public/Private Subnets and S3 Storage Tiers

**What you'll build:** On AWS this time. Create a VPC from scratch with two public subnets, two private subnets across two Availability Zones, an Internet Gateway, a NAT Gateway, and route tables. Place an EC2 instance in the private subnet that can reach the internet for updates but cannot be reached from the internet. Add an S3 bucket with lifecycle rules that transition objects from Standard → Standard-IA → Glacier on a schedule.

**Why this matters:** Almost every job description lists **VPC, subnets, IAM, networking** as core requirements. Job 4 calls out *"strong knowledge of EC2, S3, Lambda, RDS, VPC, IAM, CloudWatch"*. Job 3 wants *"networking concepts and protocols, including virtual private clouds (VPCs), subnets, load balancers, and DNS"*. This is the project that proves you understand the network layer most bootcamp grads gloss over.

**Concrete steps:**

1. Draw the architecture first. Use draw.io or Excalidraw, save the diagram as a PNG, commit it to your repo's `/docs` folder.
2. Build it once manually in the AWS console *only to learn what each piece does*. Then **delete everything**.
3. Rebuild it using the AWS CLI in a Bash script. This is your interim deliverable.
4. SSH-bastion or Session Manager into the private EC2 instance to confirm the routing works (egress yes, ingress no).
5. Write a one-page blog post: *"NAT Gateway vs NAT Instance — what I picked and why"*. This is exactly the kind of thinking Job 7 asks for.

**Resume line:** *"Designed and deployed a multi-AZ AWS VPC with public/private subnet isolation, NAT Gateway egress, and tiered S3 storage with automated lifecycle transitions."*

---

## Module 4 — Cloud Security, IAM & GitHub DevOps Workflows

### Project 4: Secure CI/CD Pipeline with Least-Privilege IAM

**What you'll build:** A GitHub Actions workflow that deploys an updated `index.html` to an S3 bucket every time you push to `main` — but the GitHub runner authenticates to AWS using **OIDC** (no long-lived access keys committed anywhere), and the IAM role it assumes has *only* the permissions needed to write to that one bucket and invalidate that one CloudFront distribution.

**Why this matters:** This single project hits four high-frequency requirements at once:

- **CI/CD with GitHub Actions** — Jobs 4, 6, 8, 10
- **IAM least privilege** — Jobs 4, 5, 6, 7, 8
- **Cloud security best practices** — every single job
- **"DO NOT commit AWS credentials to source control"** — Forrest's exact warning, and a thing real engineers still get fired for

**Concrete steps:**

1. Set up GitHub as an OIDC provider in AWS IAM (one-time setup, well-documented).
2. Write the IAM role's trust policy to only trust your specific GitHub repo's `main` branch. This is the part most tutorials skip.
3. Write the IAM permissions policy: `s3:PutObject` on one bucket, `cloudfront:CreateInvalidation` on one distribution. Nothing else.
4. Author the GitHub Actions workflow YAML. On push to main, it should: configure AWS credentials via OIDC, sync files to S3, invalidate the CloudFront cache.
5. **Test the negative case**: try to make the workflow do something it shouldn't (e.g., create an EC2 instance) and confirm it fails. Screenshot this and put it in your README. *Showing what your security stops* is more impressive than showing what it allows.

**Resume line:** *"Built a keyless GitHub Actions → AWS deployment pipeline using OIDC federation and a scoped IAM role implementing least-privilege access — eliminating long-lived credentials from source control."*

---

## Module 5 — AWS Core Services & Linux Administration

### Project 5: The Cloud Resume Challenge (Forrest's Original)

**What you'll build:** Exactly what Forrest specified — an HTML/CSS resume hosted on S3, served via CloudFront with HTTPS, on a custom domain via Route 53, with a JavaScript visitor counter backed by API Gateway → Lambda (Python) → DynamoDB, all defined in an AWS SAM template, deployed by GitHub Actions, with Python tests that must pass before deployment.

**Why this module:** Module 5 is your AWS-and-Linux module. The Cloud Resume Challenge is *the* canonical AWS portfolio piece. Job 9 explicitly lists *"AWS (EC2, S3, IAM – basic understanding)"* for freshers — this project covers all of it plus DynamoDB, Lambda, API Gateway, CloudFront, Route 53. Job 5 wants *"end-to-end cloud applications"* — that's literally the brief.

**Concrete steps:** Follow Forrest's 14 steps. They are good. Add three things:

1. **Tag him on LinkedIn / X when you finish.** He still does shoutouts, and his audience is full of recruiters.
2. **Write the blog post he requires** — and link it from the resume page itself.
3. **Add basic Linux admin to your README**: SSH into a temporary EC2 instance, install something with `apt`, write a cron job that does *anything*. Job 1 (Canonical) and Job 7 require Linux skills explicitly. Don't let your AWS-only projects hide a gap there.

**Resume line:** *"Completed the Cloud Resume Challenge — full-stack AWS application (S3, CloudFront, Route 53, API Gateway, Lambda, DynamoDB) with Python backend, automated tests, and SAM-based IaC deployed via GitHub Actions."*

---

## Module 6 — Containerization with Docker & Image Management

### Project 6: Containerize the Resume Backend, Push to ECR, Run on ECS

**What you'll build:** Take the Lambda function from Project 5, refactor it into a small Flask or FastAPI service, package it into a Docker image, push that image to Amazon ECR, and run it on ECS Fargate behind an Application Load Balancer. The frontend now calls this containerized API instead of API Gateway.

**Why this matters:** Eight of the ten jobs list Docker. Job 10 (OpenFn) calls Docker Compose *"essential"*. Job 2 (Canonical Riyadh) wants containers experience. Most importantly, this project teaches you the **"Lambda or container?"** decision — which is one of the most common architecture questions you'll get in interviews.

**Concrete steps:**

1. Write a `Dockerfile` for your API. Use a multi-stage build to keep the image small (this is a common interview talking point).
2. Build locally, run with `docker run`, hit it with `curl`.
3. Push to ECR. Use a GitHub Actions workflow for this — keep the keyless OIDC pattern from Project 4.
4. Define the ECS task definition and service in code (start with the AWS CLI, then convert to the SAM/CloudFormation template you already have).
5. Add a health check endpoint and configure the ALB to use it.
6. Write the blog post: *"When I'd use Lambda vs Fargate, after building the same API on both."* This post will get shared.

**Resume line:** *"Containerized a Python REST API using a multi-stage Docker build, automated image publishing to Amazon ECR, and deployed to AWS ECS Fargate behind an Application Load Balancer."*

---

## Module 7 — Kubernetes Architecture & Workload Orchestration

### Project 7: Deploy the App to Kubernetes (Minikube, then EKS)

**What you'll build:** Take the same containerized app from Project 6 and deploy it to Kubernetes. First on Minikube locally to learn the primitives. Then on Amazon EKS for the cloud-hosted version. Define a Deployment, a Service of type LoadBalancer, and a ConfigMap for environment configuration.

**Why this matters:** Seven of the ten jobs list Kubernetes. Job 1 and Job 2 (Canonical) want it. Job 10 (OpenFn) lists Kubernetes production experience as a "strong advantage." This is the module that separates a junior cloud engineer from a *deployable* junior cloud engineer.

**Concrete steps:**

1. Install Minikube and `kubectl`. Get the app running locally.
2. Write a `deployment.yaml` and `service.yaml`. Put them in a `/k8s` folder in your repo.
3. Practice the troubleshooting flow: `kubectl get pods`, `kubectl describe pod`, `kubectl logs`. Break the app deliberately and fix it. Document the experience.
4. Provision an EKS cluster. **Use `eksctl` from the CLI**, then immediately migrate that to a CloudFormation or Terraform definition (you'll do this properly in Module 8 — for now, just commit the `eksctl` config file).
5. Apply the same YAML manifests to EKS. Confirm the LoadBalancer Service gives you a public ELB endpoint.
6. **Tear down the EKS cluster after every session.** EKS has an hourly control-plane cost. Make this a habit.

**Resume line:** *"Deployed a containerized Python service to Kubernetes — first on local Minikube, then to Amazon EKS using `eksctl` — with declarative Deployment, Service, and ConfigMap manifests in version control."*

---

## Module 8 — Advanced Kubernetes: Ingress, Secrets, Scaling & Terraform

### Project 8: Production-Grade EKS Cluster with Terraform

**What you'll build:** Re-provision your EKS cluster, but this time entirely with **Terraform**. Add an NGINX Ingress Controller so you can route multiple paths (`/api`, `/admin`) to different services. Use Kubernetes Secrets (or, better, AWS Secrets Manager via the External Secrets Operator) for sensitive config. Configure the Horizontal Pod Autoscaler so the app scales on CPU. Add Prometheus and Grafana for monitoring.

**Why this is the centerpiece:**

- **Terraform** — Jobs 3, 4, 5, 6, 8, 10 all list Terraform explicitly.
- **Ingress, secrets, scaling** — Job 7 wants *"virtualization, containerization, networking, storage, disaster recovery, security policy and controls"*. This is that list.
- **Monitoring with Prometheus/Grafana** — Job 10 names them explicitly. Jobs 4 and 8 list "monitoring and logging" generically.

This is the project that, on its own, could get you hired.

**Concrete steps:**

1. Write Terraform modules for: VPC, EKS cluster, node groups, IAM roles. Don't use a community module on the first pass — write it yourself so you understand it. *Then* refactor to use the community `terraform-aws-modules/eks/aws` module and compare.
2. Use a remote backend (S3 + DynamoDB for state locking). This is what production teams do; show that you do it too.
3. Install the NGINX Ingress Controller via Helm.
4. Configure the HPA. Generate load with `hey` or `k6` and watch pods scale.
5. Install kube-prometheus-stack via Helm. Build one Grafana dashboard showing pod CPU, memory, and request rate.
6. Write the blog post: *"What I broke deploying my first Terraform-managed EKS cluster — and the four state-file mistakes I almost made."*

**Resume line:** *"Provisioned a production-grade Amazon EKS cluster with Terraform — including remote state, NGINX Ingress, External Secrets, Horizontal Pod Autoscaler, and a Prometheus + Grafana monitoring stack."*

---

## Module 9 — Application Hosting, DNS & Security with Cloudflare

### Project 9: The Portfolio Site — Tying It All Together

**What you'll build:** A single portfolio website that lists every project you've completed, with screenshots, architecture diagrams, blog post links, and live demo URLs. Hosted on AWS S3 + CloudFront for the origin, but fronted by **Cloudflare** for DNS, WAF, and DDoS protection. This is the URL that goes on your CV and your LinkedIn.

**Why finish here:** Module 9 is your hosting/DNS/security capstone. Forrest's challenge ends with a single resume page; yours ends with a *portfolio* — nine projects deep. That's the artifact that converts a recruiter screen into a hiring manager call.

**Concrete steps:**

1. Build the site. Keep it simple — one page, one section per project, with a brief description, the GitHub link, the live demo link, and the blog post link.
2. Deploy to S3 + CloudFront (you already know how from Project 5).
3. Move DNS from Route 53 to Cloudflare. Configure the CNAME to your CloudFront distribution.
4. Enable Cloudflare's WAF, bot protection, and rate limiting. Document why each is on.
5. Add a Cloudflare Worker that does *something small but useful* — e.g., redirects old URLs, A/B tests a headline, or adds security headers. This is the "extra mile" detail that gets remembered in interviews.
6. **Add a final blog post**: *"The 9-project journey from career-changer to cloud engineer — what each one taught me."* Link it from the homepage. This is your story; tell it.

**Resume line:** *"Built and deployed a personal cloud engineering portfolio site on AWS S3 / CloudFront, fronted by Cloudflare for DNS, WAF, and edge security — with a custom Cloudflare Worker for security header injection."*

---

## What you'll have at the end

Nine GitHub repos. Nine blog posts. One portfolio site. Specifically, you will be able to honestly claim:

- **AWS**: VPC design, EC2, S3, Lambda, API Gateway, DynamoDB, CloudFront, Route 53, IAM, ECR, ECS Fargate, EKS, CloudWatch, Secrets Manager, SAM, CloudFormation
- **Azure**: App Service, Resource Groups, Azure CLI
- **Containers**: Docker, multi-stage builds, ECR, Compose-style local dev
- **Kubernetes**: kubectl fluency, Deployments, Services, Ingress, Secrets, HPA, EKS, Helm
- **IaC**: AWS SAM, CloudFormation, Terraform with remote state
- **CI/CD**: GitHub Actions with OIDC, automated testing, automated deployments
- **Security**: Least-privilege IAM, keyless deployments, WAF, secrets management
- **Observability**: CloudWatch, Prometheus, Grafana
- **Linux & scripting**: Bash deploy/destroy scripts, Python (Lambda + tests), basic admin

That covers every "required" bullet point in 9 of the 10 jobs you listed, and most of the "nice to have" bullets in the other one (Job 10, OpenFn, which wants 7+ years and on-prem experience — that's a senior role you'll grow into, but you'll be qualified for the cloud half of it now).

---

## A few rules, in Forrest's spirit

1. **No console clicks for final state.** You can click around to learn. The thing you commit must be reproducible from code.
2. **Tear down what you build.** Set AWS billing alerts at $5, $20, $50. EKS will surprise you. Ask me how I know.
3. **Write the blog post.** Every time. The act of explaining is what cements the learning, and the post itself is what gets you the recruiter DM.
4. **Push broken code, then fix it on a branch.** Hiring managers love commit history that shows you debugging in public. They hate suspiciously perfect first commits.
5. **Tag people who can help.** Forrest, your TechCrush instructors, anyone whose tutorial you used. Don't ask them to review your work. Just tell them you finished. Most will reply.
6. **The certifications matter, but the projects matter more.** Get the AWS Cloud Practitioner cert (Job 3 requires it; most others list it as preferred) while you're working through Modules 1–4. Get the Solutions Architect Associate while you're on Modules 7–9. Put both on the portfolio site, with verification codes — exactly like Forrest said.

---

## When you're done

Send your portfolio URL to recruiters. Apply to the 10 jobs in your reference document. Apply to 30 more like them. The market is hard right now, but cloud-native infrastructure work is one of the *least* affected segments — every company has migration debt, every company needs Kubernetes ops, and almost no career-changer can show nine real projects. You will be in the top 10% of applicants.

Good luck. Build the first project this week.
