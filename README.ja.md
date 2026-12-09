# bastion

[English](README.md)

## 概要

リモートのクライアントが Cloudflare Tunnel と Cloudflare Access を経由して、サーバーのホストから到達できるネットワークに接続する Docker Compose 構成です。プロキシには `sing-box`（VLESS over WebSocket）を使用します。

```text
クライアント (sing-box、TUN で全通信を取得)
  │  TLS + ECH (443/tcp)、WebSocket + CF-Access-Client-Id / CF-Access-Client-Secret
  ▼
Cloudflare (Cloudflare Access: Service Auth ポリシー)
  │  Cloudflare Tunnel
  ▼
cloudflared (network_mode: host、Access JWT を検証)
  │  http://127.0.0.1:10080
  ▼
sing-box (network_mode: host、VLESS over WebSocket inbound -> direct outbound)
  │
  ▼
ホストから到達できるネットワーク (LAN、ホストの VPN インターフェース、インターネット)
```

- クライアントは TUN で端末の全通信を取得し、bastion に転送します。
- クライアントは QUIC を拒否します。UDP は TCP 上で転送するため、QUIC より TCP（HTTP/2）の方が高速です。
- 端末のアプリが送信する DNS 問い合わせはクライアントが取得し、bastion を経由して、サーバーのホストから到達できる DNS サーバーに転送します。
- `sing-box` 自身の名前解決（`cloudflare-ech.com` の解決と ECH 設定の取得）には DoH を使用します。直接接続では IP アドレスの `1.1.1.1` に接続し、HTTP プロキシを経由する場合はホスト名の `cloudflare-dns.com` に CONNECT します。
- 接続先と外側の SNI には `cloudflare-ech.com` を指定し、トンネルのホスト名は ECH で暗号化した内側の SNI にのみ設定します。HTTP プロキシを経由する場合は `cloudflare-ech.com` に CONNECT します。
- クライアントからホスト自身のループバック（`127.0.0.1`、`::1`）への接続は拒否します。ホストの `127.0.0.1` だけで待ち受ける管理画面や API に、クライアントから届かないようにするためです。
- 認証には Cloudflare Access のサービストークンと VLESS UUID を使用します。`cloudflared` は Access JWT を検証し、Cloudflare Access を通過していないリクエストを `sing-box` に転送しません。

## ファイル

| ファイル | 内容 |
| --- | --- |
| [`compose.yml`](compose.yml) | `cloudflared` と `sing-box` のコンテナ |
| [`cloudflared.example.yml`](cloudflared.example.yml) | `cloudflared` の設定 |
| [`sing-box.example.json`](sing-box.example.json) | `sing-box` のサーバー設定 |
| [`client.example.json`](client.example.json) | クライアントの設定 |

設定する値は各ファイルのコメントに記載しています。`sing-box` は設定ファイル内の `//` コメントに対応しています。

## 要件

- Docker と Docker Compose v2 が動作する Linux ホスト
- Cloudflare Zero Trust を有効にした Cloudflare アカウントと、Cloudflare で管理しているドメイン
- `cloudflared` CLI（初回のトンネル作成に使用）と [`cf`](https://developers.cloudflare.com/cf/) CLI（Cloudflare Access の設定に使用）
- クライアント: `sing-box` 1.12 以降（CLI で使用する場合は TUN を作成するための管理者権限）

## Cloudflare の設定

手順 1 はサーバーのホストで実行します。作成される認証情報 JSON をサーバーの起動時に使用するためです。`cloudflared tunnel login` はログイン用の URL を出力するため、画面のないホストでも別の端末のブラウザで開いてログインできます。手順 2 以降の `cf` は `cf auth login` でログインした任意のマシンで実行します。

1. **トンネルを作成する**（参照: [Create a locally-managed tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/create-local-tunnel/)）

   ```bash
   cloudflared tunnel login
   cloudflared tunnel create <TUNNEL_NAME>
   cloudflared tunnel route dns <TUNNEL_NAME> <HOSTNAME>
   ```

   `<TUNNEL_NAME>` には任意の名前、`<HOSTNAME>` には Cloudflare で管理しているドメインのサブドメインを指定します。`tunnel create` が出力するトンネル ID（`<TUNNEL_ID>`）を控えます。認証情報 JSON は `~/.cloudflared/<TUNNEL_ID>.json` に作成されます。

2. **サービストークンを作成する**（参照: [Service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/)）

   ```bash
   cf zero-trust access service-tokens create --name <TOKEN_NAME>
   ```

   出力の `id`（`<SERVICE_TOKEN_ID>`）、`client_id`、`client_secret` を控えます。`client_secret` は作成時にのみ表示されます。

3. **手順 2 のサービストークンのみを許可する Service Auth ポリシーを作成する**（参照: [Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)）

   ```bash
   cf zero-trust access policies create --name <POLICY_NAME> --decision non_identity \
     --include '[{"service_token":{"token_id":"<SERVICE_TOKEN_ID>"}}]'
   ```

   アクションは **Allow** ではなく **Service Auth**（`non_identity`）を設定します。**Allow** ではサービストークンが受け付けられず、ログインページにリダイレクトされます。出力の `id`（`<POLICY_ID>`）を控えます。

4. **`<HOSTNAME>` 用の Self-hosted Access アプリケーションを作成し、手順 3 のポリシーを適用する**（参照: [Self-hosted applications](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)）

   ```bash
   cf zero-trust access applications create --body '{
     "type": "self_hosted",
     "name": "<APP_NAME>",
     "destinations": [{"type": "public", "uri": "<HOSTNAME>"}],
     "policies": ["<POLICY_ID>"]
   }'
   cf zero-trust organization get
   ```

   アプリケーション作成時に出力される `aud`（AUD タグ）と、`organization get` で出力される `auth_domain`（`<TEAM_NAME>.cloudflareaccess.com`）の `<TEAM_NAME>`（チーム名）を控えます。

5. **ECH が有効か確認する**（Free プランのゾーンはデフォルトで有効。`dig +short HTTPS <HOSTNAME> @1.1.1.1` の出力に `ech=` が含まれていれば有効。参照: [ECH Protocol](https://developers.cloudflare.com/ssl/edge-certificates/ech/)）

## サーバーの設定

1. **`cloudflared.example.yml` と `sing-box.example.json` をコピーし、`<...>` をコメントに従って置き換える**

   ```bash
   cp cloudflared.example.yml cloudflared.yml
   cp sing-box.example.json sing-box.json
   ```

2. **`cloudflared` のプロトコルを選択する**

   デフォルトは QUIC です。AES 命令のない CPU（Raspberry Pi 4 等）では QUIC の受信処理が 1 コアで上限に達し、アップロードが遅くなります（[cloudflare/cloudflared#895](https://github.com/cloudflare/cloudflared/issues/895)）。この場合は `compose.yml` で `cloudflared` の `command` に `--protocol http2` を追加します。

   ```yaml
   command: tunnel --no-autoupdate --protocol http2 --config /etc/cloudflared/config.yml run
   ```

## サーバーの起動

秘密情報は環境変数から Docker Compose の secrets として渡します。必要に応じて SOPS 等で暗号化した値から渡すこともできます。

```bash
export CLOUDFLARED_CREDENTIALS="$(cat ~/.cloudflared/<TUNNEL_ID>.json)"
export SING_BOX_CONFIG="$(cat sing-box.json)"
docker compose up -d
docker logs cloudflared  # Registered tunnel connection があれば接続している
```

### コンテナの更新

`compose.yml` やイメージの更新、`docker compose down` の後など、コンテナを再作成する場合は同じ環境変数を再度渡してから `docker compose up -d` を実行します。

## クライアントの設定と起動

1. **`client.example.json` をコピーし、`<...>` をコメントに従って置き換える**

   ```bash
   cp client.example.json client.json
   ```

2. **`sing-box` を用意する**（参照: [Clients](https://sing-box.sagernet.org/clients/)、[Package Manager](https://sing-box.sagernet.org/installation/package-manager/)）

   | 端末 | 使用するもの | 入手先 |
   | --- | --- | --- |
   | Android | sing-box for Android | Google Play、F-Droid、GitHub Releases |
   | iPhone、iPad | sing-box for Apple platforms | App Store |
   | Mac | sing-box for Apple platforms または CLI | `brew install sfm`、GitHub Releases |
   | Windows、Linux | sing-box for Desktop または CLI | GitHub Releases、パッケージマネージャー |

   アプリでは `client.json` をローカルプロファイルとして読み込みます。sing-box for Desktop はシステムサービスとして動作します。

3. **HTTP プロキシを経由する場合は OS のプロキシ設定を無効にする**

4. **起動する**

   アプリの場合は読み込んだプロファイルを選択して開始します。CLI の場合は設定ファイルを検査してから、TUN を作成するために管理者権限で起動します。

   ```bash
   sing-box check -c client.json
   # Linux
   sudo sing-box run -c client.json
   # macOS
   sudo sh sing-box-macos.sh client.json
   # Windows（管理者として実行したターミナル）
   sing-box run -c client.json
   ```

   <details>
   <summary>macOS の <code>sing-box-macos.sh</code></summary>

   macOS で TUN を起動している間は物理インターフェースに固定したデフォルトルートがないと、`sing-box` 自身の接続が `network is unreachable` で失敗します。次のスクリプトを `sing-box-macos.sh` として保存して実行すると、このデフォルトルートを追加してから `sing-box` を起動し、停止時にデフォルトルートを削除します。

   ```sh
   #!/bin/sh
   # 使い方: sudo sh sing-box-macos.sh client.json
   set -eu
   cfg=${1:?usage: sudo $0 client.json}
   state=$(mktemp)

   # 物理インターフェースのデフォルトルートから「インターフェース ゲートウェイ」を出力する。存在しない場合は何も出力しない
   # route get default は TUN 起動中に utun のルートを返すことがあるため使用しない
   current() { netstat -rn -f inet | awk '$1=="default" && $3 !~ /I/ && $4 !~ /^utun/ && $2 ~ /^[0-9.]+$/ {print $4, $2; exit}'; }
   # 対象インターフェースに固定したデフォルトルートが存在するか確認する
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
   # ネットワークを切り替えるとインターフェースとゲートウェイが変わるため、5 秒ごとに確認して再追加する
   ( while sleep 5; do apply || echo "sing-box-macos.sh: failed to apply scoped default" >&2; done ) &
   watcher=$!
   cleanup() { kill "$watcher" 2>/dev/null || true; remove; rm -f "$state"; }
   trap cleanup EXIT
   trap 'exit 130' INT TERM
   sing-box run -c "$cfg"
   ```

   </details>

## ライセンス

[MIT](LICENSE)
