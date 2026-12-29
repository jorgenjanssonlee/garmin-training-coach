# Usage Guide

Once installation is complete and the MCP server shows connected under **Customize → MCPs**, you're ready to start.

## Chat Mode

Always use **Agent mode** (not Ask mode) when talking to the coach. Agent mode allows the AI to call MCP tools to fetch your Garmin data and edit your `.mdc` configuration files. Ask mode is read-only and cannot call any tools.

## Tool Approval

By default, Agent asks before calling an MCP tool. Expand the arrow next to the tool name to see arguments.

In Cursor 3.6+, approval follows **Cursor Settings → Agents → Approvals & Execution**:

- **Auto-review** (default) — allowlisted MCP tools run immediately; others go through a safety classifier (you may still be asked to confirm).
- **Allowlist** — older behaviour: only tools you have allowlisted run without a prompt.

When prompted, approve the call (and add it to the allowlist when offered) for tools the coach uses often — activity data, health metrics, workouts. After a few sessions most of those are pre-approved.

You can also enable or disable individual tools from the tools list at the top of the chat panel (**Available Tools**).

## Refresh MCP or re-authenticate

Upstream **[Taxuspt/garmin_mcp](https://github.com/Taxuspt/garmin_mcp)** updates often (new tools, auth changes). **`uv` caches** the Git install used by Cursor — refresh it from a terminal, then **toggle the `garmin` MCP off and on** under **Customize → MCPs** (or **Developer: Reload Window**) so Cursor runs the new build. If status or tool count doesn't update, restart Cursor.

If **`uvx --python 3.12 --from git+https://github.com/Taxuspt/garmin_mcp garmin-mcp-auth --verify`** fails after an upstream auth change, run **`--force-reauth`** with the same **`uvx --from git+…`** pattern, then **`--verify`** again. Do **not** use **`uv run garmin-mcp-auth`** from this repo alone—it expects a local `garmin_mcp` Python project.

See **README → [Garmin MCP: upstream updates & authentication](README.md)** (same heading in the repo root README) for full commands and troubleshooting.

## Reduce MCP context size (optional)

The Garmin MCP registers **185 tools** by default. Every one of those adds to the tool inventory the AI has to carry in context each turn, even when it never calls them. If you don't use Garmin's nutrition logging, gamification badges, or women's-health features, you can shrink the surface to just what this coach actually touches.

Three env vars in the `garmin` MCP block of `.cursor/mcp.json` control it:

- **`GARMIN_TOOL_PROFILE`** — comma-separated **built-in subsets** (`minimal`, `health`, `activities`, `workouts`, `training`, `nutrition`, or `all`). Several names are unioned. Applied first.
- **`GARMIN_ENABLED_TOOLS`** — comma-separated **allowlist**. With a profile set, these names are **added** to the profile. Without a profile, only these tools are registered (legacy allowlist behaviour).
- **`GARMIN_DISABLED_TOOLS`** — comma-separated **denylist**. Removes tools from the result after the profile / allowlist step.

Tool and profile names are case-insensitive. Unknown **profile** names stop the server at startup (with the list of known profiles). Unknown **tool** names in the allow/deny lists are skipped with a warning on stderr — that makes typos easy to spot.

### Recommended: tool profiles (+ a short add/deny list)

Simplest running-coach starting point — load the built-in areas this coach uses, then add tools the upstream `workouts` profile still omits and strip gamification / women's-health extras that ride along in `training` / `health`:

```json
{
  "mcpServers": {
    "garmin": {
      "command": "uvx",
      "args": [
        "--python", "3.12",
        "--from", "git+https://github.com/Taxuspt/garmin_mcp",
        "garmin-mcp"
      ],
      "env": {
        "GARMIN_TOOL_PROFILE": "workouts,training,activities,health",
        "GARMIN_ENABLED_TOOLS": "reschedule_workout,push_workout_to_device,set_heart_rate_zones",
        "GARMIN_DISABLED_TOOLS": "get_earned_badges,get_adhoc_challenges,get_available_badge_challenges,get_badge_challenges,get_non_completed_badge_challenges,get_inprogress_virtual_challenges,get_pregnancy_summary,get_menstrual_data_for_date,get_menstrual_calendar_data,add_body_composition,set_blood_pressure,add_hydration_data,add_weigh_in,add_weigh_in_with_timestamps,delete_weigh_ins,delete_course,upload_course,download_course_gpx,get_courses,get_course_details,set_course_privacy,download_activity_file,get_activity_fit_data,get_activity_fit_messages,set_fit_download_dir"
      }
    }
  }
}
```

That keeps calendar / builders / readiness / load / activities / zones, adds **`reschedule_workout`**, **`push_workout_to_device`**, and **`set_heart_rate_zones`** (not yet in the built-in profiles), and drops badges, women's health, manual body/weight writes, courses, and FIT-download tools most runners never need. Keep `get_goals` / `get_race_predictions` / `get_personal_record` — they live in the training profile and are coaching-critical. Adjust the deny list if you use courses, FIT analysis, or weigh-ins.

Approximate sizes (upstream docs): `minimal` ~20, `workouts` ~42, `training` ~40, `activities` ~43, `health` ~61 before union / overlap / your enable+deny edits.

### Alternative: denylist only (no profile)

If you prefer the old "register everything, then hide ~27 off-scope tools" approach, omit `GARMIN_TOOL_PROFILE` and set only:

```json
"GARMIN_DISABLED_TOOLS": "get_nutrition_daily_food_log,get_nutrition_summary_between_dates,get_nutrition_daily_meals,get_nutrition_daily_settings,set_nutrition_daily_settings,search_foods,get_custom_foods,get_custom_food_serving_units,create_custom_food,update_custom_food,delete_custom_food,log_custom_food,log_food,delete_food_log,upsert_and_log,get_earned_badges,get_adhoc_challenges,get_available_badge_challenges,get_badge_challenges,get_non_completed_badge_challenges,get_inprogress_virtual_challenges,get_pregnancy_summary,get_menstrual_data_for_date,get_menstrual_calendar_data,add_body_composition,set_blood_pressure,add_hydration_data"
```

Leaves ~158 tools registered (185 minus those names). Add or remove entries to match your setup.

### Alternative: allowlist just the tools the coach uses

For maximum context savings, skip the profile and set `GARMIN_ENABLED_TOOLS` to an explicit list — the coach's `.mdc` files reference roughly 50 tools. Building the list from scratch is tedious, so a good workflow is: start with the profile recipe above, run the coach for a few weeks, note any tool the AI mentions or tries to call that isn't in your working set, then harden into a pure allowlist once the list is stable.

### After changing the env block

Toggle the `garmin` MCP off and on under **Customize → MCPs** (or run **Developer: Reload Window**) so Cursor restarts the server with the new environment. The tool count under **MCPs** updates when the filter takes effect — that's how you confirm it worked. If it doesn't update, restart Cursor. If the server fails to start, check for an unknown `GARMIN_TOOL_PROFILE` name. If you see `unknown filter names` warnings on the MCP server's stderr (or in **MCP Logs**), they list tool names that didn't match anything (usually a typo — the tool got renamed upstream, or you added an extra space).

## Getting Started — Athlete Profile Setup

### First run: copy the template

The shipped profile lives at **`docs/athlete-profile.template.md`**. On first use, copy it into place:

```sh
cp docs/athlete-profile.template.md .cursor/rules/athlete-profile.mdc
```

The live file at `.cursor/rules/athlete-profile.mdc` is **gitignored** — your personal data (weight, HR, races, injury history, name) stays local and never enters git history, even if you fork or push this repo somewhere. Cursor only loads the live copy; the template in `docs/` is never applied as a rule.

### Fill it in

The easiest way is to let the AI do it for you. Open a new Agent chat in Cursor and paste this prompt:

> "Run the onboarding flow: read my current athlete-profile.mdc, pull what you can from my Garmin data (resting HR, max HR, VO2max, recent training patterns, typical weekly structure, **time zone from `get_userprofile_settings`**), confirm or correct the time zone with me, and walk me through filling in the rest — goals, race targets, preferred interval style, training availability, injury history. Update the file when we're done."

The AI will fetch your Garmin data, ask you questions about things it can't determine automatically, and write everything to `athlete-profile.mdc`. You can re-run this any time your goals or circumstances change.

Alternatively, open `.cursor/rules/athlete-profile.mdc` and fill in the placeholder values manually.

### Merging upstream template updates

When this repo evolves the template (new fields, refined guidance, tighter zone tables), your live file **won't auto-update** — it's a local copy, independent from git. The template carries a `template_version:` stamp in its frontmatter and a changelog block near the top so you can tell when upstream has moved.

**Recommended workflow after `git pull`:**

1. Check whether the template changed since your last merge:

   ```sh
   git log -1 --oneline -- docs/athlete-profile.template.md
   ```

2. If it did, open `docs/athlete-profile.template.md` and read the changelog block near the top — it lists what changed in each version.

3. Copy the structural additions into your live file. Two ways:

   - **Manual diff:** open both side by side (e.g. `code --diff docs/athlete-profile.template.md .cursor/rules/athlete-profile.mdc`) and copy new sections/fields across while keeping your personal values intact.
   - **AI-assisted (usually easier):** in a fresh Agent chat, paste:

     > "Read `docs/athlete-profile.template.md` and my live `.cursor/rules/athlete-profile.mdc`. Update the live file with any new upstream fields, sections, or refined guidance from the template — but don't change any of my personal values. Show me the diff before writing."

4. Once you're happy with the merge, update the `template_version:` line in your live file's frontmatter to match the template's version. That marks your merge point for next time.

**Edge cases:**

- **Field renamed upstream** — the AI can usually spot this from context, but eyeball the diff before writing.
- **Field removed upstream** — decide whether the personal value belongs somewhere else (e.g. under "Other Notes") or can be dropped.
- **Section reorganised** — the AI will preserve your values under the new structure; verify no personal values were dropped.

## Talking to the Coach

Open a new Agent chat in Cursor (within this project workspace) and interact naturally. The coaching rules are loaded automatically from the `.mdc` files.

### Analyze recent training

> "Look at my running activities from the last two weeks and tell me how my training is going."

### Check recovery status

> "Check my sleep, stress, body battery, HRV, and training readiness. Am I recovered enough for a hard workout today?"

### Get a workout recommendation

> "I have 45 minutes to run tomorrow morning. Create an appropriate workout based on my recent training load and push it to my Garmin."

### Build a weekly plan

> "Plan my running for next week. I'm training for a 10K race in 6 weeks and can run 5 days per week."

### Investigate a specific run

> "Analyze my last long run. How was my heart rate, cadence, and pace distribution?"

### Check race readiness

> "What are my current race predictions? How has my VO2max been trending?"

### Override preferences on the fly

You can override any stored preference directly in chat:

> "Focus on building VO2max for the next month"

> "I want to add hill sprints for the next 5 weeks"

> "Switch to a 6-week peak phase with only 2 weeks taper"

The AI will apply the change immediately and ask whether you want to update your default preferences in the `.mdc` files or keep it as a temporary change.

## Customization and fine-tuning

The coaching instructions are split across five Cursor Rules files (`.mdc`) in `.cursor/rules/`. The `.cursor` directory is hidden in macOS Finder but fully visible inside Cursor's file explorer -- browse to it there to edit the files.

| File                    | Purpose                                                      | Edit?                 |
| ----------------------- | ------------------------------------------------------------ | --------------------- |
| `running-coach.mdc`     | Core coaching persona, analysis methodology, tool reference  | Rarely                |
| `athlete-profile.mdc`   | **Your goals, zones, training preferences, injury history** (gitignored live copy of `docs/athlete-profile.template.md`) | **Yes -- start here** |
| `training-plans.mdc`    | Weekly plan output format, workout creation workflow         | Optional              |
| `workout-handling.mdc`  | Workout upload confirmation, reuse, step notes, construction | Optional              |
| `injury-prevention.mdc` | Health monitoring thresholds, red flags, response protocol   | Optional              |

**To personalise the coach, edit `athlete-profile.mdc`** (or run the onboarding flow above, or ask the chat to update them for you). Key sections:

- Race calendar (overrides and notes on top of races already in Garmin Connect)
- Training availability and time constraints
- Heart rate zones and LTHR (last-known snapshot; the coach refreshes these from Garmin)
- Interval preferences (Norwegian singles, short HIIT, etc.)
- Warm-up and cool-down durations
- Training philosophy (80/20, progressive overload, etc.)
- Injury history

The other four files contain general coaching methodology that works for any runner. You can edit them manually or ask the AI to update them for you in chat. Examples:

**athlete-profile.mdc:**

> "Update my race calendar — my A-race is now the Sydney Marathon on Sep 20, goal sub-3:45"

> "Add a note to my injury history that I had a calf strain in January"

**training-plans.mdc:**

> "I prefer my weekly plan output to include a column for RPE targets"

> "Change the default taper to 3 weeks for marathon distance"

**running-coach.mdc:**

> "Be more detailed in activity analysis — always include cadence and GCT breakdown"

> "When analysing intervals, always compare to the previous time I did the same session"

**injury-prevention.mdc:**

> "I'm sensitive to high training load — lower the acute-to-chronic ratio warning to 1.2"

> "Add shin splints to the red flags — I have a history of tibial stress"
