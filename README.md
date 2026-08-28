# Monokai Dimmed Dark 2026
Theme combining Dark 2026 UI with Monokai Dimmed syntax highlighting and terminal.

![Theme Preview](screenshot1.png)
# AWS Copilot CLI • Application Development Guide
## 1. Core Architectural Concepts
AWS Copilot models your cloud infrastructure around three core organizational building blocks:

* Application (App): A conceptual collection of related services, environments, and pipelines. It acts as the top-level boundary for your system.
* Environment (Env): A distinct deployment stage (e.g., test, staging, prod) isolated within an AWS account and region. Each environment contains its own networking topology (VPC, Subnets, Security Groups) and ECS Cluster.
* Service (Svc) / Job: The actual containerized code executing your business logic.
* Load Balanced Web Service: Public-facing applications fronted by an Application Load Balancer (ALB).
   * Backend Service: Private services reachable only from within the VPC via Service Discovery.
   * Worker Service: Services that consume messages asynchronously from an Amazon SQS queue bound to an SNS topic.
   * Scheduled Job: Ephemeral tasks triggered by a cron schedule or rate expression.
   
## 2. End-to-End Local Development Workflow
Follow this sequential blueprint to initialize an application, create an environment, configuration manifests, and deploy your service to AWS ECS.
## Step 1: System Initialization
Run the initialization command from the root directory containing your application code and Dockerfile:

# Initialize the application structure and first service
copilot init \
  --app enterprise-core \
  --name api-gateway \
  --type "Load Balanced Web Service" \
  --dockerfile ./Dockerfile \
  --port 80

## Step 2: Environment Provisioning
Set up an isolated network stage (e.g., test) to anchor your runtime clusters:

# Initialize and deploy a staging environment
copilot env init --name staging --profile default --default-config
copilot env deploy --name staging

## Step 3: Service Deployment
Push your containerized application live to the configured stage:

# Build local image, push to ECR, generate CloudFormation, and deploy to ECS
copilot svc deploy --name api-gateway --env staging

## 3. Production Service Manifest (copilot/api-gateway/manifest.yml)
The manifest file defines your container parameters, auto-scaling thresholds, storage volumes, and environment variables. Here is a production-hardened template for a Load Balanced Web Service:

name: api-gatewaytype: Load Balanced Web Service
# Distribute traffic across your public HTTP path Configurationhttp:
  path: '/'
  healthcheck:
    path: '/healthz'
    port: 80
    success_codes: '200'
    healthy_threshold: 3
    unhealthy_threshold: 2
    interval: 15s
    timeout: 5s
# Compute resources allocated to individual tasksimage:
  build: ./Dockerfile
  port: 80
cpu: 512       # 0.5 vCPUmemory: 1024   # 1 GB RAMcount:
  range: 2..10 # Horizontal Pod Autoscaling limits
  cpu_percentage: 70
  memory_percentage: 80
# Environment Variable Configurations across multiple environmentsvariables:
  LOG_LEVEL: info
  DB_TIMEOUT: 5000
environments:
  staging:
    count: 2
    variables:
      LOG_LEVEL: debug
  prod:
    count:
      range: 4..20
    variables:
      LOG_LEVEL: error
# Storage options if persistence is requiredstorage:
  volumes:
    myStaticData:
      path: /var/data
      read_only: false
      efs: true

## 4. Operational Maintenance & Diagnostic Cheat Sheet
Use these utility commands to monitor health, inspect configuration values, stream container stdout sequences, or tear down environments cleanly.

| Objective | Command Syntax |
|---|---|
| Check Service Status | copilot svc status --name api-gateway --env staging |
| Stream Live Container Logs | copilot svc logs --name api-gateway --env staging --follow |
| List Cloud Components | copilot app show |
| Execute Remote Session Shell | copilot svc exec --name api-gateway --env staging --command "/bin/sh" |
| View Service Configurations | copilot svc show --name api-gateway |
| Delete Specific Stage | copilot env delete --name staging |
| Wipe All App Infrastructure | copilot app delete |
| | |

## 5. Automated CI/CD GitOps Pipelines
AWS Copilot natively configures secure AWS CodePipeline infrastructure using your source control repositories (GitHub, Bitbucket, AWS CodeCommit) to handle continuous integration and automated deployment:

   1. Generate Pipeline Configuration:
   
   copilot pipeline init \
     --url https://github.com/your-org/enterprise-core \
     --environments "staging,prod"
   
   2. Review Core Definition Files: Copilot will emit copilot/pipeline.yml (defining deployment order and hooks) and copilot/buildspec.yml (specifying remote containerization build steps).
   3. Deploy Pipeline Resources: Push the local definitions to AWS CloudFormation to build the active execution pipeline:
   
   copilot pipeline deploy
   
   4. Execute Deployments: Commit and push changes directly to your tracked remote git branch. CodePipeline will intercept the branch trigger, build your image safely off-cluster, push to Amazon ECR, and execute sequential blue/green stage migrations automatically.
   

