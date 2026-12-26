# Awesome-Hyperconverged-Database-Storage
# Awesome-Hyperconverged-Database-Storage

# Top Hyperconverged Database Storage Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Hyperconverged Infrastructure (HCI), Software-Defined Block/Object Storage, Kubernetes NVMe CSI Volumes, Distributed Storage Fabrics & Database-Optimized Storage*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / proprietary enterprise HCI suites** and **open-source projects** for **Hyperconverged Database Storage**. These systems pool local NVMe/SSD drives across commodity compute nodes into a unified, fault-tolerant, software-defined storage fabric—delivering ultra-low-latency block volumes, erasure coding, synchronous replication, thin provisioning, and crash-consistent snapshots tailored for high-IOPS relational and distributed databases.

**Examples** include Oracle Exascale Infrastructure, Nutanix Cloud Platform (AOS), VMware vSAN, Dell VxRail, HPE SimpliVity, NetApp HCI, Pure Storage Portworx, StarWind VSAN, Scale Computing, and Ceph (Enterprise / IBM Storage Ceph) (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for distributed software-defined storage & Kubernetes CSI engines (`Ceph`, `Rook`, `Longhorn`, `OpenEBS`, `LINSTOR`, `SeaweedFS`, `MinIO`, `Garage`, `GlusterFS`), turnkey open-source HCI platforms (`Harvester HCI`, `Proxmox VE`, `oVirt + Gluster`, `Cozystack`), and high-performance NVMe-oF/SPDK block fabrics (`SPDK`, `OpenZFS`, `DRBD`, `Vitastor`) — ideal for database infrastructure engineers, storage architects, SREs, and bare-metal builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Exascale Infrastructure](https://oracle.com)**  
  Hyperconverged, cloud-native database storage architecture pooling RDMA-connected NVMe storage and compute with thin-provisioned clones, smart scan offload, and pay-per-use elasticity.

- **[Nutanix Cloud Platform (AOS & Nutanix Database Service)](https://nutanix.com)**  
  Enterprise hyperconverged infrastructure unifying distributed software-defined storage (AOS), AHV virtualization, and automated database provisioning/cloning across hybrid clouds.

- **[VMware vSAN (Broadcom)](https://vmware.com)**  
  Enterprise software-defined storage embedded directly into vSphere hypervisors using Express Storage Architecture (ESA) for high-IOPS NVMe database clusters.

- **[Dell VxRail](https://dell.com)**  
  Turnkey hyperconverged infrastructure appliance engineered with VMware vSAN delivering automated lifecycle management, NVMe performance, and enterprise database resilience.

- **[HPE SimpliVity & HPE Alletra dHCI](https://hpe.com)**  
  AI-driven hyperconverged and disaggregated HCI platforms featuring inline deduplication, compression, rapid VM/database backups, and centralized cloud management.

- **[NetApp HCI & NetApp Trident / Astra](https://netapp.com)**  
  Enterprise hybrid cloud storage and Kubernetes data management platform guaranteeing predictable QoS IOPS, instant database snapshots, and multi-cloud replication.

- **[Pure Storage Portworx (Portworx Enterprise)](https://portworx.com)**  
  Cloud-native Kubernetes storage and data management platform engineered for stateful databases with synchronous disaster recovery, container-granular volumes, and automated capacity scaling.

- **[StarWind Virtual SAN (VSAN)](https://starwindsoftware.com)**  
  Hyperconverged storage software mirroring internal NVMe/flash disks across minimal 2- or 3-node clusters using NVMe-oF and iSCSI without requiring external SAN hardware.

- **[Scale Computing Platform (SC//Platform)](https://scalecomputing.com)**  
  Autonomous hyperconverged infrastructure combining KVM virtualization with SCRIBE self-healing block storage for edge and mid-market database workloads.

- **[IBM Storage Ceph (Enterprise Ceph)](https://ibm.com)**  
  Enterprise-supported, massively scalable software-defined storage platform unifying block (RBD), file (CephFS), and S3 object storage for cloud-native databases and data lakes.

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
