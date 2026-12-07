# 🔥 AGS Player Info API

A fast, lightweight, and clean REST API built with **FastAPI** to fetch Free Fire player profile information by UID in structured JSON format.

---

## ✨ Features

- ⚡ **Fast Performance:** Built-in JWT token caching avoids repeated OAuth/MajorLogin overhead.
- 🧹 **Clean JSON Output:** Returns readable player stats (Nickname, Level, EXP, Likes, Honor Score, Rank, Guild, Pet, Profile, and Bio) with zero raw hex clutter.
- 🐳 **Ready to Deploy:** Includes `Dockerfile` and `render.yaml` for one-click deployment on Render.
- 📖 **Interactive API Docs:** Automatic Swagger UI available at `/docs`.

---

## 📁 Project Structure

```text
├── main.py             # FastAPI application & Garena protocol handler
├── requirements.txt    # Python dependencies
├── Dockerfile          # Docker container setup
├── render.yaml         # Render deployment blueprint
└── README.md           # Project documentation
```

---

## 🚀 API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Check API status & usage info |
| `GET` | `/info?uid=<UID>` | Fetch player info using query parameter |
| `GET` | `/info/<UID>` | Fetch player info using path parameter |
| `POST` | `/info` | Fetch player info using JSON body (`{"uid": "..."}`) |
| `GET` | `/docs` | Interactive Swagger API documentation |

---

## 📦 Example Response

**Request:**
```http
GET /info?uid=2727777960
```

**Response:**
```json
{
  "status": "success",
  "fetched_at": "2026-12-07 20:43:48 UTC",
  "player": {
    "uid": 2727777960,
    "nickname": "Ɗᴇʟᴇᴛᴏㅤ!",
    "region": "BD",
    "level": 68,
    "exp": 2425387,
    "likes": 10601,
    "honor_score": 100,
    "bio": "Mahdi\nA Rare Man\nWith 0% Ego 100% Trust",
    "game_version": "OB55",
    "rank": {
      "br_rank": null,
      "br_rank_points": 321,
      "cs_rank": null,
      "cs_rank_points": null
    },
    "guild": {
      "id": 3095327850,
      "name": "!MORT4LSㅤϟ",
      "leader_uid": 2727777960,
      "level": 1,
      "capacity": 25,
      "members": 16
    },
    "pet": {
      "id": 1300000091,
      "name": null,
      "level": 4,
      "exp": 508,
      "skin_id": 1310000099,
      "skill_id": 1315000023
    },
    "profile": {
      "character_id": 102000007,
      "level": 50,
      "equipped_items": [7406]
    },
    "credit_status": {
      "score": 100,
      "last_updated_ts": 1796626693,
      "reset_ts": 1796885893
    }
  },
  "dev": "@ags_atif"
}
```

---

## 💻 Local Setup & Testing

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the server:**
   ```bash
   uvicorn main:app --reload --host 127.0.0.1 --port 8000
   ```

3. **Test in browser:**
   ```text
   http://127.0.0.1:8000/info?uid=2727777960
   ```

---

## ☁️ Deploy on Render

1. Push all files (`main.py`, `requirements.txt`, `Dockerfile`, `render.yaml`, `README.md`) to a GitHub repository.
2. Go to [Render Dashboard](https://dashboard.render.com/) -> **New +** -> **Blueprint** (or **Web Service**).
3. Connect your repository and deploy.
4. *(Optional)* Set `GUEST_UID`, `GUEST_PASSWORD`, and `RELEASE_VERSION` in **Environment Variables**.

---

## ⚙️ Environment Variables

| Variable | Description | Default |
| :--- | :--- | :--- |
| `GUEST_UID` | Garena guest account UID | Configured in `main.py` |
| `GUEST_PASSWORD` | Garena guest account password | Configured in `main.py` |
| `RELEASE_VERSION` | Free Fire OB release version | `OB55` |
| `TOKEN_TTL_SECONDS` | JWT session cache duration | `1800` |

---

## 👨‍💻 Developer

- **Dev:** `@ags_atif`
- **Community:** AGS COMMUNITY
