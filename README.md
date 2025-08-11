# Advanced Gold/USD Signal Bot - Ready to Upload

This package contains a ready-to-deploy Gold (XAU/USD) signal bot that runs 3 times per day (08:00, 14:00, 20:00 UTC) and uses multiple confirmations before sending signals.

Files:
- main.py          (bot code, token & chat id embedded)
- requirements.txt (Python dependencies)
- runtime.txt      (forces Python 3.10.14 on Render)
- Procfile         (start command for Render)
- README.md        (this file)

Deployment quick steps:
1. Create a new GitHub repo (public) and upload the files above to the root.
2. On Render.com, create a **New Web Service** → connect your GitHub repo.
3. Set branch to `main` and use default build/start. Render will read `runtime.txt`.
4. Once live, configure UptimeRobot to ping your Render URL every 5 minutes to keep the free instance awake.

Security note:
- BOT_TOKEN and CHAT_ID are embedded for convenience — rotate the token after deploy if the repo is public, or move credentials to Render environment variables for better security.
