# DevOps Internship - Task 5: Building a Kubernetes Cluster with Minikube

This repository demonstrates the creation of a local Kubernetes cluster using Minikube, deployment of an NGINX application, service exposure, and scaling operations. The implementation follows DevOps best practices for container orchestration and meets the requirements outlined in Task 5 of the DevOps Internship program.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Cluster Setup](#cluster-setup)
- [Application Deployment](#application-deployment)
- [Service Exposure](#service-exposure)
- [Operations and Scaling](#operations-and-scaling)
- [Verification Screenshots](#verification-screenshots)
- [Interview Q&A](#interview-qa)
- [Repository Structure](#repository-structure)
- [Conclusion](#conclusion)

## Prerequisites
Ensure these tools are installed (Used):
- [Docker](https://docs.docker.com/get-docker/) (28.1.1)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) (v1.36.0)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) (v1.33.1)

Verify installations:
```bash
docker --version
minikube version
kubectl version --client
```

## Cluster Setup
Initialize Minikube cluster with Docker driver:
```bash
minikube start --driver=docker
```

Verify node status:
```bash
kubectl get nodes
```

## Application Deployment
1. **Deployment Manifest (`config/deployment.yaml`):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

2. **Apply configuration:**
```bash
kubectl apply -f config/deployment.yaml
```

## Service Exposure
1. **Service Manifest (`config/service.yaml`):**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort
```

2. **Apply service configuration:**
```bash
kubectl apply -f config/service.yaml
```

## Operations and Scaling
- **Verify deployment:**
```bash
kubectl get deployments
```

- **Check pod status:**
```bash
kubectl get pods
```

- **Scale application:**
```bash
kubectl scale deployment nginx-deployment --replicas=3
```

- **Access application:**
```bash
minikube service nginx-service
```

- **Inspect logs:**
```bash
kubectl logs <pod-name>
```

## Verification Screenshots

- *Minikube cluster startup verification*
![1-minikube-start](https://github.com/user-attachments/assets/d6a7fc79-09ee-4d60-aa2d-2a5ca2932ec0)


- *Single NGINX pod running*
![2-pods-initial](https://github.com/user-attachments/assets/dda0c8db-feb6-4251-a660-1467ef155480)


- *NodePort service exposing NGINX*
![3-services](https://github.com/user-attachments/assets/708a4839-e3ff-4596-8aa7-1ee03bc49626)


- *NGINX welcome page accessed via browser*
![4-nginx-browser](https://github.com/user-attachments/assets/522838e0-1636-4212-accd-d5de1bc552bc)


- *Three NGINX pods after scaling operation*
![5-pods-scaled](https://github.com/user-attachments/assets/95932719-718a-47d2-a20c-8710c1620c33)



## Interview Q&A

### 1. What is Kubernetes?
Kubernetes is an open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications. It provides declarative configuration and self-healing capabilities through a control plane that manages worker nodes.

### 2. What is the role of kubelet?
Kubelet is an agent running on each cluster node that communicates with the control plane. It ensures containers are running in pods by:
- Starting pods with the container runtime
- Monitoring pod health
- Reporting node status to the API server
- Executing liveness probes

### 3. Explain pods, deployments, and services.
| Component    | Function | Key Characteristics |
|--------------|----------|---------------------|
| **Pod**      | Smallest execution unit | Contains 1+ containers with shared storage/network |
| **Deployment** | Declarative updates for Pods | Manages replica sets, enables rolling updates |
| **Service**  | Network abstraction layer | Provides stable IP/DNS, load balancing, service discovery |

### 4. How do you scale in Kubernetes?
Horizontal scaling is achieved by:
```bash
kubectl scale deployment/<name> --replicas=N
```
- Managed automatically with Horizontal Pod Autoscaler (HPA)
- Based on CPU/memory metrics or custom metrics

### 5. What is a namespace?
Namespaces provide virtual clusters within a physical cluster:
- Resource isolation (dev/staging/prod)
- Access control boundaries
- Resource quota management
```bash
kubectl create namespace dev
```

### 6. Difference between ClusterIP, NodePort, LoadBalancer.
| Type | Use Case | Access Pattern |
|------|----------|----------------|
| **ClusterIP** | Internal cluster communication | Service accessible only within cluster |
| **NodePort** | Development/testing | Exposes service on static port on each node |
| **LoadBalancer** | Production traffic | Provisions external load balancer (cloud providers) |

### 7. What are config maps?
ConfigMaps decouple configuration artifacts from container images:
- Store non-confidential data in key-value pairs
- Mount as volumes or environment variables
- Update without rebuilding containers

### 8. How do you perform rolling updates?
Gradual pod replacement strategy:
1. Deploy the new version alongside the old
2. Shift traffic incrementally
3. Maintain application availability
```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.25
```

## Repository Structure
```
├── config/
│   ├── deployment.yaml
│   ├── kubectl
│   ├── kubectl.sha256
│   └── service.yaml
└── README.md
```

---
## Conclusion

This project demonstrates fundamental Kubernetes operations through the implementation of a local cluster using Minikube. Key accomplishments include:

1. **Infrastructure Automation**  
   - Established a production-like Kubernetes environment locally
   - Implemented infrastructure-as-code practices through declarative YAML manifests

2. **Application Lifecycle Management**  
   - Deployed containerized applications using Deployment controllers
   - Implemented service discovery and network exposure patterns
   - Performed operational scaling of stateless applications

3. **DevOps Practices Validation**  
   - Verified the portability of Kubernetes manifests across environments
   - Demonstrated GitOps principles through version-controlled configurations
   - Implemented CI/CD-ready workflows for container orchestration

This implementation provides a foundation for:
- Advanced Kubernetes concepts (StatefulSets, Operators, CRDs)
- Cloud-native application development patterns
- Production-grade cluster management strategies
- GitOps workflows with ArgoCD/Flux

The skills demonstrated align with CNCF Kubernetes Administrator (CKA) competencies and represent essential DevOps capabilities for managing modern infrastructure.
---

