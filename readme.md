# 🚀 Kubernetes Nginx Ingress Controller – Path-Based Routing Demo

This project is a complete hands-on demonstration of Kubernetes Ingress Controller using NGINX.  
It showcases how multiple applications are deployed on Kubernetes, exposed internally using Services, and routed externally using path-based Ingress rules.

---

## 📌 Project Overview

- Kind cluster creation with Ingress support  
- NGINX Ingress Controller installation from scratch  
- Two demo applications (APP1 & APP2) with beautiful UI  
- Multi-replica deployments with health checks  
- Path-based routing (/app1 and /app2)  
- ConfigMap-based application configuration  
- Production-ready resource limits and probes  
- Complete traffic flow understanding  

---

## 📂 Repository Structure

```
nginx-ingress-demo/
│
├── cluster/
│     └── kind-config.yaml           # Kind cluster configuration with port mappings
│
├── apps/
│     ├── namespace.yaml             # Namespace for applications
│     │
│     ├── app1/
│     │     ├── app1-configmap.yaml  # HTML content for APP1
│     │     ├── app1-deployment.yaml # APP1 deployment with 3 replicas
│     │     └── app1-service.yaml    # ClusterIP service for APP1
│     │
│     └── app2/
│           ├── app2-configmap.yaml  # HTML content for APP2
│           ├── app2-deployment.yaml # APP2 deployment with 3 replicas
│           └── app2-service.yaml    # ClusterIP service for APP2
│
├── ingress/
│     └── ingress.yaml               # Ingress resource with path-based routing
│
├── docs/
│     ├── architecture.png           # Architecture diagram
│     └── traffic-flow.png           # Request flow diagram
│
└── README.md                        # This file
```

---

## ✅ Features Implemented

- ✅ Kind cluster with Ingress port mappings (80, 443)  
- ✅ NGINX Ingress Controller installation  
- ✅ Multi-replica deployments (3 pods per app)  
- ✅ ConfigMap for application HTML content  
- ✅ Resource limits and requests (CPU/Memory)  
- ✅ Liveness and Readiness probes  
- ✅ Path-based routing (`/app1` → APP1, `/app2` → APP2)  
- ✅ Session affinity (sticky sessions)  
- ✅ URL rewriting in Ingress  

---

## 🧱 Architecture (High Level)

1. **Client** sends HTTP request to EC2 public IP  
2. **Kind cluster** receives traffic on port 80  
3. **NGINX Ingress Controller** examines the request path  
4. **Ingress rules** route traffic:
   - `/app1/*` → `app1-service` → `app1-pods`
   - `/app2/*` → `app2-service` → `app2-pods`
5. **Service** load-balances across healthy pod replicas  
6. **Response** flows back through the same path  

---

## 🎯 Traffic Flow Diagram

```
┌──────────┐
│  Client  │
└────┬─────┘
     │ HTTP Request: http://ec2-ip/app1
     ▼
┌────────────────┐
│  EC2 Port 80   │
└────────┬───────┘
     ▼
┌─────────────────────┐
│ Kind Container:80   │
└────────┬────────────┘
     ▼
┌──────────────────────────────┐
│ NGINX Ingress Controller     │
│ (ingress-nginx namespace)    │
└────────┬─────────────────────┘
     │
     │ Examines path: /app1
     ▼
┌──────────────────────┐
│  Ingress Resource    │
│  - /app1 → app1-svc  │
│  - /app2 → app2-svc  │
└────────┬─────────────┘
     ▼
┌──────────────────┐
│  app1-service    │ (ClusterIP)
│  Port: 80        │
└────────┬─────────┘
     │
     │ Load balances across replicas
     ▼
┌─────────────────────────────┐
│  APP1 Pods (3 replicas)     │
│  - app1-pod-xxx             │
│  - app1-pod-yyy             │
│  - app1-pod-zzz             │
└─────────────────────────────┘
```

---

## 🛠️ Prerequisites

Before starting, ensure you have the following installed on your EC2 instance:

- **Docker** (container runtime)
- **Kind** (Kubernetes in Docker)
- **kubectl** (Kubernetes CLI)

### Quick Installation (Ubuntu/Debian):

```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER

# Install Kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

---

## 📦 How to Use This Project

Below are the step-by-step commands to deploy and test the complete setup:

### ✅ 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/nginx-ingress-demo.git
cd nginx-ingress-demo
```

---

### ✅ 2. Create Kind Cluster with Ingress Support

```bash
kind create cluster --config cluster/kind-config.yaml
```

**What this does:**
- Creates a Kind cluster named `nginx-ingress-demo`
- Maps ports 80 and 443 to the host for external access
- Labels the node as `ingress-ready`

**Verify cluster:**
```bash
kubectl cluster-info --context kind-nginx-ingress-demo
kubectl get nodes
```

---

### ✅ 3. Install NGINX Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

**Wait for controller to be ready:**
```bash
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
```

**Verify installation:**
```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

---

### ✅ 4. Create Namespace

```bash
kubectl apply -f apps/namespace.yaml
```

**Verify:**
```bash
kubectl get namespace demo-apps
```

---

### ✅ 5. Deploy APP1 (Hello from APP1)

```bash
# Apply ConfigMap (HTML content)
kubectl apply -f apps/app1/app1-configmap.yaml

# Apply Deployment (3 replicas with health checks)
kubectl apply -f apps/app1/app1-deployment.yaml

# Apply Service (ClusterIP)
kubectl apply -f apps/app1/app1-service.yaml
```

**Verify APP1:**
```bash
kubectl get pods -n demo-apps -l app=app1
kubectl get svc -n demo-apps app1-service
```

---

### ✅ 6. Deploy APP2 (Hello from APP2)

```bash
# Apply ConfigMap
kubectl apply -f apps/app2/app2-configmap.yaml

# Apply Deployment
kubectl apply -f apps/app2/app2-deployment.yaml

# Apply Service
kubectl apply -f apps/app2/app2-service.yaml
```

**Verify APP2:**
```bash
kubectl get pods -n demo-apps -l app=app2
kubectl get svc -n demo-apps app2-service
```

---

### ✅ 7. Create Ingress Resource (Path-Based Routing)

```bash
kubectl apply -f ingress/ingress.yaml
```

**Verify Ingress:**
```bash
kubectl get ingress -n demo-apps
kubectl describe ingress demo-ingress -n demo-apps
```

---

### ✅ 8. Test the Applications

#### **Option 1: From EC2 Instance (localhost)**
```bash
curl http://localhost/app1
curl http://localhost/app2
```

#### **Option 2: From Browser (External Access)**

Make sure your EC2 security group allows inbound traffic on port 80.

Open your browser and navigate to:
- **APP1:** `http://<EC2-PUBLIC-IP>/app1`
- **APP2:** `http://<EC2-PUBLIC-IP>/app2`

You should see:
- **APP1:** Purple gradient background with "🚀 Hello from APP1!"
- **APP2:** Pink gradient background with "🎨 Hello from APP2!"

---

### ✅ 9. Check All Resources

```bash
# Check all pods
kubectl get pods -n demo-apps -o wide

# Check services
kubectl get svc -n demo-apps

# Check deployments
kubectl get deployments -n demo-apps

# Check ingress
kubectl get ingress -n demo-apps

# Check events
kubectl get events -n demo-apps --sort-by='.lastTimestamp'
```

---

### ✅ 10. Scale Applications

```bash
# Scale APP1 to 5 replicas
kubectl scale deployment app1-deployment -n demo-apps --replicas=5

# Scale APP2 to 2 replicas
kubectl scale deployment app2-deployment -n demo-apps --replicas=2

# Verify scaling
kubectl get pods -n demo-apps
```

---

### ✅ 11. View Logs

```bash
# View Ingress Controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller

# View APP1 pod logs
kubectl logs -n demo-apps -l app=app1

# View APP2 pod logs
kubectl logs -n demo-apps -l app=app2

# Follow logs in real-time
kubectl logs -f -n demo-apps <pod-name>
```

---

### ✅ 12. Troubleshooting Commands

```bash
# Describe a pod for detailed information
kubectl describe pod -n demo-apps <pod-name>

# Execute command inside a pod
kubectl exec -it -n demo-apps <pod-name> -- /bin/sh

# Check ConfigMap content
kubectl get configmap app1-html -n demo-apps -o yaml

# Restart deployment
kubectl rollout restart deployment app1-deployment -n demo-apps

# Check rollout status
kubectl rollout status deployment app1-deployment -n demo-apps
```

---

### ✅ 13. Update Application Content

To update the HTML content of APP1:

```bash
# Edit the ConfigMap
kubectl edit configmap app1-html -n demo-apps

# Or apply updated YAML file
kubectl apply -f apps/app1/app1-configmap.yaml

# Restart pods to pick up changes
kubectl rollout restart deployment app1-deployment -n demo-apps
```

---

### ✅ 14. Cleanup (Delete All Resources)

```bash
# Delete all resources in demo-apps namespace
kubectl delete namespace demo-apps

# Delete Kind cluster
kind delete cluster --name nginx-ingress-demo
```

---

## 🧩 Key Components Explained

### **1. Kind Cluster Configuration**
- Enables port forwarding (80, 443) from host to cluster
- Labels node for Ingress controller scheduling

### **2. NGINX Ingress Controller**
- Acts as reverse proxy and load balancer
- Reads Ingress resources and configures routing rules
- Handles SSL/TLS termination (when configured)

### **3. Deployments**
- Manages pod replicas
- Ensures desired state (3 replicas)
- Handles rolling updates
- Includes resource limits and health checks

### **4. ConfigMaps**
- Stores application configuration (HTML files)
- Decouples configuration from container images
- Can be updated without rebuilding images

### **5. Services**
- Provides stable networking for pods
- Load balances traffic across healthy replicas
- Uses ClusterIP type (internal only)

### **6. Ingress Resource**
- Defines routing rules (path-based)
- Rewrites URLs before forwarding
- Exposes services externally

---

## 🔐 Security Considerations (Production)

For production environments, consider:

- ✅ Enable SSL/TLS with Let's Encrypt
- ✅ Add authentication/authorization (OAuth, JWT)
- ✅ Implement Network Policies
- ✅ Use Pod Security Standards
- ✅ Set proper RBAC permissions
- ✅ Enable resource quotas
- ✅ Use secrets for sensitive data
- ✅ Regular security scanning

---

## 📊 Resource Requirements

**Per Application:**
- **Requests:** 100m CPU, 64Mi Memory
- **Limits:** 200m CPU, 128Mi Memory

**Total (3 replicas each):**
- **APP1:** 300m CPU, 192Mi Memory (requests)
- **APP2:** 300m CPU, 192Mi Memory (requests)
- **Total:** 600m CPU, 384Mi Memory minimum

---

## 🎓 What You'll Learn

- ✅ Kind cluster setup with custom configurations
- ✅ NGINX Ingress Controller installation and configuration
- ✅ Path-based routing in Kubernetes
- ✅ Multi-replica deployments with load balancing
- ✅ ConfigMap usage for application configuration
- ✅ Service networking (ClusterIP)
- ✅ Health checks (liveness and readiness probes)
- ✅ Resource management (requests and limits)
- ✅ Kubernetes troubleshooting and debugging
- ✅ Complete request flow through Kubernetes components

---

## 📝 Understanding Path Rewriting

**Original Request:**
```
http://your-ec2-ip/app1/index.html
```

**Ingress Processing:**
1. Receives: `/app1/index.html`
2. Matches rule: `path: /app1`
3. Applies rewrite: `nginx.ingress.kubernetes.io/rewrite-target: /`
4. Forwards to backend: `/index.html`
5. Backend pod serves: `/usr/share/nginx/html/index.html`

---

## 🚀 Future Enhancements

- Add HTTPS/TLS configuration
- Implement authentication
- Add monitoring (Prometheus/Grafana)
- Set up horizontal pod autoscaling
- Add CI/CD pipeline (GitHub Actions)
- Implement health check endpoints
- Add rate limiting
- Configure CORS policies

---

## 🎯 Project Goals

This project demonstrates:

- ✅ Real-world Kubernetes deployment patterns
- ✅ NGINX Ingress Controller configuration
- ✅ Multi-application routing
- ✅ Production-ready resource configurations
- ✅ Complete DevOps workflow

Perfect for DevOps portfolios, interviews, and hands-on learning!

---

## 👤 Author

**MOHAMMED THALHA**  
DevOps Engineer | Kubernetes | Docker | AWS | CI/CD

---

## ⭐ Support

If you found this project helpful, please ⭐ the repository!

---

## 📸 Screenshots

### APP1 - Purple Gradient
![APP1 Screenshot](docs/app1-screenshot.png)

### APP2 - Pink Gradient
![APP2 Screenshot](docs/app2-screenshot.png)

---

**Happy Learning! 🚀**
