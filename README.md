# bastion

[日本語](README.ja.md)

## Overview

A Docker Compose setup for connecting a remote client to networks reachable from the server host through Cloudflare Tunnel and Cloudflare Access. It uses `sing-box` (VLESS over WebSocket) as the proxy.

```text
Client (sing-box, all traffic captured with TUN)
  │  TLS + ECH (port 443), WebSocket + CF-Access-Client-Id / CF-Access-Client-Secret
  ▼
Cloudflare (Cloudflare Access: Service Auth policy)
  │  Cloudflare Tunnel
  ▼
cloudflared (network_mode: host, verifies Access JWT)
  │  http://127.0.0.1:10080
  ▼
sing-box (network_mode: host, VLESS over WebSocket inbound -> direct outbound)
  │
  ▼
Networks reachable from the host (LAN, host VPN interfaces, internet)
```

- The client captures all device traffic via TUN and forwards it to the bastion.
- The client rejects QUIC. UDP is carried over TCP, so TCP (HTTP/2) is faster than QUIC.
- DNS queries from applications on the device are captured by the client and forwarded through the bastion to a DNS server reachable from the server host.
- `sing-box`'s own name resolution (resolving `cloudflare-ech.com` and fetching the ECH configuration) uses DoH. For direct connections, `sing-box` connects to the IP address `1.1.1.1`; when using an HTTP proxy, it sends a CONNECT request for the hostname `cloudflare-dns.com`.
- The destination and outer SNI are set to `cloudflare-ech.com`, and the tunnel hostname is included only in the ECH-encrypted inner SNI. When using an HTTP proxy, the client sends a CONNECT request for `cloudflare-ech.com`.
- Connections from the client to the host's own loopback (`127.0.0.1`, `::1`) are rejected, so that admin pages and APIs listening only on the host's `127.0.0.1` are not reachable from the client.
- Authentication uses a Cloudflare Access service token and a VLESS UUID. `cloudflared` verifies the Access JWT and does not forward requests to `sing-box` unless they have passed through Cloudflare Access.

## Files

| File | Content |
| --- | --- |
| [`compose.yml`](compose.yml) | `cloudflared` and `sing-box` containers |
| [`cloudflared.example.yml`](cloudflared.example.yml) | `cloudflared` configuration |
| [`sing-box.example.json`](sing-box.example.json) | `sing-box` server configuration |
| [`client.example.json`](client.example.json) | Client configuration |

The comments in each file (in Japanese) describe what values to set. `sing-box` supports `//` comments in configuration files.

## Requirements

- Linux host with Docker and Docker Compose v2
- A Cloudflare account with Cloudflare Zero Trust enabled, and a domain managed on Cloudflare
- The `cloudflared` CLI (for initial tunnel creation) and the [`cf`](https://developers.cloudflare.com/cf/) CLI (for Cloudflare Access setup)
- Client: `sing-box` 1.12 or later (with the CLI, administrator privileges to create the TUN interface)

## Cloudflare setup

Run step 1 on the server host, because the credentials JSON it creates is used when starting the server. `cloudflared tunnel login` prints a login URL, so on a host without a display you can open it in a browser on another device. Run the `cf` commands in steps 2 and later on any machine where you have logged in with `cf auth login`.

1. **Create the tunnel** (see [Create a locally-managed tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/create-local-tunnel/)):

   ```bash
   cloudflared tunnel login
   cloudflared tunnel create <TUNNEL_NAME>
   cloudflared tunnel route dns <TUNNEL_NAME> <HOSTNAME>
   ```

   Use any name for `<TUNNEL_NAME>`, and a subdomain of a domain managed on Cloudflare for `<HOSTNAME>`. Note the tunnel ID (`<TUNNEL_ID>`) printed by `tunnel create`. The credentials JSON is created at `~/.cloudflared/<TUNNEL_ID>.json`.

2. **Create a service token** (see [Service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/)):

   ```bash
   cf zero-trust access service-tokens create --name <TOKEN_NAME>
   ```

   Note `id` (`<SERVICE_TOKEN_ID>`), `client_id`, and `client_secret` in the output. `client_secret` is shown only at creation.

3. **Create a Service Auth policy that allows only the service token from step 2** (see [Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)):

   ```bash
   cf zero-trust access policies create --name <POLICY_NAME> --decision non_identity \
     --include '[{"service_token":{"token_id":"<SERVICE_TOKEN_ID>"}}]'
   ```

   The action must be **Service Auth** (`non_identity`), not **Allow**. **Allow** does not accept the service token and redirects to a login page. Note `id` (`<POLICY_ID>`) in the output.

4. **Create a self-hosted Access application for `<HOSTNAME>` with the policy from step 3** (see [Self-hosted applications](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)):

   ```bash
   cf zero-trust access applications create --body '{
     "type": "self_hosted",
     "name": "<APP_NAME>",
     "destinations": [{"type": "public", "uri": "<HOSTNAME>"}],
     "policies": ["<POLICY_ID>"]
   }'
   cf zero-trust organization get
   ```

   Note `aud` (the AUD tag) in the application output, and the team name `<TEAM_NAME>` in `auth_domain` (`<TEAM_NAME>.cloudflareaccess.com`) in the `organization get` output.

5. **Check that ECH is enabled** (enabled by default on Free zones; enabled when the output of `dig +short HTTPS <HOSTNAME> @1.1.1.1` contains `ech=`; see [ECH Protocol](https://developers.cloudflare.com/ssl/edge-certificates/ech/)).

## Server configuration

1. **Copy `cloudflared.example.yml` and `sing-box.example.json`, and replace each `<...>` following the comments**:

   ```bash
   cp cloudflared.example.yml cloudflared.yml
   cp sing-box.example.json sing-box.json
   ```

2. **Choose the `cloudflared` protocol**: the default is QUIC. On CPUs without AES instructions (such as the Raspberry Pi 4), QUIC packet reception is bounded by a single core and uploads become slow ([cloudflare/cloudflared#895](https://github.com/cloudflare/cloudflared/issues/895)). In that case, add `--protocol http2` to `cloudflared`'s `command` in `compose.yml`.

   ```yaml
   command: tunnel --no-autoupdate --protocol http2 --config /etc/cloudflared/config.yml run
   ```

## Starting the server

Secrets are passed to Docker Compose from environment variables. You can also pass values encrypted with SOPS or a similar tool if needed.

```bash
export CLOUDFLARED_CREDENTIALS="$(cat ~/.cloudflared/<TUNNEL_ID>.json)"
export SING_BOX_CONFIG="$(cat sing-box.json)"
docker compose up -d
docker logs cloudflared  # connected when it shows Registered tunnel connection
```

### Updating the containers

When recreating the containers (after updating `compose.yml` or the images, or after `docker compose down`), pass the same environment variables again before running `docker compose up -d`.

## Client setup and start

1. **Copy `client.example.json` and replace each `<...>` following the comments**:

   ```bash
   cp client.example.json client.json
   ```

2. **Get `sing-box`** (see [Clients](https://sing-box.sagernet.org/clients/), [Package Manager](https://sing-box.sagernet.org/installation/package-manager/)):

   | Device | What to use | Where to get it |
   | --- | --- | --- |
   | Android | sing-box for Android | Google Play, F-Droid, GitHub Releases |
   | iPhone, iPad | sing-box for Apple platforms | App Store |
   | Mac | sing-box for Apple platforms or the CLI | `brew install sfm`, GitHub Releases |
   | Windows, Linux | sing-box for Desktop or the CLI | GitHub Releases, package managers |

   In the apps, import `client.json` as a local profile. sing-box for Desktop runs as a system service.

3. **When using an HTTP proxy, turn off the OS proxy settings.**

4. **Start the client**: in the apps, select the imported profile and start it. With the CLI, check the configuration file, then start `sing-box` with administrator privileges to create the TUN interface:

   ```bash
   sing-box check -c client.json
   # Linux
   sudo sing-box run -c client.json
   # macOS
   sudo sh sing-box-macos.sh client.json
   # Windows (from a terminal run as administrator)
   sing-box run -c client.json
   ```

   <details>
   <summary><code>sing-box-macos.sh</code> for macOS</summary>

   On macOS, while TUN is running, `sing-box`'s own connections fail with `network is unreachable` unless a default route scoped to the physical interface exists. Save the following script as `sing-box-macos.sh` and run it; it adds this default route, starts `sing-box`, and deletes the route on exit.

   ```sh
   #!/bin/sh
   # Usage: sudo sh sing-box-macos.sh client.json
   set -eu
   cfg=${1:?usage: sudo $0 client.json}
   state=$(mktemp)

   # Print "interface gateway" of the physical interface's default route, or nothing if there is none
   # Not route get default, which can return the utun route while TUN is running
   current() { netstat -rn -f inet | awk '$1=="default" && $3 !~ /I/ && $4 !~ /^utun/ && $2 ~ /^[0-9.]+$/ {print $4, $2; exit}'; }
   # Whether a default route scoped to the interface exists
   has_scoped() { netstat -rn -f inet | awk -v i="$1" -v g="$2" '$1=="default" && $2==g && $3 ~ /I/ && $4==i {f=1} END{exit !f}'; }

   apply() {
     set -- $(current)
     [ $# -eq 2 ] || return 0
     if [ "$(cat "$state")" != "$1 $2" ] || ! has_scoped "$1" "$2"; then
       remove
       route -n add -ifscope "$1" default "$2" || route -n change -ifscope "$1" default "$2"
       echo "$1 $2" > "$state"
       echo "sing-box-macos.sh: scoped default via $2 on $1"
     fi
   }
   remove() {
     [ -s "$state" ] || return 0
     set -- $(cat "$state")
     route -n delete -ifscope "$1" default "$2" || true
     : > "$state"
   }

   apply
   # The interface and gateway change when switching networks, so check every 5 seconds and add the route again
   ( while sleep 5; do apply || echo "sing-box-macos.sh: failed to apply scoped default" >&2; done ) &
   watcher=$!
   cleanup() { kill "$watcher" 2>/dev/null || true; remove; rm -f "$state"; }
   trap cleanup EXIT
   trap 'exit 130' INT TERM
   sing-box run -c "$cfg"
   ```

   </details>

## License

[MIT](LICENSE)
