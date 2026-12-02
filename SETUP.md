# Needledrop — setup guide

A concept prototype for a Spotify-native music timeline game. It runs in two modes:

- **Demo mode** — works instantly with **real 30-second audio**. Double-click `index.html`, hit *Play the demo*. Clips come from Apple's free public preview API (no login, no Client ID), so you can feel the whole loop, hear the music, and see the inclusion engine with zero setup. If a clip can't be found the round still plays (hum it / describe the vibe), and there's a Replay / mute control on the card.
- **Connected mode** — plays *real full songs* from Spotify using their Web API + Web Playback SDK. Needs a Premium account and a 2-minute developer app registration (below).

---

## Why it has to be run as a file (not a hosted claude.ai page)

Connected mode loads Spotify's Web Playback SDK (`sdk.scdn.co`) and does an OAuth redirect. Those don't work inside a sandboxed claude.ai artifact, so the app ships as a plain HTML file you open locally or host yourself.

For demo mode: just double-click `index.html`.

For connected mode you need the page served from a real URL (OAuth redirects can't come back to a `file://` path). Two easy options:

**Option A — run a local server (fastest):**
```bash
cd /path/to/needledrop
python3 -m http.server 8080
```
Then open `http://127.0.0.1:8080` (or `http://localhost:8080`).

**Option B — host it free:** drop `index.html` on Netlify Drop, Vercel, GitHub Pages, or Cloudflare Pages. You'll get an `https://…` URL.

---

## Register your Spotify app (one time, ~2 minutes)

1. Go to the **Spotify Developer Dashboard**: <https://developer.spotify.com/dashboard> and log in with your Premium account.
2. Click **Create app**. Name it anything (e.g. "Needledrop"). For *Which API/SDKs* tick **Web API** and **Web Playback SDK**.
3. In **Redirect URIs**, add the **exact** URL you'll open the app from. The app shows you this string on the *Connect real Spotify* screen — copy it in verbatim. Examples:
   - Local server: `http://127.0.0.1:8080/` (Spotify allows `127.0.0.1` for local dev; plain `localhost` may be rejected, so prefer the IP)
   - Hosted: `https://your-site.netlify.app/`
4. Save. Copy your **Client ID** from the app's settings page.

No client secret is needed — the app uses the **Authorization Code with PKCE** flow, which is the correct, secure pattern for a browser app with no backend.

---

## Add your players (Spotify's dev-mode rule)

New apps live in **Development mode**, which allows up to **~5 authenticated users**. That's fine for a family game, but every person who logs in with their own Spotify must be allow-listed first:

- Dashboard → your app → **Settings → User Management** → add each player's name + the Spotify email on their account.

For Needledrop you don't actually need everyone to log in: **one Premium host** (you) authorises, and that one account drives full-song playback for the whole room through the shared phone/speaker. Players' *eras and taste* are set by the quick self-select at setup, so no one else needs an account at all. (Later, if you wanted each person's real listening history to drive their own cards, that's where the per-player logins and the 5-user cap would come in.)

---

## Connect and play

1. Open the app from your served URL.
2. Tap **Connect real Spotify**, paste your **Client ID**, confirm the **Redirect URI** matches what you registered, then **Authorise & play**.
3. Approve the Spotify permission screen. You'll land back in the app, connected.
4. Add the room, start the game. Now the deck is built **live** from Spotify search across each player's eras/genres, and full tracks play through the Web Playback SDK.

---

## What's real vs. faked in this prototype

| Piece | Demo mode | Connected mode |
|---|---|---|
| Playback | **real 30-sec clips** via Apple's free preview API | **real full songs** via Web Playback SDK |
| Song deck | curated ~85-track catalogue across 13 genres | **live** Spotify search by era + genre |
| Release years (timeline truth) | hardcoded (accurate) | **real** from track metadata |
| Album art | real (Apple artwork) | real (Spotify artwork) |
| Inclusion / handicap engine | ✅ identical logic | ✅ identical logic |
| Taste actions (⋯ menu) | simulated with confirmations | **Add to Liked Songs is real**; Share / playlist / exclude simulated |
| "Name it" bonus | honour system | designed to auto-verify (not yet wired) |
| Steal / challenge | designed, not built | designed, not built |

---

## Notes & gotchas

- **Premium is required** for Web Playback SDK audio. Free accounts will hit an "account_error" and get no sound.
- **Endpoints Spotify removed in Nov 2024** (recommendations, audio-features, related-artists, 30-sec previews) are *not* used here — the dealing engine is built on Search + release dates + your top tracks, which remain available. That's a deliberate design choice so the app keeps working.
- The redirect URI must match **character-for-character**, including the trailing slash.
- Your Client ID is stored only in your browser's `localStorage` on your device. Nothing is sent anywhere except Spotify.

---

## Ideas for where to take it next

- Wire **auto-verified "name that track"** using the playback state (the app already knows the answer).
- Add the **steal/challenge** mechanic from Hitster (tap to contest another player's placement).
- Let a host pull from a **specific playlist** ("play from *our wedding playlist*") as the deck.
- Per-player **real listening history** dealing (needs each player logged in — hence dev-mode's 5-user cap).
- A shared end-of-game **"Room Wrapped"** card that's shareable.
