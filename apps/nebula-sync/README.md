# Nebula Sync

Nebula Sync copies Pi-hole v6 configuration and Gravity data from the primary Pi-hole to the secondary. It runs an initial full sync at startup and repeats hourly.

## Credentials and deployment

Create a separate Pi-hole API application password on each instance. The replica has `webserver.api.app_sudo` enabled for Nebula Sync. Do not put either password in Git.

The Pi-hole web services are reachable inside the cluster as:

- Primary: `http://pihole-web.dns.svc.cluster.local`
- Secondary: `http://pihole-web-secondary.dns.svc.cluster.local`

Create the Secret in namespace `dns`, substituting the two app passwords locally:

```sh
umask 077
secret_file="$(mktemp)"
read -rsp 'Primary Pi-hole API app password: ' primary_password; echo
read -rsp 'Secondary Pi-hole API app password: ' secondary_password; echo
printf 'PRIMARY=http://pihole-web.dns.svc.cluster.local|%s\nREPLICAS=http://pihole-web-secondary.dns.svc.cluster.local|%s\n' \
  "$primary_password" "$secondary_password" > "$secret_file"
kubectl create secret generic nebula-sync-secret -n dns \
  --from-env-file="$secret_file" --dry-run=client -o yaml | kubectl apply -f -
rm -f "$secret_file"
unset primary_password secondary_password
```

Do not paste the passwords into the shell command itself or commit the Secret. Once the Secret exists, register the Argo CD Application:

```sh
kubectl apply -f apps/argocd/nebula-sync-application.yaml
```

Nebula Sync runs `FULL_SYNC=true` and `RUN_GRAVITY=true` on an hourly schedule. Treat the primary as the source of truth; changes made only on the secondary will be overwritten on the next sync.

## Pi-hole API credentials

Pi-hole v6 API app passwords are created in each Pi-hole web UI under **Settings → Webserver and API**. The secondary deployment sets `webserver.api.app_sudo=true`, as required for Nebula Sync to import configuration.

## DNS ServiceLB pools

The LAN DNS cutover is separate from Nebula Sync. It uses K3s ServiceLB pools so `192.168.88.167` remains the primary endpoint and `192.168.88.164`/`192.168.88.83` are secondary endpoints. Do not enable the pools until Nebula Sync has completed a successful initial sync.
