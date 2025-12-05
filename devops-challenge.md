# DevOps Challenge

This document outlines the steps taken to containerize and deploy the Next.js application to a local Kubernetes cluster using Kind.

## 1. Understanding the Project

Analyzed the Next.js application structure, dependencies, and database requirements (PostgreSQL with Prisma).

## 2. Creating the Dockerfile

Created a multi-stage Docker build configuration for the Next.js application with standalone output.

**File:** `Dockerfile`

```bash
docker build -t nextjs-app:v1.0 .
```

## 3. Deploying the Kind Cluster

Set up a local Kubernetes cluster using Kind with the proper port mappings.

**File:** `kind-cluster.yaml`

```bash
kind create cluster --config kind-cluster.yaml
```

Load the Docker image into Kind:

```bash
kind load docker-image nextjs-app:v1.0
```

## 4. Deploying to Kubernetes

Applied the Kubernetes manifests in the following order:

**Files:** `infrastructure/`

```bash
# Create namespace
kubectl apply -f infrastructure/namespace.yaml

# Create database secret
kubectl apply -f infrastructure/database-secret.yaml

# Deploy PostgreSQL database
kubectl apply -f infrastructure/postgres-deployment.yaml

# Run Prisma seed job
kubectl apply -f infrastructure/prisma-seed-job.yaml

# Deploy the application
kubectl apply -f infrastructure/app-deployment.yaml
```

## 5. Lessons Learned

- **Next.js Standalone Mode**:

    - Using standalone output in Next.js significantly reduces the Docker image size and improves deployment efficiency.

    - “Standalone images are excellent for production, but they break any extra functionality such as seeding and tooling.”

- **Prisma Seed Job**: When removing Prisma CLI dependencies from the production build, database seeding must be handled separately through a Kubernetes Job to maintain a lean application image.

