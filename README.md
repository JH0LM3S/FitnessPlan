# Season

Jon's 2027 training app: readiness from sleep, resting heart rate and HRV; a daily check-in; a month calendar of workouts and races; sleep and recovery trends; the race season; training goals.

- Live app: https://claude.ai/artifact/BkfFLcTy5yFnSPYuW2syFx (a Claude artifact; open it signed in to Claude)
- `index.html` is the whole page. Its data (Garmin nights, plan, races, goals, check-ins) lives in the artifact's private database, not in this repo, so the page does nothing when opened from GitHub.
- Coach (`~/.claude/skills/coach`) refreshes the data on each check-in.
