# GitOps with Flux CD, Rancher and Amazon EKS

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Rancher](https://img.shields.io/badge/Rancher-0075A8?logo=rancher&logoColor=white)
![Flux CD](https://img.shields.io/badge/Flux_CD-GitOps-5468FF)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Project Overview

A hands-on GitOps implementation using Flux CD on Amazon EKS, with Rancher for centralized Kubernetes management. The project demonstrates declarative application deployment, Git-based continuous delivery, container image discovery, and Kubernetes troubleshooting using a single GitHub repository.

## Architecture

```mermaid
flowchart TD
    D[Developer] -->|Commit and push| G[GitHub Repository]
    D -->|Build and push image| H[Docker Hub]
    subgraph AWS[ AWS Cloud - Mumbai ]
        R[Rancher Manager - EC2]
        subgraph EKS[Amazon EKS - Two Worker Nodes]
            S[Flux Source Controller]
            K[Flux Kustomize Controller]
            I[Image Reflector Controller]
            A[Image Automation Controller]
            P[Nginx and Flask Pod]
            S --> K --> P
            I --> A
        end
        R -->|Manage and monitor| EKS
    end
    G -->|Fetch manifests| S
    H -->|Scan image tags| I
    A -.->|Configured Git image updates| G
    H -->|Pull container image| P
    U[User / HTTP Test] -->|Port forwarding| P
```

The dashed arrow represents the configured image automation workflow; the final automated Git commit and image rollout were not verified in the documented run.

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Amazon EKS | Managed Kubernetes cluster |
| Amazon EC2 | Worker nodes and separate Rancher management server |
| Amazon VPC | Cloud networking |
| Rancher | Kubernetes management and workload monitoring |
| Flux CD v2 | GitOps reconciliation and continuous delivery |
| Git and GitHub | Version control and desired-state configuration |
| Docker and Docker Hub | Container image build and registry |
| Kustomize | Declarative Kubernetes resource configuration |
| Python Flask | Sample application |
| Nginx | Reverse proxy sidecar |
| Linux | Administration and troubleshooting |

## Repository Structure

```text
flux-rancher-gitops/
├── Dockerfile
├── main.py
├── Deployment.yaml
├── kustomization.yaml
├── README.md
└── clusters/
    └── eks/
        ├── apps.yaml
        ├── image-repository.yaml
        ├── image-policy.yaml
        ├── image-automation.yaml
        └── flux-system/
            ├── gotk-components.yaml
            ├── gotk-sync.yaml
            └── kustomization.yaml
```

## Implementation Steps

### 1. Verify AWS EKS and Rancher Infrastructure

- Verified the EKS cluster and its two managed worker nodes in `ap-south-1`.
- Used a separate EC2 instance running Rancher Manager in Docker.
- Verified the registered EKS cluster through the Rancher dashboard.

```bash
kubectl get nodes -o wide
kubectl get pods -A
```

### 2. Configure GitHub and Docker Hub

- Prepared a single GitHub repository for application code and GitOps manifests.
- Configured SSH authentication for GitHub and authenticated with Docker Hub.

```bash
git clone git@github.com:Yash-patil000/flux-rancher-gitops.git
cd flux-rancher-gitops
ssh -T git@github.com
sudo docker login -u yashpatil000
```

### 3. Create the Application and Kubernetes Manifests

Created a Python Flask application, Dockerfile, Kubernetes Deployment, Namespace and Nginx ConfigMap. The Nginx and Flask containers share a Pod network namespace, allowing Nginx to proxy requests to Flask on port 5000.

| Resource | Configuration |
| --- | --- |
| Namespace | `my-demo` |
| Deployment | `fluxdemo` |
| Nginx port | 80 |
| Flask port | 5000 |
| ConfigMap | `nginx-conf` |
| Final application replicas | 1 |

### 4. Build and Publish the Container Image

```bash
sudo docker build -t yashpatil000/flux-flask-app:develop-v1.8.0 .
sudo docker push yashpatil000/flux-flask-app:develop-v1.8.0
```

### 5. Install and Verify Flux CLI

```bash
curl -s https://fluxcd.io/install.sh | sudo bash
flux --version
flux check --pre
```

### 6. Bootstrap Flux and Deploy the Application

With the correct EKS context and a GitHub token authorized for the repository, bootstrap Flux with image automation controllers. Never commit tokens or private keys.

```bash
flux bootstrap github \
  --owner=Yash-patil000 \
  --repository=flux-rancher-gitops \
  --branch=main \
  --path=clusters/eks \
  --personal \
  --private=false \
  --token-auth=false \
  --read-write-key=true \
  --components-extra=image-reflector-controller,image-automation-controller
```

The root `kustomization.yaml` references `Deployment.yaml`. The Flux Kustomization in `clusters/eks/apps.yaml` reconciles the application from the Git repository.

```bash
kubectl kustomize .
kubectl apply --dry-run=client -k .
flux reconcile kustomization flux-system --with-source
flux reconcile kustomization fluxdemo --with-source
flux check
flux get all -A
kubectl rollout status deployment/fluxdemo -n my-demo
```

All six Flux controllers became healthy: source, kustomize, helm, notification, image reflector and image automation.

Test the application using two terminals:

```bash
# Terminal 1
kubectl port-forward -n my-demo deployment/fluxdemo 8080:80
```

```bash
# Terminal 2
curl http://127.0.0.1:8080
```

Verified response:

```text
Hello World - myfluxdemo.K8s.GitOps.v1.0.5
```

### 7. Update the Application Through GitOps

Updated `APP_VERSION` in `Deployment.yaml` from `v1.0.5` to `v1.0.6`, committed and pushed the change, and verified Flux reconciliation and the Kubernetes rollout.

```bash
git add Deployment.yaml
git commit -m "Update application version to v1.0.6"
git push origin main
flux reconcile kustomization fluxdemo --with-source
kubectl rollout status deployment/fluxdemo -n my-demo
kubectl rollout history deployment/fluxdemo -n my-demo
```

Restart port forwarding if the previous Pod was replaced. Verified response:

```text
Hello World - myfluxdemo.K8s.GitOps.v1.0.6
```

### 8. Configure Container Image Automation

Configured the following Flux resources:

| Resource | Purpose |
| --- | --- |
| ImageRepository | Scan Docker Hub for image tags |
| ImagePolicy | Select the latest matching semantic version |
| ImageUpdateAutomation | Update the image reference in Git |

The image policy matches `develop-v*` tags with semantic versions in the range `>=1.8.0 <2.0.0`.

The intended image policy marker in `Deployment.yaml` is:

```yaml
image: docker.io/yashpatil000/flux-flask-app:develop-v1.8.0 # {"$imagepolicy":"flux-system:flask-app"}
```

The Flask response was changed from `Hello World` to `Flux World`, and the new image tag `develop-v1.9.0` was published.

```bash
flux get images repository -A
flux get images policy -A
flux get images update -A
```

**Verified:** Flux discovered both image tags and selected `develop-v1.9.0`. The automated Git update and deployment of that tag remain to be verified. Check the policy marker syntax before retesting.

## Troubleshooting: Kubernetes Pod Capacity

During deployment, application Pods remained Pending with the following scheduling error:

```text
0/2 nodes are available: 2 Too many pods.
```

Each worker node supported 11 allocatable Pods, giving the cluster 22 total Pod slots.

Diagnostic commands:

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,MAX-PODS:.status.allocatable.pods'
kubectl get events -A --field-selector reason=FailedScheduling
kubectl get pods -A -o wide
```

For this lab, CoreDNS and metrics-server replicas were temporarily reduced to one, and the application replica count was reduced to one through Git. This freed capacity and allowed the Flux controllers and application to run.

**Production consideration:** Reducing system replicas compromises redundancy. Restore redundancy when capacity permits, and provision sufficient Pod capacity for rolling updates. The Flask development server and single-instance Rancher setup are also lab configurations, not production-ready deployments.

## Project Results

| Milestone | Status |
| --- | --- |
| EKS and Rancher integration | Verified |
| Flux bootstrap and six healthy controllers | Verified |
| Git-based application deployment | Verified |
| Application version update v1.0.5 to v1.0.6 | Verified |
| HTTP application access | Verified |
| Pod scheduling troubleshooting | Verified |
| Image automation resource configuration | Verified |
| Detection of image tag develop-v1.9.0 | Verified |
| Automated image commit and rollout | Pending verification |
| Manual drift correction demonstration | Not documented |

## Key Learnings

- Git as the single source of truth for Kubernetes application configuration.
- Pull-based continuous delivery and Flux reconciliation.
- Kubernetes sidecar architecture and ConfigMap-based configuration.
- Container image versioning and semantic version policies.
- Cluster capacity planning, scheduling diagnostics and rollout troubleshooting.
- Centralized Kubernetes workload management with Rancher.

## References

- [Flux CD Documentation](https://fluxcd.io/flux/)
- [Rancher Documentation](https://ranchermanager.docs.rancher.com/)
- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Hub Repository](https://hub.docker.com/r/yashpatil000/flux-flask-app)

## Author

**Yash Patil** — RHCSA Certified | Cloud & DevOps Enthusiast

[GitHub](https://github.com/Yash-patil000)

## Acknowledgement

Special thanks to my mentor, Ashutosh Sir, for his continuous guidance, support and encouragement throughout this hands-on learning journey.

---

This project was implemented for practical learning and demonstration of cloud-native GitOps workflows.
