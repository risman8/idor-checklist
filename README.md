# IDOR & Access Control Checklist

**▶ Try it live: https://risman8.github.io/idor-checklist/**

A simple, practical checklist for testing **IDOR (Insecure Direct Object Reference)**
and **broken access control** — whether a server really checks who owns the data,
not just whether you are logged in.

Built by **Risman**, learning bug bounty from my phone, with AI assistance.

## What it covers

1. **Prepare two test accounts** — a victim and an attacker, both yours
2. **Map the objects and IDs** — URLs, API bodies, headers, predictable patterns
3. **Horizontal test** — can Account B read, edit, delete, or export Account A's data?
4. **Vertical test** — can a normal user reach admin or premium functions?
5. **Other methods & hidden parameters** — GET vs POST, `owner_id`, duplicate params
6. **API vs UI** — replay actions directly on the API, check old versions, logged-out access
7. **Prove it cleanly** — baseline vs attack request, confirm the session, stop at proof
8. **Record honestly** — vulnerable / clean / untested, status codes, one-sentence impact

## Features

- Tick each check, with a progress bar
- Progress saved locally in your browser (no account, no tracking, nothing sent anywhere)
- One-tap **copy result summary** for your notes or report draft
- Reset button
- Mobile-first, single static page, no backend

## Run it

Open `index.html` in any browser. That's it — no build step, no dependencies.

Or serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Authorized testing only

Use this checklist only in **official bug bounty programs, labs, or systems you own**,
with your own test accounts. Stay inside the program scope, stop when you have proof,
and never access or keep real users' data.

## Notes

- Hiding a button isn't security. Real security is checked on the server, on every request.
- Untested is not clean. Name the gaps plainly in your notes.
- This is a learning checklist, not a scanner. It does not send requests for you.
