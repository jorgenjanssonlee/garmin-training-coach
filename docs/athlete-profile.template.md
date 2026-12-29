---
description: Athlete profile - personal goals, training preferences, and coaching philosophy
globs:
alwaysApply: true
template_version: 2026-12-29
---

<!--
================================================================
This is the shipped template. Do NOT edit it directly.
================================================================

First-time setup:
    cp docs/athlete-profile.template.md .cursor/rules/athlete-profile.mdc

Then edit `.cursor/rules/athlete-profile.mdc` — Cursor only loads that
file (this template is not in `.cursor/rules/` so it's never applied as
a rule, and the live path is gitignored so your personal data stays
local, out of git history).

Merging upstream template updates into an already-customised live file:
    See USAGE.md → "Merging upstream template updates" for the workflow.
-->

# Athlete Profile

> **Template changelog** (most recent first — full history via `git log docs/athlete-profile.template.md`):
>
> - **2026-12-29** — Race Calendar tip: after consent the coach can create/update Connect races (`create_calendar_event` / `update_calendar_event`); keep A/B/C coaching labels in this file. Power-zone writes may use `scale_floors=true` when FTP and floors should move together. Operational rules live in `training-plans.mdc`.
> - **2026-12-25** — Power zones / FTP refresh via `get_power_zones(sport="running")`; VO2max snapshot notes `get_vo2max_trend(..., sport="running")` and `latest_measured_date`. Operational rules live in `training-plans.mdc`.
> - **2026-09-23** — Onboarding shortcut updated: Connect race goal times now come through `get_calendar_events` as `goal_time_seconds` (confirm rather than always ask from scratch). Full enrichment rules live in `training-plans.mdc`.
> - **2026-09-10** — Race Calendar section retagged `AUTO + YOU` with `get_calendar_events` as the primary race source (full precedence rules live in `training-plans.mdc`). HR Zones section reduced to a snapshot-only view with a pointer to the operational refresh rules. Behaviour-rule duplication (tool priority lists, precedence blocks, Max HR handling) moved out to the rule files — this file now owns state + user-facing context only. Onboarding shortcut tip added for auto-populating races from Connect.

This file stores your personal goals, preferences, and physical parameters. The AI coach uses it as context for every conversation.

**Setup:** Ask the AI to "run the onboarding flow" and it will pull data from your Garmin account, walk you through the rest (including **confirming your time zone**), and update this file automatically. Or fill in the sections below manually.

Sections marked with `AUTO` can be populated from Garmin data. Sections marked with `YOU` need your input.

## Athlete Info `AUTO`

Auto-populated from `get_user_profile`. Confirm during onboarding.

- **Gender:** (auto)
- **Birthday:** (auto)
- **Height:** (auto, cm)
- **Weight:** (auto, kg)
- **Measurement system:** (auto, metric/imperial)

## Time zone `AUTO` + `YOU`

Garmin Connect uses an account **time zone** for calendars, scheduling, and how some dates are interpreted. It may differ from where you actually train or your watch’s “home” location.

- **Default time zone (IANA):** (auto from `get_userprofile_settings` → `timeZone`, e.g. `Australia/Sydney`, `Europe/Stockholm`)
- **Confirmed for coaching:** `YOU` — During **onboarding**, the AI must **show the auto value** and ask you to **confirm or correct** it. If Connect is wrong, update Connect **or** store the canonical zone here for chat (scheduling, “today”, weekly plan context). Always use a valid **IANA** name (e.g. `America/New_York`), not a numeric offset alone.

> **Tip:** This value helps reason about `schedule_workout` calendar dates vs the day you see in Connect (see `workout-handling.mdc`).

## Race Calendar `AUTO` + `YOU`

List your upcoming races here. The AI uses these — combined with races pulled from Garmin Connect — to determine your current training block phase automatically (base → build → peak → taper) and to periodise your training around the primary race.

The coach reads Garmin Connect races (via `get_calendar_events`) first, then merges with this file. Use this file to add races that aren't in Connect, override priority (A/B/C), set a different goal time, or add coaching notes. Full precedence rules and the enrichment workflow live in `training-plans.mdc` § "Data sources" and § "Enriching `athlete-profile.mdc` from Connect".

### Primary Race (A race)

- **Race:** (e.g., Stockholm Half Marathon) — leave blank to accept Connect's `primary_event`
- **Distance:** (e.g., half marathon or 21.1 km)
- **Date:** (e.g., 2026-05-17)
- **Goal time:** (e.g., sub-1:45)

### Secondary Races (B/C races)

These are training races, tune-ups, or lower-priority events. The AI will fit them into the plan without compromising primary race preparation.

- (e.g., B — Parkrun 5K, 2026-04-04, use as threshold test)
- (e.g., C — Local 10K, 2026-04-19, race effort but not tapered)

> **Tip:** Goals and races are separate in Garmin Connect. `get_goals` returns only goals (distance targets, etc.), never race events — those come from `get_calendar_events`. Prefer keeping races in Connect so the watch can use them too. After you approve it, the coach can add or update a Connect race (`create_calendar_event` / `update_calendar_event`). Use this file for races Connect does not have, and for coaching overrides (A/B/C priority, goal time, notes).

> **Onboarding shortcut:** You don't have to fill this section in by hand. Ask the coach to _"pull my upcoming races from Garmin and populate my Race Calendar"_ and it will read `get_calendar_events`, auto-fill what Connect knows (name, date, distance, goal time when set in Connect, priority), confirm the Connect goal time when present (_"Connect has 55:00 — keep?"_), and only ask you for gaps (missing goal time, priority reclassification, notes). It will show you the merged draft before writing.

## Training Availability `AUTO` + `YOU`

Available training days and preferred long run day can be auto-populated from `get_user_profile` (`availableTrainingDays`, `preferredLongTrainingDays`). Quality session days and time constraints need your input.

- **Running days per week:** (auto/confirm)
- **Available days:** (auto from Garmin, confirm)
- **Long run day:** (auto from Garmin, confirm)
- **Quality session days:** `YOU` (e.g., Tuesday, Thursday)
- **Time constraints:** `YOU` (e.g., weekday runs max 60 min, weekends flexible)

## Heart Rate, Pace & Power Zones `AUTO` + `YOU`

All values below are auto-populated from Garmin. The AI should refresh these periodically — Garmin updates them dynamically from activity data when auto-detect is enabled.

**Live zones vs this file:** The values below are a **last-known snapshot**. Zones in Garmin Connect and on the watch can change week to week (manual edits, sync, auto-detect threshold updates, zone-method changes). The coach re-fetches HR zones from Garmin before every weekly plan or HR-targeted workout — see `training-plans.mdc` § "Heart rate zones — always refresh from Garmin". For power-targeted work it re-fetches **`get_power_zones(sport="running")`** — see `training-plans.mdc` § "Running power zones". VO2max trend uses **`get_vo2max_trend(..., sport="running")`**; check `latest_measured_date` before treating the snapshot as current.

- **Max HR:** `YOU` (from Garmin profile or manual entry, e.g., 185 bpm)
- **Resting HR:** (auto, e.g., 38 bpm)
- **VO2max:** (auto from `get_vo2max_trend(..., sport="running")`, e.g., 50 — note `latest_measured_date`)
- **LTHR (Lactate Threshold HR):** (auto, e.g., 162 bpm)
- **Lactate threshold pace:** (auto, e.g., 4:41/km)
- **FTP (running power):** (auto from `get_power_zones(sport="running")`, e.g., 379 W)
- **Zone method:** (auto from Garmin config, or ask athlete: %LTHR / %MaxHR / %HRR)
- **Use HR-based targets** `YOU` for: easy runs, threshold sessions, aerobic runs, recovery runs, long runs
- **Use pace-based targets** `YOU`for: race pace work, long and short intervals
- **Use power-based targets** `YOU`for: hill repeats, sprint intervals

### Zones

Default zone boundaries use %LTHR, matching Garmin Connect defaults. Recommended zone method in order of preference: **%LTHR → %HRR → %MaxHR**.

| Zone | Name      | %LTHR    | Description                        |
| ---- | --------- | -------- | ---------------------------------- |
| 5    | Maximum   | 100–107% | Max effort, short intervals only   |
| 4    | Threshold | 95–99%   | Hard, sustainable ~20–30 min       |
| 3    | Aerobic   | 89–94%   | Comfortably hard, sustained tempo  |
| 2    | Easy      | 80–88%   | Easy/conversational, base building |
| 1    | Warm Up   | 65–79%   | Very easy, warm-up and cool-down   |

> **Note:** When LTHR, HR zones, power zones / FTP, or VO2max feel outdated, ask the AI to refresh them from Garmin. If auto-detect is enabled on your device, these update after qualifying activities. To have the coach _write_ new HR or power zones back to Connect after a threshold test, ask explicitly — the operational rules live in `training-plans.mdc`.

## Recent Training Patterns `AUTO`

The onboarding flow will populate this from your Garmin activity history.

- **Typical weekly volume:** (auto, e.g., 5 runs, ~65 km)
- **Typical long run distance:** (auto, e.g., 25 km)
- **Current training status:** (auto from Garmin, e.g., Maintaining)
- **Race predictions:** (auto from Garmin)

## Training Principles & Philosophy `YOU`

These reflect your preferred coaching approach. Defaults are provided — adjust to taste.

- **Polarised / 80-20 model:** Roughly 80% of running volume at easy effort (Zone 1–2), 20% at moderate-to-hard (Zone 3–5). Most runs should feel genuinely easy.
- **Progressive overload:** Increase weekly volume by no more than 10% per week. Include periodic down weeks (every 3–4 weeks).
- **Periodisation:** The AI determines the current training block phase automatically from the race calendar (see training-plans.mdc). Trust the periodisation — don't skip phases.
- **Recovery is training:** Rest days and easy days are non-negotiable. Fitness is built during recovery.

## Interval Preferences `YOU`

- **Threshold work:** (e.g., Norwegian-style 4×8 min at sub-threshold effort with 2 min recovery, or classic 3×10 min tempo)
- **VO2max intervals:** (e.g., 5×4 min at 95% HRmax, 3 min jog recovery)
- **Hill repeats:** (e.g., 6×2 min at Powerzone 5, 3 min recovery)
- **Strides:** (e.g., 6–8 × 20s relaxed fast with full recovery, included in easy runs)
- **Repetitions:** (e.g., 10×400m for 5K-specific sharpening)

## Warm-Up and Cool-Down `YOU`

- **Default warm-up:** (e.g., 10 minutes easy running)
- **Default cool-down:** (e.g., 5–10 minutes easy running)
- **Pre-workout strides:** (e.g., optional 4×20s before quality sessions)

## Run Type Definitions

- **Easy runs:** Zone 1–2. The foundation of all training. Should feel genuinely easy.
- **Long runs:** Build aerobic endurance. Increase distance gradually. Keep the pace easy unless the plan calls for a progression or MP finish.
- **Tempo/threshold runs:** Comfortably hard. Zone 3–4. Sustainable for ~60 min at tempo, ~20–30 min at threshold.
- **Intervals:** Hard efforts with recovery. Build speed and VO2max. Zone 4–5.
- **Recovery runs:** Very short and very easy. Purpose is blood flow, not fitness gains.
- **Rest days:** Essential. No running. Strength or Cross training is optional.

## Injury History & Limitations `YOU`

- (e.g., history of plantar fasciitis — avoid sudden mileage jumps)
- (e.g., left knee IT band — sensitive to downhill volume)

## Other Notes `YOU`

- (e.g., train with power meter, morning runner, prefer hill repeats/sprints for Vo2Max intervals, prefer Norwegian Singles for threshold work)
