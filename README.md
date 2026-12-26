<p align="center">
  <img src="assets/banner.svg" alt="Awesome Hyperconverged Database Storage Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Hyperconverged-Database-Storage/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Hyperconverged Database Storage

## 🗄️ Top Hyperconverged Database Storage Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Hyperconverged Infrastructure (HCI), Software-Defined Block/Object Storage, Kubernetes NVMe CSI Volumes, Distributed Storage Fabrics & Database-Optimized Storage*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms / proprietary enterprise HCI suites** and **open-source projects** for **Hyperconverged Database Storage**. These systems pool local NVMe/SSD drives across commodity compute nodes into a unified, fault-tolerant, software-defined storage fabric—delivering ultra-low-latency block volumes, erasure coding, synchronous replication, thin provisioning, and crash-consistent snapshots tailored for high-IOPS relational and distributed databases.



**Examples** include Oracle Exascale Infrastructure, Nutanix Cloud Platform (AOS), VMware vSAN, Dell VxRail, HPE SimpliVity, NetApp HCI, Pure Storage Portworx, StarWind VSAN, Scale Computing, and Ceph (Enterprise / IBM Storage Ceph) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for distributed software-defined storage & Kubernetes CSI engines (`Ceph`, `Rook`, `Longhorn`, `OpenEBS`, `LINSTOR`, `SeaweedFS`, `MinIO`, `Garage`, `GlusterFS`), turnkey open-source HCI platforms (`Harvester HCI`, `Proxmox VE`, `oVirt + Gluster`, `Cozystack`), and high-performance NVMe-oF/SPDK block fabrics (`SPDK`, `OpenZFS`, `DRBD`, `Vitastor`) — ideal for database infrastructure engineers, storage architects, SREs, and bare-metal builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)



## ☁️ SaaS/Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The global Hyperconverged Infrastructure (HCI) and hyperconverged database storage market is estimated at **$19.6B–$21.4B in 2026** (up from ~$16B–$17.3B in 2025), growing at an 11%–23% CAGR. Historically **moderately concentrated** around a few dominant vendors (VMware/Broadcom, Nutanix, Dell VxRail, HPE), the sector is actively shifting toward **greater fragmentation** as virtualization licensing changes drive enterprises to adopt alternative hypervisors, Kubernetes-native storage, and multi-vendor software-defined fabrics.

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Dell VxRail](https://dell.com)** | Turnkey HCI appliance engineered with VMware vSAN delivering automated lifecycle management, NVMe performance, and enterprise database resilience. | ~$20,000+ (entry 3-node D/E-Series cluster) | No self-service free tier; guided virtual labs & partner-led hardware PoC available | ~$95.6B (Dell Technologies) |
| **[IBM Storage Ceph (Enterprise Ceph)](https://ibm.com)** | Enterprise-supported, massively scalable software-defined storage platform unifying block (RBD), file (CephFS), and S3 object storage for cloud-native databases and data lakes. | $0.026/GB/mo (~$26.60/TB/mo) for Ceph Pro | 60-day free trial for IBM Storage Ceph Pro (14-day access for hands-on training labs) | ~$62.8B (IBM) |
| **[Oracle Exascale Infrastructure](https://oracle.com)** | Hyperconverged, cloud-native database storage architecture pooling RDMA-connected NVMe storage and compute with thin-provisioned clones, smart scan offload, and pay-per-use elasticity. | ~$1.23/ECPU/hr (License Included) or ~$0.30/ECPU/hr (BYOL) + ~$0.36/GB/mo filesystem storage | Not in Always Free tier; $300 OCI free trial credit for 30 days (ExaDB-XS requires 8 ECPU min) | ~$57.4B (Oracle) |
| **[VMware vSAN (Broadcom)](https://vmware.com)** | Enterprise software-defined storage embedded directly into vSphere hypervisors using Express Storage Architecture (ESA) for high-IOPS NVMe database clusters. | ~$135/core/yr (VVF, includes 0.25 TiB/core; 16-core/CPU min) or ~$350/core/yr (VCF, includes 1 TiB/core) | 60-day to 90-day full-featured evaluation mode out of the box | ~$51.6B (Broadcom) |
| **[HPE SimpliVity & HPE Alletra dHCI](https://hpe.com)** | AI-driven hyperconverged and disaggregated HCI platforms featuring inline deduplication, compression, rapid VM/database backups, and centralized cloud management. | ~$25,000+ (entry-level hardware/software appliance quote) | No self-service free tier; online GreenLake software demos & partner-led paid PoC available | ~$30.1B (HPE) |
| **[NetApp HCI & NetApp Trident / Astra](https://netapp.com)** | Enterprise hybrid cloud storage and Kubernetes data management platform guaranteeing predictable QoS IOPS, instant database snapshots, and multi-cloud replication. | $0 for Trident CSI (open-source); Astra/HCI via enterprise quote | Trident is free forever (open-source); 90-day evaluation license for Astra Control Center (30-day cloud data service trials) | ~$6.5B (NetApp) |
| **[Pure Storage Portworx (Portworx Enterprise)](https://portworx.com)** | Cloud-native Kubernetes storage and data management platform engineered for stateful databases with synchronous disaster recovery, container-granular volumes, and automated capacity scaling. | Per worker node/yr or PAYG node-hours (Enterprise); $0 for Essentials | Portworx Essentials free forever: max 5 worker nodes, 500 volumes, 5–10 TiB capacity, 30 containers/node | ~$3.2B (Pure Storage) |
| **[Nutanix Cloud Platform (AOS & Nutanix Database Service)](https://nutanix.com)** | Enterprise hyperconverged infrastructure unifying distributed software-defined storage (AOS), AHV virtualization, and automated database provisioning/cloning across hybrid clouds. | Per-physical-CPU-core 1–5 yr subscription (NCI Starter/Pro/Ultimate) | Nutanix Community Edition free forever (non-production); 30-day free trial for NC2 on AWS/Azure/GCP | ~$2.2B (Nutanix) |
| **[Scale Computing Platform (SC//Platform)](https://scalecomputing.com)** | Autonomous hyperconverged infrastructure combining KVM virtualization with SCRIBE self-healing block storage for edge and mid-market database workloads. | ~$3,300/node/yr (~$5,600+ for 3-node Essentials bundle) | Guided free trial & PoC of SC//HyperCore available upon request | ~$50M–$100M est. (Scale Computing) |
| **[StarWind Virtual SAN (VSAN)](https://starwindsoftware.com)** | Hyperconverged storage software mirroring internal NVMe/flash disks across minimal 2- or 3-node clusters using NVMe-oF and iSCSI without requiring external SAN hardware. | Custom capacity/term-based subscription (quote-based) | StarWind VSAN Free forever: capped at 5 TB HA-replicated capacity (1-yr renewable); 30-day unlimited Enterprise trial | ~$20M–$50M est. (StarWind) |



## Open-Source GitHub Projects



- **[Ceph (`ceph/ceph`)](https://github.com)**  

  LGPL-2.1 / GPL-2.0 industry-standard distributed storage system delivering self-healing, fault-tolerant RADOS block devices (RBD), CephFS, and S3 object storage with zero single point of failure.



- **[Rook (`rook/rook`)](https://github.com)**  

  CNCF graduated Apache-2.0 cloud-native storage orchestrator automating the deployment, bootstrapping, scaling, and healing of Ceph clusters inside Kubernetes.



- **[Longhorn (`longhorn/longhorn`)](https://github.com)**  

  CNCF incubating Apache-2.0 lightweight, reliable distributed block storage system for Kubernetes featuring synchronous cross-node replication, incremental S3/NFS backups, and an intuitive web UI.



- **[OpenEBS (`openebs/openebs`)](https://github.com)**  

  CNCF sandbox Apache-2.0 Container Attached Storage (CAS) turning local NVMe/SSD drives into high-performance Kubernetes persistent volumes (`Mayastor` NVMe-oF engine, `ZFS-LocalPV`, `LVM-LocalPV`).



- **[LINSTOR (`LINBIT/linstor-server`)](https://github.com)**  

  GPL-3.0 ultra-fast software-defined storage orchestrator managing Linux LVM/ZFS volumes and DRBD block replication across Kubernetes, Proxmox, OpenStack, and bare metal at near-bare-metal NVMe IOPS.



- **[Harvester (`harvester/harvester`)](https://github.com)**  

  Apache-2.0 modern open-source Hyperconverged Infrastructure (HCI) built on Kubernetes, KubeVirt, and Longhorn providing turnkey compute + distributed storage on bare metal.



- **[Proxmox VE (`proxmox`)](https://github.com)**  

  AGPL-3.0 enterprise virtualization and hyperconverged platform natively integrating Ceph distributed storage and ZFS replication for high-availability database VMs and containers.



- **[OpenZFS (`openzfs/zfs`)](https://github.com)**  

  CDDL open-source enterprise copy-on-write file system and logical volume manager offering end-to-end checksums, instant atomic database snapshots, LZ4/Zstd compression, and ARC RAM caching.



- **[DRBD (`LINBIT/drbd`)](https://github.com)**  

  GPL-2.0 Linux kernel module implementing real-time synchronous block-level replication ("network RAID-1") across server nodes for zero-RPO database high availability.



- **[SPDK - Storage Performance Development Kit (`spdk/spdk`)](https://github.com)**  

  BSD-3-Clause user-space, lockless, polled-mode NVMe and NVMe-oF storage driver framework powering ultra-low-latency storage engines like OpenEBS Mayastor.



- **[SeaweedFS (`seaweedfs/seaweedfs`)](https://github.com)**  

  Apache-2.0 fast distributed blob, object, and file storage system written in Go with O(1) disk seek time—widely used as the S3 tier for database WAL archives, Iceberg lakes, and ClickHouse.



- **[MinIO (`minio/minio`)](https://github.com)**  

  AGPL-3.0 high-performance, Kubernetes-native S3-compatible object storage server delivering erasure coding, bitrot protection, and multi-gigabyte/sec throughput for cloud-native databases.



- **[Garage (`deuxfleurs-org/garage`)](https://github.com)**  

  AGPL-3.0 lightweight, geo-distributed S3-compatible object store written in Rust using CRDTs for resilient multi-site database backup and lakehouse storage on commodity hardware.



- **[Vitastor (`vitalif/vitastor`)](https://github.com)**  

  AGPL-3.0 high-performance software-defined block storage engineered in C++ for low-latency NVMe virtualization and database workloads as a faster Ceph RBD alternative.



- **[Cozystack (`cozystack/cozystack`)](https://github.com)**  

  Apache-2.0 open-source hyperconverged PaaS built on Talos Linux, KubeVirt, LINSTOR, and CloudNativePG delivering self-service Database-as-a-Service on bare-metal clusters.



- **[JuiceFS (`juicedata/juicefs`)](https://github.com)**  

  Apache-2.0 cloud-native distributed POSIX file system decoupling metadata (Redis/PostgreSQL/TiKV) from object storage (S3/MinIO) with local NVMe read/write caching.



- **[GlusterFS (`gluster/glusterfs`)](https://github.com)**  

  GPL-2.0 / LGPL-3.0 scale-out network-attached distributed file system pooling disk storage across multiple servers into a single global namespace.



### Additional Strong Open-Source Options



- **[TopoLVM (`topolvm/topolvm`)](https://github.com)** for a CNCF sandbox Apache-2.0 Kubernetes CSI plugin providing capacity-aware local LVM provisioning for latency-sensitive databases like PostgreSQL and TiDB.

- **[Kadalu (`kadalu/kadalu`)](https://github.com)** for an Apache-2.0 lightweight Kubernetes persistent storage provider leveraging GlusterFS with minimal operational overhead.

- **[MooseFS (`moosefs/moosefs`)](https://github.com)** and **[LizardFS (`lizardfs/lizardfs`)](https://github.com)** for fault-tolerant, POSIX-compliant distributed file systems supporting custom replication goals per directory.

- **[Sanoid / Syncoid (`jimsalterjrs/sanoid`)](https://github.com)** for policy-driven OpenZFS snapshot management and high-speed incremental `zfs send/receive` database replication across hosts.
