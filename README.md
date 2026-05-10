# now

> What I'm building, right now. Updated when something actually changes.
> Loose inspiration: [nownownow.com](https://nownownow.com).

**last touched:** 2026-05-10

---

## the four (klar apps)

### trubel — geo photo albums
Phase 3b polish done. 7 Y2K onboarding slides + animated bursts + liquid-glass push UI. Auth unified (mode-toggle, google removed). **IAP wired**: ASC subscription group `Premium` with monthly $4.99 / yearly $29.99 + RevenueCat entitlement `premium` and offering `default`. 3-album free-tier gate live.
- **next:** EAS dev build #3 → real-test iPhone → verify ASC product-IDs + RC store_identifiers (RC shows `80`/`81` instead of `com.trubel.app.premium.{monthly,yearly}`)

### myloo — bristol stool tracking with vision AI
**ASC submission abgeschickt 2026-05-09.** Listing + build + screenshots (iPhone 6.9" + 6.5" + iPad 13") all in. Phase 12.5. Pragmatic auth (no polling, banner pattern), ghost-session fix on confirm-email mount, 5-step photo-result pager, EntryDetail pageSheet, EF v5 with tool-use.
- **next:** Apple Review answer · Supabase SMTP via Resend · clean live-test of new auth flow

### wavelength — group calendar + heatmap voting
MVP feature-complete. Native build #2 running. Heatmap availability voting, vision-OCR for paper schedules, sport-specific lineups for 8 sports.
- **next:** live-test push / calendar-import / OCR · RevenueCat dashboard wire-up

### yarn-stash — knitting inventory + ravelry
**Live in App Store · 4★+.** Schaf-redesign shipped 2026-05-05 — 9 sheep poses replacing the 13 `cat_*.png` (no more Pusheen-risk). App-icon + splash + Android Foreground/Background/Monochrome + favicon all regenerated.
- **next:** dev-build live-test → production push · Awin re-application with live-app pitch · 4 missing sheep poses (sleeping, lying, standing, surprised)

---

## klar studio site

v0.5 live on **klar-five.vercel.app** — liquid-metal global background, brutalist black accents, click-modals per app with screenshots and store badges, affiliate + consulting forms, glitch wordmark, NowFeed (this very file). Custom domain pending.

---

## also shipping

- **moto-maintenance** — Build #9 submitted to Apple, IAP race-fix landed (defense-in-depth)
- **roblox-v4** — Phase 8.2 lobby-polish + iPhone feed; SurfaceGui mesh-layer fix needed
- **kelva** — Phase 39 Build 27 prepared (Privacy/Terms + OTA), queued for review
- **vertical-scheduling** — Prod live, outreach pipeline at 121 mails per run
- **nomadstack** — AI Trip Builder UX polish + quota refactor

## also in the pipe

- moto-maintenance review answer · roblox-v3 polish or pause · garden-planner build · rockhounding build · expo-anime-vault sync merge

---

## next 7 days (loose)

- klar.studio domain decision + custom domain wire-up
- trubel TestFlight closed beta — 10-20 friends across 2-3 birthday events
- myloo apple review answer
- wavelength push key + RC dashboard
- yarn-stash 4 missing sheep poses

---

> Auto-fetched on the klar studio site every 30min. Edit this README, push, the site updates.
