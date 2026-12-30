# canary-demoapp
### About
This is demo repo to understand how canary deployment work with istio in ambient mode, with argocd (gitops) and argocd-rollouts.

## Components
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
* Browser canary split on the ingress Gateway `HTTPRoute`
* Mesh canary split through Service `demo-app`, waypoint `demo-app-waypoint`, and `HTTPRoute` `demo-app-mesh`
* Argo Rollouts shifting weights on both Gateway API `HTTPRoute` resources between stable and canary Services
* GitOps deploy of that stack with Argo CD and Helm

What this local cluster cannot cover:

* Multi-cluster or multi-region canary
* A cloud load balancer with a real external IP (use `minikube tunnel` or `kubectl port-forward`)
* Production node failure, autoscaling, or multi-AZ behavior

Weighted canary needs Gateway API routing. `ztunnel` is L4 only, so replica-only Rollouts steps can move pods while request traffic stays unsplit. Browser traffic is split by the ingress Gateway `HTTPRoute`. In-cluster traffic is split by the mesh `HTTPRoute` on Service `demo-app` after the waypoint. Both routes use separate stable and canary Services, plus the [Argo Rollouts Gateway API plugin](https://rollouts-plugin-trafficrouter-gatewayapi.readthedocs.io/en/stable/). Istio treats `VirtualService` on waypoints as Alpha.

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

Leave the minikube Istio addon disabled. Install Istio ambient yourself after the cluster is up. This cluster uses the containerd runtime, so pod network namespaces stay in `/var/run/netns`.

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

### 3. Install Istio ambient 
https://istio.io/latest/docs/ambient/install/helm/

Helm is required. Confirm it is available:

```bash
helm version
```

Install the Gateway API CRDs, then Istio ambient. With `--container-runtime=containerd`, keep the default CNI netns path `/var/run/netns`. `global.platform=minikube` points Istio CNI at `/var/run/docker/netns`, which is empty on this runtime and leaves ambient pods stuck in `ContainerCreating`.

```bash
helm repo add istio https://blob.istio.io/istio-release/charts
helm repo update
helm install istio-base istio/base --version 1.32.2 -n istio-system --create-namespace --wait
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.1/standard-install.yaml
helm install istiod istio/istiod --version 1.32.2 -n istio-system --set profile=ambient --wait
helm install istio-cni istio/cni --version 1.32.2 -n istio-system --set profile=ambient --wait
helm install ztunnel istio/ztunnel --version 1.32.2 -n istio-system --wait
```

Check the ambient components and the Istio `GatewayClass`:

```bash
kubectl get pods -n istio-system
kubectl get gatewayclass
helm ls -n istio-system
```

You should see `istiod`, `istio-cni-node`, and `ztunnel` running, and a `GatewayClass` named `istio`.

### 4. Start minikube tunnel

minikube does not assign a cloud load balancer IP. Start the tunnel **before** creating the Gateway, otherwise the LoadBalancer Service stays `<pending>` and the Gateway stays `PROGRAMMED: False`.

Run this in a separate terminal and leave it open:

```bash
minikube tunnel --profile canary-demo
```

On Windows the tunnel usually needs an elevated terminal.

### 5. Create a gateway for all external traffic

Istio creates the ingress Deployment and Service from a Gateway API `Gateway`. One gateway in `istio-gateway` accepts routes from every namespace. The listener hostname is `*.canary.local`, so routes such as `app.canary.local` match.

```bash
kubectl apply -f manifests/istio-ingress/gateway.yaml
```

The Gateway listens on HTTP `80`. `allowedRoutes.namespaces.from: All` lets any namespace attach an `HTTPRoute`. `infrastructure.parametersRef` points at the `istio-external-gw-options` ConfigMap.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: istio-external-gw-options
  namespace: istio-gateway
data:
  deployment: |
    spec:
      replicas: 1
      strategy:
        type: RollingUpdate
        rollingUpdate:
          maxUnavailable: 1
          maxSurge: 0
  service: |
    spec:
      type: LoadBalancer
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: istio-external-gw
  namespace: istio-gateway
spec:
  gatewayClassName: istio
  infrastructure:
    parametersRef:
      group: ""
      kind: ConfigMap
      name: istio-external-gw-options
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      hostname: "*.canary.local"
      allowedRoutes:
        namespaces:
          from: All
```

Reminder: in real production, use `ClusterIP` and put an external ALB in front of the gateway.

Wait until the Gateway is programmed, then check the generated Service:

```bash
kubectl wait -n istio-gateway --for=condition=programmed gateways.gateway.networking.k8s.io/istio-external-gw --timeout=180s
kubectl -n istio-gateway get gateway,svc,pods
```

The Service name is `istio-external-gw-istio`.

### 6. Install Argo CD and sync Argo Rollouts

Argo CD is installed with Helm. After that, Argo CD syncs this repository and installs Argo Rollouts from the pinned chart.

Pinned chart versions:

| Chart | Chart version | App version |
| --- | --- | --- |
| `argo/argo-cd` | `10.20.15` | `v3.6.7` |
| `argo/argo-rollouts` | `2.44.2` | `v1.11.0` |

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade --install argocd argo/argo-cd --version 10.20.15 -n argocd --create-namespace --values manifests/argocd/values.yaml --wait
```

The values file enables an `HTTPRoute` for the Argo CD UI on `argocd.canary.local`. The Gateway is HTTP on port `80`, so `server.insecure=true` makes Argo CD serve the UI without TLS.

```yaml
configs:
  params:
    server.insecure: true

server:
  httproute:
    enabled: true
    parentRefs:
      - name: istio-external-gw
        namespace: istio-gateway
        sectionName: http
    hostnames:
      - argocd.canary.local
    rules:
      - matches:
          - path:
              type: PathPrefix
              value: /
```

Wait until Argo CD is ready, then check the route:

```bash
kubectl -n argocd get pods
kubectl -n argocd get httproute
kubectl -n argocd get secret argocd-initial-admin-secret -o go-template="{{.data.password | base64decode}}"
```

Deploy the root Application. The root Application syncs every Application in `manifests/argocd/apps`. The child `argo-rollouts` Application reads `charts/argo-rollouts` and installs chart `argo-rollouts` `2.44.2`:

```bash
kubectl apply -f manifests/argocd/root.yaml
kubectl -n argocd get applications
kubectl -n argo-rollouts get pods
```

The root and child Applications use automated sync, prune, and self-heal. `targetRevision` is `feature/argocd-and-argorollouts`. Add more Applications to `manifests/argocd/apps` and the root Application will sync them.

The Rollouts chart values enable an `HTTPRoute` for the dashboard on `rollouts.canary.local`:

```yaml
argo-rollouts:
  dashboard:
    enabled: true
    httproute:
      enabled: true
      parentRefs:
        - name: istio-external-gw
          namespace: istio-gateway
          sectionName: http
      hostnames:
        - rollouts.canary.local
      rules:
        - matches:
            - path:
                type: PathPrefix
                value: /
```

Add these lines to `/etc/hosts`, then open the UIs:

```text
127.0.0.1 argocd.canary.local
127.0.0.1 rollouts.canary.local
127.0.0.1 demo.canary.local
```

On Windows the hosts file is `C:\Windows\System32\drivers\etc\hosts`.

* Argo CD: `http://argocd.canary.local`
* Argo Rollouts dashboard: `http://rollouts.canary.local`
* Demoapp UI: `http://demo.canary.local`

Keep `minikube tunnel` running. Log in to Argo CD as `admin` with the password from the secret above. After pushing the chart values, wait for the `argo-rollouts` Application to sync, then check the route:

```bash
kubectl -n argo-rollouts get httproute
```

### 7. Deploy the demo app

The demo uses the public image `argoproj/rollouts-demo`. It is a Go app with a web UI: each request paints a rectangle in the color of the image tag that served it (`blue`, `yellow`, `green`, and so on).

The Helm chart in `charts/demo-app` pulls `argoproj/rollouts-demo:blue` by default and runs an Argo Rollouts `Rollout`. Browser traffic uses `HTTPRoute` `demo-app` on `demo.canary.local`. Other services in the cluster call Service `demo-app`, which uses waypoint `demo-app-waypoint` and `HTTPRoute` `demo-app-mesh`. Both routes send stable traffic to `demo-app-stable` and canary traffic to `demo-app-canary`. The namespace is labeled `istio.io/dataplane-mode=ambient`.

Available tags include `blue`, `green`, `yellow`, `orange`, `red`, and `purple`. Tags prefixed with `bad-` return errors; tags prefixed with `slow-` add latency.

Keep `minikube tunnel` running. After the chart is on the branch Argo CD tracks, the root Application syncs `manifests/argocd/apps/demo-app.yaml`.

Check the workload and the route:

```bash
kubectl -n demo-app get pods,svc,httproute,rollout,gateway
kubectl get namespace demo-app --show-labels
```

In-cluster clients call `http://demo-app.demo-app.svc.cluster.local`. That Service is enrolled to waypoint `demo-app-waypoint`, and `HTTPRoute` `demo-app-mesh` splits traffic with the same stable/canary weights as the browser route.

Open `http://demo.canary.local` and click **START**. The grid fills with blue rectangles while every request hits the stable `blue` pods.

```bash
curl -i http://demo.canary.local/color
```

The `/color` endpoint returns the color of the pod that handled the request, for example `"blue"`.

Browser traffic:

```mermaid
flowchart TD
    browser["Browser<br/>demo.canary.local"]
    hosts["hosts / DNS<br/>127.0.0.1"]
    tunnel["minikube tunnel :80"]
    ingress["Ingress Gateway<br/>istio-external-gw"]
    route["HTTPRoute demo-app<br/>parent = Gateway<br/>hostname demo.canary.local"]
    stable["Service demo-app-stable"]
    canary["Service demo-app-canary"]
    ztunnel["ztunnel"]
    pod["demo-app pod"]

    browser --> hosts --> tunnel --> ingress --> route
    route -->|"stable weight"| stable
    route -->|"canary weight"| canary
    stable --> ztunnel --> pod
    canary --> ztunnel --> pod
```

Mesh traffic:

```mermaid
flowchart TD
    caller["Other service in the cluster<br/>http://demo-app"]
    front["Service demo-app<br/>istio.io/use-waypoint=demo-app-waypoint"]
    zt1["ztunnel"]
    waypoint["Waypoint demo-app-waypoint"]
    meshroute["HTTPRoute demo-app-mesh<br/>parent = Service demo-app"]
    stable["Service demo-app-stable"]
    canary["Service demo-app-canary"]
    zt2["ztunnel"]
    pod["demo-app pod"]

    caller --> front --> zt1 --> waypoint --> meshroute
    meshroute -->|"stable weight"| stable
    meshroute -->|"canary weight"| canary
    stable --> zt2 --> pod
    canary --> zt2 --> pod
```

The calling pod must run in an ambient namespace so `ztunnel` can redirect `demo-app` traffic to the waypoint. A test client:

```bash
kubectl -n demo-app run curl --rm -it --image=curlimages/curl --restart=Never -- curl -s http://demo-app/color
```

### 8. Run a canary release

Istio ambient uses Gateway API `HTTPRoute` for L7 routing. `VirtualService` on waypoints is Alpha, so this demo follows the [Istio example for the Argo Rollouts Gateway API plugin](https://github.com/argoproj-labs/rollouts-plugin-trafficrouter-gatewayapi/blob/main/examples/istio/README.md): stable and canary Services, an `HTTPRoute` on the Istio Gateway, and a Rollout that references that route.

The Argo Rollouts chart installs the plugin with the official HTTPS method from the [plugin installation guide](https://rollouts-plugin-trafficrouter-gatewayapi.readthedocs.io/en/stable/installation/). The controller downloads `gatewayapi-plugin-linux-amd64` `v0.18.0` at startup:

```yaml
argo-rollouts:
  controller:
    trafficRouterPlugins:
      - name: argoproj-labs/gatewayAPI
        location: https://github.com/argoproj-labs/rollouts-plugin-trafficrouter-gatewayapi/releases/download/v0.18.0/gatewayapi-plugin-linux-amd64
```

The plugin shifts weights on both `HTTPRoute` resources, `demo-app` and `demo-app-mesh`, between `demo-app-stable` and `demo-app-canary`.

Canary steps:

1. Send 20% of traffic to the new version, then pause.
2. Send 50% of traffic to the new version, then pause.
3. Send 100% of traffic to the new version.

Change the image tag from `blue` to `yellow` in `charts/demo-app/values.yaml`, then sync.

Wait until the Rollout pauses at 20%:

```bash
kubectl -n demo-app get rollout demo-app
kubectl -n demo-app get httproute demo-app demo-app-mesh -o yaml
```

The route weights should be `80` for stable and `20` for canary. Open `http://demo.canary.local`, click **START**, and the grid shows blue and yellow rectangles together.

Promote to the next step:

```bash
kubectl argo rollouts promote demo-app -n demo-app
```

After the last promotion, yellow becomes stable and the grid is yellow only. To abort and return traffic to the previous stable version:

```bash
kubectl argo rollouts abort demo-app -n demo-app
```

Install the kubectl plugin if `kubectl argo rollouts` is missing: [Argo Rollouts kubectl plugin](https://argo-rollouts.readthedocs.io/en/stable/installation/#kubectl-plugin-installation).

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

## Q&A

### What happens if I change `blue` to `yellow` and then abort the canary? Will Argo CD keep syncing `yellow`?

Abort returns traffic to the previous stable version. It does not change Git.

1. Git and `Rollout.spec` have `argoproj/rollouts-demo:yellow`.
2. Argo CD syncs that spec, and Argo Rollouts starts the canary.
3. `kubectl argo rollouts abort demo-app -n demo-app` sends traffic back to `blue` and scales the `yellow` canary down.

After abort:

* the cluster is serving `blue` again;
* Git and `Rollout.spec` still say `yellow`;
* the Application stays **Synced**, because the live manifest matches Git;
* health becomes **Degraded**, because the desired `yellow` revision never became stable.

Argo Rollouts does not write back to Git. Self-heal does not clear the abort and does not start the `yellow` canary again while the spec stays `yellow`.

To make the Application Healthy again, set the image tag back to `blue` in Git and let Argo CD sync. Rollouts treats that as a rollback to the previous stable template and skips the canary steps.

To retry the same `yellow` revision after a fix:

```bash
kubectl argo rollouts retry rollout demo-app -n demo-app
```

### Why are there two HTTPRoutes?

Browser traffic and in-cluster traffic attach to different parents.

* Browser route `demo-app` uses `parentRefs.kind: Gateway` and hostname `demo.canary.local`.
* Mesh route `demo-app-mesh` uses `parentRefs.kind: Service` and `name: demo-app`. A mesh route does not need a hostname.

The ingress Gateway applies the Gateway route. The waypoint applies the Service route. Both routes send traffic to `demo-app-stable` and `demo-app-canary`, and Rollouts updates both weight sets together.

### Why is Service `demo-app` needed?

In-cluster clients should not choose stable or canary themselves. They call one name, `http://demo-app`. That Service is labeled `istio.io/use-waypoint: demo-app-waypoint`, so `ztunnel` sends the request to the waypoint. The waypoint then applies `HTTPRoute` `demo-app-mesh` and forwards the request to `demo-app-stable` or `demo-app-canary`.

A direct call to `demo-app-stable` or `demo-app-canary` skips the canary split.

### Does browser traffic go through the waypoint?

No. By default `istio.io/use-waypoint` affects only mesh traffic. Browser requests stop at the ingress Gateway, which already does L7 routing and applies `HTTPRoute` `demo-app`.

To send browser traffic through the waypoint as well, the Service or namespace would also need `istio.io/ingress-use-waypoint: "true"`, and the Gateway route would forward everything to Service `demo-app`. This demo keeps the two paths separate.
