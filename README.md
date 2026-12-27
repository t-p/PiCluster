# PiCluster — Self-hosted Homelab Cluster

PiCluster is a six-node Raspberry Pi homelab running K3s. It hosts services across home automation, media, personal cloud and documents, email, networking, automation, and cluster operations—not just media streaming.

The cluster combines four Raspberry Pi Compute Module 4 workers with two Raspberry Pi 5 nodes (one control plane, one worker). Applications are defined in `apps/` and managed with Argo CD; workloads use shared NFS storage or node-local NVMe as appropriate. Per-service setup and operational details live in each application's README.

---

<p align="center">
  <img src="images/pi-cluster-v2.jpeg" alt="Raspberry Pi Cluster" width="600"/>
</p>

## Contents

- [Cluster Topology](#cluster-topology)
- [Provisioning and Setup](#provisioning-and-setup)
- [Kubernetes Installation (K3s)](#kubernetes-installation-k3s)
- [Storage Configuration (NFS)](#storage-configuration-nfs)
- [Remote Access](#remote-access)
- [Cluster Services](#cluster-services)
  - [Service Catalogue](#service-catalogue)
  - [Selected Service Details](#selected-service-details)
  - [Shared Storage Architecture](#shared-storage-architecture)
  - [Network and Remote Access](#network-and-remote-access)
  - [GitOps and Operations](#gitops-and-operations)
  - [Security and Access](#security-and-access)
  - [Media Automation Example](#media-automation-example)

---

## Cluster Topology

### Architecture Overview

This cluster uses a **hybrid architecture** combining two different Raspberry Pi platforms:

- **Turing Pi 2.5 Carrier Board**: Houses 4x Raspberry Pi Compute Module 4 nodes as workers
- **Standalone Raspberry Pi 5**: Serves as the dedicated control plane node

**Benefits of this setup:**
- **Enhanced Performance**: Pi 5 provides superior CPU/memory for Kubernetes control plane
- **Improved Reliability**: Separate control plane reduces worker node impact on cluster management
- **Better Resource Allocation**: Workers focus purely on application workloads
- **Easier Maintenance**: Control plane can be maintained independently
- **Scalable Architecture**: Additional standalone Pi nodes can be added as workers if needed

### Requirements
- Turing Pi 2.5 carrier board
- 4x Raspberry Pi Compute Module 4 (with eMMC)
- 2x Raspberry Pi 5 (standalone, one for control plane, one for worker)
- Micro SD card (for OS images and Pi 5)
- Network connection to your LAN

### Node Configuration
| Node | Hardware | Role | IP Address | Hostname |
|------|----------|------|------------|----------|
| Node 1 | CM4 (Turing Pi) | Worker | 192.168.88.167 | node01 |
| Node 2 | CM4 (Turing Pi) | Worker | 192.168.88.164 | node02 |
| Node 3 | CM4 (Turing Pi) | Worker | 192.168.88.163 | node03 |
| Node 4 | CM4 (Turing Pi) | Worker | 192.168.88.162 | node04 |
| Node 5 | **Pi 5 (Standalone)** | **Control Plane** | 192.168.88.126 | node05 |
| Node 6 | **Pi 5 (Standalone)** | **Worker** | 192.168.88.83 | node06 |

## Provisioning and Setup

### Turing Pi 2.5 Setup (Nodes 1-4)

#### Flash the eMMC on the Raspberry Pi Compute Module 4 and Configure the Nodes
### Step 1: Prepare the OS Image
1. Download the latest Raspberry Pi OS Lite (64-bit) image from the [official website](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit)
2. Copy the image to the `images/` folder on your micro SD card
3. Insert the micro SD card into the slot on the back of your Turing Pi carrier board

### Step 2: Access the Turing Pi Management Interface
Log into your Turing Pi carrier board (default password is `turing`):
```bash
ssh root@turingpi.local
```
### Step 3: Flash Each Compute Module
Flash the OS image to the eMMC on each Raspberry Pi Compute Module 4 (repeat for nodes 1-4):
```bash
tpi flash -n 1 -l -i /mnt/sdcard/images/2024-11-19-raspios-bookworm-arm64-lite.img
```
### Step 4: Configure Boot Settings
Mount the eMMC to modify boot configuration:
```bash
tpi advanced msd --node 1
mount /dev/sda1 /mnt/bootfs
```
Enable UART logging for boot diagnostics:
```bash
echo "enable_uart=1" >> /mnt/bootfs/config.txt
```

Enable SSH server:
```bash
touch /mnt/bootfs/ssh
```

Create default user account (username: `pi`, password: `raspberry`):
```bash
echo 'pi:$6$c70VpvPsVNCG0YR5$l5vWWLsLko9Kj65gcQ8qvMkuOoRkEagI90qi3F/Y7rm8eNYZHW8CY6BOIKwMH7a3YYzZYL90zf304cAHLFaZE0' > /mnt/bootfs/userconf
```

Enable memory cgroups for Kubernetes (append to existing cmdline.txt):
```bash
sed -i '$ s/$/ cgroup_memory=1 cgroup_enable=memory/' /mnt/bootfs/cmdline.txt
```

Unmount and restart the node:
```bash
umount /mnt/bootfs
tpi power -n 1 off
tpi power -n 1 on
```

Monitor boot process:
```bash
tpi uart get -n 1
```

**Repeat steps 3-4 for all four Compute Module nodes (node01-node04).**

### Raspberry Pi 5 Setup (Node 5 - Control Plane)

#### Step 6: Setup Standalone Raspberry Pi 5
The control plane runs on a separate Raspberry Pi 5 for enhanced performance and reliability.

**Flash Raspberry Pi OS:**
1. Use Raspberry Pi Imager to flash Raspberry Pi OS Lite (64-bit) to a microSD card
2. Enable SSH and configure user account during imaging
3. Set hostname to `node05`
4. Configure WiFi if desired (optional - ethernet recommended)

**Initial Configuration:**
```bash
# SSH into the Pi 5
ssh pi@192.168.88.126

# Update system
sudo apt update && sudo apt upgrade -y

# Install essential tools
sudo apt install -y curl wget vim htop iptables iptables-persistent

# Enable memory cgroups for Kubernetes
sudo sed -i '$ s/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt

# Reboot to apply changes
sudo reboot
```

### Step 7: Configure Network and Hostnames
After all nodes have booted (CM4 nodes + Pi 5), SSH into each node and configure networking.

Add all node IP addresses to `/etc/hosts` on each node:
```
127.0.0.1      localhost
192.168.88.167 node01 node01.local
192.168.88.164 node02 node02.local
192.168.88.163 node03 node03.local
192.168.88.162 node04 node04.local
192.168.88.126 node05 node05.local
192.168.88.83  node06 node06.local
```

Set the appropriate hostname on each node:
```bash
# On node01 (192.168.88.167)
hostnamectl set-hostname node01

# On node02 (192.168.88.164)
hostnamectl set-hostname node02

# On node03 (192.168.88.163)
hostnamectl set-hostname node03

# On node04 (192.168.88.162)
hostnamectl set-hostname node04

# On node05 (192.168.88.126) - Control Plane
hostnamectl set-hostname node05
```

Update package lists and install essential tools:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget vim htop iptables iptables-persistent
```
## Kubernetes Installation (K3s)

### Overview
This cluster uses K3s, a lightweight Kubernetes distribution optimized for edge computing and IoT devices.

**Platform components:**
- **K3s**: Kubernetes distribution for the six-node cluster
- **K3s ServiceLB**: LAN-facing `LoadBalancer` services, with dedicated pools for DNS
- **Argo CD**: GitOps deployment and reconciliation
- **NFS and NVMe**: Shared application storage and node-local high-I/O storage

### Step 1: Initialize the Control Plane Node
On the control plane node (node05 - Raspberry Pi 5 - 192.168.88.126):
```bash
curl -sfL https://get.k3s.io | sh -s - \
  --write-kubeconfig-mode 644 \
  --node-ip 192.168.88.126 \
  --disable local-storage
```

**Installation Options Explained:**
- `--write-kubeconfig-mode 644`: Makes kubeconfig readable by non-root users
- `--node-ip`: Specifies the node's IP address for cluster communication
- `--disable local-storage`: Disables default local storage (we'll use NFS)

Retrieve the cluster join token:
```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Verify control plane is running:
```bash
kubectl get nodes
kubectl get pods --all-namespaces
```

### Step 2: Join Worker Nodes to the Cluster
On each worker node (node01, node02, node03, node04, node06), run:
```bash
curl -sfL https://get.k3s.io | K3S_URL=https://192.168.88.126:6443 K3S_TOKEN=<TOKEN_FROM_STEP_1> sh -
```

### Step 3: Label Worker Nodes
From the control plane node, label all worker nodes:
```bash
kubectl label node node01 node-role.kubernetes.io/worker=worker
kubectl label node node02 node-role.kubernetes.io/worker=worker
kubectl label node node03 node-role.kubernetes.io/worker=worker
kubectl label node node04 node-role.kubernetes.io/worker=worker
kubectl label node node06 node-role.kubernetes.io/worker=worker

# Taint node03 as NFS-only — it owns all cluster storage and must not run workloads
# that compete for memory (NFS swap = Jellyfin/media outage)
kubectl taint nodes node03 dedicated=nfs:NoSchedule
```

Verify cluster status:
```bash
kubectl get nodes -o wide
```

Expected output:
```
NAME     STATUS   ROLES                  AGE   VERSION        INTERNAL-IP      EXTERNAL-IP   OS-IMAGE
node01   Ready    worker                 1m    v1.36.2+k3s1   192.168.88.167   <none>        Debian GNU/Linux 12 (bookworm)  [CM4]
node02   Ready    worker                 1m    v1.36.2+k3s1   192.168.88.164   <none>        Debian GNU/Linux 12 (bookworm)  [CM4]
node03   Ready    worker                 1m    v1.36.2+k3s1   192.168.88.163   <none>        Debian GNU/Linux 12 (bookworm)  [CM4]
node04   Ready    worker                 1m    v1.36.2+k3s1   192.168.88.162   <none>        Debian GNU/Linux 12 (bookworm)  [CM4]
node05   Ready    control-plane,master   5m    v1.36.2+k3s1   192.168.88.126   <none>        Debian GNU/Linux 12 (bookworm)  [Pi5]
node06   Ready    worker                 1m    v1.36.2+k3s1   192.168.88.83    <none>        Debian GNU/Linux 13 (trixie)    [Pi5]
```

## Storage Configuration (NFS)

### Overview
The cluster uses NFS for shared persistent storage across all nodes. Node03 (192.168.88.163) serves as the NFS server, and the NFS Subdir External Provisioner automatically creates PersistentVolumes from PersistentVolumeClaims.

**Storage Components:**
- **NFS Server**: node03 (192.168.88.163) at `/mnt/storage`
- **NFS Provisioner**: Deployed on node01 via Helm (managed by ArgoCD)
- **Storage Class**: `nfs` (default for dynamic provisioning)

### Step 1: Install NFS Server
On node03 (192.168.88.163), install and configure NFS:
```bash
sudo apt install nfs-kernel-server -y
```

### Step 2: Create Storage Directory Structure
Create the directory structure for media server data:
```bash
sudo mkdir -p /mnt/storage/{jellyfin,transmission,sonarr,radarr,jackett}/{config,data}
sudo mkdir -p /mnt/storage/{downloads,media/{movies,tv,music}}
sudo mkdir -p /mnt/storage/monitoring/{prometheus,grafana}
sudo chown -R 1000:1000 /mnt/storage
sudo chown 65534:65534 /mnt/storage/monitoring/prometheus
sudo chown 472:472 /mnt/storage/monitoring/grafana
sudo chmod -R 755 /mnt/storage
```

### Step 3: Configure NFS Exports
Add the following line to `/etc/exports`:
```bash
echo "/mnt/storage       192.168.88.0/24(rw,sync,no_subtree_check,no_root_squash)" | sudo tee -a /etc/exports
```

Apply the NFS configuration:
```bash
sudo exportfs -ra
sudo systemctl enable nfs-kernel-server
sudo systemctl restart nfs-kernel-server
```

### Step 4: Install NFS Client on All Nodes
On all nodes (including control plane), install NFS client utilities:
```bash
sudo apt install nfs-common -y
```

Test NFS mount from a worker node:
```bash
sudo mkdir -p /tmp/nfs-test
sudo mount -t nfs 192.168.88.163:/mnt/storage /tmp/nfs-test
ls -la /tmp/nfs-test
sudo umount /tmp/nfs-test
```

### Step 5: Deploy NFS Provisioner
The NFS Subdir External Provisioner is deployed via ArgoCD and creates PersistentVolumes automatically:

```bash
# The provisioner is deployed as part of the shared-storage application
kubectl apply -f apps/argocd/shared-storage-application.yaml
```

**Configuration** (in `apps/shared-storage/00-nfs-provisioner.yaml`):
- **NFS Server**: 192.168.88.163 (node03)
- **NFS Path**: `/mnt/storage`
- **Storage Class**: `nfs`
- **Node Selector**: Runs on node01

**Usage**: Applications can request storage by creating PVCs with `storageClassName: nfs`:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-app-data
spec:
  accessModes:
    - ReadWriteOnce  # or ReadWriteMany for shared access
  storageClassName: nfs
  resources:
    requests:
      storage: 10Gi
```

The provisioner will automatically create a subdirectory under `/mnt/storage` and bind it to the PVC.

## Remote Access

### Copy Kubernetes Configuration
To manage the cluster from your local machine, copy the kubeconfig:

```bash
# From your local machine (copy from Pi 5 control plane)
scp pi@192.168.88.126:/etc/rancher/k3s/k3s.yaml ~/.kube/config-picluster

# Update server endpoint in the config
sed -i 's/127.0.0.1/192.168.88.126/g' ~/.kube/config-picluster

# Set KUBECONFIG environment variable
export KUBECONFIG=~/.kube/config-picluster

# Test connectivity
kubectl get nodes
```

## Cluster Services

The cluster runs independent services across several homelab domains. Argo CD manages application manifests under `apps/`; use each service README for current access details, prerequisites, and maintenance instructions.

### Service Catalogue

| Domain | Services |
|---|---|
| **Platform and operations** | K3s, [Argo CD](apps/argocd/README.md), [shared PostgreSQL and Redis](apps/database/README.md), [NFS storage](#storage-configuration-nfs), [Prometheus and Grafana](apps/monitoring/README.md), [Forgejo](apps/forgejo/README.md) |
| **Network and remote access** | [Pi-hole and Unbound](apps/pihole/README.md), [Cloudflare Tunnel](apps/cloudflare-tunnel/README.md), Cloudflare WARP private access |
| **Home and automation** | [Home Assistant](apps/home-assistant/README.md) with Matter and Thread, [Mealie](apps/mealie/README.md), [n8n](apps/n8n/README.md), [Homarr](apps/homarr/README.md) |
| **Photos, video, and media** | [Immich](apps/immich/README.md), [Jellyfin](apps/jellyfin/README.md), [Jellyseerr](apps/jellyseerr/README.md), [Sonarr](apps/sonarr/README.md), [Radarr](apps/radarr/README.md), [Prowlarr](apps/prowlarr/README.md), [FlareSolverr](apps/flaresolverr/README.md), [Transmission](apps/transmission/README.md) with WireGuard VPN |
| **Personal cloud and documents** | [Nextcloud](apps/nextcloud/README.md), [Paperless-ngx](apps/paperless/README.md) |
| **Email** | [Dovecot IMAP](apps/imap-server/README.md) with scheduled S3 mail sync |

### Selected Service Details


#### 🎬 Jellyfin - Media Server
- **Namespace**: `jellyfin`
- **Description**: Open-source media server for streaming movies, TV shows, and music
- **Features**:
  - Hardware transcoding support
  - Multiple client support (web, mobile, TV apps)
  - User management and content libraries
  - DLNA/UPnP support for local network streaming
- **Storage**:
  - Config: `/mnt/storage/jellyfin/config`
  - Media: `/mnt/storage/media` (shared with other apps)
- **Ports**: 8096 (HTTP), 8920 (HTTPS), 1900 (DLNA), 7359 (Discovery)
- **More info**: [apps/jellyfin/README.md](apps/jellyfin/README.md)

#### 📸 Immich - Self-hosted Photo & Video Management
- **Namespace**: `immich`
- **Description**: Modern self-hosted photo and video management solution with AI-powered features
- **Features**:
  - Automatic photo backup from mobile devices
  - AI-powered face recognition and object detection
  - Advanced search with CLIP embeddings
  - Timeline view and album organization
  - RAW photo support and thumbnail generation
  - Video transcoding and streaming
- **Storage**:
  - Database: NVMe storage on node05 (PostgreSQL)
  - Cache: Redis with persistence on node05
  - Media: `/mnt/storage/immich/` (photos, videos, thumbnails)
  - ML Models: Cached on node05 NVMe for fast inference
- **Ports**: 31283 (HTTP Web Interface)
- **Mobile Apps**: iOS and Android with automatic backup
- **More info**: [apps/immich/README.md](apps/immich/README.md)

#### ☁️ Nextcloud - File Sync & Share Platform
- **Namespace**: `nextcloud`
- **Description**: Self-hosted file sync and share platform
- **Features**:
  - File synchronization across devices
  - Web interface and desktop/mobile clients
  - Calendar, contacts, and collaboration tools
  - Cloudflare Access for browser access
  - PostgreSQL database backend
  - Redis caching for performance
- **Storage**:
  - Config: 1Gi NFS
  - Data: 50Gi NFS
  - Database: Shared PostgreSQL (database namespace)
- **Access**: Cloudflare published hostname for browsers; WARP clients can connect directly to the ClusterIP (`10.43.27.203`)
- **More info**: [apps/nextcloud/README.md](apps/nextcloud/README.md)

#### 📄 Paperless-ngx - Document Management
- **Namespace**: `paperless`
- **Description**: Self-hosted document management with OCR and full-text search
- **Features**:
  - Document ingestion, tagging, and search
  - OCR and searchable document content
  - Shared PostgreSQL and Redis services
  - Cloudflare Tunnel access at `https://paperless.pfeiffer.pw`
- **Storage**:
  - Application data: 1Gi NFS
  - Documents: 10Gi NFS
- **Deployment**: ArgoCD application; database role, database, and application secret require one-time setup
- **More info**: [apps/paperless/README.md](apps/paperless/README.md)

#### 📧 IMAP Server - Self-hosted Email Server
- **Namespace**: `email`
- **Description**: Self-hosted IMAP email server with automated S3 email sync
- **Features**:
  - Dovecot IMAP server for email access
  - Automated S3 to Maildir email synchronization every 5 minutes
  - AWS SES integration for incoming email processing
  - Maildir format storage with proper permissions
  - State tracking to prevent duplicate email downloads
- **Storage**:
  - Config: Dovecot configuration via ConfigMap
  - Email Data: `/mnt/storage/email/` (NFS persistent storage)
- **Access**: ClusterIP `10.43.95.132:143` via the Cloudflare Zero Trust Private Network Route and WARP
- **Components**:
  - Dovecot IMAP server (port 143)
  - AWS CLI email sync CronJob (pinned to v2.15.30 for ARM compatibility)
- **More info**: [apps/imap-server/README.md](apps/imap-server/README.md)

#### 🗄️ Database - Shared Database Services
- **Namespace**: `database`
- **Description**: Centralized PostgreSQL and Redis instances for shared use across applications
- **Features**:
  - PostgreSQL 15 with pgvector extension for AI/ML workloads
  - Multi-database support (immich, n8n, grafana)
  - Redis 7 with multiple database namespaces
  - NVMe storage optimization on node05
  - Prometheus metrics via postgres_exporter
  - Connection pooling ready
  - Automated health checks and monitoring
- **Storage**:
  - PostgreSQL: 100GB NVMe storage on node05
  - Redis: 10GB NVMe storage on node05
- **Usage**: Internal cluster services only
- **Applications**: Used by Immich, n8n, Grafana
- **Monitoring**: Exposed metrics on port 9187 for Prometheus
- **More info**: [apps/database/README.md](apps/database/README.md)

#### 🔒 Transmission - Torrent Client (VPN Protected)
- **Namespace**: `downloads`
- **Description**: BitTorrent client with integrated VPN protection via Gluetun
- **Features**:
  - WireGuard integration with kill-switch
  - Automatic VPN health monitoring
  - Firewall protection (only VPN traffic allowed)
  - Custom DNS server for enhanced privacy
  - Public IP verification and logging
- **VPN Status**: Automatically monitored with health checks
- **Storage**:
  - Config: `/mnt/storage/transmission/config`
  - Downloads: `/mnt/storage/shared/downloads` (shared with *arr apps)
- **More info**: [apps/transmission/README.md](apps/transmission/README.md)

#### 📺 Sonarr - TV Series Management
- **Namespace**: `downloads`
- **Description**: Automated TV series collection and management
- **Features**:
  - Automatic episode monitoring and downloading
  - Integration with Transmission and Prowlarr
  - Metadata and artwork management
  - Episode renaming and organization
- **Storage**:
  - Config: `/mnt/storage/sonarr/config`
  - TV Shows: `/mnt/storage/jellyfin/media/tv-shows`
  - Downloads: `/mnt/storage/shared/downloads` (shared)
- **More info**: [apps/sonarr/README.md](apps/sonarr/README.md)

#### 🎭 Radarr - Movie Management
- **Namespace**: `downloads`
- **Description**: Automated movie collection and management
- **Features**:
  - Automatic movie monitoring and downloading
  - Integration with Transmission and Prowlarr
  - Quality profiles and release management
  - Movie metadata and artwork
- **Storage**:
  - Config: `/mnt/storage/radarr/config`
  - Movies: `/mnt/storage/jellyfin/media/movies`
  - Downloads: `/mnt/storage/shared/downloads` (shared)
- **More info**: [apps/radarr/README.md](apps/radarr/README.md)

#### 🔍 Prowlarr - Indexer Manager
- **Namespace**: `prowlarr`
- **Description**: Modern indexer manager and proxy for torrent trackers (Jackett replacement)
- **Features**:
  - Support for 500+ torrent trackers
  - Unified search API for *arr applications
  - Automatic tracker health monitoring
  - Built-in sync with Sonarr/Radarr
  - Modern web interface with statistics
- **Storage**: Config: `/mnt/storage/prowlarr/config`
- **More info**: [apps/prowlarr/README.md](apps/prowlarr/README.md)

#### 🛡️ Pi-hole - DNS Ad Blocker
- **Namespace**: `dns`
- **Description**: Network-wide DNS ad blocking and filtering service
- **Features**:
  - Network-wide ad blocking at DNS level
  - Custom blocklists with automatic updates
  - DNS filtering for malicious domains
  - Web interface for management and statistics
  - High availability via LoadBalancer
  - DNSSEC support
- **Storage**: Config and logs: `/mnt/storage/pihole/`
- **DNS Servers**: Available on all cluster node IPs (port 53)
- **More info**: [apps/pihole/README.md](apps/pihole/README.md)

#### 🌐 Cloudflare Tunnel
- **Namespace**: `cloudflare-tunnel`
- **Description**: Secure remote access to cluster services via Cloudflare
- **Features**:
  - Secure tunneling without port forwarding
  - SSL/TLS termination at Cloudflare edge
  - Access control and authentication
  - Multiple service routing
  - Zero-trust network access
- **Access**: External via configured Cloudflare domains
- **More info**: [apps/cloudflare-tunnel/README.md](apps/cloudflare-tunnel/README.md)

#### 🔄 n8n - Workflow Automation
- **Namespace**: `automation`
- **Description**: Self-hosted workflow automation platform for connecting apps and services
- **Features**:
  - Visual workflow builder with 400+ integrations
  - PostgreSQL backend for workflow storage
  - Redis queue for reliable execution
  - Webhook support for external triggers
  - AWS integration for cloud services
  - Custom JavaScript/Python code execution
- **Storage**:
  - Database: PostgreSQL (shared database service)
  - Queue: Redis database 2
  - Workflows: `/mnt/storage/n8n/` (persistent data)
- **Access**: `http://192.168.88.126:32000`
- **More info**: [apps/n8n/README.md](apps/n8n/README.md)



#### 🏠 Homarr - Dashboard
- **Namespace**: `dashboard`
- **Description**: Modern home server dashboard for managing and monitoring all cluster services
- **Features**:
  - Unified view of all applications and services
  - Real-time status indicators and widgets
  - Configurable tiles with service integration
  - WebSocket support for live updates
- **Storage**: Config: NFS (`/mnt/storage/homarr/`)
- **Access**: `http://192.168.88.126:31880` (NodePort)
- **More info**: [apps/homarr/README.md](apps/homarr/README.md)

#### 🎟️ Jellyseerr - Media Request Management
- **Namespace**: `jellyseerr`
- **Description**: Media request management UI integrating Jellyfin, Radarr, and Sonarr
- **Features**:
  - User-facing request portal for movies and TV shows
  - Automatic approval and forwarding to Radarr/Sonarr
  - Jellyfin library sync to prevent duplicate requests
- **Storage**: Config: 250Mi NFS (`/mnt/storage/jellyseerr/config`)
- **Node**: node06
- **Access**: `http://192.168.88.126:30055`
- **More info**: [apps/jellyseerr/README.md](apps/jellyseerr/README.md)

#### 🚀 Argo CD - GitOps Kubernetes Management
- **Namespace**: `argocd`
- **Description**: Declarative GitOps continuous delivery tool for Kubernetes. Manages application deployments via Git.
- **Features**:
  - Visual dashboard for application sync/status
  - Automated sync and self-healing
  - Rollbacks, history, and audit trails
  - SSO and RBAC support
- **Access**: [http://192.168.88.163:30080](http://192.168.88.163:30080)
- **Docs**: [Argo CD Documentation](https://argo-cd.readthedocs.io/)

#### 📊 Monitoring Stack
- **Namespace**: `monitoring`
- **Description**: Complete monitoring solution for cluster and application metrics
- **Components**:
  - **Prometheus**: Time-series database collecting metrics from all cluster nodes and applications
  - **Grafana**: Visualization platform with PostgreSQL backend for dashboards and alerting
  - **Node Exporter**: System metrics collector running on all nodes (CPU, memory, disk, network)
  - **postgres_exporter**: PostgreSQL metrics exporter for database monitoring
- **Features**:
  - Real-time cluster and application monitoring
  - Persistent storage for historical data (15-day retention)
  - Auto-discovery of Kubernetes services via annotations
  - Pre-configured Prometheus datasource in Grafana
  - PostgreSQL database monitoring with detailed metrics
  - Grafana uses PostgreSQL for improved reliability (no SQLite locking issues)
- **Storage**:
  - Prometheus data: `/mnt/storage/monitoring/prometheus` (20Gi)
  - Grafana config: `/mnt/storage/monitoring/grafana` (1Gi)
  - Grafana database: PostgreSQL (shared database service)
- **Access**:
  - Grafana: `http://192.168.88.126:30300`
  - Prometheus: `http://192.168.88.126:30900`
- **More info**: [apps/monitoring/README.md](apps/monitoring/README.md)

### Shared Storage Architecture

Applications use NFS-backed persistent volumes for shared data and node-local NVMe for selected databases, caches, and model data. This tree shows representative media and monitoring paths:

```
/mnt/storage/

├── jellyfin/config/       # Jellyfin server settings and database
├── transmission/config/   # Transmission and VPN configuration
├── sonarr/config/         # Sonarr application data
├── radarr/config/         # Radarr application data
├── prowlarr/config/       # Prowlarr indexer configurations
├── monitoring/            # Monitoring stack persistent storage
│   ├── prometheus/        # Prometheus metrics data (20Gi, 15-day retention)
│   └── grafana/           # Grafana dashboards and configuration (1Gi)
├── shared/downloads/      # Shared download directory (Transmission, Sonarr, Radarr)
└── jellyfin/media/
    ├── movies/            # Organized movie library (Radarr → Jellyfin)
    ├── tv-shows/          # Organized TV show library (Sonarr → Jellyfin)
    └── music/             # Music library (manual/future automation)
```

For details on NFS setup, the provisioner, and how to create PVCs, see the [Storage Configuration (NFS)](#storage-configuration-nfs) section.

### Network and Remote Access

- **LAN DNS**: Pi-hole primary and secondary instances forward to Unbound, with router DNS as fallback.
- **Private remote access**: Enrolled WARP clients reach the advertised Kubernetes Service CIDR; selected non-browser clients use ClusterIP-direct access.
- **Published hostnames**: Cloudflare Tunnel exposes selected applications; browser access to Nextcloud is gated by Cloudflare Access.
- **Service exposure**: Applications use ClusterIP, NodePort, or K3s ServiceLB according to their access needs.
- **VPN egress**: Transmission routes its traffic through WireGuard.

### GitOps and Operations

Argo CD is the source of truth for deployed applications. Application resources under `apps/argocd/` point to each service's manifests under `apps/`; changes committed to the configured Git branch are reconciled automatically. Follow the [Argo CD README](apps/argocd/README.md) and individual service READMEs for bootstrap steps, prerequisites, and secrets.

Useful status checks:

```bash
kubectl get nodes
kubectl get applications -n argocd
kubectl get pods -A
kubectl get pv,pvc -A
```

### Security and Access

- Transmission uses WireGuard with a kill switch for download traffic.
- Cloudflare Tunnel publishes selected hostnames; Cloudflare Access gates browser access to Nextcloud.
- Enrolled WARP devices use the private Kubernetes Service CIDR route for internal services.
- Application credentials are stored in Kubernetes Secrets, not committed to Git.

### Media Automation Example

The media pipeline is one workload domain within the cluster:

1. Add a movie or show in Radarr or Sonarr.
2. Radarr/Sonarr queries Prowlarr for releases.
3. Transmission downloads through WireGuard.
4. Radarr/Sonarr organizes completed downloads.
5. Jellyfin indexes the updated library for streaming.

Other services operate independently; see the catalogue and each service README for their own workflows.

---
