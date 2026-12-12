# AWS EKS & Rancher Management with Flux CD GitOps

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazonwebservices&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-1.35-326CE5?logo=kubernetes&logoColor=white) ![Rancher](https://img.shields.io/badge/Rancher-2.14.3-0075A8?logo=rancher&logoColor=white) ![Flux](https://img.shields.io/badge/Flux-CD-5468FF) ![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white) ![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)

An end-to-end cloud-native DevOps project integrating Amazon EKS, Rancher Manager, Docker Hub and Flux CD to demonstrate centralized Kubernetes management, declarative application delivery and automated container image updates.

> **Project status:** Implementation and verification performed in an AWS learning environment. Infrastructure is intended to be decommissioned after documentation and backup. This repository preserves the desired application state and implementation evidence; it is not a live hosted service or a complete infrastructure-as-code solution.

## Table of contents

- [Project objectives](#project-objectives)
- [Technology stack](#technology-stack)
- [AWS infrastructure architecture](#aws-infrastructure-architecture)
- [Rancher management architecture](#rancher-management-architecture)
- [GitOps architecture](#gitops-architecture)
- [Automated image delivery](#automated-image-delivery)
- [Repository structure](#repository-structure)
- [Implementation guide](#implementation-guide)
- [Verification](#verification)
- [Security and limitations](#security-and-limitations)
- [Troubleshooting](#troubleshooting)
- [AWS cleanup](#aws-cleanup)
- [Documentation](#documentation)

## Project objectives

- Provision a VPC and managed Kubernetes environment on AWS.
- Install Rancher Manager on a dedicated EC2 instance and import an existing EKS cluster.
- Containerize a Python Flask application and publish images to Docker Hub.
- Bootstrap Flux CD using a single GitHub repository as the source of truth.
- Reconcile Kubernetes workloads automatically and demonstrate image-driven deployment updates.
- Preserve infrastructure configuration, deployment evidence and technical documentation for future recreation.

## Technology stack

| Layer | Technology | Purpose |
|---|---|---|
| Cloud | AWS, Mumbai (`ap-south-1`) | Infrastructure hosting |
| Networking | VPC, subnets, route tables, IGW, NAT Gateway, security groups | Network isolation and connectivity |
| Compute | EC2, Amazon Linux 2023 worker nodes | Management and application execution |
| Orchestration | Amazon EKS, Kubernetes 1.35 | Managed Kubernetes control plane |
| Management | Rancher Manager v2.14.3 | Centralized cluster visibility and administration |
| Containerization | Docker, containerd | Image build and workload runtime |
| Registry | Docker Hub | Application image storage |
| Application | Python Flask | Demonstration workload |
| Version control | Git, GitHub | Declarative desired state |
| GitOps | Flux CD v2, Kustomize | Continuous reconciliation and image automation |
| Administration | AWS CLI, kubectl, Flux CLI | Configuration and verification |

## AWS infrastructure architecture

```mermaid
flowchart TB
    Admin[Administrator] -->|HTTPS / approved access| Rancher
    Internet((Internet))
    subgraph AWS["AWS Mumbai — ap-south-1"]
      CP["Amazon EKS managed control plane"]
      subgraph VPC["Project VPC — logical network view"]
        IGW[Internet Gateway]
        subgraph Public[Public subnet tier]
          NAT[NAT Gateway]
        end
        subgraph Management[Management subnet]
          Rancher["Dedicated EC2 — Rancher Manager"]
        end
        subgraph Private[Private worker subnet tier]
          W1["EKS worker 1 — Amazon Linux 2023"]
          W2["EKS worker 2 — Amazon Linux 2023"]
        end
        W1 --> NAT
        W2 --> NAT
        NAT --> IGW
      end
      CP <-->|Kubernetes API / node communication| W1
      CP <-->|Kubernetes API / node communication| W2
      Rancher -->|Authorized API access| CP
    end
    IGW --> Internet
```

The diagram is a logical representation, not an exact subnet inventory. The management instance was observed at a private address; its final subnet routing and external access method must be checked against the saved AWS evidence. EKS workers had no external IP addresses. The managed control plane is operated by AWS, outside the customer-managed VPC boundary, with connectivity into the VPC.

| Component | Observed or intended configuration |
|---|---|
| EKS cluster | `eks-rancher-cluster` |
| Region | `ap-south-1` |
| Kubernetes version | 1.35 |
| Managed workers | Two Ready nodes at verification |
| Worker OS | Amazon Linux 2023 |
| Worker runtime | containerd |
| Management server | Separate EC2 instance |
| VPC routing | Public tier via IGW; private outbound tier via NAT |

Exact subnet CIDRs, AZs, instance types, scaling bounds and security group rules should be taken from the saved configuration and console evidence rather than inferred from this diagram.

## Rancher management architecture

```mermaid
flowchart LR
    User[Administrator browser] -->|HTTPS 443| RM
    subgraph EC2[Dedicated management EC2]
      RM["Rancher Manager v2.14.3"]
      Volume[(rancher-data-v3)] --- RM
    end
    subgraph EKS[Imported Amazon EKS cluster]
      Agent[cattle-cluster-agent]
      API[Kubernetes API]
      Workloads[Deployments / Pods / Services]
      Agent --> API
      API --> Workloads
    end
    Agent -->|Secure management connection| RM
```

Rancher provides a management interface for the imported EKS cluster. EKS remains responsible for Kubernetes orchestration; Rancher does not replace its control plane. Flux independently reconciles application state from Git.

## GitOps architecture

```mermaid
flowchart LR
    Dev[Developer] -->|Commit and push| Git[(GitHub repository)]
    subgraph EKS[Amazon EKS]
      SC[Source Controller]
      KC[Kustomize Controller]
      API[Kubernetes API]
      Deploy[Flask Deployment]
      Pods[Application Pods]
      Svc[Kubernetes Service if configured]
      SC -->|Source artifact| KC
      KC -->|Apply desired state| API
      API --> Deploy
      Deploy --> Pods
      Svc --> Pods
    end
    SC -->|Fetch main branch| Git
    Registry[(Docker Hub)] -->|Image pull| Pods
    Rancher[Rancher Manager] -.->|Observe and manage| API
```

Flux uses a pull-based delivery model. Git holds the desired state; the source controller retrieves it and the kustomize controller applies it to Kubernetes. Manual changes to Git-managed objects may be reverted during reconciliation. No Jenkins pipeline or automated image build is required for this demonstrated workflow.

## Automated image delivery

```mermaid
flowchart TD
    Code[Application code change] --> Build[Docker build]
    Build --> Push[Push versioned image]
    Push --> Hub[(Docker Hub)]
    Hub --> IR[ImageRepository / image-reflector-controller]
    IR --> IP[ImagePolicy selects eligible tag]
    IP --> IA[ImageUpdateAutomation / image-automation-controller]
    IA -->|Commit manifest update| Git[(GitHub main branch)]
    Git --> Flux[Source and Kustomize reconciliation]
    Flux --> Deploy[Kubernetes Deployment update]
    Deploy --> Roll[Rolling replacement of application pods]
    Roll --> Verify[Verify rollout and application response]
```

The image reflector scans registry tags; ImagePolicy selects an eligible tag according to its configured filter and policy. ImageUpdateAutomation updates marked YAML fields and pushes a Git commit. Flux then reconciles the changed manifest. A registry push alone does not guarantee deployment: the tag must match the policy, the automation must have Git write access, and the rollout must succeed.

## Repository structure

```text
flux-rancher-gitops/
├── .gitignore
├── README.md
├── Dockerfile
├── main.py
├── Deployment.yaml
├── kustomization.yaml
├── clusters/
│   └── eks/
│       ├── apps.yaml
│       ├── image-repository.yaml
│       ├── image-policy.yaml
│       ├── image-automation.yaml
│       └── flux-system/
│           ├── gotk-components.yaml
│           ├── gotk-sync.yaml
│           └── kustomization.yaml
└── docs/
    ├── infrastructure/
    ├── verification/
    └── project documentation PDFs
```

## Implementation guide

### 1. Provision AWS networking and EKS

Create the project VPC, public and private subnet tiers, route tables, Internet Gateway and NAT Gateway as required. Use at least two supported availability zones for EKS cluster subnets. Configure security groups and IAM roles for the cluster, managed node group and management instance. Create `eks-rancher-cluster` and a managed node group with two workers. Confirm the actual settings using the archived infrastructure evidence.

### 2. Configure administration access

From the management EC2 instance with AWS CLI and kubectl installed and an authorized IAM role:

```bash
aws sts get-caller-identity
aws eks update-kubeconfig --region ap-south-1 --name eks-rancher-cluster
kubectl get nodes -o wide
```

### 3. Install Rancher Manager

Install Docker using the official instructions for the management host OS. The following reproduces the observed Rancher image, named persistent volume and port mappings for a single-server lab:

```bash
sudo docker volume create rancher-data-v3
sudo docker run -d --name rancher --privileged \
  --restart unless-stopped \
  -p 80:80 -p 443:443 \
  -v rancher-data-v3:/var/lib/rancher \
  rancher/rancher:v2.14.3
sudo docker ps
```

Access Rancher through an approved HTTPS endpoint. Complete initial administrator setup, select the option to import an existing cluster, and apply the registration manifest generated by Rancher to the correct EKS context. Keep the registration URL private and use a trusted TLS certificate. Verify the imported cluster and agents before continuing.

```bash
kubectl get pods -n cattle-system
```

### 4. Build and publish the application image

```bash
git clone https://github.com/Yash-patil000/flux-rancher-gitops.git
cd flux-rancher-gitops
docker build -t yashpatil000/flux-flask-app:develop-v1.8.0 .
docker login
docker push yashpatil000/flux-flask-app:develop-v1.8.0
```

These tags are historical examples; do not overwrite existing published tags when recreating the lab. Use a new policy-compatible tag and your own registry namespace if necessary.

### 5. Bootstrap Flux CD

Install a Flux CLI release compatible with the target Kubernetes version. Verify the prerequisites and current context. For a new cluster, use a GitHub token supplied securely through the environment or CLI prompt, with appropriate repository access.

```bash
flux check --pre
flux bootstrap github \
  --owner=Yash-patil000 \
  --repository=flux-rancher-gitops \
  --branch=main \
  --path=clusters/eks \
  --personal \
  --read-write-key \
  --components-extra=image-reflector-controller,image-automation-controller
flux check
```

Bootstrap creates or updates the Flux installation and synchronization manifests. Review the existing repository before re-running bootstrap, especially when using a different account or cluster. The read-write deploy key enables image automation to commit updates.

### 6. Reconcile application manifests

The existing `clusters/eks/apps.yaml` defines application reconciliation. The root `kustomization.yaml` and `Deployment.yaml` describe the application desired state. Inspect these files before changing namespace, replicas or container images.

```bash
flux get sources git -A
flux get kustomizations -A
flux reconcile kustomization flux-system --with-source
kubectl get deployments,pods,svc -A
```

### 7. Configure image automation

The repository contains ImageRepository, ImagePolicy and ImageUpdateAutomation manifests. Confirm that the image reference in the deployment has the appropriate Flux image policy marker, that the policy matches the intended version tags, and that the automation targets the correct branch and update path.

```bash
flux get images all -A
```

To test a new application version, edit the application, build and push a new eligible image tag, commit the source changes, and observe the automation commit and subsequent rollout. Pull the latest Git state before pushing additional changes to avoid conflicts.

## Verification

```bash
kubectl get nodes -o wide
kubectl get deployments,pods -n flux-system
kubectl get deployments,pods,services -A
flux get all -A
flux get images all -A
kubectl get deployments -A -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,IMAGES:.spec.template.spec.containers[*].image'
git log -5 --oneline
```

For the application, use `kubectl rollout status deployment/<name> -n <namespace>` with the actual deployment name and namespace. Test its HTTP response through the configured Service or a temporary local port-forward. Confirm that the deployed image matches the Git manifest and that pods are Ready.

Recorded infrastructure verification showed an ACTIVE EKS cluster, two Ready workers and a running Rancher v2.14.3 container. Refer to the archived verification files for the final workload and Flux state; this README does not claim a currently running environment.

## Security and limitations

- Use least-privilege IAM, scoped security groups and trusted HTTPS certificates. Avoid unrestricted management access.
- Never commit AWS credentials, GitHub tokens, SSH private keys, kubeconfig credentials, Kubernetes Secrets or Rancher registration URLs.
- Review screenshots and diagnostic exports for sensitive information before publishing.
- Single-container Rancher is a lab deployment, not a highly available production installation. A persistent Docker volume is not an off-host backup.
- AWS infrastructure was provisioned manually; Terraform, automated CI builds, production monitoring and high availability are possible future improvements, not claimed implementations.
- GitOps preserves desired state, not live cluster data, credentials or AWS resources.

## Troubleshooting

| Symptom | Checks / resolution |
|---|---|
| AWS AccessDenied | Check the IAM role and action permissions; use authorized console access for read-only inventory if needed. |
| Rancher agent disconnected | Verify routing, DNS, security groups, HTTPS certificate trust and agent logs. |
| Flux prerequisites fail | Match the Flux release to the Kubernetes version. |
| Git source not Ready | Check repository URL, branch, deploy key and outbound connectivity. |
| Image policy not updating | Check registry access, tag filter, policy ordering and scan status. |
| Automation cannot push | Check deploy key write access, branch protection and automation configuration. |
| Pods Pending | Inspect scheduling events, node capacity and resource requests. |
| ImagePullBackOff | Verify image tag, architecture, registry access and pull credentials if required. |

## AWS cleanup

After preserving documentation and verifying GitHub and Docker Hub, remove project-only cloud resources in dependency order:

1. Check Kubernetes LoadBalancer services, Ingress and persistent volumes. Suspend relevant Flux reconciliation if deleting managed resources, and remove unwanted cloud-backed resources while their controllers are available.
2. Delete EKS managed node groups, then the EKS cluster.
3. Terminate the dedicated Rancher EC2 instance and remove unwanted project EBS volumes and snapshots.
4. Delete remaining project load balancers, NAT gateways and VPC endpoints; release unused project Elastic IPs.
5. Remove remaining network dependencies, custom subnets, route tables, security groups and Internet Gateway, then delete the project VPC.
6. Remove unused project-specific IAM roles and check other billable resources, including CloudWatch logs and public IPv4 addresses. Review AWS billing after usage data updates.

Do not delete shared resources or the default VPC. Keep the GitHub repository and registry images for future demonstrations.

## Documentation

- [Infrastructure configuration and project documentation](docs/)
- [Infrastructure verification exports](docs/infrastructure/)
- [Kubernetes and Flux verification exports](docs/verification/)
- [Docker Hub application images](https://hub.docker.com/r/yashpatil000/flux-flask-app/tags)

## Official references

- [Amazon EKS documentation](https://docs.aws.amazon.com/eks/)
- [Amazon VPC documentation](https://docs.aws.amazon.com/vpc/)
- [Rancher documentation](https://ranchermanager.docs.rancher.com/)
- [Flux documentation](https://fluxcd.io/flux/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Docker documentation](https://docs.docker.com/)

## Author

**Yash Patil** — Cloud & DevOps enthusiast | RHCSA certified

[GitHub — Yash-patil000](https://github.com/Yash-patil000)

This project demonstrates practical learning in AWS networking, Kubernetes administration, containerization, centralized cluster management and GitOps-based continuous delivery.
