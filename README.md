# Google Contacts for Raycast

Search your Google Contacts **and your organization's directory** from Raycast, then **paste an email or name straight into the app you're using**. Built for speed: contacts are cached on disk and only the _changes_ are pulled on each refresh, so the list opens instantly.

## What it does

- **Search Contacts** — fuzzy search across names **and** email addresses, spanning both your personal contacts and everyone in your Google Workspace directory (domain user profiles).
  - `↵` **Paste Email** (primary email) into the frontmost app
  - `⌘C` **Copy Email**
  - **Paste / Copy Name** (first + last)
  - Contacts with several addresses expose a **Paste `<email>`** action for each
  - `⌘R` **Refresh Contacts** (force a full re-sync)
  - `⌘⇧L` **Re-authenticate with Google** (clears the stored token so the next launch re-runs consent — use this after the directory scope is added)
- **Most-recently-used first** — contacts you've recently pasted or copied float to the top; the rest stay alphabetical. Usage is tracked locally and updates the order the moment you act on a contact.

## How the cache works

On launch the command renders the contacts saved from last time (instant, zero network). It then asks Google's [People API](https://developers.google.com/people) for changes only, using a **sync token**:

1. First run: fetch the full list (`people/me/connections`, paged at 1000) and store a `nextSyncToken`.
2. Later runs: send the token back — Google returns just the contacts that were added, edited, or deleted since then, which are merged into the cache.
3. If the token ever expires, the extension transparently falls back to a full re-sync.

Your **organization directory** is synced the same way via `people:listDirectoryPeople` (domain profiles), with its own independent sync token. Directory profiles already known by email are deduplicated against your personal contacts. If your Workspace has directory sharing disabled — or you're on a personal Google account — directory sync simply yields nothing and your personal contacts still work.

Contacts, the directory, the sync tokens, and per-contact usage timestamps all live in Raycast's `LocalStorage`. `⌘R` discards the tokens to force a clean full refresh.

## One-time setup: Google OAuth Client ID

Google requires you to use **your own** OAuth client for the Contacts scope, so the extension asks for a Client ID the first time you run it. It takes ~3 minutes.

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and create (or pick) a project.
2. **APIs & Services → Library** → search **People API** → **Enable**.
3. **APIs & Services → OAuth consent screen**:
   - User type **External**, fill in app name + your support email.
   - Add `raycast.com` under **Authorized domains**.
   - Under **Test users**, add the Google account whose contacts you want. _(Leaving the app in "Testing" is fine for personal use — no need to publish.)_
   - Add the scopes `.../auth/contacts.readonly` and `.../auth/directory.readonly` when prompted (or let the consent flow request them on first login).
4. **APIs & Services → Credentials → Create credentials → OAuth client ID**:
   - Application type **iOS**
   - Bundle ID **`com.raycast`**
   - Create, then **copy the Client ID**.
5. Run **Search Contacts** in Raycast and paste the Client ID when asked (or set it under the extension's preferences). Sign in with Google on first use.

> Scopes requested: `https://www.googleapis.com/auth/contacts.readonly` and `https://www.googleapis.com/auth/directory.readonly` — both **read-only**. The extension never modifies your contacts or directory.

## Development

```bash
npm install
npm run dev      # launches the command in Raycast (requires the Raycast app)
npm run build    # ray build
npm run lint
```

The command lives in `src/search-contacts.tsx`; all the People API / cache logic is in `src/contacts.ts`.

## Privacy

Everything runs locally between your machine, Raycast, and Google. Contacts are cached only in Raycast's local storage; nothing is sent to any third party.
