# FreeLLMAPI Deployment Guide

This guide covers how to deploy **FreeLLMAPI** (API proxy + unified dashboard) to the cloud or on your own server.

---

## Architecture Overview

FreeLLMAPI is a unified router that aggregates free-tier endpoints across 80+ LLM providers:
- **Backend**: Node.js & Express server serving OpenAI-compatible `/v1` routes.
- **Frontend**: Vite + React dashboard for managing keys, viewing quotas, and tracking analytics.
- **Database**: Embedded SQLite database (`better-sqlite3`) storing encrypted keys and rate-limit states.
- **Background Schedulers**: Continuous workers that monitor provider health, cooldowns, and catalog updates.

---

## Method 1: Deploy on Railway (Recommended & Fastest)

Railway provides persistent container hosting with persistent disk storage for SQLite, making it the ideal host.

### Step 1: Fork or Clone This Repository
1. Fork this repository (`freellmapi36-svg/free-server`) to your own GitHub account, or clone it:
   ```bash
   git clone https://github.com/freellmapi36-svg/free-server.git
   ```

### Step 2: Create a Project on Railway
1. Go to [railway.com](https://railway.com) and log in with your GitHub account.
2. Click **New Project** → **Deploy from GitHub repo**.
3. Select your repository from the list.

### Step 3: Add a Persistent Volume (Critical for SQLite)
FreeLLMAPI saves user accounts, encrypted API keys, and rate-limit states in SQLite. A persistent volume ensures data is not lost on redeployments:
1. Click on your newly created service box in Railway.
2. Navigate to the **Volumes** tab.
3. Click **Add Volume**.
4. Set the **Mount Path** to:
   ```text
   /app/server/data
   ```

### Step 4: Add Environment Variables
Navigate to the **Variables** tab of the service and add:
- `PORT`: `3001`
- `ENCRYPTION_KEY`: A 64-character hexadecimal key used to encrypt stored provider API keys.
  Generate one easily by running this command in your local terminal:
  ```bash
  node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
  ```

### Step 5: Generate Public Domain
1. In the service, go to **Settings** → **Networking**.
2. Click **Generate Domain**.
3. Your deployment will receive a public URL (e.g., `https://your-app-name.up.railway.app`).

### Step 6: First-Run Account Creation & Setup Code
1. Open your generated Railway domain in a browser.
2. Fill in your **Email** and **Password**.
3. To obtain the required **Setup code**:
   - Open Railway → Click on your service → Click on **View Logs** (or the active deployment logs).
   - Find the log line:
     ```text
     First-run setup code: XXXXXXXXXX
     ```
   - Copy this 10-character code, paste it into the **Setup code** field in the web dashboard, and click **Create account**.

---

## Method 2: Self-Host with Docker Compose (Local or VPS)

If you have a Linux VPS (Ubuntu/Debian), Raspberry Pi, or local computer with Docker installed:

1. Clone the repository:
   ```bash
   git clone https://github.com/freellmapi36-svg/free-server.git
   cd free-server
   ```

2. Start the container using Docker Compose:
   ```bash
   docker compose up -d
   ```

3. Open your browser:
   - Navigate to `http://localhost:3001` (or `http://<your-server-ip>:3001`).
   - Find the setup code in the Docker logs:
     ```bash
     docker compose logs
     ```

---

## Method 3: Deploy on Render

1. Go to [render.com](https://render.com) and create a **New Web Service**.
2. Connect your GitHub repository.
3. Select **Docker** as the runtime.
4. Add a **Persistent Disk** mounted at `/app/server/data` (size: 1 GB is sufficient).
5. Add the environment variables:
   - `PORT`: `3001`
   - `ENCRYPTION_KEY`: `(your-64-character-hex-key)`
6. Check server logs after deployment to grab the first-run setup code.

---

## Connecting Your LLM Clients

Once deployed, point your AI applications or IDE tools to your FreeLLMAPI instance:

- **Base URL**: `https://<your-domain>/v1`
- **API Key**: Retrieve your unified key from the **Keys** page in the dashboard.
- **Compatible Tools**: Cursor, Claude Code, Continue.dev, LibreChat, OpenWebUI, or the standard OpenAI Python/Node.js SDKs:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://<your-domain>/v1",
    api_key="your-unified-api-key"
)

response = client.chat.completions.create(
    model="gpt-4o-mini", # or any supported free model
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.choices[0].message.content)
```

---

## Frequently Asked Questions

#### Why not deploy on Vercel?
Vercel serverless functions have ephemeral (temporary) filesystems and terminate between requests. FreeLLMAPI requires a persistent SQLite database file on disk and runs continuous background loops to monitor free-tier cooldowns across 80+ providers. Container hosts with volume support (like Railway or Docker) are the recommended platforms.

#### Where do I find the setup code?
The setup code only appears in the server logs when the first account is created from a remote device. Once you create your admin account, the setup code is no longer needed.
