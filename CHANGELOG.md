# Changelog

Semantic versions. Every release lists its sandbox test result.

## 0.1.0 (2026-12-24)
- First release: Deployment, Service, optional Ingress, autoscaler, disruption budget and service account for one web app or API, with probes, a drain period and a locked-down pod.
- Local test: installed, upgraded, rolled back and removed on Kubernetes 1.31 (k3s) on 2026-12-24; 649 of 649 requests answered during a good deploy, a broken one and the rollback.
- Sandbox test: passed 2026-12-27 on Amazon EKS 1.37 (ap-south-1): install, upgrade, rollback and uninstall; 1,387 of 1,387 requests answered during the changes; the autoscaler read CPU after metrics-server was installed.
