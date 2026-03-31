# 🎨 Free AI Image Generation API

A free, self-hosted AI image generation API powered by **Cloudflare Workers AI** — no paid subscriptions, no third-party API keys. Just deploy and generate.

> ✨ Up to **100,000 free image generation requests per day** using Cloudflare's free tier.

---

## 📌 What Is This?

This tool lets you deploy your own image generation API endpoint in minutes using Cloudflare Workers and their built-in AI models (Stable Diffusion XL). Once deployed, you can call the API from any app, script, or agent with a simple HTTP POST request.

**Perfect for:**
- Blog publishing agents that need AI-generated cover images
- Personal projects needing free image generation
- Developers who want a private, self-hosted alternative to paid image APIs

---

## ⚙️ Prerequisites

Before you begin, make sure you have:

- A free [Cloudflare account](https://dash.cloudflare.com/sign-up)
- A [GitHub account](https://github.com) (optional, for version control)
- `curl` or any HTTP client to test the API

---

## 🚀 Setup Guide

### Step 1 — Create a Cloudflare Worker

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. In the left sidebar, click **Compute → Workers & Pages**
3. Click **Create** → **Start with Hello World**
4. Give your worker a name (e.g. `free-image-generation-api`)
5. Click **Deploy**

---

### Step 2 — Add the Worker Code

1. In your worker dashboard, click **Edit Code**
2. Delete all the default Hello World code
3. Copy the contents of [`worker.js`](./worker.js) from this repo
4. Paste it into the editor
5. Click **Save and Deploy**

---

### Step 3 — Set Your API Key

1. Go to your worker's **Settings → Variables**
2. Under **Environment Variables**, click **Add variable**
3. Set:
   - **Name:** `API_KEY`
   - **Value:** any strong secret string you choose
4. Click **Save and Deploy**

> 🔒 Keep your API key private. Never commit it to GitHub.

---

### Step 4 — Enable Workers AI

1. In the Cloudflare dashboard, go to **Workers & Pages → AI**
2. Enable **Workers AI** (free tier is sufficient)

---

### Step 5 — Add the AI Binding

> ⚠️ This step is critical — without it, the worker cannot access any AI models.

1. Go to your worker's **Settings → Variables**
2. Scroll down to **Service bindings**
3. Click **Add binding**
4. Set:
   - **Variable name:** `AI`
   - **Service:** select **Workers AI** from the dropdown
5. Click **Save and Deploy**

---

### Step 6 — Get Your API URL

Your worker is now live at:

```
https://<your-worker-name>.<your-cloudflare-subdomain>.workers.dev
```

You can find the exact URL on your worker's overview page.

---

## 🧪 How to Run / Test

### Using curl (Linux / Mac / Windows with curl.exe)

```bash
curl -X POST https://<your-worker-url> \
  -H "Authorization: Bearer your-secret-api-key" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A futuristic city at sunset"}' \
  --output image.jpg
```

**On Windows PowerShell**, use `curl.exe` and a body file:

```powershell
echo '{"prompt": "A futuristic city at sunset"}' > body.json

curl.exe -X POST https://<your-worker-url> `
  -H "Authorization: Bearer your-secret-api-key" `
  -H "Content-Type: application/json" `
  -d @body.json `
  --output image.jpg
```

### Using JavaScript (in your app or agent)

```javascript
const response = await fetch("https://<your-worker-url>", {
  method: "POST",
  headers: {
    "Authorization": "Bearer your-secret-api-key",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ prompt: "A cute robot cooking breakfast" }),
});

const blob = await response.blob();
const imgUrl = URL.createObjectURL(blob);
```

### Using Python

```python
import requests

response = requests.post(
    "https://<your-worker-url>",
    headers={
        "Authorization": "Bearer your-secret-api-key",
        "Content-Type": "application/json",
    },
    json={"prompt": "A mountain landscape at dawn"},
)

with open("image.jpg", "wb") as f:
    f.write(response.content)

print("Image saved as image.jpg")
```

---

## 📁 Project Structure

```
free-image-generation-api/
├── worker.js          # Cloudflare Worker — the API logic
├── frontend_demo.html # Optional browser-based demo UI
├── .gitignore         # Ignores .env and other sensitive files
└── README.md          # You are here
```

---

## 🔒 Security Tips

- Never hardcode your API key in any file that gets pushed to GitHub
- Store it locally in a `.env` file and add `.env` to your `.gitignore`
- Rotate your key in Cloudflare if it's ever exposed

```bash
# .env (never commit this)
API_KEY=your-secret-key-here
```

```bash
# .gitignore
.env
```

---

## 📊 Free Tier Limits

| Resource | Free Allowance |
|---|---|
| Requests per day | 100,000 |
| Cloudflare Workers | Free |
| Workers AI models | Free tier included |
| Custom domain | Optional |

See [Cloudflare Workers AI Pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/) for full details.

---

## 🤖 Available Models

The default model is **Stable Diffusion XL**. You can swap it out in `worker.js` for other supported Cloudflare AI image models. See the full list at [Cloudflare Workers AI Models](https://developers.cloudflare.com/workers-ai/models/).

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

⭐ **Star this repo if it helped you!**