<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00F5A0,50:00D9F5,100:7928CA&height=200&section=header&text=AGS%20FF%20PLAYER%20INFO%20API&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=High-Speed%20Async%20Free%20Fire%20BD%20Server%20Player%20API%20%E2%80%A2%20Free%20For%20All&descAlignY=58&descSize=16" width="100%" />

<p align="center">
  <img src="https://img.shields.io/badge/Version-5.0-00F5A0?style=for-the-badge&logo=semver&logoColor=black" alt="Version" />
  <img src="https://img.shields.io/badge/Access-Free%20For%20All-00D9F5?style=for-the-badge&logo=openaccess&logoColor=black" alt="Free For All" />
  <img src="https://img.shields.io/badge/Server-BD%20Region-FF4B2B?style=for-the-badge&logo=garena&logoColor=white" alt="BD Server" />
  <img src="https://img.shields.io/badge/FastAPI-Async%20Engine-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

<p align="center">
  <b>⚡ Ultra-Fast • 🔒 No API Key Required • 🇧🇩 BD Server Dedicated • 🌐 Public CORS Enabled</b>
</p>

</div>

---

## 🌟 Overview

**AGS Free Fire Player Info API (`v5.0`)** is a high-concurrency, asynchronous REST API built with **FastAPI** and **HTTPX** connection pooling. It fetches real-time Free Fire **Bangladesh (BD) Server** player statistics directly in clean, structured JSON format—ready to integrate into **Telegram bots, Discord bots, websites, and mobile apps** completely free of cost.

---

## ⚡ Key Highlights

<table>
  <tr>
    <td width="50%">
      <h3>🚀 High-Concurrency Async Engine</h3>
      <p>Powered by <code>httpx.AsyncClient</code> connection pooling (up to 200 concurrent connections) and smart 15-second UID response caching for millisecond-level responses under heavy traffic.</p>
    </td>
    <td width="50%">
      <h3>🔓 Free For All (Public Access)</h3>
      <p>Zero API keys, zero rate-limit paywalls, and full <code>CORS</code> support (<code>*</code>) so anyone can call the API directly from frontend or backend projects.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🇧🇩 BD Server Optimized</h3>
      <p>Tailored specifically for Free Fire <b>BD Region</b> player UIDs (5 to 15 numeric digits) with automatic JWT session token caching and auto-refresh.</p>
    </td>
    <td width="50%">
      <h3>🧹 Clean & Structured JSON</h3>
      <p>Delivers readable player nickname, level, EXP, likes, honor score, rank points, guild details, pet stats, equipped profile items, and bio.</p>
    </td>
  </tr>
</table>

---

## 🛠️ API Endpoints

| Method | Endpoint | Description | Example |
| :--- | :--- | :--- | :--- |
| <img src="https://img.shields.io/badge/GET-2EA44F?style=flat-square" /> | `/` | API status, usage guide & credits | `GET /` |
| <img src="https://img.shields.io/badge/GET-2EA44F?style=flat-square" /> | `/info?uid=<PLAYER_UID>` | Fetch player info via query parameter | `GET /info?uid=15966000000` |
| <img src="https://img.shields.io/badge/GET-2EA44F?style=flat-square" /> | `/info/<PLAYER_UID>` | Fetch player info via URL path parameter | `GET /info/15966000000` |
| <img src="https://img.shields.io/badge/POST-0969DA?style=flat-square" /> | `/info` | Fetch player info via JSON request body | `POST /info` |
| <img src="https://img.shields.io/badge/GET-2EA44F?style=flat-square" /> | `/health` | Lightweight server health check | `GET /health` |
| <img src="https://img.shields.io/badge/UI-8250DF?style=flat-square" /> | `/docs` | Interactive Swagger API documentation | `GET /docs` |

> **📌 Important Notes:**
> - UID must be **5 to 15 numeric digits** and belongs to the **BD Server**.
> - Responses are briefly cached to ensure ultra-fast performance and high concurrency.

---

## 📦 JSON Response Examples

### 1️⃣ Root Endpoint (`GET /`)

```json
{
  "status": "online",
  "api_name": "AGS Free Fire Player Info API",
  "version": "5.0",
  "access": "Free For All — No API Key Required",
  "how_to_use": {
    "method_1_query": {
      "method": "GET",
      "endpoint": "/info?uid=<PLAYER_UID>",
      "example": "/info?uid=15966000000"
    },
    "method_2_path": {
      "method": "GET",
      "endpoint": "/info/<PLAYER_UID>",
      "example": "/info/15966000000"
    },
    "method_3_post": {
      "method": "POST",
      "endpoint": "/info",
      "body_example": {
        "uid": "15966000000"
      }
    },
    "interactive_docs": "/docs"
  },
  "notes": [
    "UID must be 5 to 15 numeric digits and just for bd server.",
    "Responses are cached briefly for fast speed and high concurrency.",
    "Free for everyone to use in bots, websites, and apps."
  ],
  "credits": {
    "owner": "@ags_atif",
    "developer": "@ags_atif",
    "community": "AGS COMMUNITY"
  },
  "dev": "@ags_atif"
}
```

### 2️⃣ Player Info Endpoint (`GET /info?uid=15966000000`)

```json
{
  "status": "success",
  "fetched_at": "2026-12-07 21:40:33 UTC",
  "player": {
    "uid": 15966000000,
    "nickname": "—͞MrㅤFʟᴀꜱʜㅤ❶",
    "region": "BD",
    "level": 5,
    "exp": 1073,
    "likes": 13883,
    "honor_score": 100,
    "bio": "[b][c]Tg: AGS COMMUNITY - Insta: restricted__atif",
    "game_version": "OB55",
    "rank": {
      "br_rank": null,
      "br_rank_points": 301,
      "cs_rank": null,
      "cs_rank_points": null
    },
    "guild": {
      "id": 3098971834,
      "name": "LᴇᴠɪxㅤSqᴜᴀᴅ",
      "leader_uid": 14518188720,
      "level": 1,
      "capacity": 25,
      "members": 2
    },
    "pet": {
      "id": 1300000113,
      "name": null,
      "level": 1,
      "exp": null,
      "skin_id": 1310000131,
      "skill_id": 1315000012
    },
    "profile": {
      "character_id": 102000007,
      "level": 50,
      "equipped_items": [706, 1, 5506, 2, 4806, 3, 4106]
    },
    "credit_status": {
      "score": 100,
      "last_updated_ts": 1796597339,
      "reset_ts": 1796856539
    }
  },
  "dev": "@ags_atif"
}
```

---

## 💻 Quick Code Integration

<details>
<summary><b>🐍 Python (<code>requests</code>)</b></summary>

```python
import requests

url = "https://your-api-domain.onrender.com/info"
res = requests.get(url, params={"uid": "15966000000"}).json()
print(res["player"]["nickname"], res["player"]["likes"])
```
</details>

<details>
<summary><b>🟨 JavaScript / Node.js (<code>fetch</code>)</b></summary>

```javascript
fetch("https://your-api-domain.onrender.com/info/15966000000")
  .then((res) => res.json())
  .then((data) => console.log(data.player));
```
</details>

<details>
<summary><b>🐚 cURL</b></summary>

```bash
curl -X GET "https://your-api-domain.onrender.com/info?uid=15966000000"
```
</details>

---

## 📁 Project Structure

```text
├── main.py             # FastAPI async server & Garena protocol handler
├── requirements.txt    # Python dependencies
├── Dockerfile          # Production Docker image setup
├── render.yaml         # Render cloud deployment configuration
└── README.md           # Documentation
```

---

## 🚀 Local Setup & Cloud Deployment

### 🖥️ Run Locally
```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Start the server
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

### ☁️ Deploy on Render
1. Push all project files to your **GitHub** repository.
2. Open **[Render Dashboard](https://dashboard.render.com/)** → **New +** → **Web Service** (or **Blueprint**).
3. Connect your repository and use:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`

---

## ⚙️ Environment Variables

| Variable | Description | Default |
| :--- | :--- | :--- |
| `GUEST_UID` | Garena guest account UID | Configured in `main.py` |
| `GUEST_PASSWORD` | Garena guest account password | Configured in `main.py` |
| `RELEASE_VERSION` | Free Fire OB client version | `OB55` |
| `TOKEN_TTL_SECONDS` | JWT session cache duration (seconds) | `1800` |
| `UID_CACHE_TTL` | Per-UID response cache duration (seconds) | `15` |

---

<div align="center">

### 👑 Credits & Attribution

<p>
  <a href="https://t.me/ags_atif">
    <img src="https://img.shields.io/badge/Owner-%40ags__atif-00F5A0?style=for-the-badge&logo=telegram&logoColor=black" alt="Owner" />
  </a>
  <a href="https://t.me/ags_atif">
    <img src="https://img.shields.io/badge/Developer-%40ags__atif-00D9F5?style=for-the-badge&logo=codeforces&logoColor=black" alt="Developer" />
  </a>
  <img src="https://img.shields.io/badge/Community-AGS%20COMMUNITY-7928CA?style=for-the-badge&logo=discord&logoColor=white" alt="Community" />
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7928CA,50:00D9F5,100:00F5A0&height=110&section=footer" width="100%" />

</div>
