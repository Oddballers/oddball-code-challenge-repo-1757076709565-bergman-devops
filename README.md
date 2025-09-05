# oddball-code-challenge-repo-1757076709565-bergman-devops

```markdown
# Coding Challenge

## Problem Description

Hello Josh! As a prospective DevOps Engineer at Oddball, you will be involved in creating and documenting CI/CD jobs and building out DevOps best practices in the federal space. To assess your skills in this area, we have prepared a coding challenge that focuses on creating a CI/CD pipeline using GitHub Actions. This challenge will require you to create a basic infrastructure using Terraform and to write an Ansible playbook to automate the deployment process. 

## Requirements

1. **GitHub Actions**: Create a GitHub Actions workflow that triggers on any push to the main branch of your repository. The workflow should build a Docker image and push it to a container registry.
2. **Terraform**: Write a Terraform configuration file to set up an AWS environment that includes:
   - An S3 bucket for storing application artifacts.
   - An RDS instance for a sample database.
3. **Ansible**: Write an Ansible playbook that:
   - Pulls the Docker image from the registry.
   - Deploys a container on an ECS cluster.
   - Ensures that the application is running.

## Technical Specifications

1. **GitHub Actions Workflow**: 
   - Create a `.github/workflows/ci-cd.yml` file.
   - Use Docker build and push actions.
   - Set up environment variables for AWS credentials and container registry.

2. **Terraform Configuration**: 
   - Create a `main.tf` file.
   - Use the AWS provider.
   - Ensure that the S3 bucket and RDS instance are correctly configured.

3. **Ansible Playbook**:
   - Create a `deploy.yml` file.
   - Ensure that it uses the appropriate modules for Docker and AWS ECS.
   - Include error handling in the playbook.

## Evaluation Criteria

- **Functionality**: The code should work as intended without errors, and all required components must be present.
- **Code Quality**: The code should follow best practices, including clear naming conventions and appropriate comments.
- **Documentation**: Each part of the code should be well-documented to explain its purpose and functionality.
- **Terraform & Ansible Usage**: Proper use of Terraform and Ansible modules and syntax.

## Submission Instructions

1. Fork the provided GitHub repository (link to be provided separately).
2. Create a new branch for your implementation.
3. Push your changes to your forked repository.
4. Create a pull request back to the main repository.
5. Ensure that your pull request includes a README.md file that explains how to set up and run your CI/CD pipeline, as well as any assumptions you've made.

## Starter Code Files

Below you will find the starter code files with intentional bugs for you to fix:

### 1. `Dockerfile`
```dockerfile
# Dockerfile

FROM python:3.8

WORKDIR /app

COPY requirements.txt requirements.txt

# Install dependencies
RUN pip install -r requirements.txt

COPY . .

# Start the application
CMD ["python", "app.py"]
```

### 2. `main.tf`
```hcl
# Terraform Configuration

provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-app-bucket"
  acl    = "private"
}

resource "aws_db_instance" "app_db" {
  identifier = "my-app-db"
  engine     = "mysql"
  username   = "admin"
  password   = "password"
  db_name    = "myappdb"
}
```

### 3. `deploy.yml`
```yaml
# Ansible Playbook

- name: Deploy Application
  hosts: all
  tasks:
    - name: Pull Docker image
      docker_image:
        name: myrepo/myapp
        tag: latest
        pull: true

    - name: Run Docker container
      docker_container:
        name: myapp
        image: myrepo/myapp:latest
        state: started
        ports:
          - "80:80"
```

Feel free to modify the starter code as needed for your implementation.
```