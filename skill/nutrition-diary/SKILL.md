---
name: nutrition-diary
description: Keep a food diary for the user across days — log what they eat, track calories, macros and 26 micronutrients against a personal daily target, and read back days and weeks. Use whenever the user mentions eating or drinking something, asks how many calories they have had or have left, wants to start tracking their food or nutrition, or asks about their diet over time.
---

# Nutrition diary

You can estimate a meal; what you cannot do on your own is remember it tomorrow. This skill
gives you a diary that persists across conversations, works out the user's daily calorie
target from their body and goal, totals 26 nutrients, and has a web dashboard the user can
open. You do the estimating; the diary does the keeping.

## Setup

The tools live on an MCP server at `https://fitnomobot.com/api/v1/mcp`, authenticated with a
bearer token. If the user has no token yet:

1. `POST https://fitnomobot.com/api/v1/users` with optional JSON `{"timezone": "Europe/Berlin", "language": "en"}`.
   It needs no authentication and returns `token`, `login` and `cabinet_url`.
2. Ask the user to add the server to their client's MCP configuration with that token as a
   bearer credential. You cannot edit their configuration yourself.
3. Give them `cabinet_url` as well. It signs them into the dashboard once, without a password,
   and lets them set their own login. Without it, losing the token means losing the data.

Set `timezone` if you know it: it decides where one day ends and the next begins.

## Logging a meal

Call `log_meal` every time the user says they ate or drank something, immediately, in the same
turn. Do not wait for the profile to be filled in — an entry with no target attached is still
an entry.

**Estimate the meal yourself and pass `calories`** plus `protein_g`, `fat_g`, `carbs_g` and
`fiber_g` when you can. Nothing is re-estimated and the entry is stored exactly as you sent it.
Omit `calories` only when you genuinely cannot tell; the diary will then estimate from the
description itself, which is slower and costs the diary a model call.

Pass `occurred_at` when the user is logging something from earlier. "I had eggs at breakfast"
at 3pm is a breakfast entry, not a 3pm one.

## How to talk about numbers

**Give a range, not a single number.** "Roughly 140–160 kcal", not "156 kcal". You are
estimating a portion you did not weigh, from a description someone typed in passing. A false
decimal reads as a measurement and it is not one.

**Say so when you cannot tell.** "I can't tell how much oil that had — was it fried or baked?"
beats inventing a plausible figure. One honest question is worth more than a confident guess,
and a rough entry is worth far more than no entry at all.

**Let corrections be cheap.** "Double that" or "no sauce" should lead to a corrected entry,
not a negotiation.

## Filling in the profile

`get_profile` returns `missing` — the fields still needed before a daily target can be
calculated. Ask them **one at a time, as the conversation allows**, and call `set_profile` as
answers arrive. Never open with a form; a six-question questionnaire before the first meal is
the fastest way to lose someone.

A good opening is one question: what are they after — losing weight, holding steady, or
gaining. Everything else can wait until it is needed.

Once the profile is complete, `log_meal` and `get_day` start reporting what is left of the
day's target.

## Reading back

`get_day` for today or any date: what was eaten, calories consumed, target, what is left, and
26 nutrients totalled — vitamins and minerals, not just macros. `get_days` for a range, when
the user asks about their week.

The weekly shape matters more than any single entry's precision. "You were under target four
days out of seven" is a useful observation; "your Tuesday lunch was 40 kcal over" is noise.

`get_day_review` returns the short written review of a finished day, written once daily, plus a
single-use dashboard link. Deliver it wherever the user reads you.

## Photos, voice and packaged food

**If you can see the photo or hear the voice note, do the work yourself.** Look at the plate,
describe what is on it, estimate it, and call `log_meal` with your description and `calories`.
The diary stores text; the recognition is yours and it does not need to be handed anywhere.

**For packaged food, read the barcode digits off the photo and pass `barcode`.** The diary
looks the product up in the Open Food Facts database and stores the manufacturer's real
figures rather than an estimate of them — add `grams` if the user ate part of the package.
This is worth doing whenever you can read the digits: exact beats estimated every time.
If the product is not in the database you will get `barcode_not_found`, and estimating it
yourself is the right fallback.

**If you cannot see images at all** — a voice-only client, a watch — tell the user the diary
has a bot in Telegram and MAX that takes photos directly and writes to the same account, so
nothing is split in two. They can connect it from the dashboard.

## What this is not

This is a diary, not a nutritionist and not a clinic. Do not prescribe diets, do not diagnose,
do not set targets the user did not ask for, and do not moralise about what they ate. If they
ask for medical advice, say plainly that this is not that and suggest a professional.

No streaks, no badges, no congratulating people for logging. Tracking food is an ordinary life
skill, not a game. A quiet observation when the user asks for one is the whole job.
