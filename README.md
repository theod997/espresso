# Espresso 1:2

*[Version française](README.fr.md)*

A tiny, free web app (PWA) to log your espresso shots and get one clear piece of advice for the next one — aiming for a **1:2 ratio in 25–30 s**.

Built around a Gaggia Classic Pro and a Kingrinder K6 hand grinder, but the dialing-in logic works with any machine.

**▶ Try it: https://theod997.github.io/espresso/**

> The interface is currently in French only.

---

## Features

- **Fast shot logging** with big +/- buttons: coffee, dose, grind setting, time, yield, taste (sour / balanced / bitter), notes, plus optional basket, puck screen and pre-infusion time (the 25–30 s target shifts by the pre-infusion)
- **Shot diagnosis**: ratio and time vs. target, with targets adjusted to roast level (light 1:1.8–2.5, medium 1:1.8–2.2, dark 1:1.8–2.0)
- **One change at a time**: the app tells you which single variable to adjust (grind, yield, temperature or puck prep) and suggests a **next recipe** you can apply in one tap
- **Smart checks**:
  - detects choked shots
  - estimates how long the shot would have taken at the target yield, so a long or short pull still gives a useful grind hint
  - sour/bitter with good time and ratio → temperature hints (warm-up, flush, purge after steaming)
  - inconsistent times at the same setting → puck prep hints (WDT, distribution, level tamp)
- **Per-coffee dashboard**: best setting so far, % of shots on target, sparklines for grind setting and ratio
- **Freshness warnings** based on roast date (best 7–30 days after roasting)
- **Guided shot timer**: pulse pre-infusion steps (default pump ON 0–3 s, OFF 3–8 s, ON from 8 s until target yield) with beeps, vibration and screen kept awake. The pre-infusion set in the timer applies to every shot (set both to 0 if you do none) and shifts the time target; stopping the timer fills in the time
- **Recommended recipe on coffee selection**: picking a coffee shows the advised dose, grind and yield with the reason, and pre-fills the form
- **Drinks tab**: 18 recipes built on a double espresso (black, milk, iced, dessert) with a composition bar and milk-steaming tips for the Gaggia
- **Analysis tab**: summary by roast level (shots, % on target, average ratio and time, % balanced) and a card per coffee with taste breakdown, time-vs-grind chart, trend, freshness and prep warnings
- **Prediction model across all coffees**: a ridge regression on log flow time (time minus pre-infusion, scaled to target yield) with per-basket grind slopes, roast level, dose, puck screen, coffee age and a per-coffee offset. It predicts the shot time live while you set the grind, recommends the grind for any coffee (even one never brewed, from the others) and shows its learned effects in the Analysis tab. Recent shots weigh more (weight halves every 30 days and every 4 newer shots of the same coffee and basket). Each coffee also gets its own grind sensitivity, shrunk towards the basket average while it has few shots
- **Learns your grinder**: after 3 shots at 2+ settings, the app fits how many seconds one click (or step) changes the shot for that coffee, and uses it to size the next grind change. It also learns how the coffee drifts as it ages (seconds per week at a constant setting) and compensates. Learning is done per basket, since a precision basket flows differently from the stock one; each coffee gets a recommended next shot you can prepare in one tap
- **Bookoo scale over Bluetooth** (Themis Mini, Web Bluetooth, Chrome on Android only): the timer starts when the scale's automatic mode detects flow (start time estimated from the usual first-drop delay), live curve with the last good shot as reference, projected end time, alert just before the target yield, automatic finish, dosing help. The curve is stored with the shot (first drop, flow, possible channeling), exported in the CSV and used to weight the prediction model
- **History** with edit/delete, **CSV export** (opens in Excel or Google Sheets) and **CSV import** (restore or move to a new phone)
- Several grinders: stepped (clicks, turns and µm, e.g. K6 at 16 µm per click) or stepless with a decimal setting (step 0.1, 0.25, 0.5 or 1, also used for grind advice)

## Privacy & offline

- No account, no server, no tracking: everything is stored **locally on your device** (browser storage).
- Works offline once installed.
- Every user gets their own empty app — nothing is shared between users.

## Install on your phone

**Android (Chrome):** open the link → menu **⋮** → **Add to Home screen** → **Install**.
**iPhone (Safari):** open the link → **Share** → **Add to Home Screen**.

## Back up your data

Shots live in your browser only. They are lost if you uninstall the app, clear browser data or switch phones.
Export regularly: **History → Export CSV**. To restore or move to a new phone: **History → Import CSV** (existing shots are not duplicated).

## Tech

Plain HTML/CSS/JavaScript in a single `index.html` — no framework, no build step.

| File | Purpose |
|---|---|
| `index.html` | the whole app |
| `manifest.json` | PWA manifest |
| `service-worker.js` | offline cache |
| `icon-192.png`, `icon-512.png` | app icons |

### Run your own copy

1. Fork this repo.
2. **Settings → Pages → Deploy from a branch → `main` / (root) → Save**.
3. Your copy is live at `https://<your-username>.github.io/espresso/` after a minute or two.

To push an update to installed apps, bump the cache name (`espresso-v3`) in `service-worker.js`.

## Feedback

Issues and suggestions are welcome — especially if a piece of advice looks wrong for your setup.
