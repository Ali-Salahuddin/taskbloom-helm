# TaskBloom

TaskBloom is a full-stack task management application built with the MERN stack and deployed using Kubernetes and Helm.

---

## 🚀 Tech Stack

* **Frontend:** React
* **Backend:** Node.js / Express
* **Containerization:** Docker
* **Orchestration:** Kubernetes
* **Package Manager:** Helm

---

## 📁 Project Structure

```
task_bloom/
├── backend/            # Express API
├── frontend/           # React app
├── taskbloom_helm/     # Helm chart for deployment
└── README.md
```

---

## ⚙️ How to Run (Kubernetes + Helm)

### 1. Deploy using Helm

```bash
helm upgrade --install taskbloomhelm ./taskbloom_helm -n taskbloom-helm --create-namespace
```

---

### 2. Check running pods

```bash
kubectl get pods -n taskbloom-helm
```

---

### 3. Access the application

```bash
kubectl port-forward service/frontend 8080:80 -n taskbloom-helm
```

Open in browser:

```
http://localhost:8080
```

---

## 🔗 Backend Service

Inside Kubernetes, the frontend communicates with backend using:

```
http://backend:5000
```

---

## 🧠 Key Features

* Full-stack MERN application
* Dockerized services
* Kubernetes deployment
* Custom Helm chart
* Namespaced deployment

---

## 📌 Notes

* NodePorts are used for exposing services
* Port-forwarding is used for local access
* Helm manages deployment lifecycle

---

## 📈 Future Improvements

* Add Ingress for clean URLs
* CI/CD pipeline using GitHub Actions
* Environment-based configuration
