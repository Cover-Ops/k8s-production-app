# Production app on Kubernetes

A CoverOps Marketplace kit. Runs one web app or API with the settings teams usually add after an incident: requests and limits, probes, autoscaling, a disruption budget, deploys without dropped requests, and a locked-down pod. Helm 3 chart. Works on EKS, AKS, GKE or any Kubernetes 1.30 or newer. Apache 2.0.

> Status: **v0.1.0, tested on 2026-12-27** on Amazon EKS 1.37 (ap-south-1, arm64 nodes): installed, upgraded, rolled back and removed; 1,387 of 1,387 requests answered while the release changed. Not tested on AKS or GKE.

## What it installs

| Resource | Why | Cost |
|---|---|---|
| Deployment (2 to 6 pods, 100m CPU / 256 MiB requested each) | Runs your app; a new version takes traffic only once it is ready | Room on your existing nodes |
| HorizontalPodAutoscaler (70% CPU) | Adds pods under load, removes them after | Free |
| PodDisruptionBudget (one pod at a time) | Node upgrades cannot take every pod down together | Free |
| Service, and an Ingress if you set a host | Sends traffic to ready pods only | Free; your ingress controller may create a load balancer |
| ServiceAccount, with no Kubernetes token in the pod | Least privilege | Free |

**Estimated monthly cost: ₹0 extra** if your nodes have room. What you request decides how many nodes you need, so check it after a week.

## Use

```bash
git clone --branch v0.1.0 https://github.com/Cover-Ops/k8s-production-app
helm install my-app ./k8s-production-app -n my-app --create-namespace \
  --set image.repository=<your image> --set image.tag=<version> --set port=8080
```

To try it first with a small public demo app: `helm install demo ./k8s-production-app -f k8s-production-app/examples/basic.yaml`.

## Values

| Name | Description | Default |
|---|---|---|
| `image.repository` | Your app's image | `""` (required) |
| `image.tag` | A fixed version; `latest` is refused | `""` (required) |
| `port` | Port the app listens on, 1024 or higher; also given to it as `PORT` | `8080` |
| `env` | Plain settings | `{}` |
| `envFromSecret` | Name of a Secret whose keys become environment variables | `""` |
| `resources` | CPU and memory requested, and the memory limit | 100m, 256Mi, 256Mi |
| `autoscaling.minReplicas` / `maxReplicas` / `cpuPercent` | Fewest pods, most pods, target CPU | `2` / `6` / `70` |
| `probes.readinessPath` / `livenessPath` / `startupSeconds` | Health addresses, and how long the app may take to start | `/healthz` / `/healthz` / `60` |
| `shutdown.drainSeconds` / `graceSeconds` | Seconds a stopping pod keeps serving, and its total time to finish | `10` / `40` |
| `service.type` / `service.port` | Kubernetes Service | `ClusterIP` / `80` |
| `ingress.host` / `className` / `tlsSecret` / `annotations` | Public address; no host means no Ingress | `""` |
| `serviceAccountAnnotations` | Cloud permissions without keys, e.g. `eks.amazonaws.com/role-arn` | `{}` |
| `securityContext.runAsUser` / `readOnlyRootFilesystem` | The user the app runs as; `/tmp` stays writable | `10001` / `true` |
| `imagePullSecrets`, `labels` | Private registry; labels such as `team` for cost by team | none |

## Good to know
- The app must run without root and write only to `/tmp`. If it writes elsewhere, set `securityContext.readOnlyRootFilesystem=false`.
- Do not check a database in the liveness address: a slow database would restart every pod.
- There is no CPU limit on purpose. It slows an app even when the node has CPU to spare.
- Autoscaling needs metrics-server. EKS does not include it; GKE and AKS do.
- Undo a release: `helm rollback my-app -n my-app`. Remove it: `helm uninstall my-app -n my-app`.

## Support
Open an issue on GitHub, or write to CoverOps support from the platform.

## Trademarks
Not affiliated with, endorsed by or sponsored by the owners of AWS, Microsoft Azure, Google Cloud, GitHub, Kubernetes and Helm. These names are used only to describe what the kit works with; any trademarks belong to their owners.
