# bastion

[日本語](README.ja.md)

## Overview

A Docker Compose setup that lets a remote client enter the host's network through Cloudflare Tunnel and Cloudflare Access, using `sing-box` (VLESS over WebSocket).

```text
Client
  │  TLS (port 443), WebSocket + CF-Access-Client-Id / CF-Access-Client-Secret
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

- Both containers use `network_mode: host` so `sing-box` listens only on `127.0.0.1:10080` (reachable from `cloudflared` without publishing host ports) and forwards outbound traffic directly over the host's routes (LAN, VPN interfaces, and the internet).
- `cloudflared` checks the Cloudflare Access JWT on the ingress rule (`originRequest.access.required: true`), so requests without a valid Access JWT are not forwarded to `sing-box`.
- `sing-box` uses VLESS (which adds no extra encryption layer) because both the client-to-Cloudflare edge and Cloudflare edge-to-`cloudflared` segments are encrypted with TLS, and Cloudflare Tunnel assumes Cloudflare terminates TLS. Authentication is performed by both the Cloudflare Access service token and the VLESS UUID.
- The tunnel credentials JSON and the `sing-box` configuration (which contains the VLESS UUID) are passed as Docker Compose secrets sourced from environment variables (`CLOUDFLARED_CREDENTIALS` and `SING_BOX_CONFIG`). Docker Compose writes them into `/run/secrets/` when creating the containers ([Use secrets in Compose](https://docs.docker.com/compose/how-tos/use-secrets/)), so plaintext secret files do not need to be stored in the project directory.

## Requirements

- Linux host with Docker and Docker Compose v2 (required for `secrets.<name>.environment` and `network_mode: host`)
- A Cloudflare account with Cloudflare Zero Trust enabled
- A domain managed on Cloudflare
- The `cloudflared` CLI for one-time tunnel creation and DNS routing

## Cloudflare setup

1. **Create a tunnel and its credentials JSON** using a local configuration file (`cloudflared.yml`) following [Create a locally-managed tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/create-local-tunnel/):

   ```bash
   cloudflared tunnel login
   cloudflared tunnel create <TUNNEL_NAME>
   ```

   Record the tunnel UUID (`<TUNNEL_ID>`) and the path to the generated credentials JSON file (`~/.cloudflared/<TUNNEL_ID>.json`).

2. **Route a hostname to the tunnel**:

   ```bash
   cloudflared tunnel route dns <TUNNEL_NAME> <HOSTNAME>
   ```

   This creates a CNAME record pointing `<HOSTNAME>` to `<TUNNEL_ID>.cfargotunnel.com`.

3. **Create a Cloudflare Access service token** following [Service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/). Save the generated Client ID (`<CF_ACCESS_CLIENT_ID>`) and Client Secret (`<CF_ACCESS_CLIENT_SECRET>`) for client configuration.

4. **Create a self-hosted Access application** for `<HOSTNAME>` following [Self-hosted applications](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/), and attach a policy whose action is **Service Auth** that includes the service token created in step 3 (see [Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)).

   The action must be **Service Auth**, not **Allow**. An **Allow** policy targets interactive user logins via an identity provider and sends the client to a login page instead of accepting the service token headers.

5. **Get the AUD tag and team name**:
   - Obtain the **Application Audience (AUD) tag** (`<ACCESS_APPLICATION_AUD_TAG>`) for the Access application (see [Validate JWTs](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/)).
   - Note your Cloudflare Zero Trust **team name** (`<TEAM_NAME>`, the subdomain prefix of `<TEAM_NAME>.cloudflareaccess.com`).

## Configuration files

1. **Create `cloudflared.yml`** from `cloudflared.yml.example`:

   ```bash
   cp cloudflared.yml.example cloudflared.yml
   ```

   Replace each `<...>` placeholder in `cloudflared.yml`:
   - `<TUNNEL_ID>`: Tunnel UUID from step 1 of Cloudflare setup
   - `<HOSTNAME>`: Hostname routed to the tunnel
   - `<TEAM_NAME>`: Cloudflare Zero Trust team name (`<TEAM_NAME>.cloudflareaccess.com` prefix)
   - `<ACCESS_APPLICATION_AUD_TAG>`: Application Audience (AUD) tag of the Access application

   `cloudflared.yml.example` forwards traffic to `service: http://127.0.0.1:10080`. If you change the port, use the same port for `listen_port` in the `sing-box` server configuration below. See [Origin parameters](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/origin-configuration/) for `originRequest.access` details.

2. **Create the `sing-box` server configuration file** (for example `sing-box.json`, stored outside the repository if kept in plaintext):

   ```json
   {
     "log": {
       "level": "info",
       "timestamp": true
     },
     "inbounds": [
       {
         "type": "vless",
         "tag": "vless-in",
         "listen": "127.0.0.1",
         "listen_port": 10080,
         "users": [
           {
             "uuid": "<VLESS_UUID>"
           }
         ],
         "transport": {
           "type": "ws",
           "path": "/<RANDOM_PATH>"
         }
       }
     ],
     "outbounds": [
       {
         "type": "direct",
         "tag": "direct"
       }
     ]
   }
   ```

   Fields to configure:
   - `log`: Sets the log level (`info`) and prepends timestamps (`timestamp: true`) ([Log](https://sing-box.sagernet.org/configuration/log/)).
   - `inbounds[].listen`: Must be `127.0.0.1` so `sing-box` binds only to loopback and is not exposed on external host interfaces under `network_mode: host`.
   - `inbounds[].listen_port`: Must match the port in `cloudflared.yml` (`service: http://127.0.0.1:<port>`).
   - `inbounds[].users[].uuid`: A UUID v4 generated with `uuidgen`. Use the same UUID on the client.
   - `inbounds[].transport`: Uses `"type": "ws"` (WebSocket) with a non-guessable `path` such as `/<RANDOM_PATH>` (for example generated with `openssl rand -hex 16`). Using a non-guessable path instead of a fixed path like `/ws` avoids exposing a predictable WebSocket endpoint if Access rules are ever misconfigured.
   - `inbounds[].multiplex` (optional): Add `"multiplex": { "enabled": true }` to the inbound object to accept multiplexed connections ([Multiplex](https://sing-box.sagernet.org/configuration/shared/multiplex/)). Inbound multiplex is disabled by default; if you use multiplex, enable `multiplex` on both the server inbound and the client outbound.
   - `outbounds`: Uses a `direct` outbound to forward traffic over the host's routing table. When `route` is omitted, `sing-box` sends all traffic to the first outbound (`direct`).

   Reference documentation: [Log](https://sing-box.sagernet.org/configuration/log/), [VLESS inbound](https://sing-box.sagernet.org/configuration/inbound/vless/), [V2Ray Transport](https://sing-box.sagernet.org/configuration/shared/v2ray-transport/), [Multiplex](https://sing-box.sagernet.org/configuration/shared/multiplex/), [Direct outbound](https://sing-box.sagernet.org/configuration/outbound/direct/).

## Starting

1. **Export both secrets in the same shell** that will run `docker compose up -d` (if they are not exported in that shell, Docker Compose creates empty secret files):

   ```bash
   export CLOUDFLARED_CREDENTIALS="$(cat ~/.cloudflared/<TUNNEL_ID>.json)"
   export SING_BOX_CONFIG="$(cat /path/to/sing-box.json)"
   ```

2. **Start the containers** from the directory containing `compose.yml`:

   ```bash
   docker compose up -d
   ```

3. **Verify tunnel registration**:

   ```bash
   docker logs cloudflared
   ```

   Look for `Registered tunnel connection` entries in the output (`cloudflared` registers multiple connections to Cloudflare's network by default). You can also run `docker logs sing-box` to verify `sing-box` started cleanly.

### Passing the secrets with SOPS

Instead of exporting secrets from plaintext files on disk, you can store them encrypted with [SOPS](https://github.com/getsops/sops) and [age](https://github.com/FiloSottile/age), and inject them into `docker compose` at runtime.

1. **Generate an `age` key pair** and save it at SOPS's default key path on Linux (`$XDG_CONFIG_HOME/sops/age/keys.txt`, or `~/.config/sops/age/keys.txt` when `XDG_CONFIG_HOME` is unset):

   ```bash
   mkdir -p ~/.config/sops/age
   age-keygen -o ~/.config/sops/age/keys.txt
   chmod 600 ~/.config/sops/age/keys.txt
   ```

   Note the printed public key (`age1...`). You can print it again later with `age-keygen -y ~/.config/sops/age/keys.txt`. If you store the key file at another path, set `SOPS_AGE_KEY_FILE` to that path so SOPS can find it.

2. **Create `.sops.yaml`** in the project directory with a creation rule referencing the `age` public key:

   ```yaml
   creation_rules:
     - path_regex: secrets\.sops\.yaml$
       age: <AGE_PUBLIC_KEY>
   ```

3. **Create and encrypt `secrets.sops.yaml`** with `CLOUDFLARED_CREDENTIALS` and `SING_BOX_CONFIG`. Because both values are multi-line JSON and `sops exec-env` requires flat top-level scalar values, use YAML block scalars (`|`):

   ```yaml
   CLOUDFLARED_CREDENTIALS: |
     {
       "AccountTag": "<ACCOUNT_TAG>",
       "TunnelSecret": "<TUNNEL_SECRET>",
       "TunnelID": "<TUNNEL_ID>"
     }
   SING_BOX_CONFIG: |
     {
       "log": {
         "level": "info",
         "timestamp": true
       },
       "inbounds": [
         {
           "type": "vless",
           "tag": "vless-in",
           "listen": "127.0.0.1",
           "listen_port": 10080,
           "users": [
             {
               "uuid": "<VLESS_UUID>"
             }
           ],
           "transport": {
             "type": "ws",
             "path": "/<RANDOM_PATH>"
           }
         }
       ],
       "outbounds": [
         {
           "type": "direct",
           "tag": "direct"
         }
       ]
     }
   ```

   Write that content to `secrets.sops.yaml` and encrypt it in place:

   ```bash
   sops encrypt -i secrets.sops.yaml
   ```

   You can also create or update `secrets.sops.yaml` directly in `$EDITOR` with `sops edit secrets.sops.yaml` (SOPS applies `.sops.yaml` and re-encrypts the file on save). Once encrypted, remove any temporary plaintext `sing-box.json` if you no longer need it.

4. **Start the stack with `sops exec-env`**:

   ```bash
   sops exec-env secrets.sops.yaml 'docker compose up -d'
   ```

   `sops exec-env` decrypts `secrets.sops.yaml` in memory and passes `CLOUDFLARED_CREDENTIALS` and `SING_BOX_CONFIG` as environment variables to `docker compose up -d`.

## Client configuration

Configure the client outbound with:

- The same VLESS `uuid` (`<VLESS_UUID>`)
- The same WebSocket `path` (`/<RANDOM_PATH>`)
- TLS enabled with `server_name` set to `<HOSTNAME>` on port `443`
- Access service token headers (`CF-Access-Client-Id` and `CF-Access-Client-Secret`) and `Host: <HOSTNAME>` on the WebSocket handshake
- `multiplex` matching the server (enable `multiplex` on the client outbound only when `multiplex.enabled: true` is configured on the server inbound)

### 1. Create a `sing-box` client configuration file

Save a minimal client configuration (for example `client.json`) that listens on a local `mixed` (HTTP and SOCKS5) proxy port, routes only the networks reachable through the bastion host to the `bastion` outbound, and sends all other traffic directly:

```json
{
  "log": {
    "level": "info",
    "timestamp": true
  },
  "inbounds": [
    {
      "type": "mixed",
      "tag": "mixed-in",
      "listen": "127.0.0.1",
      "listen_port": 1080
    }
  ],
  "outbounds": [
    {
      "type": "vless",
      "tag": "bastion",
      "server": "<HOSTNAME>",
      "server_port": 443,
      "uuid": "<VLESS_UUID>",
      "tls": {
        "enabled": true,
        "server_name": "<HOSTNAME>"
      },
      "transport": {
        "type": "ws",
        "path": "/<RANDOM_PATH>",
        "headers": {
          "Host": "<HOSTNAME>",
          "CF-Access-Client-Id": "<CF_ACCESS_CLIENT_ID>",
          "CF-Access-Client-Secret": "<CF_ACCESS_CLIENT_SECRET>"
        }
      }
    },
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "rules": [
      {
        "domain_suffix": [
          "<REMOTE_DOMAIN_SUFFIX>"
        ],
        "ip_cidr": [
          "<REMOTE_NETWORK_CIDR>"
        ],
        "action": "route",
        "outbound": "bastion"
      }
    ],
    "final": "direct"
  }
}
```

Fields to configure:

- `log`: Sets the log level (`info`) and prepends timestamps (`timestamp: true`).
- `inbounds[0]` (`mixed`): Listens on `127.0.0.1:1080` and accepts both HTTP and SOCKS5 proxy connections on the same port. You can set `listen_port` to any unused local port independently of the server's `listen_port` (`10080`).
- `outbounds[0]` (`vless`, tag `bastion`): Connects to the bastion over TLS and WebSocket with the Access service token headers. If `multiplex.enabled: true` is set on the server inbound, add `"multiplex": { "enabled": true }` to this outbound as well.
- `outbounds[1]` (`direct`, tag `direct`): Sends non-matching traffic directly without going through the bastion.
- `route`: Sends destinations that match `domain_suffix` (`<REMOTE_DOMAIN_SUFFIX>`, such as the domain of the host's LAN) or `ip_cidr` (`<REMOTE_NETWORK_CIDR>`, such as the host's LAN `192.168.1.0/24`) to `outbound: "bastion"` with `action: "route"`; a rule matches when either condition matches. All other destinations go directly via `final: "direct"`. `domain_suffix` is needed because applications usually pass host names, not IP addresses, to the proxy; such names are resolved on the bastion host, so names that only the host's network can resolve also work. Add more entries to the arrays if needed.

### 2. Start the client

Install `sing-box` on the client machine (see [Package Manager](https://sing-box.sagernet.org/installation/package-manager/)) and start it with the configuration file:

```bash
sing-box run -c client.json
```

Keep this process running while you use the proxy (or run it as a service with your OS service manager).

### 3. Configure applications or the OS to use the proxy

Set the proxy address in each application or in the OS proxy settings to the local `mixed` inbound:

- **HTTP proxy**: `127.0.0.1:1080`
- **SOCKS5 proxy**: `127.0.0.1:1080`

Replace `1080` if you changed `inbounds[].listen_port`. You can apply this per application (for example in an application's proxy setting or via `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` environment variables) or through the OS proxy setting.

Reference documentation: [Configuration](https://sing-box.sagernet.org/configuration/), [Log](https://sing-box.sagernet.org/configuration/log/), [Mixed inbound](https://sing-box.sagernet.org/configuration/inbound/mixed/), [Listen Fields](https://sing-box.sagernet.org/configuration/shared/listen/), [VLESS outbound](https://sing-box.sagernet.org/configuration/outbound/vless/), [Direct outbound](https://sing-box.sagernet.org/configuration/outbound/direct/), [TLS](https://sing-box.sagernet.org/configuration/shared/tls/), [V2Ray Transport](https://sing-box.sagernet.org/configuration/shared/v2ray-transport/), [Multiplex](https://sing-box.sagernet.org/configuration/shared/multiplex/), [Route](https://sing-box.sagernet.org/configuration/route/), [Route Rule](https://sing-box.sagernet.org/configuration/route/rule/), [Route Rule Action](https://sing-box.sagernet.org/configuration/route/rule_action/).

## Values that must match

| Value | `cloudflared.yml` | Access application | `sing-box` server | `sing-box` client |
| --- | --- | --- | --- | --- |
| `<HOSTNAME>` | `ingress[].hostname` | Application domain (and DNS CNAME via `cloudflared tunnel route dns`) | — | `outbounds[].server`, `outbounds[].tls.server_name`, `outbounds[].transport.headers.Host` |
| `<TUNNEL_ID>` | `tunnel` (must also match `TunnelID` in `CLOUDFLARED_CREDENTIALS`) | — | — | — |
| `<TEAM_NAME>` | `ingress[].originRequest.access.teamName` | Zero Trust team domain (`<TEAM_NAME>.cloudflareaccess.com`) | — | — |
| `<ACCESS_APPLICATION_AUD_TAG>` | `ingress[].originRequest.access.audTag` | Application Audience (AUD) tag | — | — |
| `<CF_ACCESS_CLIENT_ID>`, `<CF_ACCESS_CLIENT_SECRET>` | — | Service token included in a **Service Auth** policy | — | `outbounds[].transport.headers.CF-Access-Client-Id`, `outbounds[].transport.headers.CF-Access-Client-Secret` |
| Server local port (`10080`) | `ingress[].service` (`http://127.0.0.1:<port>`) | — | `inbounds[].listen_port` (with `listen: "127.0.0.1"`) | — |
| `<VLESS_UUID>` | — | — | `inbounds[].users[].uuid` | `outbounds[].uuid` |
| `/<RANDOM_PATH>` | — | — | `inbounds[].transport.path` | `outbounds[].transport.path` |
| `multiplex` (optional) | — | — | `inbounds[].multiplex.enabled` | `outbounds[].multiplex.enabled` |

## Switching `cloudflared` to HTTP/2 (optional)

By default, `cloudflared` connects to Cloudflare over QUIC. You can switch from QUIC to HTTP/2 over TLS by adding `--protocol http2` to `cloudflared`'s `command` in `compose.yml` (both protocols are encrypted):

```yaml
command: tunnel --no-autoupdate --protocol http2 --config /etc/cloudflared/config.yml run
```

Hosts with hardware AES instructions (such as x86 CPUs) may not see a difference, so keep the default QUIC setting unless throughput is low. On a Raspberry Pi 4 (Cortex-A72, without AES/PMULL instructions), 1 GiB transfers measured:

| Direction | QUIC (default) | `http2` |
| --- | --- | --- |
| Client → host (upload) | ~22–30 Mbps | ~100 Mbps |
| Host → client (download) | ~80 Mbps | ~110 Mbps |

During QUIC uploads, `cloudflared` CPU usage hit a ceiling of exactly 1 core (100%). Running 3 transfers in parallel still totaled ~30 Mbps because all traffic rode over a single QUIC connection, while UDP receive buffer overflows (`RcvbufErrors`) remained 0. Because `cloudflared`'s QUIC implementation (`quic-go`) handles packet reception for a connection in a single loop, throughput is bounded by single-core performance (see upstream issue [cloudflare/cloudflared#895](https://github.com/cloudflare/cloudflared/issues/895)).

## License

[MIT](LICENSE)
