# oddball-code-challenge-repo-1755890932972

# Coding Challenge

## Problem Description
Hello,

In this challenge, you will be required to automate the deployment of a simple web application to a Kubernetes cluster using Jenkins as the CI/CD tool and Github Actions. The web application will require a database, so you also need to provision and configure an AWS RDS instance using Terraform.

You will be provided with a simple web application codebase hosted on Github. Your task is to create a Jenkinsfile and Terraform scripts to automate the deployment of this application and its infrastructure. 

The Jenkinsfile should define a pipeline that does the following:

- Clones the application's repository
- Builds a Docker image for the application
- Pushes the image to a Docker registry
- Deploys the application to a Kubernetes cluster

The Terraform scripts should provision the following resources on AWS:

- An RDS instance for the application's database
- An S3 bucket for storing the application's static files

Finally, you'll need to write a brief documentation on how to use these scripts and the Jenkins pipeline to deploy the application.

## Requirements
- Create a Jenkinsfile to automate the build and deployment of the application
- Create Terraform scripts to provision an RDS instance and an S3 bucket
- Write a brief documentation on how to use these resources

## Technical Specifications
- The application is a simple Node.js web application
- The deployment target is a Kubernetes cluster
- Use Jenkins as the CI/CD tool
- Use Github Actions for source code management
- Use Terraform for infrastructure provisioning
- Use AWS for hosting the RDS instance and the S3 bucket

## Evaluation Criteria
- The Jenkinsfile correctly automates the build and deployment process
- The Terraform scripts correctly provision the required AWS resources
- The documentation clearly explains how to use these resources
- The solution shows understanding of DevOps best practices

## Submission Instructions
Please submit a link to a Github repository containing all the code and documentation for this challenge. Ensure that all scripts and documentation are well-commented. The repository should contain:

- Jenkinsfile
- Terraform scripts
- README.md with usage instructions

Good luck!

Starter Code Files:

- Jenkinsfile
- main.tf (Terraform script)
- README.md (Documentation)

Note: There are some bugs in the starter code files. It is part of the challenge to identify and fix these bugs.