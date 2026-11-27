# Week 3: Kubernetes basics on a local cluster (kind)

Goal: stop only reading about Kubernetes and run it. This week covers the three things I kept mixing up: **Pod, Deployment, Service**.

> **Status:** 🟨 in progress. A step is only marked ✅ once I have run it and seen the result myself.

## Setup

- Windows, Docker Desktop (WSL2)
- [kind](https://kind.sigs.k8s.io/) (Kubernetes in Docker) and `kubectl`
- Cost: nothing, it runs locally

```bash
kind create cluster --name learn
kubectl get nodes
```

Result: one node, `learn-control-plane`, status `Ready`.

I use the public `nginx` image so anyone can reproduce this without private images.

## What I tested

| # | Step | What I wanted to see | Status |
|---|------|----------------------|--------|
| 1 | Run a bare Pod, then delete it | Nothing brings it back | ✅ |
| 2 | Deployment with 3 replicas, delete one pod | A new pod starts automatically | ✅ |
| 3 | Rolling update, a bad image, then rollback | Old pods keep running while new ones fail; `rollout undo` restores | ⬜ |
| 4 | Service in front of the pods | The Service address stays stable while pod IPs change | ⬜ |

## Files

```
week-3-kubernetes/
├── README.md
├── manifests/
│   ├── deployment.yaml   # 3 replicas of nginx
│   └── service.yaml      # ClusterIP service, selects pods by label app=web
└── docs/                 # terminal screenshots
```

## Commands I ran

### 1. Bare Pod

```bash
kubectl run web --image=nginx:1.27
kubectl get pods
kubectl delete pod web
kubectl get pods        # No resources found
```

A Pod on its own is not self-healing. When it is deleted, it stays gone.

### 2. Deployment (self-healing)

```bash
kubectl apply -f manifests/deployment.yaml
kubectl get pods                       # 3 pods
kubectl delete pod <one-pod-name>
kubectl get pods                       # still 3, one is newer
```

The Deployment owns a ReplicaSet. The ReplicaSet keeps the desired number of pods running.

### 3. Rolling update and rollback

```bash
kubectl set image deployment/web nginx=nginx:1.28
kubectl rollout status deployment/web
kubectl rollout history deployment/web

# simulate a bad release
kubectl set image deployment/web nginx=nginx:does-not-exist
kubectl get pods                       # new pods fail, old pods keep serving

kubectl rollout undo deployment/web
kubectl rollout status deployment/web
```

### 4. Service

```bash
kubectl apply -f manifests/service.yaml
kubectl get svc
kubectl get endpoints web              # lists the pod IPs behind the Service
kubectl port-forward svc/web 8080:80   # open http://localhost:8080
```

The Service finds pods by label, not by IP. Pods can be replaced and the Service address stays the same.

## What I learned

- **Pod:** the smallest unit. It runs your container(s) and is disposable.
- **ReplicaSet:** keeps N pods running.
- **Deployment:** manages ReplicaSets and gives rolling updates and rollbacks.
- **Service:** a stable address in front of changing pods. Types: ClusterIP, NodePort, LoadBalancer.

## What broke

_Add real issues here as they happen (for example: Docker Desktop engine not running, which caused `kind create cluster` to fail)._

- Docker Desktop was not running, so `kind create cluster` failed with "failed to get docker info". Fix: start Docker Desktop, wait for "Engine running", then retry.

## Next

ConfigMap and Secret, Ingress, resource requests and limits, HPA, then Helm.