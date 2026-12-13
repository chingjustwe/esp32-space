# Self-Hosting `xiaozhi-esp32-server` on a 2C4G Server

Research notes and a recommended deployment for the board described in
[`../README.md`](../README.md). Facts below were checked on **2026-12-13**; provider
quotas change often, so treat the numbers as a snapshot and verify in the vendor
console before relying on them.

## 1. Why the current attempt runs out of memory

The default `selected_module.ASR` is `FunASR` (`type: fun_local`), which loads
`SenseVoiceSmall` with PyTorch **on the server**:

- `model.pt` is about 936–949 MB on disk.
- Loading it into PyTorch peaks at roughly 2–3 GB of RAM, before Docker, Python,
  ffmpeg/libopus, and the OS.
- A 2C4G box that also runs `opencode`, Docker, and system services will thrash
  swap and may be OOM-killed.
- Historical bug: if the default ASR was not FunASR but an agent selected it,
  **every WebSocket connection loaded its own model copy (~3 GB)**. Fixed by
  PR #3577 (merged 2026-12-03); older revisions are affected.

Official minimums from the project README:

| Deployment | ASR | CPU / RAM |
| --- | --- | --- |
| Server-only (minimal) | All API | 2C / 2G |
| Server-only (minimal) | Local FunASR | 2C / 4G |
| Full module (console + DB) | All API | 2C / 4G |
| Full module (console + DB) | Local FunASR | 4C / 8G |

A 2C4G box is only enough for local ASR when it is dedicated to that single job.
It is **not** enough for local ASR alongside `opencode` or a full-module deploy.

## 2. Deployment modes

Prefer **server-only (minimal)**: one Python container, config in
`data/.config.yaml`, no MySQL/Redis, lower memory. The full module adds a web
console and databases and is overkill for one device.

Relevant endpoints in server-only mode:

- WebSocket: `ws://<host>:8000/xiaozhi/v1/`
- OTA: `http://<host>:8003/xiaozhi/ota/`

Since version 0.8.2 the published Docker images are **x86-only**; ARM64 requires
a local rebuild. Check with `uname -m`.

## 3. Free API options (snapshot 2026-12-13)

### ASR

| Provider | Free quota | Type | Notes |
| --- | --- | --- | --- |
| Alibaba Bailian Paraformer realtime | **10 h / month** (auto-granted on the 1st) | Recurring | Beijing region only; use `AliyunBLStreamASR`, `model: paraformer-realtime-v2` |
| Tencent Cloud realtime ASR | 5 h / month | Recurring | Plus one-time new-user packs |
| Tencent Cloud one-sentence ASR | 5000 calls / month | Recurring | Short clips |
| Volcengine Doubao streaming ASR 2.0 | 20 h | Trial, valid 6 months | `DoubaoStreamASRV2`; good Chinese accuracy |
| iFlytek voice dictation | New-user trial | Trial | Amount is console-dependent |

### TTS

| Provider | Free quota | Type | Notes |
| --- | --- | --- | --- |
| EdgeTTS (Microsoft) | Unlimited | Free | Project default; unofficial endpoint, can break (a 403 issue was fixed in v0.9.8); do not use via a proxy |
| Tencent Cloud basic/premium voices | **8,000,000 chars** | One-time, 3 months | Best long-lived free buffer |
| Tencent Cloud large-model voices | 100,000 chars | One-time | |
| Tencent Cloud super-natural voices | 20,000 chars | One-time | |
| Volcengine Doubao TTS | 20,000 chars or 20,000 calls | Trial, 6 months | Streaming variant available |
| iFlytek online TTS | **500 calls / day** | Recurring | Free basic voices only |
| CosyVoice / SiliconFlow | Partial | Varies | Check vendor page |

### LLM

- Zhipu `glm-4.7-flash` is free (200K context, 128K output) and supports
  function calling; the older `GLM-4-Flash-250414` is also listed as free
  (128K context). Both require an API key (`ChatGLMLLM`).
- Alibaba `qwen-flash` (`AliLLM`) is paid but cheap.

## 4. Recommended selection for a 2C4G, single-device setup

**Primary: zero-cost, server-only deployment**

| Module | Choice | Why |
| --- | --- | --- |
| VAD | `SileroVAD` | Local, small |
| ASR | `AliyunBLStreamASR` (`paraformer-realtime-v2`) | 10 h/month recurring free; streaming |
| LLM | `ChatGLMLLM` (`glm-4.7-flash`) | Free, supports function calling |
| TTS | `EdgeTTS` | Free, no key |
| Intent | `function_call` | Needed for volume/brightness/MCP-style tools |
| Memory | `nomem` | Lowest overhead |
| Deploy | Server-only Docker | Avoid MySQL/Redis and the web console |

Expected result: no local ASR model, so memory stays low and the 2C4G box is
sufficient. Swap thrashing should disappear.

**Latency-first alternative**

- ASR: `DoubaoStreamASRV2` (20 h trial) or `AliyunBLStreamASR`
- TTS: `HuoshanDoubleStreamTTS` (trial) or `TencentTTS` (free chars)
- LLM: `AliLLM` (`qwen-flash`)

**Fallback if EdgeTTS is unstable**

- Switch TTS to `TencentTTS` and use the 8,000,000-character free package.

## 5. Minimal `data/.config.yaml` override

Deep-merge overrides; keep only what is needed. Replace placeholders with keys
from the vendor consoles. Do not commit this file.

```yaml
selected_module:
  VAD: SileroVAD
  ASR: AliyunBLStreamASR
  LLM: ChatGLMLLM
  VLLM: ChatGLMVLLM
  TTS: EdgeTTS
  Memory: nomem
  Intent: function_call

server:
  # Address returned to the device by the OTA endpoint.
  # Must be reachable from the device; use a public domain + TLS for remote use.
  websocket: ws://<SERVER_HOST_OR_IP>:8000/xiaozhi/v1/

ASR:
  AliyunBLStreamASR:
    type: aliyunbl_stream
    api_key: "<ALIYUN_BAILIAN_API_KEY>"
    model: paraformer-realtime-v2
    sample_rate: 16000
    semantic_punctuation_enabled: false
    max_sentence_silence: 200

LLM:
  ChatGLMLLM:
    type: openai
    model_name: glm-4.7-flash
    url: https://open.bigmodel.cn/api/paas/v4/
    api_key: "<ZHIPU_API_KEY>"

VLLM:
  ChatGLMVLLM:
    type: openai
    model_name: glm-4v-flash
    url: https://open.bigmodel.cn/api/paas/v4/
    api_key: "<ZHIPU_API_KEY>"

TTS:
  EdgeTTS:
    type: edge
    voice: zh-CN-XiaoxiaoNeural
```

Notes:

- The project default config already contains the provider definitions; the
  override only needs the values above.
- If the device connects over the public internet, use `wss://` with a valid
  TLS certificate and enable `server.auth` / device allow-listing. Do not expose
  the server unauthenticated.
- Streaming ASR/TTS matters for perceived latency; non-streaming adds roughly
  one second or more.

## 6. Hand-off brief for the server-side agent

Copy the block below to the OpenCode instance running on the 2C4G server.

```text
Task: deploy xiaozhi-esp32-server in server-only (minimal) mode on this 2C4G
host and configure it for remote API ASR/LLM/TTS. Do NOT run local FunASR and do
NOT deploy the full module (no MySQL/Redis/web console).

Context:
- Host currently runs OpenCode and had a previous failed deploy that exhausted
  memory/swap because the default local FunASR was loaded.
- Project: https://github.com/xinnan-tech/xiaozhi-esp32-server
- Official images are x86-only since v0.8.2. Verify `uname -m` is x86_64.

Steps:
1. Inspect the host before changing anything:
   - `free -h`, `swapon --show`, `uname -m`
   - `docker ps -a`, `docker stats --no-stream`
   - `dmesg -T | grep -iE "out of memory|oom|killed process"`
   Report findings.
2. Stop and remove the previous failed xiaozhi container(s) only. Do not delete
   unrelated containers or user data. Ask before removing volumes.
3. Deploy the minimal/server-only Docker setup from the project docs
   (`docs/Deployment.md`, "方式一 Docker只运行Server"). Create the directory
   layout `xiaozhi-server/{data,models}`. Do NOT download SenseVoiceSmall.
4. Create `xiaozhi-server/data/.config.yaml` using the override in section 5 of
   docs/self-hosting-xiaozhi-server.md (ASR AliyunBLStreamASR, LLM ChatGLMLLM,
   TTS EdgeTTS). Ask the user for the Aliyun Bailian and Zhipu API keys if they
   are not already provided. Never print or commit secrets.
5. Set `server.websocket` to a device-reachable address. For a public cloud
   host, prefer a domain with TLS (`wss://`). Do not use `localhost` or
   `127.0.0.1`. Enable auth/allow-listing before exposing ports publicly.
6. Start with `docker compose up -d` and verify logs show the OTA and WebSocket
   addresses. Confirm the container is not swapping:
   `docker stats --no-stream`, `free -h`.
7. Report back: deployed version, OTA URL, WebSocket URL, container status,
   resident memory, and any errors. Do not change the device's OTA URL; that is
   a separate device-side step.

Constraints:
- No local ASR model on this host.
- No full-module install on 2C4G.
- Do not commit secrets, generated files, or vendor keys.
- Leave unrelated services and files untouched.
```

## 7. Device-side step (separate)

After the server is healthy, point the board at it:

- Enter provisioning mode and set the OTA URL under the "Advanced" tab, or
  rebuild firmware with `CONFIG_OTA_URL`.
- The current device already uses a non-official OTA host, so its OTA URL has
  been changed before; changing it again should be possible.
- This repository has no firmware source, so device-side changes are out of
  scope here. See `README.md` for the verified device state.

## 8. Sources

Official project and docs:

- https://github.com/xinnan-tech/xiaozhi-esp32-server
- https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/Deployment.md
- https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/Deployment_all.md
- https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/FAQ.md
- https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/main/xiaozhi-server/config.yaml
- Local ASR per-connection memory fix: PR #3577, merged 2026-12-03

Provider pricing / free quotas:

- Tencent Cloud ASR billing (updated 2026-11-19):
  https://cloud.tencent.com/document/product/1093/35686
- Tencent Cloud TTS billing (updated 2026-10-26):
  https://cloud.tencent.com/document/product/1073/34112
- Volcengine Doubao voice billing (updated 2026-11-23):
  https://www.volcengine.com/docs/6561/1359369
- Alibaba Model Studio pricing (updated 2026-12-10):
  https://help.aliyun.com/zh/model-studio/model-pricing
- Alibaba Bailian free-quota rules:
  https://help.aliyun.com/zh/model-studio/new-free-quota
- Zhipu BigModel API pricing (free models listed):
  https://docs.bigmodel.cn/cn/guide/start/pricing
- Zhipu model overview:
  https://docs.bigmodel.cn/cn/guide/start/model-overview
- iFlytek online TTS free trial (500 calls/day):
  https://www.xfyun.cn/doc/tts/online_tts/tts_description.html
- Self-hosting overview: https://xiaozhi.dev/docs/usage/self-hosted-server
