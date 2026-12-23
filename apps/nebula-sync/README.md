# Nebula Sync

Nebula Sync copies Pi-hole v6 configuration and Gravity data from the primary Pi-hole to the secondary. It runs hourly as a Kubernetes CronJob. The setup step below runs the initial sync immediately.

## Credentials and deployment

Create a separate Pi-hole API app password on each instance under **Settings → Webserver and API**. The secondary has `webserver.api.app_sudo=true` enabled for Nebula Sync. Do not put either password in Git or paste them into chat.

Pi-hole web UIs:

- Primary: `http://192.168.88.167:31080/admin/`
- Secondary: `http://192.168.88.164:31081/admin/`

If you are away from home, forward those ports through your existing SSH tunnel to local ports 13180 and 13181. Keep the Kubernetes API tunnel on local port 16443 as well.

Create the Kubernetes Secret using a temporary mode-600 file, then register the Argo CD Application and start the initial sync:

```bash
umask 077
secret_file="$(mktemp)"
read -r -s -p 'Primary Pi-hole API app password: ' primary_password; printf '\n'
read -r -s -p 'Secondary Pi-hole API app password: ' secondary_password; printf '\n'
printf 'PRIMARY=http://pihole-web.dns.svc.cluster.local|%s\nREPLICAS=http://pihole-web-secondary.dns.svc.cluster.local|%s\n' \
  "$primary_password" "$secondary_password" > "$secret_file"

k() { kubectl --server=https://127.0.0.1:16443 --tls-server-name=192.168.88.126 "$@"; }
k -n dns create secret generic nebula-sync-secret \
  --from-env-file="$secret_file" --dry-run=client -o yaml | k apply -f -
rm -f "$secret_file"
unset primary_password secondary_password

k apply -f apps/argocd/nebula-sync-application.yaml
initial_job="nebula-sync-initial-$(date +%s)"
k -n dns create job "$initial_job" --from=cronjob/nebula-sync
k -n dns wait --for=condition=complete "job/$initial_job" --timeout=20m
k -n dns logs "job/$initial_job" --tail=50
```

Nebula Sync runs `FULL_SYNC=true` and `RUN_GRAVITY=true`. Treat the primary as the source of truth; changes made only on the secondary will be overwritten at the next sync.

## DNS ServiceLB cutover

The DNS cutover is active. The primary ServiceLB pool exposes Pi-hole at `192.168.88.167`; the secondary pool exposes its synced replica at `192.168.88.164` and `192.168.88.83`. The MikroTik DHCP DNS list already advertises these addresses. K3s node labels keep the primary and secondary DNS pools on separate nodes while leaving other ServiceLB services eligible across the cluster.

Pools are already enabled and were verified with DNS queries against all three addresses.
