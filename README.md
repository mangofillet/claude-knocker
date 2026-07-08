# Claude Knocker

![Claude Knocker](assets/banner.svg)

A tiny, near-zero-cost cloud routine that keeps your **Claude usage window** on a predictable schedule — so you're never caught mid-task by an unexpected **Claude Pro/Max rate-limit reset**.

Also known as: a Claude usage-window keepalive, a Claude Code session pinger, a Claude 5-hour limit / rate-limit knocker, or a fix for "Claude usage resets at a random time."

## The problem

If you've searched for *"claude usage window reset unpredictable,"* *"claude pro 5 hour limit reset time,"* *"claude code rate limit mid session,"* or *"how to keep claude session active,"* this is for you.

Claude Pro/Max plans (and Claude Code sessions running on them) meter usage in a rolling ~5-hour window that starts from your first message and resets once it elapses. If you only use Claude in bursts, that reset lands at whatever time your first message happened to land — which means you can't predict when your quota refreshes, and a long work session can get cut off partway through with no warning of how much runway is left.

"Knocking" fixes the *predictability*, not the quota itself: by forcing a trivial message on a fixed clock schedule, the window's reset boundary is always anchored to known times instead of drifting with your usage habits. You always know roughly how fresh your window is before you sit down to do real work.

## How it works

This is a **cloud routine** — a scheduled agent that runs entirely in Anthropic's infrastructure, not a script on your machine. Every 6 hours it:

1. Spins up a fresh, isolated session
2. Sends one prompt: *"Reply with a single word: ok. Do not use any tools or take any other action."*
3. Gets a one-word reply and exits

| | |
|---|---|
| **Model** | `claude-haiku-4-5` — cheapest available |
| **Tools granted** | none |
| **Session persistence** | none (fresh session each run, nothing to clean up) |
| **Schedule** | every 6 hours, on the hour + 13 min (`13 */6 * * *` UTC) |
| **Cost per knock** | one input prompt + one output word |

Because it's a cloud routine, it runs identically **regardless of your OS** — Linux, macOS, Windows, it doesn't matter, and your laptop doesn't need to be on. The only requirement is a Claude Code account with cloud routines enabled.

## Setup

You don't need to write or run any code yourself — Claude Code has this built in.

1. Open Claude Code (CLI, desktop, or web) on any OS.
2. Run the slash command:
   ```
   /schedule
   ```
3. Tell it what you want, e.g.:
   > *Create a routine called "usage-window-keepalive" that runs every 6 hours (cron `13 */6 * * *` UTC), uses the cheapest model, grants no tools, and sends the prompt: "Reply with a single word: ok. Do not use any tools or take any other action."*
4. Confirm the config it shows you and let it create the routine.

**Optional / advanced:** [`routine.json`](./routine.json) is the exact config as a reference — only needed if you want to skip the guided flow above and create the routine via the API directly (`RemoteTrigger` in Claude Code, or the `/v1/code/triggers` endpoint). Swap in your own `environment_id` and a fresh UUID first. Most people won't need this file at all.

## Customizing

- **Frequency**: anything ≥ 1 hour works (`0 * * * *` for hourly, `0 */12 * * *` for twice a day). More frequent = tighter reset predictability, marginally higher (still tiny) cost.
- **Prompt**: keep it short and tool-free — the point is to knock, not to do work. Adding tools or a longer prompt defeats the "near-zero-cost" property.
- **Model**: leave it on the cheapest tier (`claude-haiku-4-5` at time of writing) unless you have a reason not to.

## Managing an existing routine

All from inside Claude Code:

- **List**: `/schedule` → "list", or ask "what routines do I have scheduled?"
- **Update** (change cron, prompt, model, enabled state): `/schedule` → describe the change
- **Run once immediately** (sanity check): `/schedule` → "run usage-window-keepalive now"
- **Delete**: routines can't be deleted via chat — go to [claude.ai/code/routines](https://claude.ai/code/routines)

## Verifying it's alive

Ask Claude Code: *"list my scheduled routines"* and check `last_fired_at` / `next_run_at` on `usage-window-keepalive`. If `last_fired_at` is more than one interval old, the routine is disabled or failing.

## Caveats

- This exploits an emergent pattern in how the usage window behaves, not an officially documented feature — Anthropic could change the underlying rate-limit mechanics at any time and this could stop being useful.
- It costs a small, nonzero amount of usage four times a day, forever, whether or not you actually work that day. Disable it during long breaks if that matters to you.
- Minimum routine interval is 1 hour; you can't knock more often than that even if you wanted to.

---

*Assisted by [Claude Code](https://claude.ai/code)*

**Keywords:** claude usage window, claude rate limit, claude pro reset time, claude max plan limit, claude code cron, claude scheduled routine, claude session keepalive, anthropic usage reset, 5 hour window claude, claude knocker, claude ping
