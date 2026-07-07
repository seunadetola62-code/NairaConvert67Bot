# Naira Convert Bot (@NairaConvert67Bot)

A Telegram bot that converts any world currency to Nigerian Naira (₦) using live exchange rates.

## Features
- `/start` — welcome message and instructions
- `/rates` — shows current rates for popular currencies (USD, GBP, EUR, etc.)
- Send `<amount> <currency>` (e.g. `50 USD`) to get an instant conversion to Naira

Uses the free [open.er-api.com](https://www.exchangerate-api.com/docs/free) endpoint — no API key required.

---

## 1. Get your bot token (if you haven't already)
1. Open Telegram, search **@BotFather**
2. Send `/newbot`
3. Set display name (e.g. "Naira Convert")
4. Set username: `NairaConvert67Bot`
5. Copy the **API token** BotFather gives you — you'll need it in step 3 below

## 2. Push this project to GitHub
```bash
cd naira-bot
git init
git add .
git commit -m "Initial commit: Naira Convert bot"
git branch -M main
git remote add origin https://github.com/<your-username>/naira-bot.git
git push -u origin main
```

## 3. Deploy on Railway
1. Go to [railway.app](https://railway.app) and sign in with GitHub
2. Click **New Project → Deploy from GitHub repo**
3. Select your `naira-bot` repo
4. Once it's imported, go to the **Variables** tab and add:
   - `BOT_TOKEN` = the token you got from BotFather
5. Railway will detect the `Procfile` and run the bot as a **worker** process automatically
6. Check the **Deployments → Logs** tab — you should see `Bot starting...`

That's it — message your bot on Telegram and it should respond.

## Local testing (optional)
```bash
python -m venv venv
source venv/bin/activate    # on Windows: venv\Scripts\activate
pip install -r requirements.txt
export BOT_TOKEN=your_token_here   # on Windows: set BOT_TOKEN=your_token_here
python bot.py
```

## Notes
- This bot uses **polling**, not webhooks — simplest to run on Railway as a background worker, no public URL needed.
- If you want to add more currencies to the `/rates` command, edit the `POPULAR_CURRENCIES` list in `bot.py`.
