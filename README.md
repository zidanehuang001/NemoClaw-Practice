# NemoClaw + Hermes Agent: Complete Setup Guide

## Prerequisites

- **GPU:** NVIDIA RTX 6000 Ada (48GB) or similar
- **Software:** Git, Docker (with NVIDIA Container Toolkit), Node.js 22.16+, Python 3.11+, `uv`, `socat`

```bash
sudo apt-get install -y socat
```

---

## Part 1 — Deploy vLLM with Qwen3.5-9B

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
- `--max-model-len 131072` — Hermes Agent requires at least 64K context; Qwen3.5-9B supports 128K natively and fits comfortably on 48GB with `--gpu-memory-utilization 0.85`
- `--tool-call-parser hermes` — Qwen3.5 uses Hermes-format tool calls matching what Hermes Agent expects

### 1.2 Wait for model to load

```bash
docker logs -f vllm-qwen
# Ready when you see: "Application startup complete"
```

### 1.3 Verify

```bash
curl -s http://127.0.0.1:8000/v1/models | jq '.data[].id'
# Expected: "Qwen/Qwen3.5-9B"
```

---

## Part 2 — Install NemoClaw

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

## Part 3 — Pre-pull the OpenShell Gateway Image

The gateway image must be present before onboarding or startup will time out waiting for the pull.

```bash
# Check which version openshell requires
openshell --version

# Pre-pull (replace version if different)
docker pull ghcr.io/nvidia/openshell/cluster:0.0.29
```

---

## Part 4 — Onboard NemoClaw with Hermes Agent + vLLM

```bash
NEMOCLAW_EXPERIMENTAL=1 \
NEMOCLAW_PROVIDER=vllm \
NEMOCLAW_MODEL=Qwen/Qwen3.5-9B \
NEMOCLAW_GATEWAY_START_TIMEOUT=900 \
nemoclaw onboard --agent hermes
```

### Wizard walkthrough

**[1/8] Preflight** — runs automatically, no input needed.

**[2/8] Starting OpenShell gateway** — k3s initialization takes 60–120s on first run after
image pre-pull. If it times out, retry with `--resume` and the same env vars:

```bash
NEMOCLAW_EXPERIMENTAL=1 \
NEMOCLAW_PROVIDER=vllm \
NEMOCLAW_MODEL=Qwen/Qwen3.5-9B \
NEMOCLAW_GATEWAY_START_TIMEOUT=900 \
nemoclaw onboard --resume --agent hermes
```

**[3/8] Configuring inference** — with vLLM running and `NEMOCLAW_EXPERIMENTAL=1` set, the
wizard detects vLLM and shows the full provider list:

```
Detected local inference option: vLLM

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

Press `8` then Enter (or just Enter since it is pre-selected). You will then see:

```
✓ Using existing vLLM on localhost:8000
Detected model: Qwen/Qwen3.5-9B
ℹ Using chat completions API (tool-call-parser requires /v1/chat/completions)
```

When asked for the model name, press Enter to accept `Qwen/Qwen3.5-9B` from the env var.

> **Note:** If option 8 is missing, vLLM was not detected on port 8000 or `NEMOCLAW_EXPERIMENTAL=1`
> was not set. Verify `curl http://127.0.0.1:8000/v1/models` returns results, then re-run
> onboard with the env vars above.

**[4/8] Setting up inference provider** — runs automatically. You should see:

```
✓ Created provider vllm-local
✓ Inference route set: vllm-local / Qwen/Qwen3.5-9B
```

Then answer:

```
Enable Brave Web Search? [y/N]:    ← press Enter to skip
```

**[5/8] Messaging channels** — press Enter to skip (Telegram/Discord/Slack are optional).

**[6/8] Creating sandbox** — enter your sandbox name, e.g. `my-hermes-assistant`.
The Hermes base image build takes ~10 minutes on first run (downloads Python deps and
`hermes-agent`). This is a one-time cost.

**[7/8] Setting up Hermes Agent** — a 90s health check runs. It may warn that Hermes did not
respond in time — this is normal on first build. Onboarding continues regardless.

**[8/8] Policy presets** — select **Balanced** (default) and press Enter. On the presets
screen press Enter again to confirm defaults. `local-inference` must be checked to allow
Hermes to reach vLLM.

---

## Part 5 — First-time Hermes Startup

### 5.1 Connect to the sandbox and start Hermes

```bash
nemoclaw <sandbox-name> connect
```

Inside the sandbox, start Hermes manually (required on first connect):

```bash
/usr/local/bin/nemoclaw-start &
```

Wait for:

```
[gateway] Hermes API: http://127.0.0.1:8642/v1
[gateway] Health:     http://127.0.0.1:8642/health
[gateway] Connect any OpenAI-compatible frontend to this endpoint.
```

**One-time setup — enable auto-start on future connects:**

```bash
echo '/usr/local/bin/nemoclaw-start > /tmp/gateway.log 2>&1 &' >> ~/.bashrc
```

Then exit the sandbox:

```bash
exit
```

> After adding the `~/.bashrc` entry, Hermes starts automatically every time you run
> `nemoclaw <sandbox-name> connect` — no manual start needed.

### 5.2 Forward Hermes port (new terminal on host)

```bash
openshell forward start --background 8642 <sandbox-name>
curl http://127.0.0.1:8642/health
# Expected: {"status": "ok", "platform": "hermes-agent"}
```

### 5.3 Expose port to Docker

`openshell forward` binds only to `127.0.0.1` which Docker containers cannot reach.
Bridge it to `0.0.0.0` with socat:

```bash
socat TCP-LISTEN:8643,bind=0.0.0.0,fork TCP:127.0.0.1:8642 &
```

### 5.4 Start Open WebUI

> **Note:** Port 8080 is used by the OpenShell gateway — use `PORT=3000` for Open WebUI.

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

### 5.5 Access from your local browser

On your **local machine**, open an SSH tunnel:

```bash
ssh -L 3000:localhost:3000 <user>@<remote-ip>
```

Keep that terminal open, then open `http://localhost:3000` in your browser.

Click **选择模型 / Select Model** at the top and choose **hermes-agent**.

---

## Part 6 — Daily Usage

Every time after a reboot or sandbox restart, run these steps in order.

### Step 1 — Start vLLM

```bash
docker start vllm-qwen

# Verify (wait ~60s for model to load)
curl -s http://127.0.0.1:8000/v1/models | jq '.data[].id'
```

### Step 2 — Connect sandbox (Hermes starts automatically)

```bash
nemoclaw <sandbox-name> connect
```

If the auto-start `~/.bashrc` entry was added during first-time setup, Hermes starts
automatically. Verify in the sandbox:

```bash
curl http://localhost:8642/health
# Expected: {"status": "ok", "platform": "hermes-agent"}
exit
```

If not yet set up, start manually and add the entry:

```bash
/usr/local/bin/nemoclaw-start &
echo '/usr/local/bin/nemoclaw-start > /tmp/gateway.log 2>&1 &' >> ~/.bashrc
exit
```

### Step 3 — Forward ports (new terminal on remote machine)

```bash
openshell forward start --background 8642 <sandbox-name>
socat TCP-LISTEN:8643,bind=0.0.0.0,fork TCP:127.0.0.1:8642 &
```

### Step 4 — Start Open WebUI

```bash
docker start open-webui
```

### Step 5 — Access from local browser

On your local machine:

```bash
ssh -L 3000:localhost:3000 <user>@<remote-ip>
```

Open `http://localhost:3000` and select **hermes-agent**.

### Step 6 — Shutdown

```bash
# Stop port forward and socat
openshell forward stop 8642 <sandbox-name>
pkill socat

# Stop Open WebUI and vLLM
docker stop open-webui
docker stop vllm-qwen
```

---

## Alternative: Remote Endpoints Instead of Local vLLM

If you prefer a cloud provider, replace the `NEMOCLAW_PROVIDER` and `NEMOCLAW_MODEL` env vars:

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
| Hermes context window error | Restart vLLM with `--max-model-len 131072` |
| Open WebUI shows no models | Use port 8643 (socat bridge) not 8642 directly |
| `nemoclaw: command not found` | Run `source ~/.bashrc` or add `$(npm config get prefix)/bin` to PATH |
| Port forward drops | Re-run `openshell forward start --background 8642 <sandbox-name>` |

---

## Quick Reference

| Task | Command |
|---|---|
| Check vLLM | `curl -s http://127.0.0.1:8000/v1/models` |
| Check Hermes | `curl http://127.0.0.1:8642/health` |
| Sandbox status | `nemoclaw <name> status` |
| Sandbox logs | `nemoclaw <name> logs --follow` |
| Switch inference | `NEMOCLAW_EXPERIMENTAL=1 nemoclaw onboard --resume` |
| Rebuild sandbox | `nemoclaw <name> rebuild` |
| List sandboxes | `openshell sandbox list` |
