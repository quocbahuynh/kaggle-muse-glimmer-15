# Kaggle Muse Glimmer 1.5 (30B) — Coding Agent Server

Run **Muse Glimmer 1.5 (30B, Q4_K)** as an OpenAI-compatible API on **Kaggle GPU T4 × 2** using `llama-server` and a free **ngrok static domain**. Optimized for coding agents like **OpenCode**, **Cline**, and **Roo Code**.

```text
IDE (OpenCode / Cline / Roo Code) ──► ngrok static URL ──► Kaggle 2×T4 (llama-server)
```

## Features

- **Pure `llama-server`:** Uses the text-only GGUF (`15.7 GB`) without Vision/DFlash overhead.
- **T4-optimized:** Splits layers across both T4 GPUs with `--flash-attn off`.
- **Agent-ready:** Configured with `-np 1` (prompt caching), `32K` context, `--jinja` (tool calling), and `--api-key` auth.
- **Static URL:** Uses a free ngrok static domain so you never have to update your IDE config.

## Repository Structure

| File | Description |
| :--- | :--- |
| `01-download-model-dataset.ipynb` | *(Optional)* Downloads the GGUF model to cache it as a Kaggle Private Dataset. |
| `02-muse-glimmer-agent-server.ipynb` | Runs `llama-server` on 2×T4 GPUs and exposes it via ngrok. |

## Prerequisites

1. A **Kaggle** account (phone-verified for GPU & Internet access).
2. A free **ngrok** account ([dashboard.ngrok.com](https://dashboard.ngrok.com)):
   - Create a static domain under **Domains** (`<your-domain>.ngrok-free.dev`).
   - Copy your token from **Your Authtoken**.

## Quick Setup

### 1. (Optional) Cache the Model in a Kaggle Private Dataset

Skip re-downloading `15.7 GB` on every session (saves several minutes of startup time):

1. Import **`01-download-model-dataset.ipynb`** into Kaggle.
2. Set **Accelerator** to **CPU** and **Internet** to **ON**.
3. Click **Save Version → Save & Run All**.
4. Once finished, go to **Output → New Dataset** and save it as **Private**.

<details>
<summary>Alternative: Manual download command (if not using the notebook)</summary>

```bash
!curl -fL -o /kaggle/working/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
  [https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/resolve/main/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/resolve/main/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf)
```
</details>

### 2. Run the Server Notebook

1. Import **`02-muse-glimmer-agent-server.ipynb`** into Kaggle and configure:
   - **Accelerator:** `GPU T4 x2`
   - **Internet:** `ON`
   - **Input (optional):** Attach your Private Dataset from Step 1 (make sure the dataset path in the notebook matches yours). If skipped, the script automatically downloads the model to `/tmp` via `aria2c`, which adds a few minutes per session.
2. Go to **Add-ons → Secrets**, add and **enable** both:
   - `NGROK_TOKEN`: Your ngrok authtoken.
   - `API_KEY`: Any custom secret string you invent (e.g., `sk-kaggle-muse-xxxx`).
3. Update `STATIC_DOMAIN` in the notebook cell to your ngrok domain and run all cells.

## Verify Connection

Once the server prints that it is ready, test the endpoint from your local machine:

```bash
curl -sS https://<your-domain>.ngrok-free.dev/v1/models \
  -H "Authorization: Bearer <your-api-key>"
```

## Coding Agent Config

### OpenCode (`~/.config/opencode/opencode.json`)

```json
{
  "$schema": "[https://opencode.ai/config.json](https://opencode.ai/config.json)",
  "provider": {
    "kaggle-muse": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Kaggle Muse 1.5",
      "options": {
        "baseURL": "https://<your-domain>.ngrok-free.dev/v1",
        "apiKey": "<your-api-key>"
      },
      "models": {
        "muse-glimmer-1.5": {
          "name": "Muse Glimmer 1.5 (Kaggle 2xT4)",
          "limit": {
            "context": 32768,
            "output": 8192
          }
        }
      }
    }
  }
}
```

### Cline / Roo Code / Continue

- **Provider:** OpenAI Compatible
- **Base URL:** `https://<your-domain>.ngrok-free.dev/v1`
- **API Key:** `<your-api-key>`
- **Model ID:** `muse-glimmer-1.5`
- **Context Window:** `32768`

## Notes & Troubleshooting

- **Save GPU quota (30h/week):** Always click **Stop Session** when done. Use **Quick Save** instead of **Save & Run All** for the server notebook.
- **Stuck on `Adding data...`:** Check **Active Events** (bottom-left on Kaggle) and stop any other running GPU sessions.
- **ngrok warning page:** Standard OpenAI-compatible API clients bypass it automatically; if testing in a browser or custom client, you may need to send the `ngrok-skip-browser-warning: true` header.
- **Speed tip:** Use `reasoning_effort: "low"` or `"medium"` for faster tool-calling loops on T4.
