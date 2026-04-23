# NemoClaw + Hermes Agent: Complete Setup Guide

## Overview

This guide covers two deployment scenarios that can run simultaneously on the same NemoClaw host:

| Scenario | Sandbox | Inference | Use case |
|---|---|---|---|
| **Personal** | `my-hermes-assistant` | Local vLLM (Qwen3.5-9B) | Single user, local GPU desktop |
| **Team** | `hermes-remote` | Remote vLLM (team GPU server) | Team sharing a larger model on a dedicated server |

Both sandboxes are exposed through Open WebUI with labeled model entries so you can switch between them per conversation.

### Port Layout

```
Sandbox 1 (my-hermes-assistant)  internal:8642 → openshell forward → host:8642 → socat → host:8643 → Open WebUI conn 1
Sandbox 2 (hermes-remote)        internal:8642 → socat(inside) → internal:8644 → openshell forward → host:8644 → socat → host:8645 → Open WebUI conn 2
```

> **Why the extra socat inside sandbox 2?** `openshell forward` maps the same port number on both sides
> (host:8644 → sandbox:8644). Hermes always listens on 8642 inside the sandbox. The internal socat bridge
> redirects sandbox:8644 → sandbox:8642 to close the gap.

---

## Prerequisites

- **GPU:** NVIDIA RTX 6000 Ada (48GB) or similar for local vLLM; a remote GPU server for the team scenario
- **Software:** Git, Docker (with NVIDIA Container Toolkit), Node.js 22.16+, Python 3.11+, `uv`, `socat`, `tmux`

```bash
sudo apt-get install -y socat tmux
```

---

## Part 1 — Local vLLM (Scenario 1: Personal)

Start vLLM **before** running NemoClaw onboarding so it is detected automatically during the wizard.

### 1.1 Start the vLLM container

```bash
docker run --gpus all --rm -d \
  --name vllm-qwen \
  -p 8000:8000 --ipc=host \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -e HF_TOKEN=<your_hf_token> \
  vllm/vllm-openai:latest \
  --model Qwen/Qwen3.5-9B \
  --dtype auto \
  --max-model-len 131072 \
  --gpu-memory-utilization 0.85 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes
```

**Key flags:**
- `--max-model-len 131072` — Hermes Agent requires at least 64K context
- `--tool-call-parser hermes` — required; without it vLLM crashes on tool-call probe requests during onboarding
- `--enable-auto-tool-choice` — lets vLLM accept tool-call requests automatically

### 1.2 Verify

```bash
docker logs -f vllm-qwen
# Ready when you see: "Application startup complete"

curl -s http://127.0.0.1:8000/v1/models | jq '.data[].id'
# Expected: "Qwen/Qwen3.5-9B"
```

---

## Part 2 — Remote vLLM (Scenario 2: Team)

The remote vLLM server must be running **before** onboarding sandbox 2. The server owner starts it — NemoClaw only needs to reach it over the network.

### 2.1 Remote server requirements

The remote vLLM **must** be started with `--tool-call-parser hermes` and `--enable-auto-tool-choice`.
Without these flags NemoClaw's onboarding probe sends tool-call requests that crash vLLM (HTTP 500).

Example for a large MoE model on a multi-GPU server:

```bash
vllm serve Qwen/Qwen3.5-122B-A10B-FP8 \
  --port 8000 \
  --tensor-parallel-size 8 \
  --max-model-len 262144 \
  --reasoning-parser qwen3 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes
```

### 2.2 Verify connectivity from the NemoClaw host

```bash
curl -s http://<remote-server-ip>:8000/v1/models | jq '.data[].id'
# Expected: the model ID served by the remote server
```

### 2.3 Create the network policy preset

Find the NemoClaw install root on the NemoClaw host:

```bash
find /home/$USER -name "local-inference.yaml" 2>/dev/null
# e.g. /home/oemsa/.nemoclaw/source/nemoclaw-blueprint/policies/presets/local-inference.yaml
```

Create a preset to allow the sandbox to reach the remote server (replace IP and port as needed):

```bash
cat > <nemoclaw-root>/nemoclaw-blueprint/policies/presets/remote-vllm.yaml << 'EOF'
# SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
# SPDX-License-Identifier: Apache-2.0

preset:
  name: remote-vllm
  description: "Remote vLLM inference server access"

network_policies:
  remote_vllm:
    name: remote_vllm
    endpoints:
      - host: <remote-server-ip>
        port: 8000
        protocol: rest
        enforcement: enforce
        rules:
          - allow: { method: GET, path: "/**" }
          - allow: { method: POST, path: "/**" }
    binaries:
      - { path: /usr/local/bin/openclaw }
      - { path: /usr/local/bin/claude }
EOF
```

---

## Part 3 — Install NemoClaw

### Option A: From cloned repo

```bash
npm install && npm link
cd nemoclaw && npm install && npm run build && cd ..
cd nemoclaw-blueprint && uv sync && cd ..
source ~/.bashrc   # or ~/.zshrc
```

### Option B: Installer script

```bash
curl -fsSL https://www.nvidia.com/nemoclaw.sh | bash
source ~/.bashrc
```

---

## Part 4 — Pre-pull the OpenShell Gateway Image

The gateway image must be present before onboarding or startup will time out waiting for the pull.

```bash
# Check which version openshell requires
openshell --version

# Pre-pull (replace version if different)
docker pull ghcr.io/nvidia/openshell/cluster:0.0.29
```

---

## Part 5 — Onboard Sandbox 1 (Personal / Local vLLM)

```bash
NEMOCLAW_EXPERIMENTAL=1 \
NEMOCLAW_PROVIDER=vllm \
NEMOCLAW_MODEL=Qwen/Qwen3.5-9B \
NEMOCLAW_GATEWAY_START_TIMEOUT=900 \
nemoclaw onboard --agent hermes
```

### Wizard walkthrough

**[1/8] Preflight** — runs automatically.

**[2/8] Starting OpenShell gateway** — k3s initialization takes 60–120s on first run. If it times out:

```bash
NEMOCLAW_EXPERIMENTAL=1 \
NEMOCLAW_PROVIDER=vllm \
NEMOCLAW_MODEL=Qwen/Qwen3.5-9B \
NEMOCLAW_GATEWAY_START_TIMEOUT=900 \
nemoclaw onboard --resume --agent hermes
```

**[3/8] Configuring inference** — with vLLM running and `NEMOCLAW_EXPERIMENTAL=1` set:

```
Inference options:
  1) NVIDIA Endpoints
  2) OpenAI
  3) Other OpenAI-compatible endpoint
  4) Anthropic
  5) Other Anthropic-compatible endpoint
  6) Google Gemini
  7) Local NVIDIA NIM [experimental]
  8) Local vLLM [experimental] — running

Choose [8]:
```

Press Enter to accept option 8. You will see:

```
✓ Using existing vLLM on localhost:8000
Detected model: Qwen/Qwen3.5-9B
```

**[4/8] Setting up inference provider** — runs automatically. Skip Brave Search when prompted.

**[5/8] Messaging channels** — press Enter to skip.

**[6/8] Creating sandbox** — enter name `my-hermes-assistant`.
The Hermes base image build takes ~10 minutes on first run (one-time cost).

**[7/8] Setting up Hermes Agent** — 90s health check runs; may warn on first build, that's normal.

**[8/8] Policy presets** — select **Balanced**. Ensure `local-inference` is checked.

---

## Part 6 — Onboard Sandbox 2 (Team / Remote vLLM)

The Hermes base image is already cached from sandbox 1, so this takes ~1–2 minutes.

```bash
NEMOCLAW_EXPERIMENTAL=1 \
NEMOCLAW_PROVIDER=custom \
NEMOCLAW_ENDPOINT_URL=http://<remote-server-ip>:8000/v1 \
NEMOCLAW_MODEL=<remote-model-id> \
COMPATIBLE_API_KEY=dummy \
NEMOCLAW_GATEWAY_START_TIMEOUT=900 \
CHAT_UI_URL=http://127.0.0.1:8644 \
nemoclaw onboard --agent hermes
```

> **Why `CHAT_UI_URL=http://127.0.0.1:8644`?** Port 8642 is already forwarded for sandbox 1.
> This tells NemoClaw to use host port 8644 for sandbox 2's forward instead.

### Wizard walkthrough

**[3/8] Configuring inference** — choose **3) Other OpenAI-compatible endpoint**.
Press Enter to accept the URL and model name from the env vars.

**[5/8] Messaging channels** — skip.

**[6/8] Creating sandbox** — enter name `hermes-remote`.

**[8/8] Policy presets** — select **Balanced**, and also check `remote-vllm` to allow the sandbox
to reach the remote server.

---

## Part 7 — First-time Startup

### 7.1 Start Hermes in sandbox 1

```bash
nemoclaw my-hermes-assistant connect
```

Inside the sandbox:

```bash
nohup /usr/local/bin/nemoclaw-start > /tmp/gateway.log 2>&1 & disown
curl http://localhost:8642/health
# Expected: {"status": "ok", "platform": "hermes-agent"}

# Add auto-start for future connects
echo 'nohup /usr/local/bin/nemoclaw-start > /tmp/gateway.log 2>&1 & disown' >> ~/.bashrc
exit
```

### 7.2 Start Hermes in sandbox 2 + add the internal port bridge

```bash
nemoclaw hermes-remote connect
```

Inside the sandbox:

```bash
nohup /usr/local/bin/nemoclaw-start > /tmp/gateway.log 2>&1 & disown
curl http://localhost:8642/health
# Expected: {"status": "ok", "platform": "hermes-agent"}

# Internal socat bridge: sandbox:8644 → sandbox:8642
# Needed because openshell forward maps host:8644 → sandbox:8644,
# but Hermes always listens on 8642 inside the sandbox.
socat TCP-LISTEN:8644,bind=0.0.0.0,fork TCP:127.0.0.1:8642 > /dev/null 2>&1 &
curl http://localhost:8644/health
# Expected: {"status": "ok", "platform": "hermes-agent"}

# Add both to auto-start
echo 'nohup /usr/local/bin/nemoclaw-start > /tmp/gateway.log 2>&1 & disown' >> ~/.bashrc
echo 'socat TCP-LISTEN:8644,bind=0.0.0.0,fork TCP:127.0.0.1:8642 > /dev/null 2>&1 &' >> ~/.bashrc
exit
```

### 7.3 Keep sandbox sessions alive with tmux

Hermes runs only while a `nemoclaw connect` session is active. Use tmux so the sessions survive
terminal disconnects:

```bash
tmux new-session -d -s sandbox1 "nemoclaw my-hermes-assistant connect"
tmux new-session -d -s sandbox2 "nemoclaw hermes-remote connect"
```

Verify both are healthy:

```bash
curl http://127.0.0.1:8642/health   # sandbox 1 (via openshell forward set up during onboarding)
curl http://127.0.0.1:8644/health   # sandbox 2
```

To attach and inspect a sandbox without killing it, use `Ctrl+B D` to detach instead of `exit`:

```bash
tmux attach -t sandbox1   # inspect; Ctrl+B D to detach
tmux attach -t sandbox2
```

### 7.4 Host socat bridges (expose to Docker)

`openshell forward` binds to `127.0.0.1` only. Bridge to `0.0.0.0` so Docker containers can reach both:

```bash
socat TCP-LISTEN:8643,bind=0.0.0.0,fork TCP:127.0.0.1:8642 &   # sandbox 1
socat TCP-LISTEN:8645,bind=0.0.0.0,fork TCP:127.0.0.1:8644 &   # sandbox 2
```

---

## Part 8 — Open WebUI Setup

### 8.1 Start Open WebUI

> **Note:** Port 8080 is used by the OpenShell gateway — use `PORT=3000`.

```bash
docker run -d \
  --name open-webui \
  --network host \
  -e OPENAI_API_BASE_URL=http://127.0.0.1:8643/v1 \
  -e OPENAI_API_KEY=dummy \
  -e WEBUI_AUTH=false \
  -e PORT=3000 \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

### 8.2 Add both connections with model prefixes

Both Hermes sandboxes return the same model ID (`hermes-agent`) from `/v1/models`. Use Open WebUI's
**Model ID prefix** field to distinguish them in the model selector.

In Open WebUI → **Settings → Connections**, add a second OpenAI connection:

| Field | Sandbox 1 (local) | Sandbox 2 (remote) |
|---|---|---|
| URL | `http://127.0.0.1:8643/v1` | `http://127.0.0.1:8645/v1` |
| Key | `dummy` | `dummy` |
| Model ID prefix | `qwen3.5-9b` | `qwen3.5-122b` |

After saving both connections you will see two entries in the model selector:
- `qwen3.5-9b/hermes-agent` — personal sandbox backed by local Qwen3.5-9B
- `qwen3.5-122b/hermes-agent` — team sandbox backed by remote Qwen3.5-122B

### 8.3 Access from your local browser

On your **local machine**, open an SSH tunnel:

```bash
ssh -L 3000:localhost:3000 <user>@<remote-ip>
```

Keep that terminal open, then open `http://localhost:3000` in your browser.

---

## Part 9 — Daily Usage

Every time after a reboot or sandbox restart, run these steps in order.

### Step 1 — Start local vLLM (sandbox 1 only)

```bash
docker start vllm-qwen

# Verify (wait ~60s for model to load)
curl -s http://127.0.0.1:8000/v1/models | jq '.data[].id'
```

### Step 2 — Launch sandbox sessions in tmux

```bash
tmux new-session -d -s sandbox1 "nemoclaw my-hermes-assistant connect"
tmux new-session -d -s sandbox2 "nemoclaw hermes-remote connect"
```

The `~/.bashrc` auto-start entries handle Hermes startup automatically. Verify:

```bash
curl http://127.0.0.1:8642/health   # sandbox 1
curl http://127.0.0.1:8644/health   # sandbox 2
```

### Step 3 — Start host socat bridges

```bash
socat TCP-LISTEN:8643,bind=0.0.0.0,fork TCP:127.0.0.1:8642 &
socat TCP-LISTEN:8645,bind=0.0.0.0,fork TCP:127.0.0.1:8644 &
```

### Step 4 — Start Open WebUI

```bash
docker start open-webui
```

### Step 5 — Access from local browser

```bash
ssh -L 3000:localhost:3000 <user>@<remote-ip>
```

Open `http://localhost:3000` and select either `qwen3.5-9b/hermes-agent` or `qwen3.5-122b/hermes-agent`.

### Step 6 — Shutdown

```bash
# Kill tmux sandbox sessions
tmux kill-session -t sandbox1
tmux kill-session -t sandbox2

# Stop host socat bridges
pkill socat

# Stop Open WebUI and local vLLM
docker stop open-webui
docker stop vllm-qwen
```

---

## Alternative: Cloud Endpoints Instead of Local/Remote vLLM

| Provider | Env vars |
|---|---|
| NVIDIA Endpoints | `NEMOCLAW_PROVIDER=build NVIDIA_API_KEY=nvapi-...` |
| OpenAI | `NEMOCLAW_PROVIDER=openai OPENAI_API_KEY=sk-...` |
| Anthropic | `NEMOCLAW_PROVIDER=anthropic ANTHROPIC_API_KEY=sk-ant-...` |
| Google Gemini | `NEMOCLAW_PROVIDER=gemini GEMINI_API_KEY=AIza...` |
| Any OpenAI-compatible | `NEMOCLAW_PROVIDER=custom NEMOCLAW_ENDPOINT_URL=https://...` |

To switch inference on an existing sandbox:

```bash
NEMOCLAW_EXPERIMENTAL=1 nemoclaw onboard --resume
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Gateway start times out | Pre-pull `ghcr.io/nvidia/openshell/cluster:<version>` and set `NEMOCLAW_GATEWAY_START_TIMEOUT=900` |
| `K8s namespace not ready` | Disk full — run `docker image prune -f` and free space, then retry |
| `invalid peer certificate: UnknownIssuer` | Run `openshell gateway destroy -g nemoclaw` then re-onboard without `--resume` |
| vLLM not listed in wizard | vLLM not running or `NEMOCLAW_EXPERIMENTAL=1` not set |
| Remote vLLM crashes during onboard probe | Server missing `--tool-call-parser hermes` and/or `--enable-auto-tool-choice` |
| Hermes context window error | Restart vLLM with `--max-model-len 131072` (minimum 65536) |
| Open WebUI shows no models | Use port 8643/8645 (socat bridge) not 8642/8644 directly |
| Only one `hermes-agent` in Open WebUI | Set a different **Model ID prefix** per connection in Settings → Connections |
| `Port 8642 already forwarded` on second onboard | Add `CHAT_UI_URL=http://127.0.0.1:8644` to the onboard command |
| Sandbox 2 health check fails from host | Internal socat bridge missing — connect to sandbox and run: `socat TCP-LISTEN:8644,bind=0.0.0.0,fork TCP:127.0.0.1:8642 > /dev/null 2>&1 &` |
| Hermes stops when terminal closes | Use tmux: `tmux new-session -d -s sandbox1 "nemoclaw <name> connect"` |
| `nemoclaw: command not found` | Run `source ~/.bashrc` or add `$(npm config get prefix)/bin` to PATH |
| Port forward drops | Re-run `openshell forward start --background <port> <sandbox-name>` |

---

## Quick Reference

| Task | Command |
|---|---|
| Check local vLLM | `curl -s http://127.0.0.1:8000/v1/models` |
| Check sandbox 1 (Hermes) | `curl http://127.0.0.1:8642/health` |
| Check sandbox 2 (Hermes) | `curl http://127.0.0.1:8644/health` |
| Attach to sandbox 1 session | `tmux attach -t sandbox1` (Ctrl+B D to detach) |
| Attach to sandbox 2 session | `tmux attach -t sandbox2` (Ctrl+B D to detach) |
| Sandbox status | `nemoclaw <name> status` |
| Sandbox logs | `nemoclaw <name> logs --follow` |
| Switch inference | `NEMOCLAW_EXPERIMENTAL=1 nemoclaw onboard --resume` |
| Rebuild sandbox | `nemoclaw <name> rebuild` |
| List sandboxes | `openshell sandbox list` |
| Apply network policy | `nemoclaw <name> policy-add <preset> --yes` |
| List applied policies | `nemoclaw <name> policy-list` |
