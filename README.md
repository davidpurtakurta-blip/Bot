# Railway Deployment Guide

## Files in this folder
- `requirements.txt` — Python dependencies
- `Procfile` — Tells Railway to run as worker (not web)
- `runtime.txt` — Python version
- `railway.json` — Auto-restart config
- `.env.example` — Environment variables template

## Steps to Deploy

### 1. Prepare your bot file
- Make sure `pyt.py` reads secrets from environment variables (NOT hardcoded):
  ```python
  import os
  from dotenv import load_dotenv
  load_dotenv()

  API_ID = int(os.getenv("API_ID"))
  API_HASH = os.getenv("API_HASH")
  BOT_TOKEN = os.getenv("BOT_TOKEN")
  OWNER_ID = int(os.getenv("OWNER_ID"))
  MAIN_GROUP_ID = int(os.getenv("MAIN_GROUP_ID"))
  ```

### 2. Create GitHub repo
1. Naya GitHub repo banao (private rakhna)
2. Is folder ki saari files + `pyt.py` upload karo
3. **`.env` file kabhi commit mat karna** — `.gitignore` me add karo

### 3. Railway pe deploy
1. https://railway.app pe signup karo (GitHub se)
2. **New Project → Deploy from GitHub repo** → apna repo select karo
3. Project khulne ke baad **Variables** tab pe jao
4. Ye 5 variables add karo (values `.env.example` se):
   - `API_ID`
   - `API_HASH`
   - `BOT_TOKEN` (naya token BotFather se lena, purana leak ho chuka hai)
   - `OWNER_ID`
   - `MAIN_GROUP_ID`
5. **Deploy** automatic ho jayega

### 4. Verify
- Railway dashboard → **Deployments** → **View Logs**
- "Bot started" ya similar message dikhe to bot live hai
- Telegram pe bot ko `/start` send karke test karo

## Important
- Railway free tier: $5 credit/month (~500 hrs) — chhote bot ke liye kaafi
- Bot ko **24/7** chalane ke liye worker type sahi hai (Procfile me set hai)
- Agar bot crash ho to railway.json ke `restartPolicyType: ALWAYS` se auto-restart hoga

## Troubleshooting
- **Logs me "API_ID None"** → Variables sahi se add nahi hue
- **"Flood wait"** → Bot bahut jaldi requests bhej raha, code me delay add karo
- **"AUTH_KEY_DUPLICATED"** → Session file conflict, Railway pe naya deploy karo
