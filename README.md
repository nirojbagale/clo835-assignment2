# CLO835 Assignment 2

This repo contains Kubernetes manifests for deploying the CLO835 Assignment 1 two-tier app (web + MySQL) onto a single-node kind cluster running on an Amazon Linux EC2 instance.

## Structure
- k8s/00-namespaces: namespaces
- k8s/01-pods: pod manifests
- k8s/02-replicasets: replicaset manifests
- k8s/03-deployments: deployment manifests
- k8s/04-services: service manifests
- report/: assignment report (questions + challenges)
- recording/: notes/script for demo recording

Author: Niroj Bagale

📦 CLO835 Assignment 2
Kubernetes Deployment of a 2-Tier Containerized Application
👨‍💻 Author

Niroj Bagale
Seneca College – CLO835

📌 Assignment Overview

This project demonstrates the deployment of a containerized 2-tier web application (Flask + MySQL) on a single-node Kubernetes cluster created using kind on an Amazon Linux EC2 instance.

The application was originally containerized in Assignment 1 and stored in Amazon ECR.
In this assignment, it is deployed using Kubernetes manifests including:

Pod

ReplicaSet

Deployment

Service (NodePort & ClusterIP)

The deployment also demonstrates rolling updates and version upgrades.

🏗️ Architecture

Client Browser
⬇
Web Application (Flask – Port 8080)
⬇
MySQL Database (Port 3306)

Key Components Used:

Amazon EC2

Amazon ECR

Docker

Kubernetes (kind)

kubectl

NodePort Service

ClusterIP Service

🚀 Implementation Steps

Provisioned Amazon Linux EC2 instance

Installed Docker, kubectl, and kind

Created a single-node Kubernetes cluster

Built and pushed container images to Amazon ECR

Deployed MySQL and Web application using:

Pod manifests

ReplicaSet manifests

Deployment manifests

Exposed:

Web application via NodePort (30000)

MySQL via ClusterIP

Performed rolling update to deploy new application version

📂 Repository Structure
k8s/
 ├── 00-namespaces/
 ├── 01-pods/
 ├── 02-replicasets/
 ├── 03-deployments/
 └── 04-services/

report/
recording/
🔐 Security Considerations

No credentials are stored in the repository

Docker images stored securely in Amazon ECR

MySQL exposed internally using ClusterIP only

Web application exposed externally using NodePort

🔄 Rolling Update Demonstration

The web application image version was updated from v1 to v2 using Kubernetes deployment rollout strategy without downtime.

🎥 Recording

A demonstration video shows:

Cluster verification

Pod creation

ReplicaSet scaling

Deployment rollout

NodePort access

Version update