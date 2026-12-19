# AVN Portal

Responsive Hindi news portal starter built as a static website.

## Run locally
Open `index.html` in a browser.

## Publish with GitHub Pages
1. Open repository Settings → Pages.
2. Under Build and deployment choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Wait for GitHub Pages to publish. The expected address is https://ajayavn512.github.io/AVN-PORTAL/

## Current demo features
- Responsive Hindi news homepage and category filters
- Search across sample headlines
- Browser-local demo Admin Panel for adding and deleting sample stories
- Demo login screen
- Basic FAQ-style chatbot placeholder

## Important before public launch
This is a front-end prototype, not a production newsroom system.
- Admin password is visible in client-side JavaScript and is NOT secure.
- News added in the demo are saved only in the current browser's localStorage; visitors will not share them.
- Login/signup is a placeholder and does not create real accounts.
- Chatbot is a placeholder, not connected to an AI service.
- Do not put passwords, private credentials, or AI API keys in this repository or browser code.

For a real multi-user portal, connect a secure backend/database, server-side admin authentication, moderated publishing workflow, and a server-side AI endpoint. Add Google Sheets only through a carefully permissioned Apps Script/backend integration.
