# canary-demoapp

### Components
* k8s
* istio (ambient)
* helm
* argocd
* argocd-rollouts

## Prerequisites

* minikube
* kubectl
* helm

## Canary on minikube

A single-cluster canary test with Istio ambient, Argo CD, and Argo Rollouts is reachable on minikube.

What this local cluster can cover:

* Ambient enrollment (`ztunnel` + Istio CNI)
* L7 canary traffic split through a waypoint proxy
* Argo Rollouts shifting weights on a Gateway API `HTTPRoute` between stable and canary Services
* GitOps deploy of that stack with Argo CD and Helm

What this local cluster cannot cover:

* Multi-cluster or multi-region canary
* A cloud load balancer with a real external IP (use `minikube tunnel` or `kubectl port-forward`)
* Production node failure, autoscaling, or multi-AZ behavior

Weighted canary in ambient mode needs a waypoint and Gateway API routing. `ztunnel` is L4 only, so replica-only Rollouts steps can move pods while request traffic stays unsplit. Use an `HTTPRoute` with separate stable and canary Services, plus the [Argo Rollouts Gateway API plugin](https://rollouts-plugin-trafficrouter-gatewayapi.readthedocs.io/en/stable/). Istio treats `VirtualService` on waypoints as Alpha.

Pin Kubernetes to a version Istio supports. Current minikube builds can default to Kubernetes `v1.38.0`. Istio 1.32 supports Kubernetes `1.33`–`1.37`.

## Create the minikube cluster

### 1. Start the cluster

Use a named profile, the Docker driver, kindnet, and Kubernetes `v1.37.0`.

```bash
minikube start \
  --profile canary-demo \
  --driver=docker \
  --container-runtime=containerd \
  --cni=kindnet \
  --kubernetes-version='v1.37.0' \
  --cpus=6 \
  --memory=16384 \
  --disk-size=40g
```

Why these flags:

| Flag | Reason |
| --- | --- |
| `--driver=docker` | Istio ambient needs a driver that supports `hostNetwork` and `/proc` mounts. |
| `--cni=kindnet` | veth-based CNI that Istio CNI can chain with. |
| `--kubernetes-version=v1.37.0` | Newest Kubernetes minor that Istio 1.32 supports. |
| `--cpus=6 --memory=16384` | Room for Kubernetes, Istio ambient, a waypoint, Argo CD, Argo Rollouts, and the demo app. Istio’s minikube guide uses 16 GB. |
| `--disk-size=40g` | Images for Istio, Argo CD, and the app. |

Leave the minikube Istio addon disabled. Install Istio ambient yourself after the cluster is up. With the Docker driver, Istio CNI needs `global.platform=minikube`.

### 2. Verify the cluster

```bash
minikube status --profile canary-demo
kubectl config use-context canary-demo
kubectl get nodes -o wide
kubectl get pods -A
```

The node should be `Ready`. Confirm the Kubernetes version is `v1.37.x`:

```bash
kubectl version
```

## Commands

```bash
minikube status --profile canary-demo
minikube stop --profile canary-demo
minikube start --profile canary-demo
minikube delete --profile canary-demo
```

## Common issues

### Windows: minikube cannot allocate memory with Docker Desktop and WSL2

WSL2 uses 50% of system RAM by default. Raise that limit in `.wslconfig`:

```bat
cd %UserProfile%
notepad .wslconfig
```

Set `memory` to a value large enough for the cluster, for example:

```ini
[wsl2]
memory=XGB
```

Then apply the change:

```powershell
wsl --shutdown
```

Restart Docker Desktop, then start the cluster again.
