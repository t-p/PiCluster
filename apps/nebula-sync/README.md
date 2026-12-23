# Nebula Sync

Nebula Sync copies Pi-hole v6 configuration and Gravity data from the primary Pi-hole to the secondary. It performs an initial full sync at startup and then syncs hourly.

## Credentials and deployment

Create a separate Pi-hole API application password on each instance. The replica has `webserver.api.app_sudo` enabled for Nebula Sync. Do not put either password in Git or paste them into chat.

The Pi-hole web services are available inside the cluster as:

- Primary: `http://pihole-web.dns.svc.cluster.local`
- Secondary: `http://pihole-web-secondary.dns.svc.cluster.local`

Create the K8s Secret from a host with cluster access. This prompts for both passwords without echoing them and deletes its temporary file afterward:

```sh
umask 077
secret_file="$(mktemp)"
read -rsp 'Primary Pi-hole API app password: ' primary_password; echo
read -rsp 'Secondary Pi-hole API app password: ' secondary_password; echo
printf 'PRIMARY=http://pihole-web.dns.svc.cluster.local|%s\nREPLICAS=http://pihole-web-secondary.dns.svc.cluster.local|%s\n' \
  "$primary_password" "$secondary_password" > "$secret_file"
kubectl create secret generic nebula-sync-secret -n dns \
  --from-env-file="$secret_file"
rm -f "$secret_file"
unset primary_password secondary_password
```

Then register the Argo CD Application:

```sh
kubectl apply -f apps/argocd/nebula-sync-application.yaml
```

Do not commit the Secret or share either password.

Nebula Sync runs with `FULL_SYNC=true` and `RUN_GRAVITY=true`. Treat the primary as the source of truth; changes made only on the secondary will be overwritten at the next sync.

## DNS ServiceLB pools

The LAN DNS cutover is separate from Nebula Sync. It will use K3s ServiceLB pools so `192.168.88.167` remains the primary endpoint and `192.168.88.164`/`192.168.88.83` are secondary endpoints. Do not enable the pools until Nebula Sync has completed a successful initial sync.
