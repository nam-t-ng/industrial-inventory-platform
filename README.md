# Industrial Inventory Platform

A cloud-native inventory management application designed for small industrial businesses, built to demonstrate AWS infrastructure provisioning, containerization, CI/CD automation, and cloud deployment practices.

## Architecture

The application uses a containerized architecture deployed on AWS EC2, with Amazon ECR for image storage and GitHub Actions for automated CI/CD.

```mermaid
flowchart TD
    A[Developer] -->|Git Push| B[GitHub Repository]
    B --> C[GitHub Actions]
    C -->|Run Tests| D[Build Docker Images]
    D -->|OIDC Authentication| E[AWS IAM]
    E -->|Push Images| F[Amazon ECR]
    C -->|Deploy via SSM| G[AWS EC2]
    F -->|Pull Images| G
    G --> H[Docker Compose]
    H --> I[Frontend - Nginx]
    H --> J[Backend - Python]
    H --> K[PostgreSQL]
    I --> J
    J --> K
```

## Tech Stack

| Category | Technologies |
|---|---|
| Cloud Platform | Amazon Web Services (AWS) |
| Infrastructure as Code | Terraform |
| Backend | Python |
| Frontend | HTML, Nginx |
| Database | PostgreSQL |
| Containerization | Docker, Docker Compose |
| Container Registry | Amazon Elastic Container Registry (ECR) |
| CI/CD | GitHub Actions |
| AWS Authentication | IAM, OpenID Connect (OIDC) |
| Deployment | AWS Systems Manager (SSM) |
| Testing | Pytest |

## Project Structure

```text
industrial-inventory-platform/
├── app/
│   ├── backend/
│   │   ├── tests/
│   │   ├── backend.py
│   │   ├── main.py
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   ├── frontend/
│   │   ├── Dockerfile
│   │   ├── index.html
│   │   └── nginx.conf
│   └── compose.yaml
├── infrastructure/
│   ├── iam/
│   │   ├── ecr-push-policy.json
│   │   ├── github-trust-policy.json
│   │   └── ssm-deploy-policy.json
│   ├── main.tf
│   ├── outputs.tf
│   ├── providers.tf
│   └── variables.tf
└── ssm-commands.json
```

## AWS Infrastructure

The project uses Terraform to manage AWS infrastructure and IAM configuration.

Key AWS services and components:

- **Amazon EC2:** Hosts the containerized application.
- **Amazon ECR:** Stores frontend and backend Docker images.
- **AWS Systems Manager:** Executes remote deployment commands on EC2 without requiring SSH-based deployment automation.
- **AWS IAM:** Manages permissions for GitHub Actions and EC2.
- **OpenID Connect (OIDC):** Allows GitHub Actions to authenticate with AWS without storing long-lived AWS access keys.

## CI/CD Pipeline

The deployment workflow is automated using GitHub Actions.

### Pipeline Workflow

1. **Code Push:** Developer pushes changes to the GitHub repository.
2. **Automated Testing:** GitHub Actions sets up Python and executes backend tests using Pytest.
3. **Docker Build:** Builds container images for the frontend and backend.
4. **AWS Authentication:** GitHub Actions assumes an IAM role using OIDC.
5. **Image Publishing:** Builds and pushes Docker images to Amazon ECR.
6. **Deployment:** AWS Systems Manager sends deployment commands to the EC2 instance.
7. **Application Update:** EC2 pulls the updated images and runs the application using Docker Compose.

## Containerization

The application is separated into three primary services:

- **Frontend:** Nginx serves the frontend application.
- **Backend:** Python application handles backend functionality.
- **Database:** PostgreSQL stores application data.

Docker Compose manages the application containers and their communication.

## Security Considerations

- GitHub Actions authenticates with AWS using OIDC instead of long-lived access keys.
- IAM roles and policies control access to AWS resources.
- EC2 uses an IAM instance profile for ECR access and Systems Manager integration.
- Deployment automation uses AWS Systems Manager instead of requiring SSH credentials in GitHub Actions.

## Local Development

Prerequisites:

- Docker
- Docker Compose
- Git

Clone the repository:

```bash
git clone https://github.com/nam-t-ng/industrial-inventory-platform.git
cd industrial-inventory-platform
```

Start the application:

```bash
cd app
docker compose up -d --build
```

Check running containers:

```bash
docker compose ps
```

Stop the application:

```bash
docker compose down
```

Refer to the application configuration and environment variables for any additional setup requirements.

## Future Improvements

- Deploy application workloads to a Kubernetes cluster.
- Implement Kubernetes Deployments, Services, and networking.
- Expand infrastructure automation using Terraform.
- Improve application monitoring and centralized logging.
- Implement additional security and availability improvements.
- Enhance application functionality and inventory management workflows.

## Author

**Nam Nguyen T.**

M.S. Computer Science | Cloud & DevOps Engineering

- GitHub: [nam-t-ng](https://github.com/nam-t-ng)
- LinkedIn: [nam-ng](https://www.linkedin.com/in/nam-ng/)
