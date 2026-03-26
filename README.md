# 💇 Appointments Scheduler — CI/CD Deployment on AWS EKS

> **AWS Cloud Institute Capstone Project** | Built and deployed using a full CI/CD pipeline on AWS

---

## 📌 Project Overview

AnyCompany Web Consultancy needed a production-ready hair salon appointment booking web application deployed on AWS. The application allows customers to browse services, select hairdressers, and book appointment time slots.

As the cloud developer on this project, the goal was to take an existing Django web application, improve its code quality, add new features, integrate it with cloud-native AWS services, containerize it, and deploy it onto a managed Kubernetes cluster — all automated through a CI/CD pipeline.

This project was completed across **10 progressive labs**, evolving from a locally-run Django app to a fully automated, container-based deployment on **Amazon EKS** with a complete **CodePipeline CI/CD pipeline**.

---

## 🧰 AWS Services Used

| Service | Role in the Project |
|---|---|
| **AWS CodeCommit** | Git-based source control repository hosting the application code |
| **AWS CodeBuild** | Automated build projects for unit testing, container image building, and pod deployment |
| **AWS CodePipeline** | Orchestrates the full CI/CD pipeline across all stages |
| **Amazon ECR** | Container registry storing versioned Docker images of the application |
| **Amazon EKS** | Managed Kubernetes cluster hosting the containerized application |
| **Amazon RDS (MySQL)** | Production-grade relational database replacing SQLite for persistent storage |
| **Amazon DynamoDB** | NoSQL database storing salon announcements displayed in the app |
| **Elastic Load Balancing** | Classic Load Balancer (replaced) → Application Load Balancer for external access |
| **AWS IAM** | Service accounts and roles for secure access between Kubernetes and AWS services |
| **Amazon CloudWatch** | Logging and monitoring for CodeBuild and application events |

---

## 🏗️ Architecture Overview

```
Developer pushes code
        │
        ▼
  AWS CodeCommit (main branch)
        │
        ▼
  AWS CodePipeline
        │
        ├── [Stage 1] Source
        │       └── Pulls latest code from CodeCommit
        │
        ├── [Stage 2] UnitTest (CodeBuild)
        │       └── Runs Pylint + coverage.py unit tests
        │       └── Generates test coverage reports
        │
        ├── [Stage 3] BuildImage (CodeBuild)
        │       └── Builds Docker image
        │       └── Tags image (latest, staging-test-image, commit ID)
        │       └── Pushes to Amazon ECR
        │
        └── [Stage 4] DeployPods (CodeBuild)
                └── Updates kubeconfig for EKS cluster
                └── Applies Kubernetes manifests
                └── Provisions Application Load Balancer
                        │
                        ▼
              Amazon EKS Cluster
              ┌─────────────────────────────┐
              │  appointments-deployment     │
              │  ├── Pod 1 (Django app)      │
              │  └── Pod 2 (Django app)      │
              │          │                  │
              │  appointments-service        │
              │  (NodePort)                  │
              │          │                  │
              │  appointments-ingress        │
              │  (Application Load Balancer) │
              └─────────────────────────────┘
                         │
                         ▼
                   Internet Traffic
```

---

## 📂 Project Structure

```
appointments-app/
├── manage.py                              # Django CLI utility
├── requirements-dev.txt                   # Python dev dependencies
├── local_build.sh                         # Local Pylint + coverage script
├── Dockerfile                             # Container image definition
├── hairdresser-django/
│   └── settings.py                        # Django settings (SQLite + RDS config)
├── appointments/
│   ├── views.py                           # Application views and business logic
│   ├── tests.py                           # Unit tests
│   └── templates/
│       ├── base.html                      # Base HTML template
│       └── appointments/
│           └── index.html                 # Appointment booking UI
├── buildspecs/
│   ├── buildspec_unittest.yml             # CodeBuild spec for unit testing
│   ├── buildspec_buildimage.yml           # CodeBuild spec for Docker image build
│   └── buildspec_deploypods.yml           # CodeBuild spec for EKS deployment
└── manifests/
    ├── appointments-deployment.yml        # Kubernetes deployment manifest
    ├── appointments-service.yml           # Kubernetes service manifest
    └── appointments-ingress.yml           # Kubernetes ingress (ALB) manifest
```

---

## 🔬 Lab-by-Lab Breakdown

### Lab 01 — Code Setup, Unit Testing & Coverage
**Objective:** Clone the application, run it locally, and improve test coverage.

- Cloned the `appointments-app` repository from **AWS CodeCommit**
- Installed Python dependencies using `pip install -r requirements-dev.txt`
- Ran the Django app locally using SQLite on port 8088
- Used **coverage.py** to measure code coverage — identified 98% coverage with 3 uncovered lines in `views.py`
- Added a new unit test to `tests.py` to cover the missing lines, achieving **100% code coverage**
- Used **Pylint** for static code analysis — achieved a perfect **10.00/10** score
- Pushed changes back to CodeCommit using `git add`, `git commit`, `git push`

**Key concepts:** Django, unit testing, code coverage, Pylint, AWS CodeCommit, Git workflow

---

### Lab 02 — New Feature Development with TDD
**Objective:** Add a new feature and verify it with a unit test.

- Implemented a new feature requested by the salon owner: **display the count of available appointment time slots** under the Time heading when booking
- Updated `views.py` to calculate `start_times_available_count` — counting unblocked time slots
- Updated `index.html` to render the count dynamically using Django template variables
- Extended `tests.py` to:
  - Store the available appointment count **before** creating an appointment
  - Store the count **after** creating an appointment
  - Assert that the count decreased — verifying the feature works correctly
- Ran `local_build.sh` to confirm Pylint and coverage still pass
- Committed and pushed all changes to CodeCommit

**Key concepts:** Test-driven development (TDD), Django views and templates, context variables, assertion testing

---

### Lab 03 — DynamoDB Integration & API Mocking
**Objective:** Integrate the app with DynamoDB and write mock unit tests for AWS API calls.

- Updated `views.py` to:
  - Import `boto3` and initialize a DynamoDB client
  - Call `dynamodb.scan(TableName="DEV_Announcement")` to retrieve salon announcements
  - Pass announcements to the template via the context dictionary
- Updated `index.html` to conditionally render announcement banners using Django template tags
- Added a `mock_scan` function to `tests.py` to **mock the DynamoDB API call** during testing — avoiding real AWS calls in unit tests
- Added `test_announcements` unit test to assert that mock announcements appear correctly in the template response
- Pushed all changes to CodeCommit

**Key concepts:** Boto3 DynamoDB integration, API mocking with `@patch`, Django template conditionals, test isolation

---

### Lab 04 — CI Pipeline with CodeBuild & CodePipeline
**Objective:** Automate unit testing on every code commit using a CI pipeline.

- Created a `buildspec_unittest.yml` file defining:
  - Python 3.11 runtime install phase
  - Pylint static analysis
  - `coverage run` for unit testing
  - `coverage xml` for test reporting
  - Report artifacts for **UnitTests** and **NewCoverage** (Cobertura XML format)
- Created a **CodeBuild project** named `UnitTest` referencing the buildspec file
- Manually triggered and verified the build — confirmed unit tests and coverage reports generated successfully
- Created an **AWS CodePipeline** named `ApplicationPipeline` with:
  - **Source stage**: CodeCommit `appointments-app` repo, `main` branch, CloudWatch Events trigger
  - **Test stage**: CodeBuild `UnitTest` project
- Verified the pipeline auto-triggers on a code push by updating `base.html` background color

**Key concepts:** CodeBuild buildspec files, CodePipeline stages, CI automation, test reporting artifacts, event-driven pipelines

---

### Lab 05 — Amazon RDS Integration & Docker Containerization
**Objective:** Replace SQLite with Amazon RDS and build a Docker container image.

- Updated `settings.py` to conditionally connect to **Amazon RDS (MySQL)** when environment variables (`DATABASE_HOST`, `DATABASE_USER`, `DATABASE_DB_NAME`) are set — falling back to SQLite otherwise
- Used `manage.py migrate` to create Django database tables in the RDS instance
- Connected to RDS using **IAM authentication tokens** (no static passwords): `aws rds generate-db-auth-token`
- Verified appointment data written to `appointments_appointment` table via MySQL CLI
- Built a **Docker image** from the existing `Dockerfile`
- Tagged the image with the ECR URI and pushed it to the **Amazon ECR** `containers-image-repository`
- Tested the containerized app locally using `docker run` with environment variables for RDS connectivity
- Verified new appointment records appeared in RDS after testing through the Docker container

**Key concepts:** Amazon RDS IAM authentication, Django database configuration, Docker build/tag/push, Amazon ECR, environment variable-based configuration

---

### Lab 06 — Automated Image Build Stage in CI Pipeline
**Objective:** Automate Docker image building and pushing to ECR via CodePipeline.

- Created `buildspec_buildimage.yml` from scratch, implementing:
  - Pre-build: Retrieve AWS account ID, login to Amazon ECR
  - Build: `docker build`, tag with `latest`, `staging-test-image`, and dynamic **CodeCommit commit ID** tag
  - Post-build: Push image with all tags to ECR (`docker push --all-tags`)
- Created a **CodeBuild project** named `BuildImage` referencing the new buildspec
- Added `BuildImage` as a new stage to `ApplicationPipeline` after the `UnitTest` stage
- Triggered the pipeline via a code push and verified:
  - All three image tags appeared in ECR
  - Newer builds correctly reassigned static tags (`latest`, `staging-test-image`) to the most recent image
- Pulled the latest image from ECR and ran it locally to verify the application

**Key concepts:** Multi-tag Docker image strategy, dynamic image versioning with commit IDs, ECR authentication in CodeBuild, pipeline stage management

---

### Lab 07 — Kubernetes Deployment on Amazon EKS
**Objective:** Deploy the containerized application to a managed Kubernetes cluster.

- Verified the existing `eks-cluster` using `eksctl` and `kubectl` CLI tools
- Confirmed 2 worker nodes (`t3.medium`) in `Ready` state
- Created `appointments-deployment.yml` Kubernetes deployment manifest:
  - 2 replicas
  - Container image referencing `staging-test-image` tag in ECR
  - Environment variables for RDS connectivity
  - `appointments-sa` service account for IAM permissions
- Reviewed `appointments-service.yml` Kubernetes service manifest:
  - `LoadBalancer` type exposing port 80 → container port 8080
- Deployed using `kubectl apply -f manifests/`
- Verified 2 pods in `Running` state
- Retrieved the **Classic Load Balancer** DNS name and accessed the live application
- Verified appointment data persisted to RDS by querying the database via MySQL CLI

**Key concepts:** Kubernetes deployments and services, kubectl apply, Amazon EKS worker nodes, Classic Load Balancer provisioning via Kubernetes

---

### Lab 08 — Kubernetes Troubleshooting & Rollbacks
**Objective:** Diagnose a broken deployment using logs and perform version rollbacks.

- Application was intentionally broken with an incorrect `AWS_DEFAULT_REGION` value in the deployment manifest
- Used `kubectl logs` and `grep` to identify the error in pod logs
- Fixed the region value in `appointments-deployment.yml`, committed to CodeCommit, and redeployed using `kubectl apply`
- **Annotated the deployment** with `kubernetes.io/change-cause` for revision tracking
- Performed a **color update workflow** to simulate real deployment cycles:
  - Updated background to orange → tagged image `background-color-updated-to-orange` → deployed → annotated
  - Updated background to cadetblue → tagged image `background-color-updated-to-cadetblue` → deployed → annotated
- Used `kubectl rollout history` to view revision history with change-cause annotations
- Performed `kubectl rollout undo --to-revision=3` to roll back to the orange background

**Key concepts:** `kubectl logs`, deployment troubleshooting, rollout history, `kubectl rollout undo`, deployment annotations, versioned image tags

---

### Lab 09 — Application Load Balancer with AWS Load Balancer Controller
**Objective:** Replace the Classic Load Balancer with an Application Load Balancer.

- Tagged public subnets (`LabProtectedSubnet`, `LabProtectedSubnet2`) with:
  - `kubernetes.io/role/elb: 1`
  - `kubernetes.io/cluster/eks-cluster: owned`
  - Required for ALB auto-discovery
- Installed **Helm** (Kubernetes package manager) and added the `eks` Helm chart repository
- Installed the **AWS Load Balancer Controller** on the cluster using Helm:
  - `helm install aws-load-balancer-controller eks/aws-load-balancer-controller`
  - Used the pre-configured `appointments-sa` service account
- Verified 2 controller pods running alongside application pods
- Removed `type: LoadBalancer` from the service manifest (deleting the Classic Load Balancer)
- Created `appointments-ingress.yml` with:
  - `alb.ingress.kubernetes.io/scheme: internet-facing`
  - `alb.ingress.kubernetes.io/target-type: ip`
  - Path routing to `appointments-service` on port 80
- Updated service manifest to `type: NodePort`
- Applied all manifests — verified Application Load Balancer provisioned with healthy targets

**Key concepts:** AWS Load Balancer Controller, Helm package manager, Kubernetes Ingress, ALB vs Classic LB, subnet tagging for auto-discovery, NodePort vs LoadBalancer service types

---

### Lab 10 — Full CI/CD Pipeline with Automated EKS Deployment
**Objective:** Complete the pipeline by automating EKS deployments on every code push.

- Created `buildspec_deploypods.yml` implementing:
  - Pre-build: `aws eks update-kubeconfig` to authenticate kubectl with the cluster
  - Build: Delete existing deployment (`kubectl delete --ignore-not-found`) → apply all manifests (`kubectl apply -f manifests/`)
  - Post-build: 30-second wait → retrieve ALB DNS name via `aws elbv2 describe-load-balancers`
- Created **CodeBuild project** named `DeployPods` referencing the new buildspec
- Added `DeployPods` as the final stage in `ApplicationPipeline` after `BuildImage`
- The pipeline is now a **full CI/CD pipeline**: Source → UnitTest → BuildImage → DeployPods
- Verified the full pipeline by pushing a background color change — confirmed automatic deployment to EKS
- Performed a **git revert** rollback:
  - Used `git log --oneline` to identify the commit to revert
  - Ran `git revert <commit-id> --no-edit` to create a revert commit
  - Pushed the revert — pipeline automatically redeployed the previous version
  - Verified the application reverted to the original background color

**Key concepts:** Full CI/CD pipeline, `kubectl apply` in CodeBuild, `aws eks update-kubeconfig`, `git revert` vs `kubectl rollout undo`, automated deployment verification

---

## 🚀 CI/CD Pipeline Summary

| Stage | Tool | Action |
|---|---|---|
| Source | CodeCommit | Detects push to `main` branch |
| UnitTest | CodeBuild | Pylint + coverage.py + test reports |
| BuildImage | CodeBuild | Docker build + multi-tag + ECR push |
| DeployPods | CodeBuild | EKS kubeconfig + kubectl apply + ALB DNS |

---

## ✅ Key Features of the Deployed Application

- Books hair salon appointments with service, hairdresser, and time slot selection
- Displays **real-time available appointment count** per day
- Shows **DynamoDB-sourced announcements** (e.g. holiday closures) on the main page
- Persists all appointment data to **Amazon RDS MySQL**
- Exposed to the internet via an **Application Load Balancer** with 2 healthy pod targets

---

## 🔐 Security Highlights

- **RDS IAM Authentication** — no static database passwords; uses temporary tokens via `aws rds generate-db-auth-token`
- **Kubernetes Service Accounts** — `appointments-sa` provides scoped IAM permissions to pods
- **ECR private registry** — container images stored in a private, access-controlled registry
- **SSL/TLS enforced** on RDS connections (`--ssl=1`)

---

## 📖 Skills Demonstrated

- Python web development with **Django**
- Unit testing, mocking, and code coverage with **pytest / coverage.py / unittest**
- Static code analysis with **Pylint**
- CI/CD pipeline design with **AWS CodePipeline** and **AWS CodeBuild**
- Container development with **Docker** and **Amazon ECR**
- Kubernetes cluster management with **Amazon EKS**, `kubectl`, and `eksctl`
- Kubernetes manifests: Deployments, Services, Ingress
- Load balancer management: Classic LB → Application LB migration
- **Helm** package manager for Kubernetes
- Application rollbacks with both `kubectl rollout undo` and `git revert`
- AWS database integration: **Amazon RDS** and **Amazon DynamoDB**
- Infrastructure as Code mindset with buildspec YAML files

---

> **Completed as part of the AWS Cloud Institute Developer Fundamentals program.**
> Labs were executed in a proctored AWS sandbox environment provided by AWS Traini
