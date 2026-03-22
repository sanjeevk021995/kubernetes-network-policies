## Kubernetes Network Policies:
By default, Kubernetes networking is "flat"—**any pod can talk to any other pod** across the entire cluster, regardless of namespace. Network Policies are the tool used to change this "allow-all" behavior to a **Zero Trust** model.



### 1. What is a Network Policy?
A Network Policy is a Kubernetes resource that defines how groups of pods are allowed to communicate with each other and other network endpoints. It uses **labels** and **selectors** to identify traffic, rather than static IP addresses (which are ephemeral in K8s).

### 2. Why do we need them?
* **Micro-segmentation:** To isolate sensitive workloads (e.g., ensuring a "Frontend" pod can talk to a "Backend" pod, but never directly to the "Database").
* **Blast Radius Reduction:** If one pod is compromised, a strict network policy prevents the attacker from moving laterally to other parts of the cluster.
* **Compliance:** Many regulatory standards (PCI-DSS, HIPAA) require strict network isolation between environments.

### 3. When should you use them?
* **Immediately:** As soon as you deploy an application.
* **Multi-tenancy:** When different teams or projects share the same cluster.
* **Sensitive Data:** For any pod handling secrets, PII, or financial data.

### 4. Where are they enforced?
Network Policies are **not** enforced by the Kubernetes API server itself. They are enforced by the **Container Network Interface (CNI)** plugin (e.g., Calico, Cilium, Antrea, or Azure/AWS/GCP native CNIs). 
> **Note:** If your cluster uses a CNI that doesn't support policies (like standard Flannel), your NetworkPolicy objects will be ignored, and all traffic will remain open.

### 5. How do they work? 
Network Policies are **additive**. If no policies apply to a pod, it is "non-isolated" (all traffic allowed). As soon as a policy selects a pod, that pod becomes "isolated" and will **drop** any traffic not specifically allowed by that policy or others.

#### The 4 Main Components of a Policy:
1.  **podSelector:** Identifies the pods the policy applies to (e.g., `app: database`).
2.  **policyTypes:** Defines if the rule is for **Ingress** (incoming), **Egress** (outgoing), or both.
3.  **Ingress Rules:** White-list for who can talk *to* the pod.
4.  **Egress Rules:** White-list for who the pod can talk *to*.

#### Example: "Allow only Backend to Database"
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-backend
  namespace: prod
spec:
  podSelector:
    matchLabels:
      role: db           # This policy applies to pods with label role=db
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: backend  # Only allow traffic from pods with label role=backend
    ports:
    - protocol: TCP
      port: 5432         # Only allow traffic on the Postgres port
```

---
# LAB 

```text
Namespace: demo

Components:
- frontend (Pod) → Service: frontend-svc
- backend (Pod) → Service: backend-svc
- db (Pod)       → Service: db-svc

Traffic Rules:
- frontend → backend  =  Allowed
- backend → db   = Allowed
- frontend → db  = Blocked
- db → anyone  = Blocked
- backend → internet  =   Allowed
```

---

# STEP 1: Create Namespace

```bash
kubectl create namespace demo
```

---

# STEP 2: Deploy Pods

---

##  frontend.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: demo
  labels:
    app: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: nginx
        image: nginx
        resources:
          limits:
            memory: "256Mi"
            cpu: "150m"
          requests:
            memory: "256Mi"
            cpu: "150m"
```

---

##  backend.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: demo
  labels:
    app: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: nginx
        image: nginx
        resources:
          limits:
            memory: "256Mi"
            cpu: "150m"
          requests:
            memory: "256Mi"
            cpu: "150m"

```

---

##  db.yaml 
Note - for demo purpose nginx is taken as db component

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db
  namespace: demo
  labels:
    app: db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
      - name: nginx
        image: nginx
        resources:
          limits:
            memory: "256Mi"
            cpu: "150m"
          requests:
            memory: "256Mi"
            cpu: "150m"
```

---

## Apply

```bash
kubectl apply -f frontend.yaml
kubectl apply -f backend.yaml
kubectl apply -f db.yaml
```

---

# STEP 3: Create Services

---

## frontend-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-svc
  namespace: demo
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
```

---

##  backend-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
  namespace: demo
spec:
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 80
```

---

##  db-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db-svc
  namespace: demo
spec:
  selector:
    app: db
  ports:
  - port: 80
    targetPort: 80
```

---

## Apply

```bash
kubectl apply -f frontend-service.yaml
kubectl apply -f backend-service.yaml
kubectl apply -f db-service.yaml
```

---

#  STEP 4: Verify DNS

```bash
kubectl exec -n demo frontend -- curl backend-svc
kubectl exec -n demo frontend -- curl db-svc
kubectl exec -n demo backend -- curl db-svc
```

 Result (before policies):

* Everything works

---

# STEP 5: Apply Default Deny (Zero Trust)

---

## deny-all.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: demo
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

---

```bash
kubectl apply -f deny-all.yaml
```

---

## Test

```bash
kubectl exec -n demo frontend -- curl backend-svc
```

 - ##### Result - Blocked (expected)

---
# STEP 6 allow-dns.yaml
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: demo
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
```
```bash
kubectl apply -f allow-dns.yaml -n demo
```
- allow-dns NetworkPolicy is important because Kubernetes Services rely on DNS resolution through CoreDNS. Without DNS, Pods can’t resolve service names like backend-svc into their ClusterIP addresses, so even if your ingress/egress rules are correct, connections will fail.
- When you apply a deny-all policy (Ingress + Egress), Pods lose the ability to talk to anything unless explicitly allowed. That includes CoreDNS in the kube-system namespace.
### This policy is essential because:
- It restores DNS resolution for Pods under a strict deny-all baseline.
- Without it, Pods can’t resolve service names, breaking communication even if ingress/egress rules are otherwise correct.
- It’s a common best practice, whenever you use a default deny-all, you almost always need an allow-dns policy so Pods can still resolve names.
---
# STEP 7: Allow frontend → backend

---

##  allow-frontend-backend.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-backend
  namespace: demo
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 80
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 80
```

---

Test:

```bash
kubectl exec -n demo frontend -- curl backend-svc
```
- ##### Result -  Works

---

# STEP 8: Allow backend → db

---

##  allow-backend-db.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-db
  namespace: demo
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
    ports:
    - protocol: TCP
      port: 80
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: backend
    ports:
    - protocol: TCP
      port: 80
```

---

Test:

```bash
kubectl exec -n demo backend -- curl db-svc
```

##### Result -   Works
#####  Test restriction:


```bash
kubectl exec -n demo frontend -- curl db-svc
```

- ##### Result - Blocked

---

# STEP 9: Block DB Outgoing

---

##  db-egress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-egress
  namespace: demo
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes:
  - Egress
  egress: []
```

---

- ##### Result - DB cannot call anything

---

# STEP 10: Allow Backend Internet

---

##  backend-egress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-egress
  namespace: demo
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
```

---



# FINAL TEST MATRIX

| Source   | Destination | Expected |
| -------- | ----------- | -------- |
| frontend | backend-svc | Allowed     |
| backend  | db-svc      | Allowed        |
| frontend | db-svc      |Blocked        |
| db       | frontend    | Blocked        |
| backend  | internet    | Allowed       |

---

#  DEBUGGING

```bash
kubectl get networkpolicy -n demo
kubectl describe networkpolicy -n demo
kubectl exec -n demo frontend -- nslookup backend-svc
```


#  LEARNINGS

---


####  NetworkPolicy works on Pods

* Not Service layer

---

####  Default deny first

* Then allow only required traffic

---

####  Always allow DNS

* Most common production issue

---


