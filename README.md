# PulseGram — Roleplay Prop Suite (`prop.html`)

A self-contained, single-file interactive web prop designed for filming a cyber-scam awareness video. It simulates an end-to-end phishing scenario—from a social media DM bait link to a fake giveaway trap, simulated account breach, and breaking news broadcast—without requiring a backend, build step, or external libraries[cite: 7].

---

## Included Scenes

1. **Social Feed (`PulseGram`)**
   - Simulated social feed with **For You** and **Following** tabs, stories bar, likes, reposts, and live reply comments.
   - Interactive **Messages** modal featuring a DM from `@trump_fund_support99` containing a clickable bait link (`http://trump-fund.giveaway-support.ca/claim`).
   - Built-in fake reply flow that repeats the bait link to move the actor directly into Scene 2[cite: 7].

2. **Fake Giveaway Trap Page (`scene-trap`)**
   - Deliberately loud, high-urgency phishing page with a blinking banner, live countdown timer (`00:29`), and demo-only input fields (Name, Card Number, PIN).
   - Clicking **CLIAM FRE FUND NOW!!** transitions straight into the breach animation[cite: 7].

3. **Breach & Debt Animation (`scene-hack`)**
   - Animated folder unlock and terminal log simulating credential extraction and multiple unauthorized transfers.
   - Spawns Windows-style warning popups followed by an overdraft debt banner (`-RM 2,250.00 (IN DEBT)`).
   - Includes a top-right **↻ Replay** button to re-trigger the animation cleanly between takes[cite: 7].

4. **MetroPulse News & Live TV Broadcast (`scene-news`)**
   - Digital news portal reporting the incident alongside 2026 scam statistics, reader comments, and an **Emergency Scam Protocol** sidebar (**997 NSRC**, Kill Switch, screenshots, police report).
   - **Switch to Live TV Broadcast** button opens a full-screen broadcast overlay with a breaking chyron, scrolling ticker, and anchor script cue[cite: 7].

---

## How to Use During Filming

- **Open the prop:** Double-click `prop.html` in any modern desktop or mobile browser, or host it directly on GitHub Pages.
- **Jump between scenes discreetly:**
  - Press **`Alt + M`** on your keyboard, **or**
  - Click the subtle **`PROP`** button in the **bottom-left corner** (nearly invisible until hovered or clicked).
- **Reset the breach scene:** Click **↻ Replay** in the top-right corner of Scene 3, or jump away and back using the prop menu—all timers and popups clean up automatically[cite: 7].

---

## Customization Notes

All HTML, CSS, and JavaScript live inside `prop.html`:
- **Change victim name / handle:** Search for `@alex_tan` and `Alex Tan` inside the `#scene-social` section and JS comment helper.
- **Change scam amounts & terminal logs:** Edit `logLines`, `errorMessages`, and `#debt-banner` inside the `SCENE 3` section.
- **Change news headline & stats:** Edit the `#scene-news` article card and `#tv-overlay` chyron/ticker text.
- **Scammer Dispatch Bar (Optional):** `#scammer-sender-bar` is present in the markup with `display: none` if you want to reveal a separate sender console during filming[cite: 7].

---

## Disclaimer

This file is a **fictional stage prop** created strictly for educational roleplay and video production. No data entered into any input field is stored, transmitted, or processed over a network[cite: 7].
