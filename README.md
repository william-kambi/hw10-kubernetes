# Homework 10: Kubernetes and Model Serving

Part of the [DataTalksClub Machine Learning Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp) (2026 cohort).

This project deploys the lead-scoring API from Homework 5 to a local Kubernetes cluster created with [kind](https://kind.sigs.k8s.io/). The API takes a lead record and returns the probability that the lead converts.

```json
{
  "conversion_probability": 0.0,
  "conversion": false
}
```

Versions used:

| Tool | Version |
|------|---------|
| kind | 0.33.0 |
| kubectl (client) | v1.37.4 |
| Kustomize | v5.8.1 |

## How to run

### 1. Build and test the image locally

```bash
cd 05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
```

In another terminal:

```bash
python q6_test.py
```

Stop the container (Ctrl+C) before continuing, because the later port-forward also uses port 9696.

### 2. Create the cluster

```bash
cd ../10-kubernetes
kind create cluster --name mlzoomcamp-2026
kubectl cluster-info --context kind-mlzoomcamp-2026
```

### 3. Load the image into the cluster

kind nodes cannot see images in the host Docker daemon, so the image has to be loaded:

```bash
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
```

### 4. Deploy the API

```bash
kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026
kubectl rollout status deployment/subscription --context kind-mlzoomcamp-2026
kubectl get pods --context kind-mlzoomcamp-2026
```

The pod should reach `1/1 Running` once the readiness probe on `/health` passes.

### 5. Expose the service and test it

```bash
kubectl apply -f service.yaml --context kind-mlzoomcamp-2026
kubectl get endpoints subscription --context kind-mlzoomcamp-2026
kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026
```

In another terminal:

```bash
python ../05-deployment/q6_test.py
```

The prediction should match the one from the local container.

### 6. Autoscaling

```bash
kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
kubectl get hpa subscription-hpa --context kind-mlzoomcamp-2026
```

The HPA is configured for 1 to 3 replicas. The CPU target shows `<unknown>` unless metrics-server is installed in the cluster.



## Configuration summary

| Item | Value |
|------|-------|
| Image | `zoomcamp-model:2026-hw10` |
| Cluster name | `mlzoomcamp-2026` |
| Deployment name | `subscription` |
| Pod label / Service selector | `app: subscription` |
| Container port | 9696 |
| Service type and port | ClusterIP, 80 |
| HPA replicas | min 1, max 3 |

