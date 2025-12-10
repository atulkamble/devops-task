# ✅ **Cloud & DevOps Engineer – AWS Test – Dec 2025**

Design and partially implement the following in an AWS sandbox/demo environment.
(You don’t need a full production setup—just working steps, configs, IaC, or scripts.)

---

# 🎯 **Task Requirements (AWS Version)**

## **1️⃣ Provision a simple web application**

Deploy a “Hello World” **containerized** application on **AWS Elastic Container Service (ECS)** using:

* **AWS Fargate (serverless containers)**
* Public endpoint via **Application Load Balancer (ALB)**

### Expected Output

* A running ECS Service using Fargate
* Docker image hosted in **Amazon Elastic Container Registry (ECR)**
* ALB DNS URL serving the Hello World app

---

## **2️⃣ Mirror the same deployment on AWS App Runner**

Deploy the same containerized app on:

* **AWS App Runner (fully managed deploy-from-ECR service)**

### Expected Output

* Running App Runner service with HTTPS URL
* Auto-deploy enabled from ECR

---

## **3️⃣ Configure CI/CD pipeline (GitHub Actions OR AWS CodePipeline)**

Your pipeline must:

### ✔ Pull code from GitHub

### ✔ Run a dependency/security check

Examples:

* `npm audit`
* `pip check`
* `trivy fs .`
* `bandit -r src`

### ✔ Build & push Docker image to ECR

### ✔ Deploy automatically to both environments:

* ECS Fargate (update service)
* AWS App Runner

### **Sample GitHub Actions workflow `.github/workflows/deploy.yml`**

```yaml
name: Deploy to AWS

on:
  push:
    branches: [ "main" ]

jobs:
  build-deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout
      uses: actions/checkout@v3

    - name: Install dependencies
      run: |
        pip install -r requirements.txt || true
        pip check || true

    - name: Login to ECR
      uses: aws-actions/amazon-ecr-login@v1

    - name: Build image
      run: |
        docker build -t helloapp .
        docker tag helloapp:latest ${{ secrets.ECR_URI }}:latest

    - name: Push image to ECR
      run: docker push ${{ secrets.ECR_URI }}:latest

    - name: Deploy to ECS Fargate
      uses: aws-actions/amazon-ecs-deploy-task-definition@v1
      with:
        task-definition: ecs-task.json
        service: helloapp-svc
        cluster: helloapp-cluster
        wait-for-service-stability: true

    - name: Deploy to App Runner
      run: |
        aws apprunner update-service \
          --service-arn ${{ secrets.APP_RUNNER_ARN }} \
          --source-configuration ImageRepository="{ImageIdentifier=${{ secrets.ECR_URI }}:latest,ImageRepositoryType=ECR}"
```

---

## **4️⃣ Implement one security control**

Choose one of the following:

### **Option A — Restrict ECS ALB access to specific IP ranges**

Use a **Security Group inbound rule**:

* Allow: `13.67.22.101/32` (example office IP)
* Deny all others

### **Option B — App Runner IAM-based access**

Enable:

* **AWS IAM authentication**
* **VPC ingress + private endpoint**

### **Option C — WAF rule**

Attach **AWS Web Application Firewall (WAF)** to ALB:

* `IPSet` whitelist
* Block everything except allowed IPs

**Deliverable:** show SG or WAF screenshot + rule JSON/YAML.

---

## **5️⃣ Demonstrate scaling configuration**

### **ECS Fargate Auto Scaling**

Configure:

* Min tasks: 1
* Max tasks: 5
* Scale out when CPU > 60%
* Scale in when CPU < 20%

Uses:

* **Application Auto Scaling**
* **TargetTrackingScalingPolicy**

### **App Runner Auto Scaling**

Configure:

* Max concurrency: 80
* Min/max instances: 1/5
* CPU/memory auto config

Show screenshots of scaling rules from AWS Console.

---

# 📄 **Deliverables During Interview**

You must demonstrate:

---

## **1️⃣ Pipeline YAML / scripts**

Show your `.github/workflows/deploy.yml` or CodePipeline screenshot.

---

## **2️⃣ Deployment logs / screenshots**

Examples:

* ECR image pushed
* ECS task running
* App Runner deployment logs
* GitHub Actions logs
* ALB DNS URL response

---

## **3️⃣ Explain AWS Scaling & IAM security**

You should be able to describe:

### ✔ ECS Security Groups & WAF IP restrictions

### ✔ App Runner IAM/VPC restrictions

### ✔ ECS Fargate scaling policies

### ✔ App Runner scaling concurrency model

---

## **4️⃣ Discuss how you would extend this setup**

Prepare to explain:

### **Database scaling**

* Use **Amazon RDS with Multi-AZ**
* Enable **Read Replicas**
* Use **Aurora Serverless v2** for automatic scaling
* Secret management via **Secrets Manager**

### **Load balancing**

* ECS → **ALB** with:

  * path-based routing
  * host-based routing
* App Runner → built-in HTTPS endpoint
* Global scaling → **Route53 weighted or latency routing**

---

# ✅ Output Summary (AWS Version)

| Requirement           | GCP/Azure Original             | AWS Mapping                                    |
| --------------------- | ------------------------------ | ---------------------------------------------- |
| Container Deployment  | Cloud Run                      | ECS Fargate                                    |
| Mirror Deployment     | Azure App Service              | AWS App Runner                                 |
| CI/CD                 | GitHub Actions or Azure DevOps | GitHub Actions or CodePipeline                 |
| Security Restrictions | IAM/Network                    | SG + WAF + IAM                                 |
| Autoscaling           | Cloud Run & App Service        | Fargate Auto Scaling + App Runner Auto Scaling |

---
