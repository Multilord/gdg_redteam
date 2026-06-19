# Codex Prompt 02 — Prepare Deployment Instructions

I have a safe Streamlit classroom app for an AI red teaming workshop. Prepare deployment instructions so students can access it.

Context:
- The app is local-only and uses fake data only.
- It does not need API keys or secrets.
- Main file: `app.py`.
- Requirements file: `requirements.txt`.

Prepare two deployment options:

Option A: Streamlit Community Cloud
- Explain how to push the project to GitHub.
- Explain how to choose the repository and set `app.py` as the main file.
- Explain how to deploy.
- Explain how to share the public app URL with students.

Option B: Render or similar Python web app hosting
- Provide a simple `start` command.
- Mention the required Python version.
- Explain how to set the port if the platform requires it.

Also prepare a short troubleshooting section:
- Dependency installation issues.
- Port already in use.
- App works locally but not after deployment.
- Students cannot access the app.

Do not add any real secrets or external API calls.
