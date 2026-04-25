# Brain Tasks App - DevOps Deployment

## Project Overview

This project demonstrates a complete DevOps pipeline for deploying a frontend application using Docker, AWS ECR, AWS EKS, AWS CodeBuild, AWS CodePipeline, and Amazon CloudWatch.

The application is a static frontend (built using Vite) and is served using Nginx.

---

## Architecture

GitHub → CodePipeline → CodeBuild → ECR → EKS → LoadBalancer → Browser

---

## Project Structure

Brain-Tasks-App/

* dist/ (Production build files)
* Dockerfile (Docker configuration)
* nginx.conf (Nginx configuration)
* deployment.yaml (Kubernetes Deployment)
* service.yaml (Kubernetes Service)
* buildspec.yml (CodeBuild configuration)
* package.json
* README.md
<img width="1269" height="308" alt="image" src="https://github.com/user-attachments/assets/c8a0b0dc-41af-4f85-bcd2-d570dd4e3714" />

---

## Prerequisites

* AWS account
* IAM user with required permissions
* Ubuntu EC2 instance
* Installed tools:

  * Docker
  * AWS CLI
  * kubectl
  * eksctl

---

## Step 1: Clone Repository

git clone https://github.com/Vennilavanguvi/Brain-Tasks-App.git
cd Brain-Tasks-App
<img width="1269" height="308" alt="image" src="https://github.com/user-attachments/assets/b16d5750-a0f9-4afa-9b66-d5d9ea07f842" />

---

## Step 2: Run Application Locally

npm install
npm run build
npm install -g serve
serve -s dist -l 3000

Access the application using:
http://3.85.49.152:3000
<img width="1911" height="967" alt="image" src="https://github.com/user-attachments/assets/8038160e-1d19-47d0-be50-88902f562c37" />
<img width="1591" height="383" alt="image" src="https://github.com/user-attachments/assets/91958b30-1a20-41ce-8ff3-49f401d0ddbc" />


---

## Step 3: Dockerize Application

Dockerfile:

FROM public.ecr.aws/nginx/nginx:alpine

COPY dist/ /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 3000

CMD ["nginx", "-g", "daemon off;"]

---

## Build and Run Docker

docker build -t brain-app .
docker run -d -p 3000:3000 brain-app

<img width="1603" height="513" alt="image" src="https://github.com/user-attachments/assets/fe619cf1-94d7-4e28-b845-d23776decac9" />

---

## Step 4: Push to AWS ECR

aws ecr create-repository --repository-name brain-app --region us-east-1

aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 355653384808.dkr.ecr.us-east-1.amazonaws.com

docker tag brain-app:latest 355653384808.dkr.ecr.us-east-1.amazonaws.com/brain-app:latest
docker push 355653384808.dkr.ecr.us-east-1.amazonaws.com/brain-app:latest

<img width="1900" height="827" alt="image" src="https://github.com/user-attachments/assets/cdfa8365-e697-469e-8fde-466c38cd2d46" />


---

## Step 5: Create EKS Cluster

eksctl create cluster --name brain-cluster --region us-east-1 --nodes 2
<img width="1918" height="810" alt="image" src="https://github.com/user-attachments/assets/14e466ad-e3b3-401d-a5eb-daf9bf1a2e45" />

---

## Step 6: Kubernetes Deployment

deployment.yaml:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: brain-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: brain-app
  template:
    metadata:
      labels:
        app: brain-app
    spec:
      containers:
      - name: brain-app
        image: 355653384808.dkr.ecr.us-east-1.amazonaws.com/brain-app
        ports:
        - containerPort: 3000

service.yaml:

apiVersion: v1
kind: Service
metadata:
  name: brain-service
spec:
  type: LoadBalancer
  selector:
    app: brain-app
  ports:
    - port: 80
      targetPort: 3000

Deploy commands:

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

Check status:

kubectl get pods
<img width="712" height="104" alt="image" src="https://github.com/user-attachments/assets/1c95f344-db4b-4d66-a026-6b2456b177fd" />

kubectl get svc
<img width="1503" height="107" alt="image" src="https://github.com/user-attachments/assets/cf0c1b92-bce6-4fe2-a76f-4dd44c4f08cc" />

---

## Step 7: CI/CD with CodeBuild

version: 0.2

env:
  variables:
    AWS_REGION: us-east-1
    ECR_REPO: brain-app
    IMAGE_TAG: latest

phases:
  install:
    commands:
      - echo Installing kubectl
      - curl -LO https://dl.k8s.io/release/v1.34.0/bin/linux/amd64/kubectl
      - chmod +x kubectl
      - mv kubectl /usr/local/bin/

  pre_build:
    commands:
      - echo Logging into ECR
      - aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin 355653384808.dkr.ecr.$AWS_REGION.amazonaws.com

  build:
    commands:
      - echo Build Docker image
      - docker build -t $ECR_REPO:$IMAGE_TAG .
      - docker tag $ECR_REPO:$IMAGE_TAG 355653384808.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO:$IMAGE_TAG

  post_build:
    commands:
      - echo Push image
      - docker push 355653384808.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO:$IMAGE_TAG
      - echo Deploy to EKS
      - aws eks update-kubeconfig --region $AWS_REGION --name brain-cluster
      - kubectl apply -f deployment.yaml
      - kubectl apply -f service.yaml


---

## Step 8: CodePipeline

Pipeline stages:

* Source: GitHub repository
* Build: CodeBuild project
* Deploy: EKS using kubectl

<img width="1892" height="820" alt="image" src="https://github.com/user-attachments/assets/04b754d6-3188-49b5-90f8-5b5956343a6f" />
<img width="1894" height="826" alt="image" src="https://github.com/user-attachments/assets/27146bbf-0ca1-48e6-a710-0bdc71b8c707" />
<img width="1920" height="480" alt="image" src="https://github.com/user-attachments/assets/e2612f26-a085-4282-abc9-6ba521c06c8a" />



---

## Step 9: Monitoring

Monitoring is done using Amazon CloudWatch for build logs and Kubernetes logs for application status.
<img width="1584" height="635" alt="image" src="https://github.com/user-attachments/assets/ab06155f-bbec-495f-b772-ae44c3f57225" />
<img width="1869" height="807" alt="image" src="https://github.com/user-attachments/assets/b66c0ff8-fd6f-453a-8310-15ce83fa9590" />
<img width="1897" height="821" alt="image" src="https://github.com/user-attachments/assets/07153102-38a3-4b68-9dff-1529dd7e7539" />



---

## Output

* Application deployed on AWS EKS
* Accessible through LoadBalancer external IP
* CI/CD pipeline automates build and deployment
* ARN: **http://ad3569d65dcba4f3aab22a739d732bbd-464478403.us-east-1.elb.amazonaws.com**

  <img width="1919" height="955" alt="image" src="https://github.com/user-attachments/assets/08069064-6df4-4562-9295-ff24da065ca7" />


---

## Learnings

* Docker containerization
* Kubernetes deployment
* AWS DevOps services integration
* CI/CD pipeline setup
* Monitoring and logging
