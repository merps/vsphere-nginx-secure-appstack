# VMware → NGINX Secure App Stack

This repository provisions a secure NGINX-based application stack on VMware using Terraform and cloud-init.

## Key Components
- vSphere VM automation
- Cloud-init provisioned app & LB nodes
- NGINX L7 load balancing
- Optional Kubernetes ingress layer
- Secure profile (TLS, headers, WAF optional)

## Quick Start
```
terraform init
terraform apply -var-file="env/dev.tfvars"
```

## Architecture
(see docs/vsphere-architecture.png)

Includes:
- vSphere VM deployment
- App nodes
- NGINX gateway nodes
- Optional kube layer