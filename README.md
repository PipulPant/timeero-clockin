# Timeero Clock In/Out — Cloud cron (GitHub Actions)

Runs your Timeero clock-in/out on GitHub's always-on infrastructure. No phone or
Mac needs to be awake. It logs in fresh each run (so the token never expires),
then clocks in or out.

## Schedule

Each run picks a **random time inside the window** (not a fixed minute). The cron
fires ~3 min early, then the job sleeps until a random second within the window.

| Action | Random window (NPT) | UTC cron (3 min early) |
|---|---|---|
| Clock IN | 17:30:00 – 17:40:00 | `42 11 * * *` |
| Clock OUT | 02:00:00 – 02:10:00 | `12 20 * * *` |

To change a window, edit `WIN_START` / `WIN_LEN` in the "Wait until a random time"
step (and keep the cron a few minutes before `WIN_START`).

## One-time setup

> Use a **private** repo — your login lives in GitHub Secrets (encrypted, only
> decrypted inside the run), but private keeps the workflow itself private too.

```bash
cd /Users/soanitech/Desktop/auth/timeero-clock-cloud
git init -b main
git add .
git commit -m "Timeero clock in/out cloud cron"

# Create a PRIVATE GitHub repo and push (requires: gh auth login)
gh repo create timeero-clock-cloud --private --source=. --push

# Add your credentials as encrypted secrets.
# NEVER hardcode them in any committed file. Run these interactively —
# omit --body and gh will prompt (so the password isn't stored in shell history):
gh secret set TIMEERO_EMAIL
gh secret set TIMEERO_PASSWORD
```

## Test it immediately (manual run)

```bash
gh workflow run "Timeero Clock In/Out" -f action=clockin
gh run watch        # or check the Actions tab in the browser
```

`workflow_dispatch` runs skip the random jitter, so it fires right away.

## Important caveats

- **Timing isn't exact.** GitHub scheduled workflows commonly run **3–15 minutes
  late** (sometimes more) under load. Combined with the jitter, expect a window,
  not a precise minute. Fine for clock in/out; not for second-level precision.
- **60-day auto-pause.** GitHub disables scheduled workflows in repos with no
  commit activity for 60 days. Push any commit occasionally to keep it alive
  (or add a tiny weekly "keepalive" commit job).
- **Failure alerts.** GitHub emails you when a scheduled run fails (enable in
  GitHub → Settings → Notifications → Actions). A bad login or rejected clock-in
  fails the run with `::error::`, so you'll get notified.
- **Credentials in the cloud.** Secrets are encrypted at rest and masked in logs,
  but they do leave your machine. That's the tradeoff for always-on.

## How it works

`.github/workflows/timeero-clock.yml`:
1. Picks `clockin`/`clockout` from which cron fired (or the manual input).
2. POSTs to `/api/v2/auth/login` → extracts `payload.apiToken`.
3. POSTs to `/users-clockin` or `/users-clockout` with a Nepal-time timestamp.
4. Checks the real HTTP status and fails loudly on 4xx/5xx.
