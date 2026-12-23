# Pi-hole DNS Ad Blocker

Pi-hole provides network-wide DNS ad blocking and filtering for the entire cluster. It acts as a DNS server that blocks ads, trackers, and malicious domains at the DNS level.

## Architecture

Pi-hole has a primary deployment on `node02` and a secondary deployment on `node04`, each with its own NFS-backed configuration volume. Both use:
- **Primary upstream**: Internal Unbound recursive resolver (`unbound.dns.svc.cluster.local:5053`)
- **Fallback upstream**: Router DNS (`192.168.88.1`)
- **DNSSEC**: Validated by Unbound during recursive resolution

Normal queries use Unbound. The router is a secondary availability fallback. Nebula Sync copies the primary configuration and Gravity data to the secondary hourly; the primary remains the source of truth.

## Features

- Network-wide ad blocking at DNS level
- Custom blocklists with automatic updates
- DNS filtering for malicious domains
- Web interface for management and statistics
- Primary/secondary Pi-hole replicas synchronized by Nebula Sync
- DNS failover via separate K3s ServiceLB pools
- Comprehensive logging and monitoring

## Configuration

### DNS Servers
Pi-hole uses strict primary/secondary ordering:
1. **Unbound**: `unbound.dns.svc.cluster.local:5053`, full recursive IPv4 resolver with DNSSEC validation
2. **Router**: `192.168.88.1`, used when Unbound is unavailable

### Firebog blocklists

Selected two green/ticked lists per category are configured on the primary and synced to the secondary by Nebula Sync:

- Suspicious: [KADhosts](https://raw.githubusercontent.com/PolishFiltersTeam/KADhosts/master/KADhosts.txt), [WaLLy3K](https://v.firebog.net/hosts/static/w3kbl.txt)
- Advertising: [AdAway](https://adaway.org/hosts.txt), [AdGuard DNS](https://v.firebog.net/hosts/AdguardDNS.txt)
- Tracking/telemetry: [EasyPrivacy](https://v.firebog.net/hosts/Easyprivacy.txt), [FadeMind 2o7Net](https://raw.githubusercontent.com/FadeMind/hosts.extras/master/add.2o7Net/hosts)
- Malicious: [DandelionSprout Anti-Malware](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/Alternate%20versions%20Anti-Malware%20List/AntiMalwareHosts.txt), [Phishing Army](https://phishing.army/download/phishing_army_blocklist_extended.txt)

### Storage
- **Config**: `/mnt/storage/pihole/` (NFS persistent storage)
- **Logs**: Managed with automatic rotation and cleanup
- **Database**: Pi-hole FTL database for query logging

## Deployment

The Pi-hole deployment consists of:

### ConfigMaps
- `unbound-config`: Unbound recursive resolver configuration
- `pihole-config`: Main Pi-hole configuration
- `pihole-custom-dnsmasq`: Custom dnsmasq settings for Kubernetes
- `pihole-logging-config`: Log rotation and cleanup scripts

### Services
- **Primary DNS**: `192.168.88.167:53` (node01)
- **Secondary DNS**: `192.168.88.164:53` and `192.168.88.83:53` (same replica via nodes node02/node06)
- **Web UIs**: Primary NodePort 31080; secondary NodePort 31081

The MikroTik DHCP configuration advertises `.167`, `.164`, and `.83`; the latter two route to the secondary. DNS clients may query either server without honoring the listed order.

K3s ServiceLB pool labels were applied to preserve existing LoadBalancer services and pin these DNS endpoints. Reapply them if nodes are replaced; label all nodes before using pool labels so unpooled services remain eligible everywhere:

```sh
kubectl label nodes node01 node02 node03 node04 node05 node06 svccontroller.k3s.cattle.io/enablelb=true --overwrite
kubectl label node node01 svccontroller.k3s.cattle.io/lbpool=pihole-primary --overwrite
kubectl label nodes node02 node06 svccontroller.k3s.cattle.io/lbpool=pihole-secondary --overwrite
```

### CronJobs
- **Gravity Update**: Daily blocklist updates
- **Log Cleanup**: Regular log maintenance
- **Nebula Sync**: Initial full sync completed; repeats hourly from primary to secondary

## Access

- **Web Interface**: `http://192.168.88.167:31080/admin/`
- **Primary DNS**: `192.168.88.167:53`
- **Secondary DNS**: `192.168.88.164:53` and `192.168.88.83:53`

## Network Integration

Pi-hole is configured as the primary DNS server for:
- All cluster nodes (`/etc/resolv.conf`)
- DHCP clients (via router configuration)
- Kubernetes pods (via cluster DNS)

Unbound handles full recursive resolution and DNSSEC validation by contacting authoritative DNS servers directly. The router at `192.168.88.1` is used only as Pi-hole's secondary fallback.

## Deployment Steps

### Step 1: Create the Secret (Required)
```bash
kubectl create secret generic pihole-secret \
  --from-literal=WEBPASSWORD='your-secure-password-here' \
  --namespace=dns
```

### Step 2: Deploy through Argo CD

The `pihole` Argo CD Application watches `apps/pihole/`. Push manifest changes to `main` and Argo CD syncs them. For a fresh cluster, register the Application with:

```sh
kubectl apply -f apps/argocd/pihole-application.yaml
```

The Nebula Sync Secret is created separately and is never stored in Git; see [Nebula Sync setup](../nebula-sync/README.md).

### Step 3: Verify Deployment
```bash
kubectl get pods -n dns
kubectl get services -n dns
```

## Testing

Run these from the Pi-hole pod. First check direct DNS egress to an authoritative root server; this bypasses both Pi-hole and the router fallback:

```bash
kubectl exec -n dns deployment/pihole -- dig @198.41.0.4 . NS +short +time=3 +tries=1
kubectl exec -n dns deployment/pihole -- dig +tcp @198.41.0.4 . NS +short +time=3 +tries=1
```

Both should return root nameservers. `198.41.0.4` is a root server, so a “recursion requested but not available” warning is normal.

Test Unbound directly, bypassing Pi-hole:

```bash
kubectl exec -n dns deployment/pihole -- \
  dig @unbound.dns.svc.cluster.local -p 5053 example.com A +dnssec
kubectl exec -n dns deployment/pihole -- \
  dig @unbound.dns.svc.cluster.local -p 5053 dnssec-failed.org A +dnssec
```

Expect `NOERROR` with the `ad` flag for `example.com`, and `SERVFAIL` for the intentionally invalid DNSSEC domain `dnssec-failed.org`.

Finally test through Pi-hole:

```bash
kubectl exec -n dns deployment/pihole -- dig @127.0.0.1 example.com A
kubectl exec -n dns deployment/pihole -- dig @127.0.0.1 dnssec-failed.org A +dnssec
```

Expect a normal answer and `SERVFAIL`, respectively. For an uncached query, the Pi-hole Query Log should show `unbound.dns.svc.cluster.local#5053` as the upstream. The router at `192.168.88.1` is only a fallback, so successful Pi-hole resolution alone does not prove Unbound is healthy.

Test ad blocking separately:

```bash
kubectl exec -n dns deployment/pihole -- dig @127.0.0.1 doubleclick.net +short
```

## Maintenance

```bash
# Restart primary or secondary Pi-hole
kubectl rollout restart deployment/pihole -n dns
kubectl rollout restart deployment/pihole-secondary -n dns

# Update blocklists manually
kubectl create job --from=cronjob/pihole-gravity-update manual-gravity-update -n dns

# Check logs
kubectl logs -n dns deployment/pihole
```
