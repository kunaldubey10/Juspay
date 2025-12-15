# 📚 JUSPAY K8S LEARNATHON - COMPLETE STUDY GUIDE

## 🎯 PROJECT OVERVIEW

**Project Name:** Pinger - Uptime Monitoring Microservices Application  
**Purpose:** Learn Kubernetes, microservices architecture, containerization, and service mesh concepts  
**Tech Stack:** Node.js, Express, Docker, Kubernetes (Kind), Envoy (optional)

**Project Location:** `D:\Juspay`

---

## 🏗️ ARCHITECTURE

### **Microservices Architecture (3 Services)**

```
┌─────────────┐
│   Browser   │
└──────┬──────┘
       │ http://localhost:9000
       ▼
┌─────────────────┐
│   FRONTEND      │ Port 9000
│  (Node.js/UI)   │
└────┬────────┬───┘
     │        │
     │        └──────────────┐
     ▼                       ▼
┌─────────────┐      ┌──────────────┐
│   PINGER    │      │   DETAILS    │
│  (v1 & v2)  │      │   SERVICE    │
│  Port 3000  │      │  Port 4000   │
└─────────────┘      └──────────────┘
     │                       │
     └───────┬───────────────┘
             ▼
      External URLs
   (google.com, nasa.gov, etc.)
```

---

## 📦 SERVICE DETAILS

### **1. FRONTEND SERVICE** (`app/frontend/`)

**Purpose:** User interface & API gateway  
**Port:** 9000  
**Dependencies:** Express, Axios, Morgan (logging)

**Key Features:**
- Serves HTML UI (`index.html`)
- Acts as API gateway - proxies requests to backend services
- Uses environment variables to locate other services
  ```javascript
  PINGER_BASE_URL = "http://pinger-v1-service:3000"
  DETAILS_BASE_URL = "http://details-service:4000"
  ```

**API Endpoints:**
- `GET /` - Serves UI
- `GET /ping/stats` - Get ping statistics (proxies to pinger)
- `GET /ping/urls` - Get list of URLs being monitored
- `POST /ping/updateUrl` - Add new URL to monitor
- `POST /url/info` - Get detailed info about a URL

**Code Highlights:**
```javascript
// Frontend acts as API Gateway
const pingerBaseUrl = process.env.PINGER_BASE_URL || 'http://localhost:3000';
const detailsBaseUrl = process.env.DETAILS_BASE_URL || 'http://localhost:4000';

app.get('/ping/stats', (req, res) => {
  getApiCall(pingerBaseUrl + '/ping/stats')
    .then(data => sendResponse(res, data))
})
```

**Learning Points:**
- API Gateway pattern
- Environment-based service discovery
- Error handling & resilience
- Logging middleware (Morgan)
- Request proxying

---

### **2. PINGER SERVICE** (`app/pinger/v1/` & `app/pinger/v2/`)

**Purpose:** Continuously ping URLs and collect metrics  
**Port:** 3000  
**Dependencies:** Express, Axios

**Key Features:**
- Runs infinite loop every 10 seconds
- Monitors URL uptime, latency, response codes
- Uses SHA256 hash for URL identification
- Axios interceptors for latency measurement

**Default URLs Monitored:**
```javascript
['https://google.com', 'https://api.nasa.gov', 
 'https://juspay.in', 'https://127.0.0.1/fail']
```

**API Endpoints:**
- `GET /` - Health check
- `GET /ping/stats` - Returns ping statistics
- `GET /ping/urls` - Returns monitored URLs
- `POST /ping/updateUrl` - Add URL to monitoring list

**Data Structure (pingState):**
```javascript
{
  'url_hash': {
    'url': 'https://example.com',
    'total': 10,      // Total pings
    'success': 8,     // Successful pings
    'latency': 123,   // Last ping latency (ms)
    'statusCode': 200 // Last HTTP status
  }
}
```

**Latency Measurement (Axios Interceptors):**
```javascript
axios.interceptors.request.use(a => {
  a.meta = a.meta || {};
  a.meta.startTime = new Date().getTime();
  return a;
})

axios.interceptors.response.use(a => {
  let endTime = new Date().getTime();
  a.config.meta.endTime = endTime;
  a.config.meta.latency = endTime - a.config.meta.startTime;
  return a
})
```

**Version Differences:**
- **v1:** Basic monitoring (latency, status, success count)
- **v2:** Enhanced - also tracks response size (`responseSize`)

**Learning Points:**
- Background job processing
- HTTP interceptors for metrics
- State management in memory
- Hashing for data indexing
- Continuous polling patterns

---

### **3. DETAILS SERVICE** (`app/details/`)

**Purpose:** Fetch detailed information about URLs  
**Port:** 4000  
**Dependencies:** Express, Axios

**API Endpoints:**
- `GET /` - Health check
- `POST /url/info` - Fetch URL metadata

**Response Data:**
```javascript
{
  'url': 'https://example.com',
  'status': 200,
  'contentType': 'text/html',
  'server': 'nginx',
  'data': '<html>...'  // Response body
}
```

**Code Example:**
```javascript
const fetchUrlInfo = (url) => {
  return axios.get(url).then(response => {
    return {
      'url': url,
      'status': response.status,
      'contentType': response.headers['content-type'],
      'server': response.headers.server,
      'data': response.data
    };
  })
}
```

**Learning Points:**
- REST API design
- HTTP header inspection
- Error handling
- Data extraction

---

## 🐳 DOCKER & CONTAINERIZATION

### **Dockerfile Structure** (All services use similar pattern)

```dockerfile
FROM node:alpine        # Lightweight Node.js base image (~5MB vs ~900MB)

WORKDIR /usr/src/app   # Set working directory

# Copy dependency files first (for layer caching)
COPY package*.json ./  
RUN npm install        # Install dependencies (cached layer)

# Copy source code
COPY . .               

EXPOSE <PORT>          # Document port (9000/3000/4000)
CMD [ "node", "index.js" ]  # Start command
```

**Key Docker Concepts:**

1. **Layering:** 
   - Each instruction creates a layer
   - Layers are cached for faster rebuilds
   - Order matters: less frequently changed items first

2. **Alpine Linux:** 
   - Minimal base image (smaller size)
   - Faster downloads and deployments
   - Reduced attack surface

3. **Port Exposure:** 
   - `EXPOSE` is documentation only
   - Doesn't actually publish ports
   - Actual publishing done via `-p` flag or K8s service

4. **Multi-stage Builds:** 
   - Not used here, but important concept
   - Build in one stage, copy artifacts to minimal runtime stage
   - Reduces final image size

### **Build Script** (`scripts/build-docker.sh`)

```bash
#!/bin/bash
set -e  # Exit on error

# 1. Remove old images
docker rmi -f localhost/details:v1
docker rmi -f localhost/frontend:v1
docker rmi -f localhost/pinger:v1
docker rmi -f localhost/pinger:v2

# 2. Build new images
docker build ./app/details -t localhost/details:v1
docker build ./app/frontend -t localhost/frontend:v1
docker build ./app/pinger/v1 -t localhost/pinger:v1
docker build ./app/pinger/v2 -t localhost/pinger:v2

# 3. Load into kind cluster (kind doesn't access Docker Hub)
kind load docker-image localhost/details:v1
kind load docker-image localhost/frontend:v1
kind load docker-image localhost/pinger:v1
kind load docker-image localhost/pinger:v2
```

**Image Naming Convention:**
- `localhost/` prefix: Indicates local registry
- `service-name`: Descriptive name
- `:version`: Tag for versioning (v1, v2, latest, etc.)

**Learning Points:**
- Image building workflow
- Tagging strategies
- Kind-specific image loading
- Bash scripting for automation
- Error handling with `set -e`

---

## ☸️ KUBERNETES CONCEPTS

### **1. Cluster Architecture** (`k8s/cluster/kind-cluster-config.yaml`)

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane  # Master node
  - role: worker         # Worker node 1
  - role: worker         # Worker node 2
  - role: worker         # Worker node 3
```

**Components:**

**Control Plane (Master Node):**
- **API Server:** Entry point for all REST commands
- **Scheduler:** Assigns pods to nodes
- **Controller Manager:** Manages controllers (Deployment, ReplicaSet, etc.)
- **etcd:** Distributed key-value store for cluster state

**Worker Nodes:**
- **Kubelet:** Ensures containers are running
- **Container Runtime:** Docker/containerd
- **Kube-proxy:** Network proxy for services

**Add-ons:**
- **CoreDNS:** Internal DNS for service discovery
- **CNI:** Container Network Interface for pod networking
- **StorageClass:** Dynamic volume provisioning

---

### **2. Kubernetes Resources** (`k8s/configs/pinger-all-in-one.yaml`)

#### **A. Deployment**

**Purpose:** Manages replica sets and rolling updates

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: default
  labels:
    app: frontend
    version: v1
spec:
  replicas: 1              # Number of pods
  selector:
    matchLabels:
      app: frontend        # Match pods with this label
  template:
    metadata:
      labels:
        app: frontend      # Label for pods
    spec:
      containers:
      - name: frontend
        image: localhost/frontend:v1
        env:
        - name: PINGER_BASE_URL
          value: "http://pinger-v1-service:3000"
        - name: DETAILS_BASE_URL
          value: "http://details-service:4000"
        ports:
        - containerPort: 9000
        imagePullPolicy: IfNotPresent  # Use local image
```

**Key Deployment Concepts:**

1. **Replicas:** 
   - Number of identical pods
   - Enables horizontal scaling
   - Ensures high availability

2. **Labels & Selectors:** 
   - Identify and group resources
   - Loose coupling between resources
   - Enables flexible querying

3. **Image Pull Policy:** 
   - `Always`: Pull from registry every time
   - `IfNotPresent`: Use local if available (default for :latest)
   - `Never`: Only use local images

4. **Environment Variables:** 
   - Configuration injection
   - Service discovery
   - Runtime configuration

5. **Pod Template:**
   - Blueprint for pod creation
   - Includes labels, containers, volumes
   - Used by ReplicaSet

#### **B. Service**

**Purpose:** Network abstraction providing stable endpoint for pods

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: default
  labels:
    app: frontend
    version: v1
spec:
  type: ClusterIP          # Internal cluster IP
  ports:
  - port: 9000             # Service port
    targetPort: 9000       # Container port
    protocol: TCP
  selector:
    app: frontend          # Route to pods with this label
  sessionAffinity: None    # No sticky sessions
```

**Service Types:**

1. **ClusterIP (Default):**
   - Internal cluster IP only
   - Not accessible from outside
   - Used for inter-service communication
   - Example: `pinger-v1-service`, `details-service`

2. **NodePort:**
   - Exposes service on each node's IP
   - Port range: 30000-32767
   - Accessible via `<NodeIP>:<NodePort>`
   - Used for development/testing

3. **LoadBalancer:**
   - Cloud provider's load balancer
   - External IP assigned
   - Production use in cloud environments
   - Costs money

4. **ExternalName:**
   - DNS CNAME record
   - Maps to external service
   - No proxying

**Key Service Concepts:**

1. **Service Discovery:** 
   - Services get DNS names: `<service-name>.<namespace>.svc.cluster.local`
   - Short names work within same namespace: `frontend-service`
   - Environment variables injected into pods

2. **Load Balancing:** 
   - Distributes traffic across pods
   - Round-robin by default
   - Session affinity optional

3. **Stable Endpoint:** 
   - IP stays same even if pods change
   - Decouples service consumers from providers
   - Enables rolling updates

---

### **3. Service Communication & DNS**

**Internal DNS Resolution:**
```
frontend pod → pinger-v1-service:3000
             → DNS lookup
             → Resolves to ClusterIP (e.g., 10.96.200.42)
             → Proxied to one of the pinger pods
```

**FQDN (Fully Qualified Domain Name):**
```
<service-name>.<namespace>.svc.cluster.local

Examples:
pinger-v1-service.default.svc.cluster.local
details-service.default.svc.cluster.local
frontend-service.default.svc.cluster.local
```

**Short Names (Same Namespace):**
```
pinger-v1-service:3000  ✓
details-service:4000    ✓
```

**Cross-Namespace Communication:**
```
service-name.other-namespace.svc.cluster.local
```

**How It Works:**
1. Pod makes request to `pinger-v1-service:3000`
2. CoreDNS resolves to ClusterIP
3. kube-proxy intercepts and load balances
4. Request reaches one of the backend pods
5. Response flows back

---

### **4. Multi-Version Deployment Strategy**

**Two versions of Pinger running simultaneously:**

```yaml
# Version 1
pinger-v1 deployment → pinger-v1-service (port 3000)
  Labels: app=pinger, version=v1

# Version 2
pinger-v2 deployment → pinger-v2-service (port 3000)
  Labels: app=pinger, version=v2
```

**Use Cases:**

1. **Canary Deployments:** 
   - Route 90% traffic to v1, 10% to v2
   - Monitor v2 performance
   - Gradually increase v2 traffic
   - Rollback if issues

2. **Blue-Green Deployments:** 
   - v1 (blue) serves all traffic
   - Deploy v2 (green) alongside
   - Switch traffic instantly
   - Keep v1 for quick rollback

3. **A/B Testing:** 
   - Compare v1 vs v2 performance
   - Different features/optimizations
   - Data-driven decisions

4. **Rolling Updates:**
   - Gradually replace v1 pods with v2
   - Zero downtime
   - Kubernetes handles automatically

**Switching Versions:**
```yaml
# Frontend environment variable
env:
- name: PINGER_BASE_URL
  value: "http://pinger-v2-service:3000"  # Switch to v2
```

---

## 🛠️ KUBERNETES COMMANDS REFERENCE

### **Cluster Management**

```bash
# Create cluster from config
kind create cluster --config k8s/cluster/kind-cluster-config.yaml

# Create cluster with custom name
kind create cluster --name my-cluster

# List clusters
kind get clusters

# Check cluster info
kubectl cluster-info
kubectl cluster-info dump  # Detailed info

# View cluster context
kubectl config current-context
kubectl config get-contexts

# Switch context
kubectl config use-context kind-kind

# Delete cluster
kind delete cluster
kind delete cluster --name my-cluster
```

### **Deployment Commands**

```bash
# Apply configuration (create/update)
kubectl apply -f k8s/configs/pinger-all-in-one.yaml

# Apply all YAML files in directory
kubectl apply -f k8s/configs/

# Delete resources from file
kubectl delete -f k8s/configs/pinger-all-in-one.yaml

# Delete specific resource
kubectl delete deployment frontend
kubectl delete service frontend-service

# View all resources
kubectl get all
kubectl get all -o wide
```

### **Resource Inspection**

```bash
# View pods
kubectl get pods
kubectl get po                    # Short form
kubectl get po -o wide           # Show node, IP
kubectl get po -o yaml           # YAML format
kubectl get po -o json           # JSON format
kubectl get po --show-labels     # Show labels
kubectl get po -l app=frontend   # Filter by label

# View services
kubectl get services
kubectl get svc                   # Short form
kubectl get svc -o wide

# View deployments
kubectl get deployments
kubectl get deploy                # Short form

# View replica sets
kubectl get replicasets
kubectl get rs                    # Short form

# View all in namespace
kubectl get all -n default

# View all namespaces
kubectl get namespaces
kubectl get ns                    # Short form
```

### **Detailed Information**

```bash
# Describe resources (very detailed)
kubectl describe pod <pod-name>
kubectl describe svc <service-name>
kubectl describe deploy <deployment-name>
kubectl describe node <node-name>

# Get YAML/JSON of running resource
kubectl get pod <pod-name> -o yaml
kubectl get svc <service-name> -o json

# Get events
kubectl get events
kubectl get events --sort-by=.metadata.creationTimestamp
```

### **Debugging Commands**

```bash
# View logs
kubectl logs <pod-name>
kubectl logs -f <pod-name>              # Follow/stream logs
kubectl logs <pod-name> --tail=100      # Last 100 lines
kubectl logs <pod-name> --since=1h      # Last hour
kubectl logs <pod-name> -c <container>  # Multi-container pod

# Execute commands in pod
kubectl exec <pod-name> -- ls /app
kubectl exec -it <pod-name> -- /bin/sh  # Interactive shell
kubectl exec -it <pod-name> -- /bin/bash

# Copy files to/from pod
kubectl cp <pod-name>:/path/to/file ./local-file
kubectl cp ./local-file <pod-name>:/path/to/file

# Port forwarding (access from local machine)
kubectl port-forward <pod-name> 9000:9000
kubectl port-forward svc/frontend-service 9000:9000
kubectl port-forward deployment/frontend 9000:9000

# Check pod status
kubectl get pod <pod-name> --watch     # Watch for changes
```

### **Scaling & Updates**

```bash
# Scale deployment
kubectl scale deployment frontend --replicas=3
kubectl scale deploy frontend --replicas=5

# Auto-scaling (Horizontal Pod Autoscaler)
kubectl autoscale deployment frontend --min=2 --max=5 --cpu-percent=80

# Check HPA
kubectl get hpa

# Rolling update (change image)
kubectl set image deployment/frontend frontend=localhost/frontend:v2

# Check rollout status
kubectl rollout status deployment/frontend

# Rollout history
kubectl rollout history deployment/frontend

# Rollback to previous version
kubectl rollout undo deployment/frontend

# Rollback to specific revision
kubectl rollout undo deployment/frontend --to-revision=2

# Restart deployment (recreate pods)
kubectl rollout restart deployment/frontend
```

### **Resource Management**

```bash
# Create resources
kubectl create deployment nginx --image=nginx
kubectl create service clusterip my-svc --tcp=80:80

# Edit resources (opens in editor)
kubectl edit deployment frontend
kubectl edit svc frontend-service

# Patch resources (partial update)
kubectl patch deployment frontend -p '{"spec":{"replicas":3}}'

# Label resources
kubectl label pod <pod-name> env=production
kubectl label pod <pod-name> env-  # Remove label

# Annotate resources
kubectl annotate pod <pod-name> description="Frontend pod"
```

### **Troubleshooting**

```bash
# Check pod status
kubectl get pod <pod-name> -o jsonpath='{.status.phase}'

# Check why pod is not running
kubectl describe pod <pod-name> | grep -A 10 Events

# Check resource usage
kubectl top nodes
kubectl top pods

# Run temporary pod for testing
kubectl run -it --rm debug --image=alpine --restart=Never -- sh

# DNS debugging
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup frontend-service

# Network debugging
kubectl run -it --rm debug --image=nicolaka/netshoot --restart=Never -- bash
```

### **Configuration & Context**

```bash
# View kubeconfig
kubectl config view

# Set namespace preference
kubectl config set-context --current --namespace=default

# Create namespace
kubectl create namespace dev

# Delete namespace (deletes all resources!)
kubectl delete namespace dev
```

---

## 🔍 ADVANCED KUBERNETES CONCEPTS

### **1. Service Mesh (Envoy Example)**

**File:** `k8s/configs/envoy-example.yaml`

**What is Service Mesh?**
- Infrastructure layer for microservice communication
- Handles service-to-service communication
- Provides observability, security, reliability

**Features Provided:**
1. **Load Balancing:** Advanced algorithms (round-robin, least-request, random)
2. **Circuit Breaking:** Prevent cascading failures
3. **Retries & Timeouts:** Automatic retry logic
4. **Observability:** Metrics, tracing, logging
5. **Security:** mTLS, authentication, authorization
6. **Traffic Management:** Canary, blue-green, traffic splitting

**Envoy as Sidecar Pattern:**
```
┌─────────────────────────────────┐
│           Pod                   │
│  ┌──────────────────────────┐   │
│  │   Application Container  │   │
│  │   (frontend:9000)        │   │
│  └───────────┬──────────────┘   │
│              │                  │
│  ┌───────────▼──────────────┐   │
│  │   Envoy Proxy Container  │   │
│  │   (intercepts traffic)   │   │
│  └──────────────────────────┘   │
└─────────────────────────────────┘
         │
         ▼
    External Traffic
```

**Benefits:**
- Application code doesn't handle networking concerns
- Centralized configuration
- Consistent behavior across services
- Language-agnostic

**Popular Service Meshes:**
- **Istio:** Full-featured, complex
- **Linkerd:** Lightweight, simple
- **Consul Connect:** HashiCorp ecosystem
- **AWS App Mesh:** AWS native

---

### **2. ConfigMaps & Secrets**

#### **ConfigMaps** (Non-sensitive configuration)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: default
data:
  # Key-value pairs
  PINGER_BASE_URL: "http://pinger-v1-service:3000"
  DETAILS_BASE_URL: "http://details-service:4000"
  LOG_LEVEL: "info"
  
  # File content
  app.properties: |
    color.good=green
    color.bad=red
```

**Using ConfigMap in Pod:**
```yaml
spec:
  containers:
  - name: frontend
    env:
    # Single value
    - name: PINGER_BASE_URL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: PINGER_BASE_URL
    
    # All values as env vars
    envFrom:
    - configMapRef:
        name: app-config
    
    # Mount as volume
    volumeMounts:
    - name: config
      mountPath: /etc/config
  volumes:
  - name: config
    configMap:
      name: app-config
```

#### **Secrets** (Sensitive data - base64 encoded)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: default
type: Opaque
data:
  # Base64 encoded values
  API_KEY: YWJjMTIzCg==
  DB_PASSWORD: cGFzc3dvcmQxMjMK
```

**Creating Secret from Command:**
```bash
# From literal
kubectl create secret generic app-secrets \
  --from-literal=API_KEY=abc123 \
  --from-literal=DB_PASSWORD=password123

# From file
kubectl create secret generic app-secrets \
  --from-file=./api-key.txt

# From env file
kubectl create secret generic app-secrets \
  --from-env-file=./secrets.env
```

**Using Secret in Pod:**
```yaml
spec:
  containers:
  - name: frontend
    env:
    - name: API_KEY
      valueFrom:
        secretKeyRef:
          name: app-secrets
          key: API_KEY
    
    # Mount as volume (files)
    volumeMounts:
    - name: secrets
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: secrets
    secret:
      secretName: app-secrets
```

**Important Notes:**
- Secrets are base64 encoded, NOT encrypted (use encryption at rest)
- RBAC controls who can read secrets
- Never commit secrets to git
- Use external secret managers (Vault, AWS Secrets Manager) for production

---

### **3. Health Checks (Probes)**

#### **Liveness Probe** (Restart if fails)
```yaml
spec:
  containers:
  - name: frontend
    livenessProbe:
      httpGet:
        path: /health
        port: 9000
      initialDelaySeconds: 30  # Wait before first check
      periodSeconds: 10         # Check every 10s
      timeoutSeconds: 5         # Timeout after 5s
      successThreshold: 1       # 1 success = healthy
      failureThreshold: 3       # 3 failures = restart
```

#### **Readiness Probe** (Remove from service if fails)
```yaml
spec:
  containers:
  - name: frontend
    readinessProbe:
      httpGet:
        path: /ready
        port: 9000
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 3
      successThreshold: 1
      failureThreshold: 3
```

#### **Startup Probe** (For slow-starting apps)
```yaml
spec:
  containers:
  - name: frontend
    startupProbe:
      httpGet:
        path: /startup
        port: 9000
      initialDelaySeconds: 0
      periodSeconds: 10
      failureThreshold: 30  # 30 * 10s = 5min max startup time
```

**Probe Types:**
1. **HTTP GET:** Check HTTP endpoint
2. **TCP Socket:** Check if port is open
3. **Exec:** Run command in container

**Example TCP Probe:**
```yaml
livenessProbe:
  tcpSocket:
    port: 9000
  initialDelaySeconds: 15
  periodSeconds: 10
```

**Example Exec Probe:**
```yaml
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
```

**When to Use:**
- **Liveness:** Detect deadlocks, restart unhealthy pods
- **Readiness:** Wait for dependencies, remove from load balancer during maintenance
- **Startup:** Slow-starting apps, avoid premature kills

---

### **4. Resource Requests & Limits**

```yaml
spec:
  containers:
  - name: frontend
    image: localhost/frontend:v1
    resources:
      requests:         # Minimum guaranteed
        memory: "64Mi"   # 64 Mebibytes
        cpu: "250m"      # 250 millicores (0.25 CPU)
      limits:          # Maximum allowed
        memory: "128Mi"  # OOM kill if exceeded
        cpu: "500m"      # Throttled if exceeded
```

**CPU Units:**
- `1` = 1 CPU core
- `1000m` = 1000 millicores = 1 CPU core
- `250m` = 0.25 CPU core
- `0.5` = 500m = 0.5 CPU core

**Memory Units:**
- `128Mi` = 128 Mebibytes (binary)
- `128M` = 128 Megabytes (decimal)
- `1Gi` = 1 Gibibyte
- `1G` = 1 Gigabyte

**What Happens:**
1. **Requests:**
   - Scheduler uses this to place pod
   - Pod guaranteed this amount
   - Can use more if available

2. **Limits:**
   - Hard cap on resource usage
   - CPU: Throttled if exceeded
   - Memory: OOM killed if exceeded

**Best Practices:**
- Always set requests (for scheduling)
- Set limits to prevent resource hogging
- Monitor actual usage and adjust
- Requests ≤ Limits
- QoS classes: Guaranteed, Burstable, BestEffort

**Quality of Service (QoS):**
```yaml
# Guaranteed (highest priority)
requests = limits

# Burstable (medium priority)
requests < limits OR only requests set

# BestEffort (lowest priority)
No requests or limits set
```

---

### **5. Persistent Storage**

**PersistentVolumeClaim (PVC):**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-storage
spec:
  accessModes:
    - ReadWriteOnce  # Single node read-write
  resources:
    requests:
      storage: 1Gi
  storageClassName: standard
```

**Using PVC in Pod:**
```yaml
spec:
  containers:
  - name: frontend
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: app-storage
```

**Access Modes:**
- `ReadWriteOnce (RWO)`: Single node read-write
- `ReadOnlyMany (ROX)`: Multiple nodes read-only
- `ReadWriteMany (RWX)`: Multiple nodes read-write

---

### **6. Namespaces**

**Why Use Namespaces:**
- Logical separation (dev, staging, prod)
- Resource isolation
- Access control (RBAC)
- Resource quotas

**Creating Namespace:**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

**Using Namespace:**
```bash
kubectl apply -f deployment.yaml -n production
kubectl get pods -n production
kubectl get all --all-namespaces
```

**Default Namespaces:**
- `default`: Default namespace
- `kube-system`: Kubernetes system components
- `kube-public`: Publicly readable
- `kube-node-lease`: Node heartbeats

---

### **7. Ingress (External Access)**

**Ingress Controller:** Routes external HTTP/HTTPS to services

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 9000
  - host: api.example.com
    http:
      paths:
      - path: /pinger
        pathType: Prefix
        backend:
          service:
            name: pinger-v1-service
            port:
              number: 3000
```

**Popular Ingress Controllers:**
- **NGINX Ingress Controller**
- **Traefik**
- **HAProxy**
- **AWS ALB Ingress Controller**

---

## 📊 DEPLOYMENT STRATEGIES

### **1. Rolling Update (Default)**
```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Max new pods above desired
      maxUnavailable: 0  # Max old pods unavailable
```

**Process:**
1. Create 1 new pod (v2)
2. Wait for readiness
3. Terminate 1 old pod (v1)
4. Repeat until all updated

**Pros:** Zero downtime, gradual rollout  
**Cons:** Both versions running simultaneously

### **2. Recreate**
```yaml
spec:
  strategy:
    type: Recreate
```

**Process:**
1. Terminate all old pods
2. Create all new pods

**Pros:** Simple, no version mixing  
**Cons:** Downtime during transition

### **3. Blue-Green**
```yaml
# Deploy green (v2) alongside blue (v1)
# Switch service selector instantly
selector:
  app: frontend
  version: v2  # Changed from v1
```

**Process:**
1. Deploy v2 (green) fully
2. Test v2 thoroughly
3. Switch service to v2
4. Keep v1 (blue) for rollback

**Pros:** Instant switch, easy rollback  
**Cons:** Requires 2x resources

### **4. Canary**
```yaml
# Deploy small percentage of v2
# Gradually increase v2, decrease v1
spec:
  replicas: 1  # v2 (10% of traffic)

# Existing v1
spec:
  replicas: 9  # v1 (90% of traffic)
```

**Process:**
1. Deploy v2 with 10% traffic
2. Monitor metrics
3. Gradually increase v2 replicas
4. Decrease v1 replicas
5. Eventually replace all

**Pros:** Risk mitigation, gradual rollout  
**Cons:** Complex traffic management

---

## 🎓 KEY LEARNING AREAS SUMMARY

### **1. Microservices Architecture Patterns**
✅ **Service Decomposition**
- Breaking monolith into smaller services
- Single responsibility principle
- Independent deployment

✅ **API Gateway Pattern**
- Single entry point for clients
- Request routing and aggregation
- Authentication & rate limiting
- Example: Frontend service

✅ **Service Discovery**
- DNS-based (Kubernetes services)
- Environment variables
- Service registry pattern

✅ **Inter-Service Communication**
- Synchronous (HTTP/REST)
- Asynchronous (Message queues)
- gRPC for performance

✅ **Versioning Strategies**
- URL versioning (`/v1/api`, `/v2/api`)
- Header versioning (`Accept: application/vnd.api.v2+json`)
- Multiple deployments (v1, v2 services)

✅ **Circuit Breaker Pattern**
- Prevent cascading failures
- Fallback mechanisms
- Automatic recovery

✅ **Retry & Timeout Patterns**
- Exponential backoff
- Jitter for retry storms
- Timeout configuration

---

### **2. Containerization Concepts**

✅ **Docker Image Building**
- Dockerfile instructions
- Layer caching strategies
- Multi-stage builds
- Image optimization

✅ **Container Networking**
- Bridge networks
- Host networks
- Overlay networks (Swarm/K8s)
- Port mapping

✅ **Image Registries**
- Docker Hub (public)
- Private registries
- Kind local loading
- Image pull policies

✅ **Best Practices**
- Use specific tags (not `latest`)
- Minimal base images (Alpine)
- Non-root users
- Health checks
- Clean up in same layer
- .dockerignore files

---

### **3. Kubernetes Core Concepts**

✅ **Pods**
- Smallest deployable unit
- Can contain multiple containers
- Shared network namespace
- Ephemeral by nature

✅ **Deployments**
- Manage ReplicaSets
- Rolling updates
- Rollback capability
- Self-healing

✅ **Services**
- ClusterIP, NodePort, LoadBalancer
- Service discovery
- Load balancing
- Stable endpoints

✅ **Labels & Selectors**
- Organize resources
- Loose coupling
- Flexible querying
- Version management

✅ **Namespaces**
- Logical separation
- Resource isolation
- RBAC boundaries
- Resource quotas

✅ **ConfigMaps & Secrets**
- Configuration management
- Sensitive data handling
- Decoupling config from code
- Environment-based configuration

---

### **4. Operations & DevOps**

✅ **Deployment Strategies**
- Rolling updates
- Blue-green deployments
- Canary releases
- Recreate strategy

✅ **Scaling**
- Horizontal Pod Autoscaler (HPA)
- Vertical Pod Autoscaler (VPA)
- Cluster autoscaling
- Manual scaling

✅ **Health Monitoring**
- Liveness probes
- Readiness probes
- Startup probes
- Metrics collection

✅ **Logging & Debugging**
- Container logs
- Centralized logging
- Log aggregation
- Troubleshooting techniques

✅ **Port Forwarding & Access**
- kubectl port-forward
- Ingress controllers
- NodePort services
- Load balancers

✅ **Resource Management**
- CPU/Memory requests
- Resource limits
- QoS classes
- Resource quotas

---

### **5. Best Practices & Security**

✅ **Configuration Management**
- Environment variables
- ConfigMaps for non-sensitive
- Secrets for sensitive data
- External secret managers

✅ **Graceful Degradation**
- Error handling
- Fallback responses
- Circuit breakers
- Retry logic

✅ **Observability**
- Structured logging
- Metrics (Prometheus)
- Distributed tracing (Jaeger)
- Dashboards (Grafana)

✅ **Security**
- Least privilege principle
- RBAC policies
- Network policies
- Pod security policies
- Image scanning
- Secret encryption

✅ **High Availability**
- Multiple replicas
- Anti-affinity rules
- Health checks
- Self-healing

---

## 🎯 INTERVIEW QUESTIONS & ANSWERS

### **Kubernetes Questions**

**Q1: What's the difference between Deployment and Pod?**

**A:** 
- **Pod:** Smallest deployable unit, ephemeral, manually managed
- **Deployment:** Higher-level abstraction, manages ReplicaSets, provides:
  - Rolling updates
  - Rollback capability
  - Self-healing (recreates failed pods)
  - Declarative updates
  - Scaling

**Q2: How does Service Discovery work in Kubernetes?**

**A:** Kubernetes provides two mechanisms:
1. **DNS (Preferred):**
   - CoreDNS creates DNS records for services
   - Format: `<service-name>.<namespace>.svc.cluster.local`
   - Pods can use short names within same namespace
   
2. **Environment Variables:**
   - Kubernetes injects env vars for services created before pod
   - Format: `<SERVICE_NAME>_SERVICE_HOST`, `<SERVICE_NAME>_SERVICE_PORT`

**Q3: Explain ClusterIP vs NodePort vs LoadBalancer**

**A:**
- **ClusterIP:** 
  - Default type
  - Internal cluster IP only
  - For inter-service communication
  - Not accessible from outside

- **NodePort:**
  - Exposes service on each node's IP
  - Port range: 30000-32767
  - Accessible via `<NodeIP>:<NodePort>`
  - Used for development/testing

- **LoadBalancer:**
  - Cloud provider's load balancer
  - External IP assigned
  - Production use in cloud
  - Automatically creates NodePort and ClusterIP

**Q4: What are liveness vs readiness probes?**

**A:**
- **Liveness Probe:**
  - Checks if container is alive
  - Restarts container if fails
  - Detects deadlocks, hung processes
  - Example: HTTP GET to `/health`

- **Readiness Probe:**
  - Checks if container is ready to serve traffic
  - Removes from service endpoints if fails
  - Used during startup, maintenance
  - Example: Check database connection

**Q5: How do you perform zero-downtime deployments?**

**A:** Multiple strategies:
1. **Rolling Update:**
   - Gradually replace pods
   - Configure `maxSurge` and `maxUnavailable`
   - Ensure readiness probes are configured

2. **Blue-Green:**
   - Deploy new version alongside old
   - Switch service selector instantly
   - Keep old version for quick rollback

3. **Canary:**
   - Deploy new version to small percentage
   - Monitor and gradually increase
   - Requires service mesh or ingress controller

**Q6: How does Kubernetes handle pod failures?**

**A:**
- **ReplicaSet** maintains desired number of replicas
- Continuously monitors pod status
- If pod fails/deleted:
  1. ReplicaSet detects discrepancy
  2. Creates new pod automatically
  3. Scheduler assigns to node
  4. Kubelet starts containers
- **Self-healing** ensures high availability

---

### **Docker Questions**

**Q1: How does Docker layering work?**

**A:**
- Each Dockerfile instruction creates a layer
- Layers are read-only
- Cached for faster rebuilds
- Final container adds writable layer on top
- **Best Practice:** Put frequently changing items last
  ```dockerfile
  COPY package.json .  # Changes rarely
  RUN npm install      # Cached if package.json unchanged
  COPY . .             # Source code changes frequently
  ```

**Q2: What's the difference between CMD and ENTRYPOINT?**

**A:**
- **CMD:**
  - Default command to run
  - Can be overridden by docker run arguments
  - Example: `CMD ["node", "index.js"]`

- **ENTRYPOINT:**
  - Main command that always runs
  - Arguments passed to it
  - Example: `ENTRYPOINT ["node"]`, `CMD ["index.js"]`
  
- **Together:**
  - ENTRYPOINT is executable
  - CMD provides default arguments
  - Can override CMD but not ENTRYPOINT

**Q3: How do you optimize Docker image size?**

**A:**
1. **Use Alpine base images** (5MB vs 900MB)
2. **Multi-stage builds** (build artifacts in one stage, copy to minimal runtime)
3. **Minimize layers** (combine RUN commands)
4. **Clean up in same layer**
   ```dockerfile
   RUN apt-get update && apt-get install -y package \
       && apt-get clean && rm -rf /var/lib/apt/lists/*
   ```
5. **Use .dockerignore** (exclude unnecessary files)
6. **Don't install recommended packages**
   ```dockerfile
   RUN apt-get install -y --no-install-recommends package
   ```

**Q4: Explain Docker networking modes**

**A:**
1. **Bridge (Default):**
   - Private network for containers
   - Containers can communicate via IP
   - Port mapping to host

2. **Host:**
   - Container uses host's network
   - No isolation
   - Best performance

3. **None:**
   - No networking
   - Complete isolation

4. **Overlay:**
   - Multi-host networking
   - Used in Swarm/Kubernetes
   - Containers across nodes communicate

---

### **Microservices Questions**

**Q1: What's the API Gateway pattern?**

**A:**
- **Single entry point** for all clients
- **Routes requests** to appropriate microservices
- **Aggregates responses** from multiple services
- **Cross-cutting concerns:**
  - Authentication/Authorization
  - Rate limiting
  - Logging/Monitoring
  - Request/Response transformation
- **Example:** Frontend service in this project

**Q2: How do you handle service failures?**

**A:**
1. **Circuit Breaker:**
   - Detect failures
   - Stop calling failing service
   - Return fallback response
   - Periodically retry (half-open state)

2. **Retry with Exponential Backoff:**
   - Retry failed requests
   - Increase delay between retries
   - Add jitter to prevent thundering herd

3. **Timeout:**
   - Set reasonable timeouts
   - Fail fast, don't hang

4. **Bulkhead Pattern:**
   - Isolate resources
   - Failure in one service doesn't affect others

5. **Fallback:**
   - Cache responses
   - Default values
   - Degraded functionality

**Q3: Explain CAP theorem**

**A:**
In distributed systems, you can only guarantee 2 of 3:
- **Consistency:** All nodes see same data
- **Availability:** Every request gets response
- **Partition Tolerance:** System works despite network failures

**Examples:**
- **CA (Not possible in distributed systems):** Traditional RDBMS
- **CP (Consistency + Partition):** MongoDB, HBase, Redis
- **AP (Availability + Partition):** Cassandra, DynamoDB, CouchDB

**Microservices:** Typically choose AP, use eventual consistency

**Q4: What's circuit breaker pattern?**

**A:**
Pattern to prevent cascading failures:

**States:**
1. **Closed (Normal):**
   - Requests pass through
   - Monitor failures
   - If failures exceed threshold → Open

2. **Open (Failed):**
   - Requests immediately fail (fast-fail)
   - Return fallback response
   - After timeout → Half-Open

3. **Half-Open (Testing):**
   - Allow limited requests
   - If successful → Closed
   - If failed → Open

**Implementation:**
```javascript
class CircuitBreaker {
  constructor(threshold, timeout) {
    this.failures = 0;
    this.threshold = threshold;
    this.timeout = timeout;
    this.state = 'CLOSED';
  }
  
  async call(fn) {
    if (this.state === 'OPEN') {
      return fallbackResponse();
    }
    
    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
}
```

**Q5: How do you version APIs?**

**A:**
1. **URL Versioning:**
   - `/v1/users`, `/v2/users`
   - Clear and explicit
   - Easy to route

2. **Header Versioning:**
   - `Accept: application/vnd.api.v2+json`
   - Cleaner URLs
   - More complex

3. **Query Parameter:**
   - `/users?version=2`
   - Simple but not RESTful

4. **Multiple Deployments:**
   - Deploy v1 and v2 separately
   - Use different services
   - Example: `pinger-v1-service`, `pinger-v2-service`

**Best Practice:** Maintain backward compatibility when possible

---

### **System Design Questions**

**Q1: How would you scale this application?**

**A:**
1. **Horizontal Scaling:**
   - Increase replicas: `kubectl scale deployment frontend --replicas=5`
   - Use HPA for auto-scaling based on CPU/memory
   - Add more worker nodes to cluster

2. **Vertical Scaling:**
   - Increase resource limits (CPU/memory)
   - Use larger node instances
   - Less flexible, has limits

3. **Database Scaling:**
   - Add database layer (currently in-memory)
   - Use Redis for shared state
   - Database read replicas
   - Sharding for write scaling

4. **Caching:**
   - Redis/Memcached for frequently accessed data
   - CDN for static content
   - Application-level caching

5. **Load Balancing:**
   - Ingress controller (NGINX, Traefik)
   - Cloud load balancer
   - Service mesh (Istio, Linkerd)

6. **Asynchronous Processing:**
   - Message queues (RabbitMQ, Kafka)
   - Background workers
   - Event-driven architecture

**Q2: How would you monitor service health?**

**A:**
1. **Health Checks:**
   - Liveness probes (restart if dead)
   - Readiness probes (remove from service)
   - Custom health endpoints

2. **Metrics Collection:**
   - **Prometheus:** Metrics scraping
   - **Grafana:** Visualization
   - **Node Exporter:** Node metrics
   - **Kube-state-metrics:** K8s metrics

3. **Logging:**
   - **Centralized:** ELK stack (Elasticsearch, Logstash, Kibana)
   - **Cloud:** CloudWatch, Stackdriver
   - **Fluentd/Fluent Bit:** Log forwarding

4. **Tracing:**
   - **Jaeger:** Distributed tracing
   - **Zipkin:** Alternative
   - **OpenTelemetry:** Standard

5. **Alerting:**
   - **Alertmanager:** Prometheus alerts
   - **PagerDuty:** Incident management
   - **Slack/Email:** Notifications

6. **Synthetic Monitoring:**
   - Automated tests
   - Uptime monitoring
   - Performance testing

**Q3: What metrics would you track?**

**A:**
**Golden Signals (Google SRE):**
1. **Latency:** Response time
2. **Traffic:** Requests per second
3. **Errors:** Error rate
4. **Saturation:** Resource utilization

**Application Metrics:**
- Request count
- Error rate (4xx, 5xx)
- Response time (p50, p95, p99)
- Active connections
- Queue depth

**Infrastructure Metrics:**
- CPU usage
- Memory usage
- Disk I/O
- Network I/O
- Pod restarts

**Business Metrics:**
- User registrations
- Successful transactions
- Feature usage
- Conversion rates

**Kubernetes Metrics:**
- Pod status
- Deployment health
- Node status
- Resource usage vs limits

**Q4: How would you handle database in microservices?**

**A:**
1. **Database per Service:**
   - Each service owns its database
   - Loose coupling
   - Independent scaling
   - Data duplication

2. **Shared Database (Anti-pattern):**
   - Single database for all services
   - Tight coupling
   - Single point of failure
   - Not recommended

3. **Event Sourcing:**
   - Store events instead of current state
   - Event log is source of truth
   - Can replay events
   - Audit trail

4. **CQRS (Command Query Responsibility Segregation):**
   - Separate read and write models
   - Optimize each independently
   - Different databases for read/write

5. **Saga Pattern:**
   - Distributed transactions
   - Compensating transactions
   - Eventual consistency

**For this project:**
- Add PostgreSQL for Frontend (users, configurations)
- Redis for Pinger (shared state, fast access)
- MongoDB for Details (flexible schema for URL data)

---

## 🚀 HANDS-ON EXERCISES

### **Beginner Level**

1. **Add Health Check Endpoints**
   - Add `/health` endpoint to all services
   - Configure liveness and readiness probes
   - Test by killing a pod and observing restart

2. **Implement ConfigMaps**
   - Move environment variables to ConfigMap
   - Update deployments to use ConfigMap
   - Change values and observe updates

3. **Add Resource Limits**
   - Add CPU/memory requests and limits
   - Test with `kubectl top pods`
   - Observe behavior when limits exceeded

4. **Scale Manually**
   - Scale frontend to 3 replicas
   - Test load balancing with port-forward
   - Observe pod distribution across nodes

5. **View Logs**
   - Stream logs from all pods
   - Filter logs by service
   - Search for errors

### **Intermediate Level**

6. **Create Horizontal Pod Autoscaler**
   - Install metrics-server
   - Create HPA based on CPU usage
   - Generate load and observe scaling

7. **Implement Blue-Green Deployment**
   - Deploy v2 alongside v1
   - Switch service selector
   - Rollback to v1

8. **Add Persistent Storage**
   - Create PersistentVolumeClaim
   - Mount volume in pod
   - Write data and verify persistence

9. **Create Ingress**
   - Install NGINX Ingress Controller
   - Create Ingress resource
   - Access application via hostname

10. **Add Database Layer**
    - Deploy PostgreSQL/MongoDB
    - Update services to use database
    - Implement data persistence

### **Advanced Level**

11. **Deploy Envoy Proxy**
    - Use provided Envoy config
    - Deploy as sidecar
    - Configure traffic routing

12. **Implement Circuit Breaker**
    - Add circuit breaker logic
    - Test with failing service
    - Observe fallback behavior

13. **Add Prometheus Metrics**
    - Instrument code with metrics
    - Deploy Prometheus
    - Create Grafana dashboards

14. **Implement Distributed Tracing**
    - Add Jaeger/Zipkin
    - Instrument code with trace IDs
    - Visualize request flow

15. **Create CI/CD Pipeline**
    - GitHub Actions or GitLab CI
    - Automated builds
    - Automated deployments
    - Rollback on failure

16. **Implement Service Mesh**
    - Deploy Istio or Linkerd
    - Configure traffic management
    - Implement mTLS
    - Observe telemetry

17. **Add Security**
    - Implement RBAC
    - Network policies
    - Pod security policies
    - Secret encryption

18. **Multi-Cluster Deployment**
    - Create multiple kind clusters
    - Deploy across clusters
    - Implement cross-cluster communication

19. **Chaos Engineering**
    - Install Chaos Mesh
    - Test pod failures
    - Test network latency
    - Test resource limits

20. **Production Readiness**
    - Add all monitoring
    - Implement backup/restore
    - Disaster recovery plan
    - Performance optimization

---

## 📚 ADDITIONAL RESOURCES

### **Official Documentation**
- **Kubernetes:** https://kubernetes.io/docs/
- **Docker:** https://docs.docker.com/
- **Kind:** https://kind.sigs.k8s.io/
- **Kubectl Cheatsheet:** https://kubernetes.io/docs/reference/kubectl/cheatsheet/

### **Learning Platforms**
- **Kubernetes The Hard Way:** https://github.com/kelseyhightower/kubernetes-the-hard-way
- **Play with Kubernetes:** https://labs.play-with-k8s.com/
- **Katacoda:** https://www.katacoda.com/courses/kubernetes
- **KillerCoda:** https://killercoda.com/

### **Books**
- **"Kubernetes in Action"** by Marko Luksa
- **"The Kubernetes Book"** by Nigel Poulton
- **"Docker Deep Dive"** by Nigel Poulton
- **"Building Microservices"** by Sam Newman
- **"Site Reliability Engineering"** by Google

### **Best Practices**
- **12-Factor App:** https://12factor.net/
- **Kubernetes Best Practices:** https://kubernetes.io/docs/concepts/configuration/overview/
- **Docker Best Practices:** https://docs.docker.com/develop/dev-best-practices/

### **Community**
- **Kubernetes Slack:** https://kubernetes.slack.com/
- **CNCF Community:** https://www.cncf.io/community/
- **Reddit:** r/kubernetes, r/docker
- **Stack Overflow:** kubernetes, docker tags

### **Tools**
- **k9s:** Terminal UI for Kubernetes
- **Lens:** Kubernetes IDE
- **Helm:** Package manager for Kubernetes
- **Kustomize:** Template-free Kubernetes configuration
- **Skaffold:** Development workflow automation

### **Monitoring & Observability**
- **Prometheus:** https://prometheus.io/
- **Grafana:** https://grafana.com/
- **Jaeger:** https://www.jaegertracing.io/
- **ELK Stack:** https://www.elastic.co/elk-stack

### **Service Mesh**
- **Istio:** https://istio.io/
- **Linkerd:** https://linkerd.io/
- **Consul:** https://www.consul.io/

---

## 🎯 PROJECT STATUS SNAPSHOT

### **Current Setup**
- ✅ **Cluster:** 4-node kind cluster running (1 control-plane + 3 workers)
- ✅ **Images:** All Docker images built and loaded
  - `localhost/frontend:v1`
  - `localhost/details:v1`
  - `localhost/pinger:v1`
  - `localhost/pinger:v2`
- ✅ **Deployments:** 4 deployments running (frontend, details, pinger-v1, pinger-v2)
- ✅ **Services:** 4 ClusterIP services configured
- ✅ **Pods:** All pods running and healthy

### **How to Access**
```bash
# Port forward to access frontend
kubectl port-forward svc/frontend-service 9000:9000

# Then open in browser
http://localhost:9000
```

### **Quick Commands**
```bash
# Check status
kubectl get all

# View logs
kubectl logs -f <pod-name>

# Scale
kubectl scale deployment frontend --replicas=3

# Update image
kubectl set image deployment/frontend frontend=localhost/frontend:v2

# Rollback
kubectl rollout undo deployment/frontend
```

---

## 🏆 LEARNING OUTCOMES

After completing this learnathon, you will understand:

✅ **Microservices Architecture**
- Service decomposition
- Inter-service communication
- API Gateway pattern
- Service versioning

✅ **Containerization**
- Docker fundamentals
- Image building and optimization
- Container networking
- Registry management

✅ **Kubernetes Orchestration**
- Cluster architecture
- Pods, Deployments, Services
- Service discovery and DNS
- Scaling and self-healing

✅ **DevOps Practices**
- CI/CD concepts
- Deployment strategies
- Monitoring and logging
- Resource management

✅ **Production Readiness**
- Health checks
- Resource limits
- Security best practices
- High availability

---

## 📝 CONCLUSION

This Juspay K8s Learnathon project is a **comprehensive, hands-on learning experience** covering:

1. **Modern microservices architecture** with real-world patterns
2. **Docker containerization** with best practices
3. **Kubernetes orchestration** from basics to advanced concepts
4. **Production-ready practices** for reliability and scalability
5. **Operational skills** for debugging and monitoring

**Next Steps:**
1. Complete the hands-on exercises
2. Experiment with different configurations
3. Break things and fix them (best way to learn!)
4. Build your own microservices project
5. Contribute to open-source Kubernetes projects

**This is not just a tutorial—it's a foundation for building production-grade cloud-native applications!** 🚀

---

**Created:** December 15, 2025  
**Project:** Juspay K8s Learnathon  
**Location:** `D:\Juspay`  
**Author:** Study Guide for MNC Learnathon Participants

---

## 🔗 QUICK REFERENCE LINKS

| Resource | URL |
|----------|-----|
| Kubernetes Docs | https://kubernetes.io/docs/ |
| Docker Docs | https://docs.docker.com/ |
| Kind Docs | https://kind.sigs.k8s.io/ |
| Kubectl Cheatsheet | https://kubernetes.io/docs/reference/kubectl/cheatsheet/ |
| 12-Factor App | https://12factor.net/ |
| CNCF Landscape | https://landscape.cncf.io/ |

---

**Happy Learning! 🎓**
