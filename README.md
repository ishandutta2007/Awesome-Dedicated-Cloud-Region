<p align="center">
  <img src="assets/banner.svg" alt="Awesome Dedicated Cloud Region Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Dedicated-Cloud-Region/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Dedicated-Cloud-Region?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Dedicated-Cloud-Region/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Dedicated-Cloud-Region?style=flat-square&color=blue" alt="GitHub forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Dedicated-Cloud-Region/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Dedicated-Cloud-Region?style=flat-square&color=green" alt="Last Commit" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Dedicated Cloud Region

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects for Sovereign On-Premises Cloud Regions, Private IaaS Platforms, Bare-Metal Provisioning, Hyperconverged Infrastructure (HCI), and Air-Gapped Cloud Stacks.**

> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Dedicated Cloud Regions**. These platforms bring full public-cloud APIs, managed compute, software-defined storage, virtual networking, and Kubernetes control planes directly into customer-owned datacenters, colocation cages, or air-gapped sovereign facilities—ensuring strict data residency, ultra-low local latency, regulatory compliance, and complete physical isolation.

**Ideal for:** Cloud Architects, Infrastructure Engineers, Sovereign Cloud Operators, Platform Teams, and DevOps/SRE Leaders building private cloud regions or evaluating on-premises hyperscaler stacks.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 🌐 Sector Overview & Market Dynamics

The global sovereign and dedicated cloud market is valued at approximately **$115B–$143B in 2025–2026** (with Gartner projecting **$80B** in sovereign cloud IaaS spending alone in 2026, growing at ~22%–25% CAGR). The sector exhibits a **dual-nature market structure**: it is **concentrated at the hyperscale tier**—where AWS, Microsoft, Google, Oracle, and IBM dominate enterprise-wide dedicated region deployments—yet **moderately to highly fragmented at the regional and sovereign level**, where strict data residency laws (e.g., Gaia-X, SecNumCloud) and local compliance mandates sustain numerous national telcos, neoclouds, and open-source private cloud operators.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Annual Revenue, descending).*

| Platform | Description | Company Size (Annual Revenue) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Outposts](https://amazon.com)** | Fully managed AWS-designed hardware racks and servers installed on-premises that extend native AWS services, APIs, EC2 instances, EBS/S3 storage, and EKS to local datacenters. | Amazon (~$638B+) | ~$300+/month (1U server, 3-year term) or ~$3,000+/month (42U rack capacity) | No free tier or self-service trial; enterprise PoC funding/grants available via AWS MAP & partners. |
| **[Google Distributed Cloud Hosted (Air-Gapped)](https://google.com)** | Fully isolated, software-and-hardware cloud infrastructure solution bringing Google Cloud compute, Kubernetes (GKE), databases, and AI services into air-gapped sovereign environments. | Alphabet / Google (~$350B+) | $35/vCPU/month (connected baseline; 96 vCPU/site minimum, 3–5 year term) | No free tier or trial for physical GDC hardware; general GCP $300 new-customer credit does not apply to GDC nodes. |
| **[Microsoft Azure Stack Hub / Azure Local](https://microsoft.com)** | Hybrid and disconnected cloud platform enabling organizations to run Azure IaaS and PaaS services inside sovereign or air-gapped datacenters using familiar Azure Resource Manager APIs. | Microsoft (~$260B+) | $10/physical core/month (Azure Local L1); $20.10/core/month (L2) | 60-day free trial for Azure Local host service fee; free single-node Azure Stack Hub Development Kit (ASDK) for evaluation. |
| **[Dell APEX Cloud Platforms](https://dell.com)** | Turnkey, engineered cloud infrastructure stacks integrating compute, software-defined storage, and automated lifecycle management for dedicated on-premises cloud regions. | Dell Technologies (~$95B+) | ~$5,000+/month (entry-level 3-year commitment; ~$100,000 baseline contract value) | No self-service free trial; tailored Proof of Concept (PoC) and guided lab environments available via Dell sales. |
| **[IBM Cloud Satellite](https://ibm.com)** | Distributed cloud solution that deploys and manages consistent IBM Cloud services, Red Hat OpenShift clusters, and security policies across on-premises datacenters and edge locations. | IBM (~$63B+) | $0.09–$0.11/hour per location (~$65–$79/month) + $0.11/hour per connector (plus underlying infra) | No always-free tier for Satellite; IBM Cloud Pay-As-You-Go offers $200 credit for 30 days + 40+ always-free foundational services. |
| **[Oracle Dedicated Region Cloud@Customer](https://oracle.com)** | Complete, self-contained Oracle Cloud Infrastructure (OCI) region deployed inside a customer's datacenter, delivering over 100 OCI public cloud services and Autonomous Database with full physical data residency. | Oracle (~$55B+) | ~$1,000,000/year minimum consumption commitment (5-year term; OCI public list rates apply) | No free tier or trial for Dedicated Region hardware; standard OCI public cloud offers Always Free + 30-day $300 trial. |
| **[VMware Cloud Foundation (Broadcom)](https://vmware.com)** | Enterprise private cloud platform combining vSphere compute virtualization, vSAN storage, NSX software-defined networking, and Aria automation into a unified datacenter cloud stack. | Broadcom (~$52B+) | $350–$400/core/year list price ($158–$315/core/year negotiated; 16-core/CPU minimum) | 90-day "Try & Buy" enterprise trial via Broadcom Support Portal (requires Support Site ID); free cloud-based VMware Hands-on Labs (HOL). |
| **[HPE GreenLake](https://hpe.com)** | Edge-to-cloud platform delivering a pay-per-use, managed private cloud experience on dedicated on-premises hardware with unified control-plane management. | Hewlett Packard Enterprise (~$30B+) | Custom consumption-based quote (varies by compute/storage/workload; 90-day deferred payment financing available) | HPE GreenLake Test Drive (limited-time free hands-on sandbox); 90-day evaluation licenses for select modules (e.g., Aruba Central). |
| **[Equinix Metal](https://equinix.com)** | Automated, single-tenant Bare-Metal-as-a-Service (BMaaS) platform enabling API-driven deployment of dedicated physical servers and private interconnects across global IBX colocation datacenters. | Equinix (~$8.7B+) | Historically ~$0.40–$0.50/hour (Note: service sunset on June 30, 2026) | No permanent free tier; historically offered promotional trial credits via partner/sales programs (now discontinued). |
| **[Rackspace Hosted Private Cloud](https://rackspace.com)** | Managed single-tenant private cloud environments built on OpenStack, VMware, or bare-metal infrastructure with dedicated compliance and 24/7 operational engineering. | Rackspace Technology (~$2.7B+) | $0.020/hour (OpenStack Flex) or $148.84/month minimum (Managed Infrastructure) | 14-day free trial for OpenStack Business tiers; enterprise private cloud PoC available via sales engineering. |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[MinIO](https://github.com/minio/minio)** [![GitHub Repo stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, Kubernetes-native open-source S3-compatible object storage engine designed for private cloud regions, AI data lakes, and sovereign storage infrastructure.

- **[Firecracker](https://github.com/firecracker-microvm/firecracker)** [![GitHub Repo stars](https://img.shields.io/github/stars/firecracker-microvm/firecracker?style=social&color=white)](https://github.com/firecracker-microvm/firecracker/stargazers)  
  Lightweight open-source virtualization technology purpose-built for creating and managing secure, multi-tenant microVMs for serverless and container workloads in dedicated cloud regions.

- **[K3s](https://github.com/k3s-io/k3s)** [![GitHub Repo stars](https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white)](https://github.com/k3s-io/k3s/stargazers)  
  Lightweight, CNCF-certified Kubernetes distribution packaged as a single binary, ideal for edge, air-gapped, and resource-constrained dedicated cloud deployments.

- **[Rancher](https://github.com/rancher/rancher)** [![GitHub Repo stars](https://img.shields.io/github/stars/rancher/rancher?style=social&color=white)](https://github.com/rancher/rancher/stargazers)  
  Complete open-source multi-cluster Kubernetes management platform enabling centralized authentication, policy enforcement, and cluster lifecycle operations across on-premises regions.

- **[Cilium](https://github.com/cilium/cilium)** [![GitHub Repo stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  CNCF eBPF-based networking, observability, and security platform providing high-speed container/VM networking, BGP peering, and service mesh capabilities for private cloud clusters.

- **[NetBox](https://github.com/netbox-community/netbox)** [![GitHub Repo stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers)  
  Leading open-source Infrastructure Resource Modeling (IRM), IP Address Management (IPAM), and Data Center Infrastructure Management (DCIM) source of truth for private cloud regions.

- **[Ceph](https://github.com/ceph/ceph)** [![GitHub Repo stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers)  
  Industry-standard open-source distributed storage system delivering unified object (S3/Swift), block (RBD), and POSIX file (CephFS) storage with zero single points of failure for private cloud regions.

- **[Rook](https://github.com/rook/rook)** [![GitHub Repo stars](https://img.shields.io/github/stars/rook/rook?style=social&color=white)](https://github.com/rook/rook/stargazers)  
  CNCF open-source cloud-native storage orchestrator for Kubernetes, automating the deployment, scaling, and management of Ceph storage clusters on bare metal.

- **[OpenZFS](https://github.com/openzfs/zfs)** [![GitHub Repo stars](https://img.shields.io/github/stars/openzfs/zfs?style=social&color=white)](https://github.com/openzfs/zfs/stargazers)  
  Advanced open-source file system and logical volume manager featuring end-to-end data integrity checksumming, copy-on-write snapshots, compression, and high-throughput storage pools.

- **[Talos Linux](https://github.com/siderolabs/talos)** [![GitHub Repo stars](https://img.shields.io/github/stars/siderolabs/talos?style=social&color=white)](https://github.com/siderolabs/talos/stargazers)  
  Modern, immutable, API-driven open-source Linux OS purpose-built for running bare-metal Kubernetes cloud regions with zero SSH access and declarative configuration.

- **[OpenEBS](https://github.com/openebs/openebs)** [![GitHub Repo stars](https://img.shields.io/github/stars/openebs/openebs?style=social&color=white)](https://github.com/openebs/openebs/stargazers)  
  CNCF open-source Container Attached Storage (CAS) transforming local NVMe disks into high-performance replicated block storage for private cloud nodes.

- **[Longhorn](https://github.com/longhorn/longhorn)** [![GitHub Repo stars](https://img.shields.io/github/stars/longhorn/longhorn?style=social&color=white)](https://github.com/longhorn/longhorn/stargazers)  
  Cloud-native distributed block storage system for Kubernetes providing replicated persistent volumes and automated snapshots on bare metal.

- **[KubeVirt](https://github.com/kubevirt/kubevirt)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubevirt/kubevirt?style=social&color=white)](https://github.com/kubevirt/kubevirt/stargazers)  
  CNCF open-source virtualization add-on for Kubernetes enabling organizations to run and manage traditional Virtual Machines side-by-side with containers on bare-metal clusters.

- **[Incus](https://github.com/lxc/incus)** [![GitHub Repo stars](https://img.shields.io/github/stars/lxc/incus?style=social&color=white)](https://github.com/lxc/incus/stargazers)  
  Modern, secure open-source system container and virtual machine manager providing a unified, API-driven experience for building lightweight private cloud clusters.

- **[OpenStack](https://github.com/openstack/openstack)** [![GitHub Repo stars](https://img.shields.io/github/stars/openstack/openstack?style=social&color=white)](https://github.com/openstack/openstack/stargazers)  
  Flagship open-source cloud computing platform providing modular IaaS services for compute (Nova), networking (Neutron), block storage (Cinder), object storage (Swift), and bare-metal provisioning (Ironic) to build full private cloud regions.

- **[Harvester (Rancher / SUSE)](https://github.com/harvester/harvester)** [![GitHub Repo stars](https://img.shields.io/github/stars/harvester/harvester?style=social&color=white)](https://github.com/harvester/harvester/stargazers)  
  Modern open-source Hyperconverged Infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn providing unified VM and container orchestration on bare-metal servers.

- **[Cluster API (Kubernetes SIGs)](https://github.com/kubernetes-sigs/cluster-api)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubernetes-sigs/cluster-api?style=social&color=white)](https://github.com/kubernetes-sigs/cluster-api/stargazers)  
  Declarative Kubernetes sub-project providing lifecycle management APIs to provision, upgrade, and operate multiple tenant Kubernetes clusters across bare-metal and private cloud providers.

- **[Apache CloudStack](https://github.com/apache/cloudstack)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/cloudstack?style=social&color=white)](https://github.com/apache/cloudstack/stargazers)  
  Turnkey, highly scalable open-source Infrastructure-as-a-Service (IaaS) cloud orchestration platform managing pools of compute, storage, and networking resources with an integrated multi-tenant web UI and AWS-compatible APIs.

- **[OKD (Community Distribution of Kubernetes / OpenShift)](https://github.com/okd-project/okd)** [![GitHub Repo stars](https://img.shields.io/github/stars/okd-project/okd?style=social&color=white)](https://github.com/okd-project/okd/stargazers)  
  Open-source upstream distribution of Red Hat OpenShift delivering a complete self-hosted PaaS and container cloud platform with integrated CI/CD, registry, and operator hub.

- **[OpenNebula](https://github.com/OpenNebula/one)** [![GitHub Repo stars](https://img.shields.io/github/stars/OpenNebula/one?style=social&color=white)](https://github.com/OpenNebula/one/stargazers)  
  Lightweight, enterprise-ready open-source cloud and edge management platform unifying KVM virtualization, LXD containers, and Firecracker microVMs into a private cloud region.

- **[Nautobot](https://github.com/nautobot/nautobot)** [![GitHub Repo stars](https://img.shields.io/github/stars/nautobot/nautobot?style=social&color=white)](https://github.com/nautobot/nautobot/stargazers)  
  Extensible open-source Network Source of Truth and automation platform powering automated rack, cable, IPAM, and switch provisioning in dedicated cloud datacenters.

- **[Tinkerbell](https://github.com/tinkerbell/tink)** [![GitHub Repo stars](https://img.shields.io/github/stars/tinkerbell/tink?style=social&color=white)](https://github.com/tinkerbell/tink/stargazers)  
  CNCF open-source bare-metal provisioning engine built for cloud-native datacenters using declarative workflows, DHCP/PXE booting, and containerized actions to provision physical servers.

- **[OVN (Open Virtual Network)](https://github.com/ovn-org/ovn)** [![GitHub Repo stars](https://img.shields.io/github/stars/ovn-org/ovn?style=social&color=white)](https://github.com/ovn-org/ovn/stargazers)  
  Open-source virtual networking control plane providing multi-tenant VPC overlays, distributed virtual routers, security groups, and load balancers for private cloud regions.

- **[Ironic (OpenStack Bare Metal)](https://github.com/openstack/ironic)** [![GitHub Repo stars](https://img.shields.io/github/stars/openstack/ironic?style=social&color=white)](https://github.com/openstack/ironic/stargazers)  
  Open-source bare-metal lifecycle management service capable of provisioning, cleaning, and managing physical servers via IPMI, Redfish, and PXE either standalone or inside OpenStack.

- **[MAAS (Metal as a Service - Canonical)](https://github.com/canonical/maas)** [![GitHub Repo stars](https://img.shields.io/github/stars/canonical/maas?style=social&color=white)](https://github.com/canonical/maas/stargazers)  
  Open-source bare-metal provisioning engine that turns physical datacenter servers into an elastic, API-driven cloud region with PXE booting, BMC management, and automated OS deployment.

- **[Eucalyptus](https://github.com/Corymbia/eucalyptus)** [![GitHub Repo stars](https://img.shields.io/github/stars/Corymbia/eucalyptus?style=social&color=white)](https://github.com/Corymbia/eucalyptus/stargazers)  
  Open-source software for building AWS-compatible private and hybrid cloud computing environments supporting EC2, S3, IAM, and Auto Scaling APIs on-premises.

- **[Proxmox Virtual Environment (Proxmox VE)](https://github.com/proxmox/pve-manager)** [![GitHub Repo stars](https://img.shields.io/github/stars/proxmox/pve-manager?style=social&color=white)](https://github.com/proxmox/pve-manager/stargazers)  
  Complete open-source server virtualization and private cloud management platform integrating KVM hypervisors, LXC containers, Ceph distributed storage, and software-defined networking.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Dedicated-Cloud-Region&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Dedicated-Cloud-Region&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Dedicated Cloud Region**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new platforms
- 📢 **Share** it with your cloud architecture, DevOps, and platform engineering teams

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and maintenance!
