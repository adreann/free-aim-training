# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Competitive FPS players (Valorant, CS2 and similar) who run a short warm-up, roughly 5 to 10 minutes, at their desk before they queue for matches, usually in the evening or at night.

## Product Purpose

Free Aim Training is a browser aim trainer: six short drills, a results screen, stats over time, and settings for crosshair, targets and sound. It exists so a player can warm up their aim without installing anything. Success is a player who opens it before every gaming session as part of their routine and can see their aim improving.

## Positioning

A calm, focused daily warm-up routine rather than a loud competitive tool. The difference from Aim Lab or KovaaK's is the feel: quiet, distraction-free, and centered on the habit of warming up and tracking progress, in a browser tab with no install or account.

## Operating Context

- Used right before playing a match, at a desk with mouse and keyboard, often in a dim room at night.
- Sessions are short: pick a drill, set a length (30 to 120 seconds) and difficulty, play, read the result, maybe play again.
- Progress lives in this browser only (localStorage); there are no accounts.
- Mobile visitors can browse, but the drills need a landscape screen.

## Capabilities and Constraints

- Six drills, kept exactly as they are with their game logic, scoring and grades: Gridshot, Sixshot, Microshot, Tracking, Flick Shot, Reaction Time.
- Stats view (score and accuracy charts, personal bests, session history) and Settings view (name, difficulty, target size, sensitivity, target color, sound, music, reset, crosshair editor) keep all current features.
- Single static file, `aim.html`, plain HTML/CSS/JS with an embedded game script on canvas. No build step.
- Open decision: the warm-up lane on the lobby may be replaced with something else; the user is open to a better idea there.

## Brand Commitments

- Name: "Free Aim Training".
- Binding visual constraint from the user: warm ambient colors.

## Evidence on Hand

No testimonials, user counts, benchmarks or press exist. None may be invented. Scores shown in the UI come from the player's own sessions.

## Product Principles

1. The warm-up is a ritual: the lobby gets the player into a drill fast and calmly.
2. Progress over noise: show how the player is improving, not hype.
3. Stay out of the way while aiming: nothing distracting during a drill.
4. Honest numbers only: every figure on screen is the player's own data.
