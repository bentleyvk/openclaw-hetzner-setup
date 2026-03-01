---
name: setup-openclaw
description: Deploy OpenClaw gateway on a Hetzner VPS with Tailscale-only access (zero public ports). Use when setting up a new OpenClaw instance.
---

# Deploy OpenClaw Gateway on Hetzner VPS with Tailscale

Deploy an OpenClaw gateway on a Hetzner VPS secured exclusively via Tailscale. Zero ports are exposed to the public internet.

## Architecture

- **Tailscale sidecar pattern**: Two Docker containers — Tailscale + OpenClaw sharing the Tailscale container's network namespace (`network_mode: service:tailscale`)
- **Zero public exposure**: Gateway listens only on the Tailscale interface; UFW blocks all public inbound
- **HTTPS via Tailscale Serve**: Tailscale provisions Let's Encrypt certs and reverse-proxies HTTPS (443) to the gateway (18789)
- **Host Tailscale for SSH**: Separate Tailscale instance on the host provides SSH after public SSH is locked down

## Prerequisites — Collect Before Starting

Ask the user for ALL of these before proceeding:

1. **Hetzner server IP** (if VPS already exists) OR **Hetzner API token** (to create one via CLI)
2. **Tailscale auth key** — generate at https://login.tailscale.com/admin/settings/keys (reusable recommended)
3. **Tailscale tailnet domain** — find at https://login.tailscale.com/admin/settings/general (looks like `tail1a2b3c.ts.net`)
4. **Desired Tailscale hostname** (default: `openclaw-gateway`)
5. **VPS root password or SSH key** for initial access
6. **Server architecture**: ARM64 (Hetzner CAX series, cheaper) or AMD64 (CPX/CX series). Default: ARM64

Store these as variables for substitution throughout:

- `VPS_IP` — server public IPv4
- `TS_AUTHKEY` — Tailscale auth key
- `TAILNET_DOMAIN` — e.g. `tail172a11.ts.net`
- `TS_HOSTNAME` — e.g. `openclaw-gateway`
- `ARCH` — `arm64` or `amd64`

---

## Phase 1: Provision the Hetzner VPS

### Option A: User already has a VPS

Get the server's public IPv4 address. Verify SSH works: `ssh root@{{VPS_IP}}`. Skip to Phase 2.

### Option B: Create via Hetzner CLI

IMPORTANT: Always use IPv4. IPv6-only servers cause Docker networking issues.

```bash
hcloud server create \
  --name openclaw-gw \
  --type cax11 \
  --image ubuntu-24.04 \
  --location fsn1 \
  --ssh-key <USER_SSH_KEY_NAME>
```

Get the IP: `hcloud server ip openclaw-gw`

---

## Phase 2: Prepare Setup Files

Create a working directory (e.g., `/tmp/openclaw-setup/`) and write these 6 files:

### File 1: `Dockerfile`

For ARM64 servers (CAX series). For AMD64, change `arm64` to `amd64` in download URLs.

```dockerfile
FROM node:22-bookworm

RUN apt-get update && apt-get install -y socat && rm -rf /var/lib/apt/lists/*

# gog (Google Workspace CLI)
RUN curl -L https://github.com/steipete/gogcli/releases/latest/download/gogcli_0.11.0_linux_arm64.tar.gz \
  | tar -xz -C /usr/local/bin && chmod +x /usr/local/bin/gog

# goplaces (Google Places CLI)
RUN curl -L https://github.com/steipete/goplaces/releases/latest/download/goplaces_0.3.0_linux_arm64.tar.gz \
  | tar -xz -C /usr/local/bin && chmod +x /usr/local/bin/goplaces

WORKDIR /app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml .npmrc ./
COPY ui/package.json ./ui/package.json
COPY scripts ./scripts

RUN corepack enable
RUN pnpm install --frozen-lockfile

COPY . .
RUN pnpm build
RUN pnpm ui:install
RUN pnpm ui:build

ENV NODE_ENV=production

CMD ["node","dist/index.js"]
```

### File 2: `docker-compose.yml`

```yaml
services:
  tailscale:
    image: tailscale/tailscale:latest
    hostname: ${TS_HOSTNAME:-openclaw-gateway}
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY}
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_SERVE_CONFIG=/config/serve.json
    volumes:
      - tailscale-state:/var/lib/tailscale
      - ./serve.json:/config/serve.json:ro
    devices:
      - /dev/net/tun:/dev/net/tun
    cap_add:
      - net_admin
      - sys_module
    restart: unless-stopped

  openclaw-gateway:
    image: ${OPENCLAW_IMAGE}
    build:
      context: /root/openclaw
      dockerfile: Dockerfile
    restart: unless-stopped
    network_mode: service:tailscale
    depends_on:
      - tailscale
    env_file:
      - .env
    environment:
      - HOME=/home/node
      - NODE_ENV=production
      - TERM=xterm-256color
      - OPENCLAW_GATEWAY_BIND=${OPENCLAW_GATEWAY_BIND}
      - OPENCLAW_GATEWAY_PORT=${OPENCLAW_GATEWAY_PORT}
      - OPENCLAW_GATEWAY_TOKEN=${OPENCLAW_GATEWAY_TOKEN}
      - GOG_KEYRING_PASSWORD=${GOG_KEYRING_PASSWORD}
      - XDG_CONFIG_HOME=${XDG_CONFIG_HOME}
      - PATH=/home/linuxbrew/.linuxbrew/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
    volumes:
      - ${OPENCLAW_CONFIG_DIR}:/home/node/.openclaw
      - ${OPENCLAW_WORKSPACE_DIR}:/home/node/.openclaw/workspace
    command:
      [
        "node",
        "dist/index.js",
        "gateway",
        "--bind",
        "lan",
        "--port",
        "18789",
        "--allow-unconfigured",
      ]

volumes:
  tailscale-state:
    driver: local
```

### File 3: `.env`

Generate tokens first:

```bash
GATEWAY_TOKEN=$(openssl rand -hex 32)
GOG_PASSWORD=$(openssl rand -hex 32)
```

Then write:

```
OPENCLAW_IMAGE=openclaw:latest
OPENCLAW_GATEWAY_TOKEN={{GATEWAY_TOKEN}}
OPENCLAW_GATEWAY_BIND=lan
OPENCLAW_GATEWAY_PORT=18789
OPENCLAW_CONFIG_DIR=/root/.openclaw
OPENCLAW_WORKSPACE_DIR=/root/.openclaw/workspace
GOG_KEYRING_PASSWORD={{GOG_PASSWORD}}
XDG_CONFIG_HOME=/home/node/.openclaw
TS_AUTHKEY={{TS_AUTHKEY}}
TS_HOSTNAME={{TS_HOSTNAME}}
```

### File 4: `serve.json`

Replace hostname and tailnet domain:

```json
{
  "TCP": {
    "443": {
      "HTTPS": true
    }
  },
  "Web": {
    "{{TS_HOSTNAME}}.{{TAILNET_DOMAIN}}:443": {
      "Handlers": {
        "/": {
          "Proxy": "http://127.0.0.1:18789"
        }
      }
    }
  }
}
```

### File 5: `setup-vps.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== [1/5] Installing Docker ==="
apt-get update
apt-get install -y git curl ca-certificates
curl -fsSL https://get.docker.com | sh
docker --version
docker compose version

echo "=== [2/5] Configuring UFW Firewall ==="
apt-get install -y ufw
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp comment "SSH"
ufw allow 41641/udp comment "Tailscale direct connections"
ufw --force enable
ufw status verbose

echo "=== [3/5] Cloning OpenClaw ==="
git clone https://github.com/openclaw/openclaw.git /root/openclaw

echo "=== [4/5] Setting Up Directories ==="
mkdir -p /root/.openclaw/workspace
chown -R 1000:1000 /root/.openclaw
cp /root/openclaw-setup/Dockerfile /root/openclaw/Dockerfile

echo "=== [5/5] Building and Starting ==="
cd /root/openclaw-setup
docker compose build
docker compose up -d

echo ""
echo "=== Setup Complete ==="
echo "Check Tailscale: docker compose logs tailscale"
echo "Check gateway:   docker compose logs openclaw-gateway"
```

### File 6: `bootstrap-tailscale.sh`

```bash
#!/bin/bash
# Run via Hetzner web console to bootstrap host Tailscale for SSH
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

---

## Phase 3: Deploy to VPS

```bash
# Copy files to VPS
scp -r /tmp/openclaw-setup root@{{VPS_IP}}:/root/openclaw-setup

# SSH in and run setup
ssh root@{{VPS_IP}} "chmod +x /root/openclaw-setup/setup-vps.sh && bash /root/openclaw-setup/setup-vps.sh"
```

### Verify

```bash
ssh root@{{VPS_IP}} "cd /root/openclaw-setup && docker compose logs tailscale 2>&1 | tail -20"
# Should show Tailscale connected with an IP

ssh root@{{VPS_IP}} "cd /root/openclaw-setup && docker compose logs openclaw-gateway 2>&1 | tail -20"
# Should show gateway listening on port 18789
```

If Tailscale is not connecting: check TS_AUTHKEY validity, `/dev/net/tun` existence, NET_ADMIN capability.

---

## Phase 4: Enable HTTPS and Harden Security

### 4a: Enable Tailscale HTTPS

Tell the user to:

1. Go to https://login.tailscale.com/admin/settings/features
2. Enable **HTTPS Certificates**
3. The Tailscale container auto-provisions certs via serve.json

Verify: `https://{{TS_HOSTNAME}}.{{TAILNET_DOMAIN}}/` should load from any tailnet device.

### 4b: Install Host Tailscale for SSH

Run on VPS (while still connected via public SSH):

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up --authkey={{TS_AUTHKEY}}
```

Get host Tailscale IP:

```bash
tailscale ip -4
```

### 4c: Lock Down UFW

CRITICAL: Only do this AFTER confirming host Tailscale SSH works (`ssh root@<HOST_TAILSCALE_IP>`).

```bash
ufw delete allow 22/tcp
ufw allow in on tailscale0 to any port 22 comment "SSH via Tailscale only"
ufw status verbose
```

### 4d: Install Fail2ban

Fail2ban protects against brute-force attacks and unauthorized access.

```bash
ssh root@{{HOST_TAILSCALE_IP}} "apt install -y fail2ban && systemctl enable --now fail2ban"
```

### Verify

```bash
# From tailnet device — should work:
ssh root@{{HOST_TAILSCALE_IP}}

# From public internet — should timeout:
ssh root@{{VPS_IP}}

# Check Fail2ban is running:
ssh root@{{HOST_TAILSCALE_IP}} "fail2ban-client status sshd"
```

---

## Phase 5: Post-Setup Configuration

### Configure AI Provider

#### AI Enabler (default custom provider)

Write the provider config directly into `openclaw.json` on the VPS. The config file is at `/root/.openclaw/openclaw.json`.

Ask the user for:

- **AI Enabler API key** (from https://llm.cast.ai)
- **Model ID** (default: `qwen3-coder-next-fp8`)

SSH into the VPS and write the config (merge with any existing keys like `gateway.trustedProxies`):

```bash
ssh root@{{HOST_TAILSCALE_IP}} 'cat > /root/.openclaw/openclaw.json << '\''EOF'\''
{
  "gateway": {
    "trustedProxies": ["127.0.0.1/8"]
  },
  "models": {
    "providers": {
      "ai-enabler": {
        "baseUrl": "https://llm.cast.ai/openai/v1",
        "apiKey": "{{AI_ENABLER_API_KEY}}",
        "models": [
          {
            "id": "qwen3-coder-next-fp8",
            "name": "Qwen3 Coder Next FP8",
            "api": "openai",
            "input": ["text"]
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "ai-enabler/qwen3-coder-next-fp8"
      }
    }
  }
}
EOF'
```

Then restart the gateway:

```bash
ssh root@{{HOST_TAILSCALE_IP}} "cd /root/openclaw-setup && docker compose restart openclaw-gateway"
```

CRITICAL: The `"api": "openai"` field on each model definition is **required**. Without it, OpenClaw throws `Error: No API provider registered for api: undefined` and all messages (chat + Telegram) silently fail.

#### Provider config schema reference

```json
{
  "models": {
    "providers": {
      "<provider-name>": {
        "baseUrl": "<OpenAI-compatible API base URL>",
        "apiKey": "<API key>",
        "auth": "api-key",
        "models": [
          {
            "id": "<model-id>",
            "name": "<display name>",
            "api": "openai",
            "input": ["text"],
            "reasoning": false,
            "contextWindow": 131072,
            "maxTokens": 8192
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "<provider-name>/<model-id>"
      }
    }
  }
}
```

Valid `api` values: `"openai"` for OpenAI-compatible endpoints. The `contextWindow` and `maxTokens` are optional but recommended.

#### Alternative: Use the gateway UI or CLI

Access the UI at `https://{{TS_HOSTNAME}}.{{TAILNET_DOMAIN}}/#token={{GATEWAY_TOKEN}}` and configure via settings.

Or use the CLI:

```bash
ssh root@{{HOST_TAILSCALE_IP}} "cd /root/openclaw-setup && docker exec -it openclaw-setup-openclaw-gateway-1 node dist/index.js models set ai-enabler/qwen3-coder-next-fp8"
```

### Optional: Telegram Bot

#### Step 1: Create the bot

Ask the user to:

1. Open Telegram and message **@BotFather**
2. Send `/newbot`, choose a name and username
3. Copy the bot token (looks like `123456789:AAE...`)

#### Step 2: Add Telegram config to `openclaw.json`

Merge this into the existing `/root/.openclaw/openclaw.json` on the VPS (alongside models, gateway, etc.):

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "{{TELEGRAM_BOT_TOKEN}}",
      "dmPolicy": "pairing",
      "groups": {
        "*": {
          "requireMention": true
        }
      },
      "groupPolicy": "allowlist",
      "streaming": "off"
    }
  },
  "plugins": {
    "entries": {
      "telegram": {
        "enabled": true
      }
    }
  }
}
```

Then restart the gateway:

```bash
ssh root@{{HOST_TAILSCALE_IP}} "cd /root/openclaw-setup && docker compose restart openclaw-gateway"
```

Verify Telegram connected:

```bash
ssh root@{{HOST_TAILSCALE_IP}} "docker logs openclaw-setup-openclaw-gateway-1 --since 15s 2>&1 | grep telegram"
# Should show: [telegram] [default] starting provider (@yourbotname)
```

#### Step 3: Pair the user's Telegram account

1. Ask the user to send any message to their bot in Telegram
2. List pending pairing requests:
   ```bash
   ssh root@{{HOST_TAILSCALE_IP}} "docker exec openclaw-setup-openclaw-gateway-1 node dist/index.js pairing list telegram"
   ```
3. Approve the pairing code shown:
   ```bash
   ssh root@{{HOST_TAILSCALE_IP}} "docker exec openclaw-setup-openclaw-gateway-1 node dist/index.js pairing approve telegram {{PAIRING_CODE}}"
   ```
   Pairing codes expire after 1 hour.

#### Step 4: Find user's Telegram ID (for lockdown)

After pairing, get the user's numeric Telegram ID:

```bash
curl -s "https://api.telegram.org/bot{{TELEGRAM_BOT_TOKEN}}/getUpdates" | python3 -c "import json,sys; data=json.load(sys.stdin); [print(f'User: {m[\"message\"][\"from\"][\"first_name\"]} ID: {m[\"message\"][\"from\"][\"id\"]}') for m in data.get('result',[]) if 'message' in m]"
```

#### Step 5: Lock DMs to user only (recommended)

To restrict the bot to only the owner's Telegram account, update `openclaw.json`:

```json
{
  "channels": {
    "telegram": {
      "dmPolicy": "allowlist",
      "allowFrom": ["{{USER_TELEGRAM_ID}}"]
    }
  }
}
```

Then restart the gateway.

#### DM policy options reference

| Policy      | Behavior                                                                |
| ----------- | ----------------------------------------------------------------------- |
| `pairing`   | Requires initial pairing approval (default, good for first setup)       |
| `allowlist` | Restricts to specific user IDs in `allowFrom` (recommended after setup) |
| `open`      | Allows any sender (requires `allowFrom: "*"`)                           |
| `disabled`  | Blocks DMs entirely                                                     |

### Final Access Points

- **Gateway UI**: `https://{{TS_HOSTNAME}}.{{TAILNET_DOMAIN}}/#token={{GATEWAY_TOKEN}}`
- **SSH**: `ssh root@{{HOST_TAILSCALE_IP}}` (Tailscale only)
- **Docker logs**: `ssh root@{{HOST_TAILSCALE_IP}} "cd /root/openclaw-setup && docker compose logs -f"`

---

## Troubleshooting

| Issue                                           | Solution                                                                                 |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------- |
| IPv6-only Hetzner server                        | Recreate with IPv4 enabled — Docker has issues with IPv6-only                            |
| Docker build fails on ARM64                     | Verify binary download URLs use `linux_arm64`                                            |
| Tailscale container restarts                    | Check auth key validity, `/dev/net/tun` exists                                           |
| `No API provider registered for api: undefined` | Add `"api": "openai"` to each model definition in `openclaw.json`, then restart gateway  |
| Gateway "untrusted proxy"                       | Configure `gateway.trustedProxies` to include `127.0.0.1/8` in `openclaw.json`           |
| Gateway not accessible                          | Verify listening on `0.0.0.0:18789`, check `docker exec <ts-container> tailscale status` |
| Locked out of SSH                               | Use Hetzner web console to fix UFW rules                                                 |

## Reference

- OpenClaw repo: https://github.com/openclaw/openclaw
- Tailscale serve docs: https://tailscale.com/kb/1312/serve
