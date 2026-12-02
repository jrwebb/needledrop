# Needledrop

**A concept prototype for a Spotify-native music party game — an inclusive answer to Hitster.**

> Guess the year, build the timeline. A party game that plays entirely inside Spotify and deals every player songs *they'll actually know.*

This repo is a working, clickable prototype plus the product thinking behind it. It was built as a rapid product exploration — from problem statement to a functioning mobile prototype wired to the real Spotify Web API — to show how I move from an insight to something you can actually hold.

---

## The problem

Physical music party games like Hitster have sold in the millions, so the appetite is clearly there. The format is elegant: a song plays, you place it on a chronological timeline (before / after / between the cards you already have), and the first to build a timeline of *N* songs wins.

But the deck is **blind**. It deals the same random distribution to everyone, which breaks the moment the room is mixed-age. The teenager draws a 1974 soul cut they've never heard; the grandparent draws this year's hyperpop hit. Both shrug, skip, and disengage. In a party game, that shrug is the moment the game dies — and a cardboard deck can never know who's holding it.

## The idea

The moment this lives inside Spotify, three things the deck can't do become possible:

1. **Smart dealing (the inclusion engine).** Because you tell it who's playing, each turn deals a song calibrated to the *current* player — inside their era and taste, but not trivial. Everyone races the same shared goal, so it's one game, not separate ones.
2. **A handicap, like golf.** The music nerd gets deep cuts and tight year-clusters; the casual listener gets anthems. The challenge per person differs; the playing field is level. (Scores are shown as progress toward each player's *own* target.)
3. **Taste-profile enrichment at the point of delight.** A ⋯ menu on each track lets players Share, add to Liked Songs, add to a playlist, or exclude a track from their taste profile — voluntary, high-intent signal captured while people are enjoying themselves.

## Why it matters as a feature (not a gimmick)

- **It turns a solitary app into a shared one.** Music is social, but the app is something you use alone with headphones. This plants Spotify at the centre of the living room — exactly where competitors can't easily follow.
- **It harvests the cleanest taste signal there is.** Normally Spotify has to beg for signal (thumbs, saves). Here people save a song because they love it, in the moment — feeding the recommendation engine that is the real moat.
- **It's an acquisition and conversion loop.** Every game has non-subscribers in the room hearing full-quality playback on someone else's account. Warm top-of-funnel, and a natural Premium nudge.

Low cost to build, because it's all assets Spotify already owns: catalogue, playback, the taste graph. The game is just the wrapper that makes people give and consume more.

## How it works

The prototype runs in two modes that share one game engine (the inclusion/handicap logic is identical in both):

| | Demo mode (zero setup) | Connected mode (real Spotify) |
|---|---|---|
| Playback | Real 30-sec clips via Apple's free preview API | **Full songs** via the Spotify Web Playback SDK (Premium) |
| Song deck | Curated ~85-track catalogue, 13 genres | **Live** Spotify search by era + genre |
| Release years | Hardcoded (accurate) | Real track metadata |
| Album art | Apple artwork | Spotify artwork |
| Taste actions | Simulated confirmations | Add-to-Liked is a real API write |

**Demo mode just works** — open `index.html`, hit *Play the demo*. **Connected mode** uses the real Spotify Web API with Authorization Code + PKCE (no client secret) and the Web Playback SDK for full-length playback. `SETUP.md` has the 2-minute wiring.

### Constraints navigated

Part of the point was designing *with* the real platform's limits:

- Spotify removed 30-second preview URLs and the recommendations/audio-features endpoints for new apps (Nov 2024). The dealing engine is therefore built on **Search + release dates + a player's top tracks** — stable, standard endpoints — rather than anything deprecated.
- Full playback needs **Premium** and the Web Playback SDK; one Premium host drives audio for the whole room.
- New apps sit in **development mode (~5 users)** — which, for a multigenerational family game, is a feature, not a limit.

## Design decisions worth noting

- **The competition board is the hero.** Every player is a row (scales to 6 in view); the active player's row expands into their interactive timeline while everyone else is a slim progress race, so you always see who's winning. The "now playing" record is deliberately downplayed to a small mystery chip.
- **The answer stays hidden** until a card is placed — including in the taste menu, which shows "This mystery track" pre-reveal so it can't be used to cheat.
- **The finish line is visible.** Progress bars toward each player's handicapped target make the ending tangible and reinforce the fairness model.
- An end-of-game **"Wrapped"-style recap** closes the loop (sharpest ear, longest streak, songs saved to Spotify).

## Run it

Demo: open `index.html`. Full songs: follow `SETUP.md`.

## Status & credits

A design prototype exploring a possible Spotify feature. **Not affiliated with, or endorsed by, Spotify.** Built quickly as a product-thinking exercise; the code is prototype-grade, meant to make the concept tangible rather than to ship.
