# QualiBytesShop — End-to-End DevSecOps & GitOps Pipeline on AWS

An automated, cloud-native deployment architecture for **QualiBytesShop**, a full-stack Next.js 14 and MongoDB e-commerce application. This project demonstrates a production-grade **DevSecOps** and **GitOps** workflow using Terraform, Jenkins, Trivy, AWS EKS, ArgoCD, Prometheus, and Grafana.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph P1 [Phase 1: Infrastructure as Code]
        TF[Terraform] -->|State| S3[S3 and DynamoDB]
        TF -->|Creates| AWS[AWS VPC and IAM]
        AWS --> EC2[EC2 Server]
        AWS --> EKS[EKS Cluster]
    end

    subgraph P2 [Phase 2: CI and DevSecOps]
        Dev[Developer] -->|Push| GH[GitHub Repo]
        GH -->|Webhook| Jen[Jenkins CI]
        Jen -->|Build| Doc[Docker Image]
        Doc -->|Scan| Tri[Trivy CVE Scan]
        Tri -->|Push| Reg[ECR or DockerHub]
        Tri -->|Tag| GitOps[GitOps Manifests]
    end

    subgraph P3 [Phase 3: GitOps and EKS]
        Usr[End User] -->|HTTPS| Ing[NGINX Ingress]
        Ing --> Svc[ClusterIP Service]
        Svc --> App[Next.js App Pods]
        HPA[HPA AutoScaler] -.-> App
        App -->|Port 27017| DB[MongoDB StatefulSet]
        DB --> PVC[PVC] --> PV[AWS EBS]
        Argo[ArgoCD] -->|Sync| App
        Prom[Prometheus] -->|Metrics| App
        Graf[Grafana UI] --> Prom
    end

    EC2 -.-> Jen
    GitOps --> Argo
    EKS -.-> P3
```

---

## 🚀 Workflow Breakdown

### Phase 1: Infrastructure as Code (Terraform)
* **Network & Security:** Provisions an isolated custom **AWS VPC** with public/private subnets and fine-grained **IAM** roles following the principle of least privilege.
* **State Management:** Configures an **AWS S3** backend for remote state storage paired with **DynamoDB** for state locking to prevent concurrent execution conflicts.
* **Compute Layer:** Spins up an **AWS EKS** cluster with managed worker nodes for container orchestration, alongside a dedicated **EC2** instance bootstrapped via `install_tools.sh` to host the CI server.

### Phase 2: Continuous Integration & DevSecOps (GitHub + Jenkins)
* **Automated Triggers:** Code pushes to the Next.js/TypeScript repository trigger a **GitHub Webhook** to initiate the Jenkins pipeline.
* **Modular Pipelines:** Uses **Jenkins Shared Libraries** to standardize build, test, and scan stages across services.
* **Shift-Left Security:** Builds the application image from the `Dockerfile` and executes a **Trivy** vulnerability scan. Pipelines automatically fail if critical CVEs are detected.
* **Artifact & Manifest Automation:** Verified images are pushed to **Docker Hub / AWS ECR**, and Jenkins automatically commits the updated image tag to the `kubernetes/` manifests in the GitOps repository.

### Phase 3: GitOps Delivery, Orchestration & Telemetry (AWS EKS)
* **Pull-Based Continuous Delivery:** **ArgoCD** continuously monitors the GitOps repository, automatically syncing manifest updates to the EKS cluster while enabling one-click rollbacks.
* **Ingress & Auto-Scaling:** External traffic enters securely over **HTTPS (`:443`)** via an **NGINX Ingress Controller** (`kubernetes/10-ingress.yaml`), routing through a **ClusterIP Service** to Next.js 14 pods (`:3000`). A **Horizontal Pod Autoscaler (HPA)** dynamically scales pods based on CPU/memory demand.
* **Stateful Data Persistence:** MongoDB (`:27017`) runs as a Kubernetes **StatefulSet** connected to a **PersistentVolumeClaim (PVC)** backed by **AWS EBS**, guaranteeing data durability across pod restarts.
* **Observability Stack:** **Prometheus** (deployed via Helm) scrapes real-time cluster and pod metrics, visualized through a standalone **Grafana** dashboard for uptime and performance monitoring.

---

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Application** | Next.js 14 (TypeScript), Mongoose ODM, MongoDB |
| **Cloud & IaC** | AWS (VPC, EKS, EC2, S3, DynamoDB, EBS, IAM), Terraform |
| **CI & DevSecOps** | GitHub, Jenkins (Shared Libraries), Docker, Trivy, AWS ECR / Docker Hub |
| **CD & Orchestration** | Kubernetes (EKS), ArgoCD, NGINX Ingress, Helm, HPA |
| **Monitoring** | Prometheus, Grafana |
EOF

