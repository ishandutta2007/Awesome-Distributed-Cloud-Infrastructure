<p align="center">
  <img src="assets/banner.svg" alt="Awesome Distributed Cloud Infrastructure Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Distributed-Cloud-Infrastructure/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Distributed-Cloud-Infrastructure?style=flat-square" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Distributed-Cloud-Infrastructure/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Distributed Cloud Infrastructure

> **Curated List of Distributed Cloud Infrastructure SaaS Platforms & Open-Source GitHub Projects**  
> *Edge Compute Networks • Multi-Region Orchestration • Hybrid Cloud Control Planes • Distributed Storage & Databases • Anycast/Mesh Networking*  
> **Last updated: December 2026**

This repository is a comprehensive, SEO-curated directory of **SaaS/commercial platforms** and **open-source projects** for **Distributed Cloud Infrastructure**, **edge computing**, and **multi-cloud orchestration**. These platforms extend cloud compute, distributed storage, geo-distributed SQL databases, and Anycast/mesh networking across global edge PoPs, local metro zones, on-premises datacenters, and sovereign cloud regions—delivering single-digit millisecond latency, strict data residency compliance, automated geo-routing, and unified multi-cluster Kubernetes management.

Contributions are welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **distributed cloud infrastructure** market is valued at approximately **$5.9B–$9.1B in 2026** (up from ~$4.8B–$5.3B in 2025) and is projected to reach **$14.8B–$19.2B by 2030** (~17%–23% CAGR), fueled by edge AI inference, 5G/MEC rollouts, and strict data sovereignty mandates. The sector is **moderately concentrated at the hyperscale/CDN core**—where AWS, Microsoft Azure, Google Cloud, Oracle, and Cloudflare capture the majority of enterprise spend—while remaining **vibrantly fragmented in developer-first edge runtimes, sovereign/hybrid Kubernetes orchestration, and specialized bare-metal/mesh layers**.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Local Zones & Wavelength](https://amazon.com)** | Infrastructure deployment extending AWS compute, storage, and database services closer to major metropolitan centers and 5G telecom networks for ultra-low-latency applications. | $0 to enable; pay-as-you-go compute at a regional premium (e.g., `t3.micro` On-Demand from ~$0.013–$0.015/hr depending on Local Zone) + cross-region data transfer. | **12-Month Free Tier:** 750 hrs/mo `t2.micro`/`t3.micro`, 30 GB EBS, 100 GB outbound transfer (applicable where eligible instances exist in Local Zones). | **$716.9B** (Amazon 2025 revenue) |
| **[Google Distributed Cloud](https://google.com)** | Portfolio of managed hardware and software solutions extending Google Cloud and GKE infrastructure to edge locations, telecom networks, and air-gapped sovereign datacenters. | **GDC Connected:** Starts at **$35/vCPU/month** (96 vCPU minimum per site); 5-year commitment ~$1,344/mo/site. Air-gapped evaluation starts around $300,000/mo. | **90-Day Free Trial:** $300 in GCP credits (public cloud only; not applicable to GDC hardware) + Always Free tier (e.g., 1 `e2-micro` VM/mo). | **$402.8B** (Alphabet 2025 revenue) |
| **[Microsoft Azure Arc](https://microsoft.com)** | Hybrid and multi-cloud management bridge projecting Azure Resource Manager, GitOps configurations, security policies, and Azure data services onto any Kubernetes cluster or server anywhere. | Core control plane is **$0**; Azure Policy Guest Configuration starts at **$6/server/month** (~$0.009/server/hr). | **Always Free:** Core Arc control plane (inventory, tagging, RBAC, Resource Graph). **30-Day Trial:** $200 Azure credit for paid add-ons. | **$331.8B** (Microsoft FY 2026 revenue) |
| **[Oracle Distributed Cloud](https://oracle.com)** | Comprehensive distributed cloud portfolio spanning public regions, Dedicated Region Cloud@Customer, Oracle Alloy, EU Sovereign Cloud, and Roving Edge Infrastructure with consistent OCI APIs. | Pay-as-you-go OCI compute starting around **$0.01/OCPU/hr** (e.g., E4/A1 Flex) after free tier; Dedicated Region Cloud@Customer is enterprise-contracted. | **Always Free:** 2 AMD Micro VMs, up to 2 Ampere ARM OCPUs + 12 GB RAM, 2 Autonomous DBs, 200 GB Block Storage, 10 TB/mo egress. **30-Day Trial:** $300 credits. | **$67.4B** (Oracle FY 2026 revenue) |
| **[Equinix Metal](https://equinix.com)** | Automated, single-tenant Bare-Metal-as-a-Service (BMaaS) platform enabling API-driven server provisioning and private interconnection across global colocation metros. | *Discontinued June 30, 2026* (historically started at ~$0.50/hr for `c3.small.x86`). | *Discontinued June 30, 2026* (no new trials or instances available). | **$9.22B** (Equinix 2025 revenue) |
| **[Akamai Connected Cloud (including Linode)](https://akamai.com)** | Massively distributed edge and cloud platform combining global core compute regions with thousands of edge Points of Presence (PoPs) for low-latency application and media delivery. | **$5/month** ($0.0075/hr) for Nanode 1 GB (1 vCPU, 1 GB RAM, 25 GB SSD). | **60-Day Free Trial:** $100 promotional credit for new accounts (requires valid payment method). | **$4.21B** (Akamai 2025 revenue) |
| **[Cloudflare (Workers, Magic Transit & Global Edge)](https://cloudflare.com)** | Global Anycast edge network operating across 300+ cities delivering serverless V8 isolate compute (Workers), distributed SQL (D1), object storage (R2), and L3/L4/L7 network security. | **$5/month** (Workers Paid) including 10M requests/mo and 30M CPU ms/mo ($0.30 per additional 1M requests); zero egress fees. | **Always Free:** 100,000 requests/day, 10 ms CPU time per request. | **$2.17B** (Cloudflare 2025 revenue) |
| **[Fastly Edge Cloud](https://fastly.com)** | Software-defined edge cloud platform offering real-time programmable CDN, WebAssembly edge compute (`Compute@Edge`), KV/object stores, and instant global cache purging. | Pay-as-you-go starting at **$50/month** minimum commitment for standard production accounts (usage-based bandwidth & requests). | **Free Developer Account:** 60s max runtime, 10 backend requests/execution, 50 ms CPU/request, 128 MB heap (legacy accounts had $50 trial credit). | **$624.0M** (Fastly 2025 revenue) |
| **[Fly.io](https://fly.io)** | Developer-focused distributed application platform running Firecracker microVMs across 30+ global regions with private WireGuard mesh networking, Anycast routing, and distributed Postgres/LiteFS. | Pay-as-you-go Developer plan with **$0 base fee**; `shared-cpu-1x` (256 MB RAM) from **~$2.19/30 days**, volumes $0.15/GB/mo, egress $0.02/GB. | **Free Plan:** $5/month free usage allowance (with credit card, up to 3 Machines); or **7-Day Trial:** $1 credit without a card. | **~$475M+** valuation (~$10M–$15M est. revenue) |
| **[StackPath (Edge Compute & CDN Infrastructure)](https://stackpath.com)** | Edge-centric cloud infrastructure architecture engineered around distributed edge VMs, containers, and Anycast delivery close to end users. | *Shut down June 12, 2024* (company dissolved and liquidated). | *Shut down June 12, 2024* (historically offered $500 new-user credit). | **$0** (Defunct / liquidated) |

---

## 🛠️ Open-Source GitHub Projects

Sorted descending by GitHub Stars_Count.

- **[MinIO](https://github.com/minio/minio)** [![GitHub Repo stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, Kubernetes-native open-source S3-compatible object storage supporting active-active multi-site bucket replication for distributed cloud architectures.

- **[Tailscale](https://github.com/tailscale/tailscale)** [![GitHub Repo stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers)  
  Zero-config WireGuard-based mesh VPN connecting distributed edge nodes, cloud VPCs, and on-premises servers with NAT traversal and ACLs.

- **[Istio](https://github.com/istio/istio)** [![GitHub Repo stars](https://img.shields.io/github/stars/istio/istio?style=social&color=white)](https://github.com/istio/istio/stargazers)  
  Industry-standard CNCF service mesh providing mTLS, traffic routing, and multi-cluster observability across distributed Kubernetes deployments.

- **[Firecracker (AWS)](https://github.com/firecracker-microvm/firecracker)** [![GitHub Repo stars](https://img.shields.io/github/stars/firecracker-microvm/firecracker?style=social&color=white)](https://github.com/firecracker-microvm/firecracker/stargazers)  
  Open-source virtualization technology written in Rust for launching lightweight, secure multi-tenant microVMs in milliseconds—powering modern distributed platforms like Fly.io and AWS Lambda.

- **[K3s (Rancher / CNCF)](https://github.com/k3s-io/k3s)** [![GitHub Repo stars](https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white)](https://github.com/k3s-io/k3s/stargazers)  
  Lightweight, CNCF-certified Kubernetes distribution packaged as a single binary optimized for distributed edge nodes, IoT gateways, and resource-constrained sites.

- **[CockroachDB](https://github.com/cockroachdb/cockroach)** [![GitHub Repo stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  Distributed, resilient SQL database engineered for geo-distributed data placement, survival goals, and automated multi-region horizontal scaling.

- **[Cilium (Cluster Mesh & eBPF Networking)](https://github.com/cilium/cilium)** [![GitHub Repo stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  CNCF eBPF-based networking and security platform connecting multiple distributed Kubernetes clusters into a unified, encrypted Layer 3 mesh with global service load balancing.

- **[Vitess](https://github.com/vitessio/vitess)** [![GitHub Repo stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated database clustering system for horizontal scaling and geo-distributed sharding of MySQL across cloud regions.

- **[NATS & JetStream](https://github.com/nats-io/nats-server)** [![GitHub Repo stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  Ultra-fast, lightweight open-source distributed messaging system supporting global super-clusters, leaf nodes, and geo-replicated JetStream streams across edge and cloud regions.

- **[Ceph](https://github.com/ceph/ceph)** [![GitHub Repo stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers)  
  Industry-standard open-source distributed storage platform providing unified S3 object, RBD block, and CephFS file storage with self-healing replication across clusters.

- **[Nomad (HashiCorp)](https://github.com/hashicorp/nomad)** [![GitHub Repo stars](https://img.shields.io/github/stars/hashicorp/nomad?style=social&color=white)](https://github.com/hashicorp/nomad/stargazers)  
  Simple, flexible, single-binary distributed workload orchestrator capable of scheduling containers, VMs, and standalone binaries across multi-region cloud and edge clusters.

- **[Netmaker](https://github.com/gravitl/netmaker)** [![GitHub Repo stars](https://img.shields.io/github/stars/gravitl/netmaker?style=social&color=white)](https://github.com/gravitl/netmaker/stargazers)  
  Cloud-native open-source virtual networking and WireGuard mesh platform automating encrypted, low-latency overlay networks across multi-cloud VPCs and edge servers.

- **[Talos Linux](https://github.com/siderolabs/talos)** [![GitHub Repo stars](https://img.shields.io/github/stars/siderolabs/talos?style=social&color=white)](https://github.com/siderolabs/talos/stargazers)  
  Immutable, API-driven open-source Linux OS built specifically for running distributed Kubernetes clusters with zero SSH drift.

- **[WasmEdge](https://github.com/WasmEdge/WasmEdge)** [![GitHub Repo stars](https://img.shields.io/github/stars/WasmEdge/WasmEdge?style=social&color=white)](https://github.com/WasmEdge/WasmEdge/stargazers)  
  CNCF lightweight, high-performance WebAssembly runtime optimized for cloud-native microservices, serverless functions, and AI inference at the distributed edge.

- **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** [![GitHub Repo stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  High-performance, Apache 2.0-licensed distributed SQL database built on PostgreSQL and Raft consensus supporting geo-partitioned tables and multi-region active-active writes.

- **[workerd (Cloudflare Workers Runtime)](https://github.com/cloudflare/workerd)** [![GitHub Repo stars](https://img.shields.io/github/stars/cloudflare/workerd?style=social&color=white)](https://github.com/cloudflare/workerd/stargazers)  
  Open-source JavaScript and WebAssembly serverless edge runtime powering Cloudflare Workers, enabling self-hosted isolate-based compute across distributed PoPs.

- **[Longhorn](https://github.com/longhorn/longhorn)** [![GitHub Repo stars](https://img.shields.io/github/stars/longhorn/longhorn?style=social&color=white)](https://github.com/longhorn/longhorn/stargazers)  
  Cloud-native open-source distributed block storage system for Kubernetes offering replicated persistent volumes, incremental snapshots, and cross-cluster disaster recovery.

- **[Coroot](https://github.com/coroot/coroot)** [![GitHub Repo stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers)  
  Open-source eBPF observability platform automatically mapping cross-region service dependencies, network latency, and distributed bottlenecks.

- **[KubeEdge](https://github.com/kubeedge/kubeedge)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubeedge/kubeedge?style=social&color=white)](https://github.com/kubeedge/kubeedge/stargazers)  
  CNCF graduated open-source platform extending native Kubernetes container orchestration to edge hosts with local autonomy and metadata sync over intermittent links.

- **[Spin (Fermyon / CNCF)](https://github.com/fermyon/spin)** [![GitHub Repo stars](https://img.shields.io/github/stars/fermyon/spin?style=social&color=white)](https://github.com/fermyon/spin/stargazers)  
  Open-source framework for building and running ultra-fast, sub-millisecond cold-start WebAssembly microservices across distributed cloud and edge nodes.

- **[OpenStack](https://github.com/openstack/openstack)** [![GitHub Repo stars](https://img.shields.io/github/stars/openstack/openstack?style=social&color=white)](https://github.com/openstack/openstack/stargazers)  
  Comprehensive open-source IaaS cloud platform capable of powering distributed multi-region private and sovereign cloud infrastructure.

- **[Karmada](https://github.com/karmada-io/karmada)** [![GitHub Repo stars](https://img.shields.io/github/stars/karmada-io/karmada?style=social&color=white)](https://github.com/karmada-io/karmada/stargazers)  
  CNCF open-source multi-cloud and multi-cluster Kubernetes orchestration system enabling centralized scheduling, failover, and federated deployment across geographically distributed clusters.

- **[Kubernetes Cluster API](https://github.com/kubernetes-sigs/cluster-api)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubernetes-sigs/cluster-api?style=social&color=white)](https://github.com/kubernetes-sigs/cluster-api/stargazers)  
  Declarative Kubernetes sub-project providing unified lifecycle management APIs to provision, upgrade, and operate distributed clusters across multi-cloud, bare-metal, and edge environments.

- **[FRRouting (FRR)](https://github.com/FRRouting/frr)** [![GitHub Repo stars](https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white)](https://github.com/FRRouting/frr/stargazers)  
  Open-source IP routing suite implementing BGP, EVPN, and BFD for building custom Anycast edge PoPs and multi-region interconnects.

- **[Submariner](https://github.com/submariner-io/submariner)** [![GitHub Repo stars](https://img.shields.io/github/stars/submariner-io/submariner?style=social&color=white)](https://github.com/submariner-io/submariner/stargazers)  
  CNCF open-source networking tool enabling direct, encrypted cross-cluster pod and service connectivity across multi-cloud and on-premises Kubernetes clusters.

- **[OpenYurt](https://github.com/openyurtio/openyurt)** [![GitHub Repo stars](https://img.shields.io/github/stars/openyurtio/openyurt?style=social&color=white)](https://github.com/openyurtio/openyurt/stargazers)  
  CNCF open-source edge computing framework transforming standard upstream Kubernetes clusters into distributed cloud-edge architectures with node autonomy.

- **[Liqo](https://github.com/liqotech/liqo)** [![GitHub Repo stars](https://img.shields.io/github/stars/liqotech/liqo?style=social&color=white)](https://github.com/liqotech/liqo/stargazers)  
  Open-source dynamic multi-cluster Kubernetes peering platform allowing clusters across different clouds and edge sites to seamlessly share compute, storage, and pod networking.

---

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Distributed-Cloud-Infrastructure&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Distributed-Cloud-Infrastructure&type=date&legend=topeleft)

---

## 💖 Support

Thank you for exploring **Awesome Distributed Cloud Infrastructure**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new platforms or open-source projects
- 📢 **Sharing** it with your cloud architecture, SRE, and DevOps community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
