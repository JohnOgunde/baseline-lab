# Azure Services Cheatsheet — AZ-900

## Compute

| Service | What it is | When to use |
|---|---|---|
| Azure Virtual Machines | Full VM — you manage OS | Maximum control needed |
| Azure App Service | Managed platform for web apps | Deploy web apps without managing servers |
| Azure Container Instances | Run containers without orchestration | Quick, simple container workloads |
| Azure Kubernetes Service (AKS) | Managed Kubernetes | Large-scale container orchestration |
| Azure Functions | Serverless — runs code on trigger | Event-driven, short tasks |

## Storage

| Service | What it is | When to use |
|---|---|---|
| Blob storage | Unstructured data — images, videos, backups | Files that don't need a file system |
| File storage | Managed file share (like a network drive) | Shared access across VMs |
| Queue storage | Message queue between services | Async communication between apps |
| Table storage | NoSQL key-value store | Structured data, no complex queries |
| Disk storage | Managed disk for VMs | VM operating system and data disks |

## Networking

| Service | What it is |
|---|---|
| Virtual Network (VNet) | Private network in Azure — like your own LAN |
| VPN Gateway | Encrypted tunnel between Azure and on-premises |
| ExpressRoute | Private dedicated connection to Azure (not over internet) |
| Azure Load Balancer | Distributes traffic across multiple VMs |
| Azure DNS | Host your DNS domains in Azure |
| Azure CDN | Deliver content from servers close to users |

## Identity (Entra ID — formerly Azure AD)

| Service | What it does |
|---|---|
| Azure AD / Entra ID | Cloud identity and access management |
| Single Sign-On (SSO) | One login for multiple applications |
| Multi-factor Authentication (MFA) | Requires 2+ verification methods |
| Conditional Access | Rules that control access based on conditions |
| Role-Based Access Control (RBAC) | Grant access based on job role, not individual |

## Management and governance

| Service | What it does |
|---|---|
| Azure Policy | Enforce rules across all resources |
| Resource locks | Prevent accidental deletion or changes |
| Azure Monitor | Metrics, logs, alerts for all Azure resources |
| Azure Advisor | Personalised recommendations to improve Azure use |
| Azure Cost Management | Track and optimise spending |
| Azure Arc | Manage non-Azure resources (on-prem, other clouds) from Azure |

## Pricing tools

| Tool | Purpose |
|---|---|
| Pricing calculator | Estimate cost before you deploy |
| TCO calculator | Compare on-prem costs vs Azure costs |
| Azure Cost Management | Monitor and optimise actual spend |
