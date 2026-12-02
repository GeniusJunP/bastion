# bastion

[English](README.md)

## 概要

Cloudflare Tunnel と Cloudflare Access を経由してリモートクライアントからホストのネットワークに入るための Docker Compose 構成です。プロキシ本体として `sing-box`（VLESS over WebSocket）を使用します。

```text
クライアント
  │  TLS (443/tcp), WebSocket + CF-Access-Client-Id / CF-Access-Client-Secret
  ▼
Cloudflare (Cloudflare Access: Service Auth ポリシー)
  │  Cloudflare Tunnel
  ▼
cloudflared (network_mode: host, Access JWT を検証)
  │  http://127.0.0.1:10080
  ▼
sing-box (network_mode: host, VLESS over WebSocket inbound -> direct outbound)
  │
  ▼
ホストから到達可能なネットワーク (LAN、ホスト上の VPN インターフェース経由、インターネット)
```

- 両コンテナに `network_mode: host` を指定しています。`sing-box` を `127.0.0.1:10080` のみで待ち受けさせてホスト側にポートを公開せずに `cloudflared` から接続でき、`sing-box` からの送信通信も LAN や VPN インターフェースを含むホストの経路テーブルをそのまま使用できます。
- `cloudflared` の ingress ルールで `originRequest.access.required: true` を設定しているため、有効な Access JWT を持たないリクエストは `sing-box` へ転送されません。
- クライアントから Cloudflare エッジ、および Cloudflare エッジから `cloudflared` の各区間は TLS で暗号化されており、Cloudflare Tunnel は Cloudflare が TLS を終端する前提で使用するため、`sing-box` には追加の暗号化を行わない VLESS を使用しています。認証は Cloudflare Access のサービストークンと VLESS の UUID の 2 つで行います。
- トンネルの認証情報 JSON と VLESS UUID を含む `sing-box` 設定は環境変数（`CLOUDFLARED_CREDENTIALS` と `SING_BOX_CONFIG`）をソースとする Docker Compose シークレットとして渡します。コンテナ作成時に Docker Compose が値を `/run/secrets/` に書き出すため（[Use secrets in Compose](https://docs.docker.com/compose/how-tos/use-secrets/)）、プロジェクトディレクトリ内に平文の秘密情報ファイルを置かずに運用できます。

## 要件

- Docker および Docker Compose v2 が動作する Linux ホスト（`secrets.<name>.environment` と `network_mode: host` を使用するため）
- Cloudflare Zero Trust を有効化した Cloudflare アカウント
- Cloudflare で管理しているドメイン
- 初回のトンネル作成と DNS ルーティングに使用する `cloudflared` CLI

## Cloudflare の設定

1. **トンネルと認証情報 JSON の作成**（参照: [Create a locally-managed tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/create-local-tunnel/)）

   `cloudflared tunnel create` で作成し、設定をファイル（`cloudflared.yml`）で持つトンネルを用意します。

   ```bash
   cloudflared tunnel login
   cloudflared tunnel create <TUNNEL_NAME>
   ```

   出力されたトンネル UUID（`<TUNNEL_ID>`）と生成された認証情報 JSON（`~/.cloudflared/<TUNNEL_ID>.json`）のパスを控えます。

2. **ホスト名の DNS ルーティング**

   ```bash
   cloudflared tunnel route dns <TUNNEL_NAME> <HOSTNAME>
   ```

   `<HOSTNAME>` から `<TUNNEL_ID>.cfargotunnel.com` への CNAME レコードが作成されます。

3. **Access サービストークンの作成**

   [Service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/) を参照してサービストークンを作成し、発行された Client ID（`<CF_ACCESS_CLIENT_ID>`）と Client Secret（`<CF_ACCESS_CLIENT_SECRET>`）を控えます。

4. **Self-hosted Access アプリケーションと Service Auth ポリシーの作成**

   [Self-hosted applications](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/) を参照して `<HOSTNAME>` を対象とする Self-hosted アプリケーションを作成し、[Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/) を参照して手順 3 のサービストークンを含めるポリシーを追加します。

   ポリシーのアクションには **Allow** ではなく **Service Auth** を指定してください。**Allow** ポリシーは IdP による対話ログインを対象とするため、サービストークンを受け付けずにログインページへリダイレクトされます。

5. **AUD タグとチーム名の確認**
   - 作成した Access アプリケーションの **Application Audience (AUD) タグ**（`<ACCESS_APPLICATION_AUD_TAG>`）を取得します（参照: [Validate JWTs](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/)）。
   - Cloudflare Zero Trust の**チーム名**（`<TEAM_NAME>`。`<TEAM_NAME>.cloudflareaccess.com` の先頭部分）を確認します。

## 設定ファイルの作成

1. **`cloudflared.yml` の作成**

   `cloudflared.yml.example` をコピーして `cloudflared.yml` を作成します。

   ```bash
   cp cloudflared.yml.example cloudflared.yml
   ```

   `cloudflared.yml` 内の各 `<...>` プレースホルダを実際の値に置き換えます。
   - `<TUNNEL_ID>`: 「Cloudflare の設定」手順 1 で作成したトンネル UUID
   - `<HOSTNAME>`: トンネルにルーティングしたホスト名
   - `<TEAM_NAME>`: Cloudflare Zero Trust のチーム名（`<TEAM_NAME>.cloudflareaccess.com` の先頭部分）
   - `<ACCESS_APPLICATION_AUD_TAG>`: Access アプリケーションの AUD タグ

   `cloudflared.yml.example` の転送先は `service: http://127.0.0.1:10080` です。ポートを変更する場合は下の `sing-box` サーバー設定でも `listen_port` を同じ値に変更します。`originRequest.access` の仕様は [Origin parameters](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/origin-configuration/) を参照してください。

2. **`sing-box` サーバー設定ファイルの作成**

   `sing-box` の設定ファイル（例: `sing-box.json`、平文で保管する場合はリポジトリ外に配置）を用意します。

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

   各フィールドの設定内容は以下の通りです。
   - `log`: ログレベル（`info`）とタイムスタンプ出力（`timestamp: true`）を設定します（[Log](https://sing-box.sagernet.org/configuration/log/)）。
   - `inbounds[].listen`: `network_mode: host` の環境で外部インターフェースにポートを公開しないよう、必ず `127.0.0.1` を指定します。
   - `inbounds[].listen_port`: `cloudflared.yml` の `service: http://127.0.0.1:<port>` と一致するポート番号を指定します。
   - `inbounds[].users[].uuid`: `uuidgen` などで生成した UUID v4 を設定します。クライアント側にも同じ UUID を指定します。
   - `inbounds[].transport`: `"type": "ws"`（WebSocket）を指定し、`path` には `/ws` のような推測されやすいパスではなく `/<RANDOM_PATH>`（例: `openssl rand -hex 16` で生成した文字列）を設定します。Access 設定に誤りがあった場合でも WebSocket エンドポイントを推測されにくくするためです。
   - `inbounds[].multiplex`（任意）: 接続の多重化を使用する場合は inbound に `"multiplex": { "enabled": true }` を追加します（[Multiplex](https://sing-box.sagernet.org/configuration/shared/multiplex/)）。サーバー側 multiplex はデフォルトで無効のため、使用する場合はサーバー側 inbound とクライアント側 outbound の両方で有効にします。
   - `outbounds`: ホストの経路テーブルでそのまま外部へ転送する `direct` outbound を定義します。`route` を省略すると、すべての通信が先頭の outbound（`direct`）へ送出されます。

   公式ドキュメント: [Log](https://sing-box.sagernet.org/configuration/log/) / [VLESS inbound](https://sing-box.sagernet.org/configuration/inbound/vless/) / [V2Ray Transport](https://sing-box.sagernet.org/configuration/shared/v2ray-transport/) / [Multiplex](https://sing-box.sagernet.org/configuration/shared/multiplex/) / [Direct outbound](https://sing-box.sagernet.org/configuration/outbound/direct/)

## 起動

1. **秘密情報を環境変数にエクスポートする**

   `docker compose up -d` を実行する**同じシェル**で `CLOUDFLARED_CREDENTIALS` と `SING_BOX_CONFIG` をエクスポートします（別のシェルで実行したり未設定のまま起動したりすると、シークレットが空になります）。

   ```bash
   export CLOUDFLARED_CREDENTIALS="$(cat ~/.cloudflared/<TUNNEL_ID>.json)"
   export SING_BOX_CONFIG="$(cat /path/to/sing-box.json)"
   ```

2. **コンテナを起動する**

   `compose.yml` のあるディレクトリで実行します。

   ```bash
   docker compose up -d
   ```

3. **トンネル接続の登録を確認する**

   ```bash
   docker logs cloudflared
   ```

   出力に `Registered tunnel connection` のログがあることを確認します（`cloudflared` はデフォルトで複数の接続を確立します）。必要に応じて `docker logs sing-box` で `sing-box` に起動エラーがないことも確認します。

### SOPS で秘密情報を渡す（任意）

平文ファイルから環境変数をエクスポートする代わりに、[SOPS](https://github.com/getsops/sops) と [age](https://github.com/FiloSottile/age) で秘密情報を暗号化して保管し、起動時のみ環境変数として渡すこともできます。

1. **`age` 鍵ペアを作成する**

   Linux における SOPS のデフォルト鍵パス（`$XDG_CONFIG_HOME/sops/age/keys.txt`、`XDG_CONFIG_HOME` 未設定時は `~/.config/sops/age/keys.txt`）へ鍵を作成します。

   ```bash
   mkdir -p ~/.config/sops/age
   age-keygen -o ~/.config/sops/age/keys.txt
   chmod 600 ~/.config/sops/age/keys.txt
   ```

   出力された公開鍵（`age1...`）を控えます。後から確認する場合は `age-keygen -y ~/.config/sops/age/keys.txt` を実行します。別のパスに鍵を置く場合は環境変数 `SOPS_AGE_KEY_FILE` に鍵ファイルのパスを設定します。

2. **`.sops.yaml` を作成する**

   プロジェクトディレクトリに `.sops.yaml` を作成し、上記公開鍵を指定した作成ルールを記述します。

   ```yaml
   creation_rules:
     - path_regex: secrets\.sops\.yaml$
       age: <AGE_PUBLIC_KEY>
   ```

3. **`secrets.sops.yaml` を作成して暗号化する**

   `CLOUDFLARED_CREDENTIALS` と `SING_BOX_CONFIG` の 2 つのキーを用意します。いずれも複数行の JSON であり、`sops exec-env` はトップレベルにスカラー値のみを受け付けるため、YAML のブロックスカラー（`|`）で記述します。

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

   上記の内容を `secrets.sops.yaml` に保存し、その場で暗号化します。

   ```bash
   sops encrypt -i secrets.sops.yaml
   ```

   `sops edit secrets.sops.yaml` で `$EDITOR` を直接開いて作成・編集することもできます（保存時に `.sops.yaml` のルールで暗号化されます）。暗号化後、不要になった平文の `sing-box.json` は削除しておきます。

4. **`sops exec-env` で起動する**

   ```bash
   sops exec-env secrets.sops.yaml 'docker compose up -d'
   ```

   `sops exec-env` は `secrets.sops.yaml` をメモリ上で復号し、`CLOUDFLARED_CREDENTIALS` と `SING_BOX_CONFIG` を環境変数として `docker compose up -d` に渡します。

## クライアント側の設定

クライアントの outbound には以下を設定します。

- サーバーと同じ VLESS `uuid`（`<VLESS_UUID>`）
- サーバーと同じ WebSocket `path`（`/<RANDOM_PATH>`）
- ポート `443` への TLS 接続（`server_name` に `<HOSTNAME>` を指定）
- WebSocket ハンドシェイク時の `Host: <HOSTNAME>` および Access サービストークンヘッダ（`CF-Access-Client-Id` と `CF-Access-Client-Secret`）
- サーバーと一致する `multiplex` 設定（サーバー側 inbound で `multiplex.enabled: true` を設定した場合のみクライアント側でも有効化）

### 1. `sing-box` クライアント設定ファイルの作成

ローカルの `mixed`（HTTP / SOCKS5 両対応）ポートで待ち受け、ホスト経由で到達可能なネットワークのみ `bastion` outbound へ転送し、その他の通信を直接送信する最小設定ファイル（例: `client.json`）を作成します。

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

各セクションの設定内容は以下の通りです。

- `log`: ログレベル（`info`）とタイムスタンプ出力（`timestamp: true`）を設定します。
- `inbounds[0]`（`mixed`）: `127.0.0.1:1080` で待ち受け、HTTP プロキシと SOCKS5 プロキシを同一ポートで受け付けます。`listen_port` にはサーバー側 `listen_port`（`10080`）とは独立して任意の空きローカルポートを指定できます。
- `outbounds[0]`（`vless`、タグ `bastion`）: TLS と WebSocket および Access サービストークンヘッダを使用して bastion へ接続します。サーバー側 inbound で `multiplex.enabled: true` を設定している場合はこの outbound にも `"multiplex": { "enabled": true }` を追加します。
- `outbounds[1]`（`direct`、タグ `direct`）: ルールに一致しない通信を bastion を経由せず直接送信します。
- `route`: `domain_suffix` (`<REMOTE_DOMAIN_SUFFIX>`、例: ホスト側 LAN のドメイン) か `ip_cidr` (`<REMOTE_NETWORK_CIDR>`、例: ホスト側 LAN の `192.168.1.0/24`) のどちらかに一致する宛先を、`action: "route"` で `outbound: "bastion"` へ転送します。その他の宛先は `final: "direct"` で直接送信します。アプリケーションは通常、IP アドレスではなくホスト名をプロキシに渡すため、`domain_suffix` が必要です。ホスト名は bastion のホストで名前解決するので、ホストのネットワークの中でしか引けない名前も使用できます。複数ある場合は配列に追加します。

### 2. クライアントの起動

クライアント端末に `sing-box` をインストールし（参照: [Package Manager](https://sing-box.sagernet.org/installation/package-manager/)）、作成した設定ファイルを指定して起動します。

```bash
sing-box run -c client.json
```

プロキシ利用中はプロセスを起動したまま維持します（必要に応じて OS のサービス管理機能で常駐させます）。

### 3. アプリケーションまたは OS のプロキシ設定

各アプリケーションまたは OS のプロキシ設定にクライアント側 `mixed` inbound のアドレスとポートを指定します。

- **HTTP プロキシ**: `127.0.0.1:1080`
- **SOCKS5 プロキシ**: `127.0.0.1:1080`

`inbounds[].listen_port` を変更した場合は `1080` を変更後のポート番号に読み替えます。アプリケーション単位の設定（アプリ固有のプロキシ設定や `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` 環境変数など）でも OS 全体のプロキシ設定でも利用できます。

公式ドキュメント: [Configuration](https://sing-box.sagernet.org/configuration/) / [Log](https://sing-box.sagernet.org/configuration/log/) / [Mixed inbound](https://sing-box.sagernet.org/configuration/inbound/mixed/) / [Listen Fields](https://sing-box.sagernet.org/configuration/shared/listen/) / [VLESS outbound](https://sing-box.sagernet.org/configuration/outbound/vless/) / [Direct outbound](https://sing-box.sagernet.org/configuration/outbound/direct/) / [TLS](https://sing-box.sagernet.org/configuration/shared/tls/) / [V2Ray Transport](https://sing-box.sagernet.org/configuration/shared/v2ray-transport/) / [Multiplex](https://sing-box.sagernet.org/configuration/shared/multiplex/) / [Route](https://sing-box.sagernet.org/configuration/route/) / [Route Rule](https://sing-box.sagernet.org/configuration/route/rule/) / [Route Rule Action](https://sing-box.sagernet.org/configuration/route/rule_action/)

## 一致させる必要がある値

| 値 | `cloudflared.yml` | Access アプリケーション | `sing-box` サーバー | `sing-box` クライアント |
| --- | --- | --- | --- | --- |
| `<HOSTNAME>` | `ingress[].hostname` | アプリケーションのドメイン（`cloudflared tunnel route dns` で作成する CNAME を含む） | — | `outbounds[].server`, `outbounds[].tls.server_name`, `outbounds[].transport.headers.Host` |
| `<TUNNEL_ID>` | `tunnel`（`CLOUDFLARED_CREDENTIALS` 内の `TunnelID` とも一致させる） | — | — | — |
| `<TEAM_NAME>` | `ingress[].originRequest.access.teamName` | Zero Trust チームドメイン（`<TEAM_NAME>.cloudflareaccess.com`） | — | — |
| `<ACCESS_APPLICATION_AUD_TAG>` | `ingress[].originRequest.access.audTag` | Application Audience (AUD) タグ | — | — |
| `<CF_ACCESS_CLIENT_ID>`, `<CF_ACCESS_CLIENT_SECRET>` | — | **Service Auth** ポリシーに含めたサービストークン | — | `outbounds[].transport.headers.CF-Access-Client-Id`, `outbounds[].transport.headers.CF-Access-Client-Secret` |
| サーバー側ローカル待受ポート（`10080`） | `ingress[].service`（`http://127.0.0.1:<port>`） | — | `inbounds[].listen_port`（`listen: "127.0.0.1"`） | — |
| `<VLESS_UUID>` | — | — | `inbounds[].users[].uuid` | `outbounds[].uuid` |
| `/<RANDOM_PATH>` | — | — | `inbounds[].transport.path` | `outbounds[].transport.path` |
| `multiplex`（任意） | — | — | `inbounds[].multiplex.enabled` | `outbounds[].multiplex.enabled` |

## `cloudflared` の HTTP/2 への切り替え（任意）

`cloudflared` はデフォルトで QUIC を使用して Cloudflare へトンネルを張ります。`compose.yml` の `cloudflared` の `command` に `--protocol http2` を追加すると、QUIC ではなく HTTP/2 over TLS を使用するように変更できます（どちらのプロトコルも暗号化されます）。

```yaml
command: tunnel --no-autoupdate --protocol http2 --config /etc/cloudflared/config.yml run
```

AES 命令を持つ x86 などの環境ではこの差が出ない可能性があるため、デフォルト設定（QUIC）のまま運用し、スループットが低い場合にこのオプションを検討してください。Raspberry Pi 4（Cortex-A72、AES/PMULL 命令なし）で 1 GiB の転送を実測した結果は次の通りです。

| 方向 | QUIC（デフォルト） | `http2` |
| --- | --- | --- |
| クライアント → ホスト（上り） | 約 22〜30 Mbps | 約 100 Mbps |
| ホスト → クライアント（下り） | 約 80 Mbps | 約 110 Mbps |

QUIC 使用時は上り転送で `cloudflared` の CPU 使用率がちょうど 1 コア分（100%）で頭打ちになりました。3 本並列で転送してもすべての通信が 1 本の QUIC 接続に乗るため合計は約 30 Mbps のままであり、UDP 受信バッファ溢れ（`RcvbufErrors`）は 0 でした。`cloudflared` の QUIC 実装（`quic-go`）は 1 本の接続の受信処理を 1 つのループで行うため、1 コアの性能が上限になります（関連する上流 issue: [cloudflare/cloudflared#895](https://github.com/cloudflare/cloudflared/issues/895)）。

## ライセンス

[MIT](LICENSE)
