
# 🐮 Wisecow – Kubernetes Deployment with TLS & CI/CD

<div align="center">

![Wisecow Banner](screenshots/wisecow-banner.png)

**Containerization | Kubernetes | TLS | GitHub Actions CI/CD**

</div>

## 📌 Project Overview

Wisecow is a DevOps project focused on containerizing a web application, deploying it on Kubernetes, enabling secure HTTPS communication using TLS, and automating the build process using GitHub Actions.

## 🎯 Project Objectives

- Containerize the Wisecow application using Docker.
- Deploy the application on Kubernetes.
- Configure Kubernetes Services and Ingress.
- Enable secure HTTPS communication using TLS.
- Automate Docker image builds using GitHub Actions.
- Implement a CI/CD pipeline.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Linux (Ubuntu) | Development environment |
| Shell Scripting | Application execution |
| Docker | Containerization |
| Kubernetes | Container orchestration |
| Git & GitHub | Version control |
| GitHub Actions | CI/CD automation |
| TLS/SSL | Secure communication |
| YAML | Kubernetes configuration |

## 📂 Project Structure

```text
wisecow-k8s-tls-cicd/
│
├── .github/
│   └── workflows/
│       └── docker-build.yml
│
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
│
├── screenshots/
│   ├── wisecow-banner.png
│   └── wisecow-output.webp
│
├── dockerfile
├── wisecow.sh
├── .gitignore
└── README.md
```

## ⚙️ Prerequisites

Make sure the following tools are installed:

- Ubuntu / Linux
- Docker
- Kubernetes (Minikube or another cluster)
- kubectl
- Git
- OpenSSL

Install application dependencies:

```bash
sudo apt update
sudo apt install fortune-mod cowsay -y
```

## 🐳 Step 1: Clone the Repository

```bash
git clone https://github.com/mullafurqan/wisecow-k8s-tls-cicd.git

cd wisecow-k8s-tls-cicd
```

## 🐳 Step 2: Build and Run Docker Image

Build the Docker image:

```bash
docker build -t wisecow:latest -f dockerfile .
```

Run the container:

```bash
docker run -d -p 4499:4499 --name wisecow wisecow:latest
```

Access the application:

```text
http://localhost:4499
```

## ☸️ Step 3: Kubernetes Deployment

Check Kubernetes cluster:

```bash
kubectl get nodes
```

Deploy Kubernetes resources:

```bash
kubectl apply -f k8s/
```

Verify deployment:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

Check application logs:

```bash
kubectl logs -l app=wisecow
```

## 🔐 Step 4: TLS Configuration

Generate a self-signed TLS certificate:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout tls.key \
-out tls.crt \
-subj "/CN=wisecow.local"
```

Create a Kubernetes TLS secret:

```bash
kubectl create secret tls wisecow-tls \
--cert=tls.crt \
--key=tls.key
```

Verify TLS secret:

```bash
kubectl get secrets
```

Configure the Kubernetes Ingress resource to use the TLS secret and enable HTTPS access.

## 🔄 Step 5: CI/CD Using GitHub Actions

GitHub Actions automates the Docker image build and publishing process.

### CI/CD Workflow

1. Developer pushes code to GitHub.
2. GitHub Actions workflow gets triggered.
3. Docker image is built automatically.
4. Docker image is pushed to the container registry.
5. The image is available for Kubernetes deployment.

Configure repository secrets:

**GitHub → Settings → Secrets and variables → Actions**

Example secrets:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

## 🏗️ Project Architecture

```text
       Developer
           |
           v
       Git Push
           |
           v
    GitHub Repository
           |
           v
    GitHub Actions
           |
           v
      Docker Build
           |
           v
    Container Registry
           |
           v
    Kubernetes Cluster
           |
           v
       Wisecow Pod
           |
           v
    Kubernetes Service
           |
           v
      Ingress + TLS
           |
           v
       HTTPS Access
```

## 🖥️ Application Output

The Wisecow application is successfully deployed and accessible through HTTPS using TLS.

<div align="center">

![Wisecow Application Output](screenshots/wisecow-output.png)

**Application URL:** https://wisecow.local:8443

</div>

## 🔍 Step 6: Verify Deployment

Check Kubernetes resources:

```bash
kubectl get all
```

Check Ingress:

```bash
kubectl get ingress
```

Check TLS configuration:

```bash
kubectl describe ingress
```

Test HTTPS:

```bash
curl -k https://wisecow.local:8443
```

Note: Configure hostname resolution and the Ingress controller before accessing the application.

## 🔒 Security Considerations

- TLS encryption for secure communication.
- Kubernetes Secrets for certificate management.
- GitHub Secrets for sensitive credentials.
- Avoid committing private keys and certificates.
- Use trusted certificates in production.

## 📚 What I Learned

Through this project, I gained practical experience in:

- Docker image creation and containerization.
- Kubernetes deployments and services.
- Kubernetes Ingress and TLS configuration.
- GitHub Actions CI/CD automation.
- Container registry integration.
- Linux commands and shell scripting.
- Troubleshooting containerized applications.

## 👨‍💻 Author

**Furqan Mulla**

GitHub: [mullafurqan](https://github.com/mullafurqan)

Project Repository: [Wisecow Kubernetes TLS CI/CD](https://github.com/mullafurqan/wisecow-k8s-tls-cicd)

---

⭐ If you find this project useful, feel free to explore the repository!

**The best is yet to come!**
  
