# 🧸 Maxx Toy Shop — Three-Tier E-Commerce DevOps Project

**Maxx Toy Shop** is a containerized three-tier e-commerce web application built to demonstrate end-to-end DevOps practices, including containerization with Docker, automated CI/CD pipelines using **GitHub Actions** and **Jenkins**, automated cloud deployment to **AWS EC2**, and container orchestration with **Kubernetes**.

---

## 🏗️ Architecture Overview

```text
                       ┌───────────────────────────────────────────┐
                       │           CI/CD (GitHub Actions /         │
                       │                 Jenkins)                  │
                       │  Checkout ─► Build ─► Push ─► SSH Deploy  │
                       └─────────────────────┬─────────────────────┘
                                             │
                                             ▼
                                     ┌───────────────┐
                                     │  Docker Hub   │
                                     │ (3 Images)    │
                                     └───────┬───────┘
                                             │ Pull
                                             ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                     AWS EC2 / Kubernetes Cluster                                │
│                                                                                 │
│   User (Port 80) ──► [ Frontend ] ──► [ Backend (Spring Boot) ] ──► [ MySQL ]   │
│                     toystore-front         toystore-back          toystore-data │
│                                                                       │         │
│                                                                  [Persistent    │
│                                                                   Volume]       │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology / Configuration |
| :--- | :--- |
| **Frontend** | Web UI served via container on **Port 80** (`toystore-front`) |
| **Backend** | **Java / Spring Boot** REST API (`toystore-back`) connecting via JDBC |
| **Database** | **MySQL** (`toystore-data`, database: `maxx_toy_shop`) with persistent volume (`mysql_data`) |
| **Containerization** | Docker & Docker Compose (`maxx-toystore-network` bridge network) |
| **Container Registry** | Docker Hub (`shankarmurugaiyan/maxx-toystore-*`) |
| **CI/CD** | GitHub Actions & Jenkins Declarative Pipeline |
| **Orchestration** | Kubernetes (Deployments, Services, ConfigMap, Secret, PVC) |
| **Cloud / Hosting** | AWS EC2 (Linux) |

---

## 📂 Repository Structure

```text
Maxx-toyshop/
├── .github/                 # GitHub Actions CI/CD workflow
├── backend/                 # Spring Boot backend source code & Dockerfile
├── database/                # MySQL initialization scripts & Dockerfile
├── frontend/                # Frontend application source code & Dockerfile
├── k8s/                     # Kubernetes manifests
│   ├── 00-namespace.yml     # Dedicated 'maxx-toyshop' namespace
│   ├── 01-config-secret.yml # ConfigMap (DB host/port/name) & Secret (credentials)
│   ├── 02-mysql.yml         # MySQL Deployment, 5Gi PVC, and ClusterIP Service
│   ├── 03-backend.yml       # Backend Deployment (2 replicas) & ClusterIP Service
│   └── 04-frontend.yml      # Frontend Deployment (2 replicas) & NodePort Service (30080)
├── Jenkinsfile              # Jenkins declarative CI/CD pipeline
├── docker-compose.yml       # Local multi-container setup
└── README.md
```

---

## 🔄 CI/CD Pipeline Workflow

Both **GitHub Actions** and **Jenkins** execute the same automated CI/CD workflow on every push to `main` (or manual trigger):

1. **Checkout Source Code:** Pulls the latest commit and captures the Git commit SHA as the immutable `IMAGE_TAG`.
2. **Docker Hub Authentication:** Logs into Docker Hub securely using `--password-stdin`.
3. **Build & Push Images:** Builds and pushes three separate Docker images tagged with both `<git-sha>` and `latest`:
   * `shankarmurugaiyan/maxx-toystore-database`
   * `shankarmurugaiyan/maxx-toystore-backend`
   * `shankarmurugaiyan/maxx-toystore-frontend`
4. **Automated EC2 Deployment (via SSH):**
   * Verifies/installs Docker on the EC2 host.
   * Creates the isolated Docker bridge network (`maxx-toystore-network`) and persistent volume (`mysql_data`).
   * Pulls the newly built commit-tagged images.
   * Preserves the existing MySQL container (`toystore-data`) if present to prevent data loss, or initializes a new one.
   * Runs a readiness loop (`mysqladmin ping`) until MySQL is healthy before starting the backend.
   * Recreates the Spring Boot backend (`toystore-back`) with live JDBC environment variables (`SPRING_DATASOURCE_URL`, credentials, and `Asia/Kolkata` timezone).
   * Recreates the frontend (`toystore-front`) exposed on port `80`.
5. **Post-Build Cleanup:** Logs out of Docker Hub and removes temporary deployment scripts.

---

## 🔐 Required Secrets & Credentials

### GitHub Actions
Configure under **Settings → Secrets and variables → Actions**:
* **Repository Variable:** `DOCKERHUB_USERNAME` (`shankarmurugaiyan`)
* **Repository Secrets:** `DOCKERHUB_PASSWORD`, `EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`, `MYSQL_ROOT_PASSWORD`

### Jenkins
Configure under **Manage Jenkins → Credentials → Global**:

| Credential ID | Type | Description |
| :--- | :--- | :--- |
| `dockerhub-cred` | Username with password | Docker Hub username & Personal Access Token |
| `ec2-host` | Secret text | EC2 Public IP or DNS |
| `ec2-user` | Secret text | EC2 SSH username (e.g., `ubuntu` / `ec2-user`) |
| `ec2-ssh-key` | Secret file | EC2 `.pem` private key |
| `mysql-root-password` | Secret text | MySQL root password |

---

## 🚀 Deployment Options

### 1. Local Development (Docker Compose)
```bash
git clone [https://github.com/shankarmurugaiyan14/Maxx-toyshop.git](https://github.com/shankarmurugaiyan14/Maxx-toyshop.git)
cd Maxx-toyshop
docker compose up --build -d
```

### 2. Kubernetes Deployment
Apply all manifests in the `k8s/` directory:
```bash
kubectl apply -f k8s/
kubectl get pods,svc -n maxx-toyshop
```
* **Internal Communication:** Managed via Kubernetes CoreDNS using `ClusterIP` services (`mysql-service:3306` and `backend-service:5000`).
* **External Access:** Exposed via `frontend-service` (`NodePort` on port `30080`).

---

## 🔍 Verification Commands

**On EC2 (Docker):**
```bash
sudo docker ps
sudo docker logs -f toystore-back
```

**On Kubernetes:**
```bash
kubectl get pods,svc,endpoints -n maxx-toyshop
kubectl logs -l app=backend -n maxx-toyshop
```

---

## 👤 Author

**Shankar Murugaiyan**  
GitHub: [@shankarmurugaiyan14](https://github.com/shankarmurugaiyan14)
