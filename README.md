# 🧳 Travel Booking System – Kubernetes & Ansible Deployment

## 📘 Project Overview
This project demonstrates the **deployment of a full-stack Travel Booking System** using **Kubernetes** for orchestration, **Docker** for containerization, and **Ansible** for automation and configuration management.

The goal is to achieve **scalability**, **automation**, and **high availability** through Infrastructure as Code (IaC).  
The Travel Booking System enables users and travel agencies to handle **trip planning, booking confirmations, and payments** efficiently.

---

## 🌐 Project Links (Provided in Question)
- **Fullstack Application Source:** [https://tinyurl.com/pj4eu78v](https://tinyurl.com/pj4eu78v)  
- **Dockerfiles & Ansible Templates:** [https://tinyurl.com/5us7tyyx](https://tinyurl.com/5us7tyyx)

---

## 🏗️ Project Architecture

TRAVEL-BOOKING-SYSTEM/
│
├── travel-app/ # Full-stack application (frontend + backend)
│ ├── travel_booking_backend/ # Node.js / Express API server
│ └── travel_booking_frontend/ # React / Angular / Vue frontend app
│
├── travel-templates/ # Deployment templates
│ ├── ansible/ # Ansible playbook and inventory
│ │ ├── inventory
│ │ ├── site.yml
│ │ └── group_vars/
│ │ └── all.yml
│ └── k8s/ # Kubernetes manifests
│ ├── namespace.yml
│ ├── config.yml
│ ├── backend-deploy.yml
│ ├── frontend-deploy.yml
│ └── hpa.yml
│
└── travel-deploy/ # Combined deployment folder (for GitHub)
├── app/
├── templates/
└── README.md

yaml
Copy code

---

## ⚙️ Technologies Used

| Tool | Purpose |
|------|----------|
| **Docker** | Containerizes the frontend and backend applications |
| **Kubernetes** | Orchestrates containers and manages scaling & networking |
| **Ansible** | Automates deployment to Kubernetes cluster |
| **YAML** | Defines Kubernetes manifests and Ansible playbooks |
| **Node.js / React.js** | Backend and frontend technologies of the Travel Booking System |
| **Minikube / Docker Desktop** | Local Kubernetes environment |

---

## 🚀 Deployment Procedure

### **Step 1 – Prerequisites**
Ensure the following are installed:
- Docker  
- Kubernetes (Minikube or Docker Desktop with K8s enabled)  
- Ansible  
- Git  
- Kubectl CLI  

---

### **Step 2 – Clone the Repositories**
Clone the provided project sources:
```bash
git clone https://tinyurl.com/pj4eu78v travel-app
git clone https://tinyurl.com/5us7tyyx travel-templates
Move them into a common project directory:

bash
Copy code
mkdir travel-deploy
mv travel-app travel-deploy/app
mv travel-templates travel-deploy/templates
cd travel-deploy
Step 3 – Build Docker Images
Build Docker images for backend and frontend:

bash
Copy code
docker build -t travel-backend ./app/travel_booking_backend
docker build -t travel-frontend ./app/travel_booking_frontend
(Optional) Push to Docker Hub:

bash
Copy code
docker login
docker tag travel-backend username/travel-backend:latest
docker tag travel-frontend username/travel-frontend:latest
docker push username/travel-backend:latest
docker push username/travel-frontend:latest
Step 4 – Review Kubernetes Manifests
Inside templates/k8s/, you’ll find YAML manifests for:

Namespace: Creates isolated environment (travel)

ConfigMap: Stores app configurations

Backend Deployment & Service: Runs backend on port 8080

Frontend Deployment & Service: Exposes frontend via LoadBalancer on port 80

HPA: Enables horizontal pod autoscaling

Apply manually (if needed):

bash
Copy code
kubectl apply -f templates/k8s/namespace.yml
kubectl apply -f templates/k8s/config.yml
kubectl apply -f templates/k8s/backend-deploy.yml
kubectl apply -f templates/k8s/frontend-deploy.yml
kubectl apply -f templates/k8s/hpa.yml
Step 5 – Deploy Using Ansible (Automation)
Run the playbook that automates the Kubernetes deployment:

bash
Copy code
ansible-playbook -i templates/ansible/inventory templates/ansible/site.yml
This playbook:

Applies Kubernetes manifests in the correct order

Ensures namespace creation

Verifies pod rollout status

Enables scalability with HPA

Step 6 – Verify Deployment
Check pods and services:

bash
Copy code
kubectl get all -n travel
Check rollout status:

bash
Copy code
kubectl rollout status deployment/travel-backend -n travel
kubectl rollout status deployment/travel-frontend -n travel
Step 7 – Access the Application
If using Minikube:

bash
Copy code
minikube service travel-frontend-service -n travel
This will open the Travel Booking frontend in your browser.

📦 Expected Output
✅ Backend and Frontend pods running successfully
✅ Services exposed (frontend via LoadBalancer, backend via ClusterIP)
✅ Namespace isolation (travel)
✅ Automatic scaling via HPA
✅ Ansible automated deployment logs

🧠 Key Learnings
How to containerize applications with Docker

How to deploy applications on Kubernetes

How to use Ansible for CI/CD automation

How to manage scaling and availability with HPA

🔍 Troubleshooting
Issue	Possible Cause	Solution
ansible-playbook not recognized	Ansible not installed in Windows	Use WSL and install Ansible via sudo apt install ansible -y
ImagePullBackOff	Image not found	Push Docker images to Docker Hub and update image name in YAML
Service not accessible	Wrong service type or port mapping	Verify with kubectl describe service <name>
Pods stuck in pending	Insufficient resources	Restart Minikube or increase memory

🧾 Author & Credits
Developed for: Cognizant Technology Solutions – Cloud-Native Modernization Project
Created by: Your Name
Tools Used: Docker · Kubernetes · Ansible · Minikube · Git

🏁 Final Outcome
This project successfully demonstrates:

Deployment of a full-stack web application on Kubernetes

Automation using Ansible playbooks

Scalability through Horizontal Pod Autoscaler (HPA)

End-to-end CI/CD style deployment pipeline

🖋️ Example GitHub Repo Structure (Final Upload)
arduino
Copy code
travel-deploy/
├── app/
│   ├── travel_booking_backend/
│   └── travel_booking_frontend/
├── templates/
│   ├── ansible/
│   │   ├── inventory
│   │   ├── site.yml
│   │   └── group_vars/all.yml
│   └── k8s/
│       ├── namespace.yml
│       ├── backend-deploy.yml
│       ├── frontend-deploy.yml
│       └── hpa.yml
└── README.md
✅ Final Note:
This repository showcases a complete cloud-native deployment pipeline using Ansible, Docker, and Kubernetes — fulfilling the goal of automating a scalable and high-availability Travel Booking System deployment.

yaml
Copy code

---

### 🪄 Instructions to Upload
1. In your `travel-deploy` folder, create a new file named `README.md`.  
2. Copy all the text above and paste it in.  
3. Save the file.  
4. Run:
   ```bash
   git add README.md
   git commit -m "Added detailed README"
   git push
Go to your GitHub repo — you’ll see this README beautifully formatted at the top.
