# Awesome-Dedicated-Cloud-Region

## Top Dedicated Cloud Region Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Sovereign On-Premises Cloud Regions, Private IaaS Platforms, Bare-Metal Provisioning, Hyperconverged Infrastructure & Air-Gapped Cloud Stacks*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Dedicated Cloud Regions**. These platforms bring full public-cloud APIs, managed compute, software-defined storage, virtual networking, and Kubernetes control planes directly into customer-owned datacenters, colocation cages, or air-gapped sovereign facilities—ensuring strict data residency, ultra-low local latency, and complete physical isolation.



**Examples** include Oracle Dedicated Region, AWS Outposts, Azure Stack Hub, Google Distributed Cloud Hosted, HPE GreenLake, IBM Cloud Satellite, Dell APEX, VMware Cloud, Equinix Metal, and Rackspace Private Cloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting full private cloud regions, bare-metal orchestration, software-defined storage/networking, and multi-tenant virtualization — ideal for cloud architects, infrastructure engineers, sovereign cloud operators, and platform teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Oracle Dedicated Region Cloud@Customer](https://oracle.com)** | Complete, self-contained Oracle Cloud Infrastructure (OCI) region deployed inside a customer's datacenter, delivering over 100 OCI public cloud services and Autonomous Database with full physical data residency. | ~$1,000,000/year minimum consumption commitment (5-year term; OCI public list rates apply) | No free tier or trial for Dedicated Region hardware; standard OCI public cloud offers Always Free + 30-day $300 trial. |
| **[AWS Outposts](https://amazon.com)** | Fully managed AWS-designed hardware racks and servers installed on-premises that extend native AWS services, APIs, EC2 instances, EBS/S3 storage, and EKS to local datacenters. | ~$300+/month (1U server, 3-year term) or ~$3,000+/month (42U rack capacity) | No free tier or self-service trial; enterprise PoC funding/grants available via AWS MAP & partners. |
| **[Microsoft Azure Stack Hub / Azure Local](https://microsoft.com)** | Hybrid and disconnected cloud platform enabling organizations to run Azure IaaS and PaaS services inside sovereign or air-gapped datacenters using familiar Azure Resource Manager APIs. | $10/physical core/month (Azure Local L1); $20.10/core/month (L2) | 60-day free trial for Azure Local host service fee; free single-node Azure Stack Hub Development Kit (ASDK) for evaluation. |
| **[Google Distributed Cloud Hosted (Air-Gapped)](https://google.com)** | Fully isolated, software-and-hardware cloud infrastructure solution bringing Google Cloud compute, Kubernetes (GKE), databases, and AI services into air-gapped sovereign environments. | $35/vCPU/month (connected baseline; 96 vCPU/site minimum, 3–5 year term) | No free tier or trial for physical GDC hardware; general GCP $300 new-customer credit does not apply to GDC nodes. |
| **[HPE GreenLake](https://hpe.com)** | Edge-to-cloud platform delivering a pay-per-use, managed private cloud experience on dedicated on-premises hardware with unified control-plane management. | Custom consumption-based quote (varies by compute/storage/workload; 90-day deferred payment financing available) | HPE GreenLake Test Drive (limited-time free hands-on sandbox); 90-day evaluation licenses for select modules (e.g., Aruba Central). |
| **[IBM Cloud Satellite](https://ibm.com)** | Distributed cloud solution that deploys and manages consistent IBM Cloud services, Red Hat OpenShift clusters, and security policies across on-premises datacenters and edge locations. | $0.09–$0.11/hour per location (~$65–$79/month) + $0.11/hour per connector (plus underlying infra) | No always-free tier for Satellite; IBM Cloud Pay-As-You-Go offers $200 credit for 30 days + 40+ always-free foundational services. |
| **[Dell APEX Cloud Platforms](https://dell.com)** | Turnkey, engineered cloud infrastructure stacks integrating compute, software-defined storage, and automated lifecycle management for dedicated on-premises cloud regions. | ~$5,000+/month (entry-level 3-year commitment; ~$100,000 baseline contract value) | No self-service free trial; tailored Proof of Concept (PoC) and guided lab environments available via Dell sales. |
| **[VMware Cloud Foundation (Broadcom)](https://vmware.com)** | Enterprise private cloud platform combining vSphere compute virtualization, vSAN storage, NSX software-defined networking, and Aria automation into a unified datacenter cloud stack. | $350–$400/core/year list price ($158–$315/core/year negotiated; 16-core/CPU minimum) | 90-day "Try & Buy" enterprise trial via Broadcom Support Portal (requires Support Site ID); free cloud-based VMware Hands-on Labs (HOL). |
| **[Equinix Metal](https://equinix.com)** | Automated, single-tenant Bare-Metal-as-a-Service (BMaaS) platform enabling API-driven deployment of dedicated physical servers and private interconnects across global IBX colocation datacenters. | Historically ~$0.40–$0.50/hour (Note: service sunset on June 30, 2026) | No permanent free tier; historically offered promotional trial credits via partner/sales programs (now discontinued). |
| **[Rackspace Hosted Private Cloud](https://rackspace.com)** | Managed single-tenant private cloud environments built on OpenStack, VMware, or bare-metal infrastructure with dedicated compliance and 24/7 operational engineering. | $0.020/hour (OpenStack Flex) or $148.84/month minimum (Managed Infrastructure) | 14-day free trial for OpenStack Business tiers; enterprise private cloud PoC available via sales engineering. |



## Open-Source GitHub Projects



- **[OpenStack](https://github.com)**  

  Flagship open-source cloud computing platform providing modular IaaS services for compute (Nova), networking (Neutron), block storage (Cinder), object storage (Swift), and bare-metal provisioning (Ironic) to build full private cloud regions.



- **[Apache CloudStack](https://github.com)**  

  Turnkey, highly scalable open-source Infrastructure-as-a-Service (IaaS) cloud orchestration platform managing pools of compute, storage, and networking resources with an integrated multi-tenant web UI and AWS-compatible APIs.



- **[OpenNebula](https://github.com)**  

  Lightweight, enterprise-ready open-source cloud and edge management platform unifying KVM virtualization, LXD containers, and Firecracker microVMs into a private cloud region.



- **[Proxmox Virtual Environment (Proxmox VE)](https://github.com)**  

  Complete open-source server virtualization and private cloud management platform integrating KVM hypervisors, LXC containers, Ceph distributed storage, and software-defined networking.



- **[MAAS (Metal as a Service - Canonical)](https://github.com)**  

  Open-source bare-metal provisioning engine that turns physical datacenter servers into an elastic, API-driven cloud region with PXE booting, BMC management, and automated OS deployment.



- **[Tinkerbell](https://github.com)**  

  CNCF open-source bare-metal provisioning engine built for cloud-native datacenters using declarative workflows, DHCP/PXE booting, and containerized actions to provision physical servers.



- **[Ironic (OpenStack Bare Metal)](https://github.com)**  

  Open-source bare-metal lifecycle management service capable of provisioning, cleaning, and managing physical servers via IPMI, Redfish, and PXE either standalone or inside OpenStack.



- **[Harvester (Rancher / SUSE)](https://github.com)**  

  Modern open-source Hyperconverged Infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn providing unified VM and container orchestration on bare-metal servers.



- **[KubeVirt](https://github.com)**  

  CNCF open-source virtualization add-on for Kubernetes enabling organizations to run and manage traditional Virtual Machines side-by-side with containers on bare-metal clusters.



- **[Ceph](https://github.com)**  

  Industry-standard open-source distributed storage system delivering unified object (S3/Swift), block (RBD), and POSIX file (CephFS) storage with zero single points of failure for private cloud regions.



- **[MinIO](https://github.com)**  

  High-performance, Kubernetes-native open-source S3-compatible object storage engine designed for private cloud regions, AI data lakes, and sovereign storage infrastructure.



- **[OpenZFS](https://github.com)**  

  Advanced open-source file system and logical volume manager featuring end-to-end data integrity checksumming, copy-on-write snapshots, compression, and high-throughput storage pools.



- **[OVN (Open Virtual Network) & Open vSwitch](https://github.com)**  

  Open-source virtual networking control plane providing multi-tenant VPC overlays, distributed virtual routers, security groups, and load balancers for private cloud regions.



- **[Cilium](https://github.com)**  

  CNCF eBPF-based networking, observability, and security platform providing high-speed container/VM networking, BGP peering, and service mesh capabilities for private cloud clusters.



- **[Talos Linux](https://github.com)**  

  Modern, immutable, API-driven open-source Linux OS purpose-built for running bare-metal Kubernetes cloud regions with zero SSH access and declarative configuration.



- **[Cluster API (Kubernetes SIGs)](https://github.com)**  

  Declarative Kubernetes sub-project providing lifecycle management APIs to provision, upgrade, and operate multiple tenant Kubernetes clusters across bare-metal and private cloud providers.



- **[OKD (Community Distribution of Kubernetes / OpenShift)](https://github.com)**  

  Open-source upstream distribution of Red Hat OpenShift delivering a complete self-hosted PaaS and container cloud platform with integrated CI/CD, registry, and operator hub.



- **[Okapi / Eucalyptus](https://github.com)**  

  Open-source software for building AWS-compatible private and hybrid cloud computing environments supporting EC2, S3, IAM, and Auto Scaling APIs on-premises.



- **[NetBox](https://github.com)**  

  Leading open-source Infrastructure Resource Modeling (IRM), IP Address Management (IPAM), and Data Center Infrastructure Management (DCIM) source of truth for private cloud regions.



- **[Nautobot](https://github.com)**  

  Extensible open-source Network Source of Truth and automation platform powering automated rack, cable, IPAM, and switch provisioning in dedicated cloud datacenters.



### Additional Strong Open-Source Options



- **[Longhorn](https://github.com)** — Cloud-native distributed block storage system for Kubernetes providing replicated persistent volumes and automated snapshots on bare metal.

- **[OpenEBS](https://github.com)** — CNCF open-source Container Attached Storage (CAS) transforming local NVMe disks into high-performance replicated block storage for private cloud nodes.
