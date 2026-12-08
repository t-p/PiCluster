# Home Assistant, Matter Server, and OpenThread Border Router

This app runs Home Assistant Container, Matter.js Server, and OTBR on `node06` using host networking. It is not HAOS: there is no Supervisor or add-on store. Matter and OTBR run as separate containers.

## Before syncing

1. Reserve `192.168.88.105` for the SMLIGHT adapter in DHCP. This address was discovered as `SLZB-06MU.local` on the LAN; update `RCP_HOST` in `04-openthread-border-router.yaml` if it changes.
2. Stop any Zigbee2MQTT/ZHA client using this adapter. In the SMLIGHT UI, select **Thread to remote OTBR** and set the radio baud rate to `460800`. This changes the single radio from Zigbee to Thread. The cluster runs OTBR; do not enable the adapter's on-device OTBR mode.
3. On `node06`, persist the IPv6 routing settings OTBR needs:

   ```sh
   sudo tee /etc/sysctl.d/60-otbr.conf <<'EOF'
   net.ipv6.conf.all.forwarding = 1
   net.ipv6.conf.eth0.accept_ra = 2
   net.ipv6.conf.eth0.accept_ra_rt_info_max_plen = 64
   net.ipv6.conf.eth0.accept_ra_from_local = 1
   EOF
   sudo sysctl --system
   ```

   This turns `node06` into an IPv6 router for the Thread mesh and preserves router-advertisement handling on `eth0`. Matter needs IPv6 and link-local multicast on the LAN. Avoid VLANs or multicast filtering between the phone, `node06`, and the adapter.

## Deploy

The Argo CD Application is already registered. Push changes to `main` and Argo CD will sync them. To render the manifests locally:

```sh
kubectl kustomize apps/home-assistant
```

Home Assistant is available on the LAN at `http://192.168.88.83:8123`. The Cloudflare Tunnel publishes it at `https://ha.pfeiffer.pw` for remote access; the iOS Companion app should use that as its external URL. This hostname is intentionally not Cloudflare Access-gated because the native app needs direct API/WebSocket access. Home Assistant's own account authentication protects it; enable MFA on the account.

## Configure Home Assistant

1. Complete the initial setup.
2. Add the **Matter** integration and choose the external Matter Server at `ws://127.0.0.1:5580/ws`.
3. Add **OpenThread Border Router** at `http://127.0.0.1:8081`, then add/configure the **Thread** integration. In Settings → Connectivity → Thread, create or select the Home Assistant Thread network and make it preferred. This forms the network; before that, `ot-ctl state` reports `disabled`.
4. Pair LILJEBAGGE from the Home Assistant Companion app using its Matter QR code. Enable Bluetooth on the phone and sync Thread credentials in the app if prompted.

The host-network pods are pinned to `node06`: this lets Matter use LAN IPv6/mDNS and lets HA reach the loopback-bound Matter and OTBR APIs. The OTBR REST API is unauthenticated and intentionally bound to loopback.

## Reverse proxy

The tunnel reaches Home Assistant through the node's LAN IP. `configuration.yaml` trusts the Pod CIDRs of nodes where the cloudflared Deployment may run, so HA accepts its forwarded client-IP headers. Keep those CIDRs aligned if cloudflared scheduling or node Pod CIDRs change.

## Code-managed Home Assistant YAML

Edit `config/configuration.yaml`, `config/automations.yaml`, `config/scripts.yaml`, and `config/scenes.yaml` in this directory, then push to `main`. Kustomize generates a content-hashed ConfigMap, so Argo CD rolls out Home Assistant with the new files. The mounted files are read-only; make these edits in Git, not in Home Assistant’s YAML editor.

The `/config` PVC still holds UI-managed state, including `.storage`, `secrets.yaml`, and the recorder database. Those stay on NFS and must not be committed. Use `!secret` references in Git-managed YAML for values kept in the PVC’s `secrets.yaml`.

## Limitations

- Matter Server in a standalone container is not the officially supported HAOS setup; Matter.js documents this as a self-managed deployment. Host networking and host IPv6 are required.
- OTBR uses the community `bnutzer/otbr-tcp` image because the SMLIGHT RCP is reached over TCP. OTBR upstream warns that serial-over-TCP can be less reliable than a directly attached radio. Keep the adapter on wired Ethernet with a stable DHCP reservation.
- Matter fabric data and the Thread dataset are persistent on NFS PVCs. Back them up; losing Matter fabric state can require recommissioning devices.
