# ⭐ Starbuck App Deployment Project

Welcome to the **Starbuck Clone Deployment Project**!  
This project demonstrates how to deploy a **StarBucks Clone Next.js application** on a **Kubernetes cluster** using modern **DevOps** and **DevSecOps** practices.

---

## 🛠️ Tools & Services

- **Version Control:** GitHub  
- **CI/CD:** Jenkins  
- **Code Quality:** SonarQube  
- **Containerization:** Docker  
- **Orchestration:** Kubernetes (local/on-premises)  
- **Monitoring:** Prometheus, Grafana  
- **Security:** OWASP, Trivy  
- **Infrastructure as Code (IaC):** Terraform  

---

## 🚦 Project Stages

### Phase 1 – Docker Deployment
- Containerize the Next.js application using Docker
- Build and push Docker images to a container registry
- Run the application in a Docker container locally

### Phase 2 – Kubernetes Deployment & Monitoring (Local)
- Deploy the application to a **local/on-premises Kubernetes cluster** (Minikube, Kind, or bare-metal)
- Set up **Prometheus** and **Grafana** for monitoring and visualization of application and cluster metrics
- Use **Trivy** for vulnerability scanning and follow **OWASP** security best practices
- Access the application locally via **port forwarding** or **Ingress controller**

---

<img width="1344" height="768" alt="Whisk_722a704ae18d4a38e8546cb3f21498c8dr" src="https://github.com/user-attachments/assets/d5d00a2e-3db9-483c-8765-6edc6211193b" />

## 📂 Code Repository

Explore, clone, or contribute to the project:  
[GitHub Repository](https://github.com/shivani0234/starbucks-devsecops-project)

---

## ⚡ Quick Start (Local Setup)

## 1. Clone the Repository
 git clone https://github.com/shivani0234/starbucks-devsecops-project.git
cd starbucks-devsecops-project

## 2. Docker Setup
Build Docker Image
docker build -t starbucks-app .
Run Application in Docker Container
docker run -p 3000:3000 starbucks-app
Verify Docker Container
Open browser: http://localhost:3000
Check logs:
docker logs <container_id>
Stop & Remove Docker Container
docker stop <container_id>
docker rm <container_id>

## 3. Kubernetes Deployment (Local)
Apply Kubernetes Manifests
kubectl apply -f kubernetes/
Verify Pods & Services
kubectl get pods
kubectl get svc
Access Application via Port Forwarding
kubectl port-forward svc/starbucks-service 3000:3000
Open browser: http://localhost:3000

## 4. Monitoring Setup
Prometheus
Access Prometheus dashboard: http://localhost:9090
Verify application metrics
Grafana
Access Grafana dashboard: http://localhost:3000
Import dashboards for visualization
Connect to Prometheus as a data source

<img width="1344" height="768" alt="Whisk_de9e23cb389b9fe8a39441daa142a550dr" src="https://github.com/user-attachments/assets/a8282010-8550-44a7-b510-f7c3b9ba3bb2" />
<img width="1344" height="768" alt="Whisk_7ca1a4c42be3eada9fe4f17a828aaf2fdr" src="https://github.com/user-attachments/assets/0b3507cd-f1e4-4e8f-b4fa-9e6c5b2b303b" />




## 5. Security & Compliance
Scan Docker images and Kubernetes manifests using Trivy
trivy image starbucks-app
Follow OWASP best practices for application and container security
# 🚀 Contribution
Contributions are welcome!
Open issues or submit pull requests to improve the project
