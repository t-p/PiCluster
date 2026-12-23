# Pi-hole DNS Ad Blocker

Pi-hole provides network-wide DNS ad blocking and filtering for the entire cluster. It acts as a DNS server that blocks ads, trackers, and malicious domains at the DNS level.

## Architecture

Pi-hole has a primary deployment on `node02` and a secondary deployment on `node04`, each with its own NFS-backed configuration volume. Both use:
- **Primary upstream**: Internal Unbound recursive resolver (`unbound.dns.svc.cluster.local:5053`)
- **Fallback upstream**: Router DNS (`192.168.88.1`)
- **DNSSEC**: Validated by Unbound during recursive resolution

Normal queries use Unbound. The router is a secondary availability fallback. The secondary instance is deployed and available on NodePort `31081`, but Nebula Sync and the separate DNS ServiceLB pools are not active yet; until that cutover, LAN DNS still reaches the existing primary through the current LoadBalancer.

## Features

- Network-wide ad blocking at DNS level
- Custom blocklists with automatic updates
- DNS filtering for malicious domains
- Web interface for management and statistics
- Primary and secondary Pi-hole instances; DNS failover cutover is pending Nebula Sync setup
- Comprehensive logging and monitoring

## Configuration

### DNS Servers
Pi-hole uses strict primary/secondary ordering:
1. **Unbound**: `unbound.dns.svc.cluster.local:5053`, full recursive IPv4 resolver with DNSSEC validation
2. **Router**: `192.168.88.1`, used when Unbound is unavailable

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
- **LoadBalancer**: Current DNS service (port 53) is available on all cluster nodes and still targets the primary only. The planned cutover will assign separate ServiceLB pools for primary (`192.168.88.167`) and secondary (`192.168.88.164`, `192.168.88.83`).
- **NodePort**: Primary web interface on port 31080; secondary web interface on port 31081

### CronJobs
- **Gravity Update**: Daily blocklist updates
- **Log Cleanup**: Regular log maintenance

## Access

- **Web Interface**: `http://192.168.88.167:31080/admin/`
- **DNS Service**: Available on all cluster node IPs (port 53)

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

### Step 2: Deploy Pi-hole
```bash
kubectl apply -f apps/pihole/01-namespace-and-storage.yaml
kubectl apply -f apps/pihole/04-configmaps.yaml
kubectl apply -f apps/pihole/06-unbound.yaml
kubectl apply -f apps/pihole/03-services.yaml
kubectl apply -f apps/pihole/02-deployment.yaml
kubectl apply -f apps/pihole/05-cronjob.yaml
kubectl apply -f apps/pihole/07-secondary.yaml
```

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
