# Reliable external trigger (cron-job.org → GitHub)

> STATUS: ✅ CONFIGURED & VERIFIED (2026-06-02)
> cron-job.org jobs created via API and tested end-to-end:
>   - jobId 7724796  "Timeero clock IN"   17:33 Asia/Kathmandu
>   - jobId 7724797  "Timeero clock OUT"  02:05 Asia/Kathmandu
> A test trigger at 20:02 NPT produced GitHub run #26825763103 (success, idempotent no-op).
> Manage jobs at https://console.cron-job.org/ or via the cron-job.org REST API.
> The steps below document how it was set up / how to reconfigure.


GitHub's built-in `schedule` cron is best-effort and frequently delayed or dropped.
This sets up a punctual external scheduler that calls GitHub's `workflow_dispatch`
API, which runs the workflow **immediately**. The workflow's idempotency check
(`/workingUsers`) makes it safe even if GitHub's native cron also fires.

Flow:  cron-job.org (fires on time) → POST GitHub API → workflow runs now → clock in/out

---

## Step 1 — Create a GitHub token (fine-grained PAT)

1. Go to: https://github.com/settings/personal-access-tokens/new
2. **Token name:** `timeero-clock-trigger`
3. **Expiration:** 1 year (or your preference — set a reminder to rotate)
4. **Resource owner:** `PipulPant`
5. **Repository access:** *Only select repositories* → check **`timeero-clockin`**
6. **Permissions → Repository permissions:**
   - **Actions:** `Read and write`
   - **Contents:** `Read-only`
   - (Metadata: `Read-only` is added automatically)
7. Click **Generate token** and copy it (starts with `github_pat_...`). You won't see it again.

---

## Step 2 — Create the two cron-job.org jobs

Sign up (free) at https://cron-job.org → **Create cronjob**. Make TWO jobs.

Common settings for BOTH jobs:

- **URL:**
  `https://api.github.com/repos/PipulPant/timeero-clockin/actions/workflows/timeero-clock.yml/dispatches`
- **Request method:** `POST`  (under Advanced / "Custom request")
- **Headers** (Advanced → Headers):
  - `Authorization: Bearer github_pat_...`   ← your token from Step 1
  - `Accept: application/vnd.github+json`
  - `X-GitHub-Api-Version: 2022-11-28`
- **Expected response:** treat HTTP `204` as success (GitHub returns 204 No Content).

### Job A — Clock IN
- **Title:** `Timeero clock IN`
- **Request body:** `{"ref":"main","inputs":{"action":"clockin"}}`
- **Schedule:** 17:33 Asia/Kathmandu  ( = 11:48 UTC )
  - If cron-job.org timezone = Asia/Kathmandu: set time **17:33**
  - If it uses UTC: cron `48 11 * * *`

### Job B — Clock OUT
- **Title:** `Timeero clock OUT`
- **Request body:** `{"ref":"main","inputs":{"action":"clockout"}}`
- **Schedule:** 02:05 Asia/Kathmandu  ( = 20:20 UTC )
  - If cron-job.org timezone = Asia/Kathmandu: set time **02:05**
  - If it uses UTC: cron `20 20 * * *`

---

## Step 3 — Test immediately

In cron-job.org, open **Job A** and click **Run now** (or "Test run").
Then check GitHub → Actions, or run locally:

    gh run list --limit 3

You should see a new `workflow_dispatch` run appear within seconds.
Because the job is idempotent, running clock-IN while already clocked in is a safe no-op.

---

## Notes

- The native GitHub `schedule` crons stay in place as a free backup.
- Times are chosen inside the existing windows (clock-in 17:30–17:40, clock-out 02:00–02:10 NPT).
- Nepal time is UTC+5:45, no DST. To change times, recompute UTC = NPT − 5:45.
- Token security: the PAT lives only in cron-job.org's header field. Rotate before expiry.
