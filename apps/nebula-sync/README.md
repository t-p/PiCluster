# Nebula Sync

Nebula Sync copies Pi-hole v6 configuration and Gravity data from the primary Pi-hole to the secondary. It performs an initial full sync at startup and then syncs hourly.

## Credentials and deployment

Create a separate Pi-hole API application password on each instance. The replica has `webserver.api.app_sudo` enabled for Nebula Sync. Do not put either password in Git or paste them into chat.

The Pi-hole web services are available inside the cluster as:

- Primary: `http://pihole-web.dns.svc.cluster.local`
- Secondary: `http://pihole-web-secondary.dns.svc.cluster.local`

Keep the SSH tunnel to the Kubernetes API open on `127.0.0.1:16443`, then run the setup wizard. It prompts for both passwords without echoing them, creates the Kubernetes Secret `nebula-sync-secret`, and registers the Argo CD Application. Passwords are held in a temporary mode-600 file that is deleted after the Secret is created; no password is written to Git.

```sh
bash apps/nebula-sync/setup-secret.sh
```

Nebula Sync runs with `FULL_SYNC=true` and `RUN_GRAVITY=true`. Treat the primary as the source of truth; changes made only on the secondary will be overwritten at the next sync.

## DNS ServiceLB pools

The LAN DNS cutover is separate from Nebula Sync. It will use K3s ServiceLB pools so `192.168.88.167` remains the primary endpoint and `192.168.88.164`/`192.168.88.83` are secondary endpoints. Do not enable the pools until Nebula Sync has completed a successful initial sync.
