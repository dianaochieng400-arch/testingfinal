# AI AppAdvice: set up

1. Firebase: create the project, turn on Authentication (Email/Password), create Firestore and Storage, then publish `firestore.rules` and `storage.rules`.
2. Put your Firebase config at the top of the script in `index.html` and in `admin.html` and `contact.html`.
3. Vercel: upload this folder. Add `api/service-account.json` (Firebase, Project settings, Service accounts, Generate new private key) or the variable FIREBASE_SERVICE_ACCOUNT. Use a PRIVATE repository.
4. Open `/admin.html` (your UID is the admin in `firestore.rules`).

## Plans (no payments in the app)
Free, Plus (monthly), Pro (every 3 months) and Go AI (yearly). Users tap Message us; you activate the plan in /admin.html under Activate a plan (email, plan, how long). It appears in the user's app automatically.
Prices on /admin.html are only shown to users.

## Go AI (paraphrasing)
Needs an AI key on the server: Vercel variable AI_API_KEY (and AI_MODEL), or `api/ai-key.json` with {"key":"..."}. Each paraphrase is billed by your AI provider.

## Optional
Daily notifications: `functions/` (needs VAPID keys and the Blaze plan). Ads and ads.txt: set on /admin.html.
