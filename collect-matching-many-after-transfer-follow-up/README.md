# Collect Matching Files from Many Devices When the Previous Transfer Ends With Follow-Up Actions

> Builder page: <https://innorix.com/en/builder/collect-matching-many-after-transfer-follow-up>
> Pattern: **Collect from many** · **Matching files only** · **After the previous transfer** · **Follow-up actions**

Run it once, and INNORIX registers a chained job: every time another automation you name finishes, the files in a folder on each of several devices (the **sources**) are gathered into one folder on a single device (the **target**), one transfer per source. This is how you build step 2 of a workflow on top of an existing transfer. Only files that pass your filter are included (for example, everything except `.exe`, `.msi` and `.bat`). Around the transfer, the follow-up actions you picked run automatically: a Microsoft Defender virus scan before the files leave the source, and a Slack message when the transfer starts, completes or fails.

You do not write any code. The script in each language folder is written for this pattern; everything you need to supply lives in one `.env` file next to it.

---

## 1. What this example does

| Builder choice | This example | In `.env` |
|---|---|---|
| Transfer type | Several source devices → one target device | `SOURCE_IDS`, `SOURCE_PATHS` → `TARGET_ID`, `TARGET_PATH` |
| Files | Only files matching the type and size filter | `FILTER_EXT`, `FILTER_MODE`, `FILTER_MIN_MB`, `FILTER_MAX_MB` |
| Start | Each time another automation finishes | `PREV_AUTOMATION_ID`, `FLOW_ID` |
| After transfer | Virus scan and Slack message are on; email, monitoring and run-API can be added | `ON_VIRUS_SCAN`, `ON_MESSAGE` (on), `ON_EMAIL`, `ON_MONITORING`, `ON_RUN_API` |

The script in this folder is written for exactly this pattern, so there is nothing to choose in the code: it reads `.env`, signs in to the INNORIX Public API, creates the follow-up integrations (`POST /api/integrations`), then creates one automation whose trigger is another automation finishing (`POST /api/automations` with `triggerAutomation`), placed in the same workflow (`flowId`). All device pairs go into one automation, so you get one job with several transfers inside it.

If you want more or less than this, a neighbouring example is one option away. See [Related examples](#related-examples).

---

## 2. What you need before you start

Tick these off first. Everything below is done in the INNORIX Platform console (<https://app.innorix.com>), not in code.

1. **An INNORIX Platform account.** Sign up for free at <https://innorix.com/en/> if you do not have one.
2. **Your API key.** In the console, open the profile menu at the bottom-left → **Developer** → copy the **API Key**. The same dialog shows your **Workspace ID**.
3. **At least two source devices and one target device**, all connected. Go to **Devices → Connect Device** for each one. A PC or server needs the INNORIX Agent installed; object storage (S3, Azure Blob, …) is connected with its own credentials. Every device must show as **online**. (The `.env` template lists three sources; two is enough to try it.)
4. **The device IDs.** In **Devices**, select a device; its ID is at the top-right. You need every source's ID and the target's ID.
5. **A folder with a few test files on each source device** (the same path on all of them, or one path per source), and a **target folder path** on the target device (it is created if it does not exist).
6. **The ID of the automation that should run first.** Any existing automation works. Open **Automations** in the console and copy its ID, or create one with the [`send-one-now`](../send-one-now/) example and copy the `automation created: A…` line from its output.
7. **For the follow-up actions:**
   - **Message (Slack):** a Slack *Incoming Webhook* URL for the channel that should get the message.
   - **Virus scan:** Microsoft Defender on the source device. Other scanners are accepted by the API but do not scan yet, so keep `VIRUS_SCAN_TYPE=microsoft_defender`.
8. **One runtime**, whichever language you prefer:

   | Language | Needs |
   |---|---|
   | Python | Python 3.8+ and `pip install requests` |
   | Node.js | Node.js 18+ (no packages to install) |
   | Java | Java 11+ (no build tool needed) |
   | C# | .NET 8 SDK or later |

---

## 3. Files in this folder

```text
collect-matching-many-after-transfer-follow-up/
├── README.md                 ← you are here
├── python/
│   ├── combo_builder.py      ← the script, written for this pattern (do not edit)
│   ├── .env                  ← this pattern's settings; fill in the blanks
│   ├── .env.builder.example  ← every key explained, for reference
│   └── README.md             ← Python-specific notes
├── nodejs/   combo_builder.js  + the same three files
├── java/     ComboBuilder.java + the same three files
└── csharp/   ComboBuilder.cs, combo_builder.csproj + the same files
```

All four language folders behave identically. Pick one and ignore the rest.

---

## 4. Fill in `.env`

Open the language folder you chose. It already contains a `.env` for this pattern, with placeholders for your own values. Open it in any text editor and replace them. If the file is missing, create it from the template:

```bash
cp .env.builder.example .env            # macOS / Linux / Git Bash
```
```powershell
Copy-Item .env.builder.example .env     # Windows PowerShell
```

These are the parts of that file that matter for this example (the full file also lists the alternative sign-in options and every other key):

```ini
# ── Authentication — set ONE of these ───────────────────────────────────
#   INNORIX_API_KEY       long-lived user API key -> sent as the x-api-key header (recommended)
#   INNORIX_ACCESS_TOKEN  short-lived JWT          -> sent as Authorization: Bearer
#   INNORIX_EMAIL + INNORIX_PASSWORD               -> the script logs in for a token
INNORIX_API_KEY=
INNORIX_WORKSPACE_ID=          # Workspace ID (Developer dialog, next to the API key)

# ── Devices ─────────────────────────────────────────────────────────────
# Use each device's deviceId (in the product: Devices -> select the device -> the ID at the top-right).
SOURCE_IDS=<deviceId>,<deviceId>,<deviceId>   # every source device, comma separated
SOURCE_PATHS=C:/data/out,/data/out,/data/out   # one path for every source, or one per source in the same order
# SOURCE_PATHS=["C:/Data, 2026/in","/data/incoming"]   # JSON array form when a path contains a comma
TARGET_ID=<deviceId>
TARGET_PATH=C:/collect
SOURCE_IS_DIR=true            # false when the source path is a single file
NAME=                         # automation name: unique in the workspace, 30 characters max (blank = builder-<yymmddHHMMSS>, new every run)

# ── When it runs ────────────────────────────────────────────────────────
# After another automation finishes (workflow chaining).
PREV_AUTOMATION_ID=           # the automationId this one waits for
FLOW_ID=                      # workflow id shared by the chain (blank = the previous automation's)
SCHEDULE_TZ=Asia/Seoul        # timezone of the automation

# ── File options ────────────────────────────────────────────────────────
# Matching files only — Type Filter (extensions) and/or Size Filter (MB)
FILTER_EXT=exe,msi,bat        # extension list (blank = no type filter)
FILTER_MODE=deny              # allow = only these pass ; deny = these are blocked
FILTER_MIN_MB=                # keep files >= this size, e.g. 1
FILTER_MAX_MB=                # keep files <= this size, e.g. 500 (one bound only: MIN wins if both are set)
SAVE_PATH=root                # root (no subfolder) | date (run-date subfolder) | device (subfolder per source device name)
# SAVE_PATH_DATE_FORMAT=%y%m%d   # folder name format for SAVE_PATH=date
DUPLICATE_ACTION=overwrite    # overwrite | rename | skip   (same file name at the target)
INTEGRITY=true                # verify each file after the transfer

# ── After transfer — follow-up actions (enable any; they may combine) ───
# Events that fire Message / Virus Scan / Email / Monitoring:
#   started, completed, paused, resumed, recovered, canceled, error, skipped
NOTIFY_EVENTS=completed,error

# Message (slack, microsoft_teams, discord, telegram, ...) — a workspace-wide integration.
#   Slack needs webhookUrl (and channel) in MESSAGE_CONFIG. While a *_CONFIG still has a placeholder (XXX)
#   or misses a required field, that action is skipped for the run; the transfer itself still runs.
#   MESSAGE_EVENTS overrides NOTIFY_EVENTS for this action only (blank = NOTIFY_EVENTS).
ON_MESSAGE=true
MESSAGE_TYPE=slack
MESSAGE_NAME=builder-message-slack
MESSAGE_EVENTS=started,completed,error
MESSAGE_CONFIG={"webhookUrl":"https://hooks.slack.com/services/XXX","channel":"#transfers"}

# Virus Scan — a workspace-wide security integration.
#   Only microsoft_defender is wired into the transfer pipeline today; other tools
#   (mcafee, crowdstrike, kaspersky, clamav, ...) are saved but do not scan.
#   VIRUS_SCAN_CONFIG (all required):
#     scanTiming  : before_transfer_source | after_transfer_target | both
#     onDetection : block_transfer | alert_only | admin_confirm   (stored; infected files are always skipped)
#     scanScope   : all | executable_files_only | custom_exceptions
ON_VIRUS_SCAN=true
VIRUS_SCAN_TYPE=microsoft_defender
VIRUS_SCAN_NAME=builder-virus-scan-defender
VIRUS_SCAN_CONFIG={"scanTiming":"before_transfer_source","onDetection":"block_transfer","scanScope":"all"}

# Email, Monitoring and Run API are also available here; see .env.builder.example.
```

### Where each value comes from

| Key | Put here | Where to find it |
|---|---|---|
| `INNORIX_API_KEY` | Your personal API key | Console → profile menu (bottom-left) → **Developer** |
| `INNORIX_WORKSPACE_ID` | Your workspace ID (optional) | Same dialog. Set it if your account has more than one workspace |
| `SOURCE_IDS` | All source device IDs, comma-separated | Console → **Devices** → select device → ID at top-right |
| `TARGET_ID` | The collecting device's ID | Same place |
| `SOURCE_PATHS` | One folder read on every source, or one per source | Must exist on each source; same order as `SOURCE_IDS` |
| `TARGET_PATH` | Folder on the target device | Created if missing; not `/` or empty |
| `PREV_AUTOMATION_ID` | ID of the automation that must finish first (`A…`) | Console → **Automations** → open it, or the `automation created:` line of another example |
| `FLOW_ID` | Workflow ID (optional) | Leave blank to join the previous automation's workflow as its next step, or paste another workflow ID |
| `FILTER_EXT` + `FILTER_MODE` | Extensions and whether they are blocked or allowed | Your choice. The Builder default blocks `exe,msi,bat` |
| `FILTER_MIN_MB` / `FILTER_MAX_MB` | Size bounds in megabytes (optional) | One bound is applied; if both are set, the minimum wins |
| `MESSAGE_CONFIG` | JSON with the Slack webhook URL and channel | Slack → Apps → Incoming Webhooks |
| `VIRUS_SCAN_CONFIG` | When to scan and what to do on detection | Keep the defaults to scan before sending and stop on a hit |

Tips:

- `INNORIX_API_KEY` is the easiest way to authenticate. The file also accepts `INNORIX_ACCESS_TOKEN`, or `INNORIX_EMAIL` + `INNORIX_PASSWORD`; set only one.
- `.env` holds secrets. Never commit it or paste it into a ticket.
- Every key is explained line by line in `.env.builder.example`.

---

## 5. Run it

Run the command **inside the language folder**, so the script finds `.env`.

**Python**
```bash
pip install requests
python combo_builder.py
```

**Node.js**
```bash
node combo_builder.js
```

**Java**
```bash
java ComboBuilder.java
```

**C#**
```bash
dotnet run
```

To use a different `.env`, pass its path: `python combo_builder.py path/to/other.env` (C#: `dotnet run -- path/to/other.env`).

### What you should see

```text
[collect-matching-many-after-transfer-follow-up]  3 device pair(s)
integrations:
  ON_MESSAGE: notification/slack 'builder-message-slack' created (I2025…)
  ON_VIRUS_SCAN: security/microsoft_defender 'builder-virus-scan-defender' created (I2025…)
automation created: A2025…  (name: builder-261030…)
  chained after automation: A2025…PREV (flowId F2025…, the previous automation's)
```

A follow-up action that is not set up yet is skipped for this run, and the transfer still runs. The script says which one and why:

```text
  ON_MESSAGE: skipped - MESSAGE_CONFIG still has the placeholder value (XXX). Put your real settings in to turn it on.
  ON_MESSAGE: skipped - MESSAGE_CONFIG is missing required fields: webhookUrl. Add them to turn it on.
```

Put your real values in `MESSAGE_CONFIG` (or `VIRUS_SCAN_CONFIG`) and run again. An integration the script already created (same type and name) is reused, but each run creates a new automation.

### Confirm the result

1. **Right away, in the console:** open **Automations**; the new automation (`builder-<yymmddHHMMSS>`, or your `NAME`) is listed in the same workflow as the automation in `PREV_AUTOMATION_ID`.
2. **Run the first automation** (open it in the console and run it, or re-run the script that created it). When it finishes, this one starts on its own and appears under **Transfers**. Slack gets the start and completion messages.
3. **Files arrived:** the files are in `TARGET_PATH` on the target device, with the files from every source. Files that matched the deny list (`.exe`, `.msi`, `.bat`) are *not* there. Files with the same name from different sources overwrite each other by default; set `SAVE_PATH=device` to keep each source in its own subfolder.
4. **Chain a third step:** copy this automation's ID from the `automation created:` line and use it as `PREV_AUTOMATION_ID` in another example.

---

## 6. Something went wrong?

| What you see | What to do |
|---|---|
| `missing required setting in .env: …` | Fill in the key named in the message. Check you ran the command inside the language folder. |
| `set INNORIX_API_KEY or INNORIX_ACCESS_TOKEN, or …` | No credential is set. Paste your API key into `INNORIX_API_KEY`. |
| `API error 401` | The key is wrong or expired. Regenerate it in **Developer**; if you have several workspaces, set `INNORIX_WORKSPACE_ID`. |
| `API error 404` / device not found | A device ID is wrong or belongs to another workspace. Copy it again from **Devices**. |
| `SOURCE_PATHS must have 1 entry (same for all) or exactly N` | Give one path (read on every source) or exactly one path per ID in `SOURCE_IDS`, same order. |
| `missing required setting in .env: PREV_AUTOMATION_ID` | Paste the ID of the automation that should run first (it starts with `A`). |
| It never starts | It only starts when the *previous* automation finishes a run. Run that one from the console and watch **Transfers**. Both must be in the same workspace. |
| Blocked files still arrive | `FILTER_MODE` is `allow`, not `deny`, or the extension is missing from `FILTER_EXT`. Use `FILTER_MODE=deny` and `FILTER_EXT=exe,msi,bat`. |
| `skipped - … placeholder value (XXX)` / `skipped - … missing required fields` | That follow-up was turned off for this run; the transfer still ran. Put real values in the `*_CONFIG` JSON. To see all fields a provider needs: `GET /api/integrations/rules/<type>`. |
| The files are not scanned | Only `VIRUS_SCAN_TYPE=microsoft_defender` scans today; other scanners are saved but do nothing. Defender must be present on the source device. |
| `SAVE_PATH must be root|date|device` / `DUPLICATE_ACTION must be …` | Use one of the listed values exactly as written. |
| `cannot reach https://app.innorix.com` | Network or proxy. Node.js behind a proxy: `NODE_USE_ENV_PROXY=1 node combo_builder.js` (Node 22.21+ / 24+). |
| Anything else | Set `DEBUG=true` in `.env` and run again: every request and response is printed (secrets masked). |

---

## 7. Change it without touching the code

Everything below is a one-line change in `.env`. Anything beyond these keys (another transfer type, another start condition) is a different example: pick it from the table.

- **Send only certain types instead of blocking some:** `FILTER_MODE=allow` and `FILTER_EXT=pdf,docx`.
- **Filter by size:** `FILTER_MIN_MB` or `FILTER_MAX_MB` (one bound is applied).
- **Message only on completion:** `MESSAGE_EVENTS=completed,error`.
- **Scan after arrival instead of before sending:** `"scanTiming":"after_transfer_target"` in `VIRUS_SCAN_CONFIG`.
- **Skip infected files but keep going:** `"onDetection":"alert_only"` (the default `block_transfer` stops the transfer).
- **Add more follow-ups:** `ON_MONITORING=true` (Grafana, Datadog, …), `ON_EMAIL=true`, `ON_RUN_API=true` + `RUN_API_URL` to call your own webhook. They can be combined.
- **Use another workflow:** paste its ID into `FLOW_ID` (blank = the previous automation's workflow).
- **Build a longer chain:** use this automation's ID as `PREV_AUTOMATION_ID` in the next example.
- **Keep each source apart:** `SAVE_PATH=device` creates one subfolder per source device under `TARGET_PATH`.
- **Keep the files in a dated subfolder:** `SAVE_PATH=date`. What to do with a file that already exists: `DUPLICATE_ACTION=overwrite|rename|skip`.

### Related examples

| If you want… | Use |
|---|---|
| The same, but every file (no filter) | [`collect-many-after-transfer-follow-up/`](../collect-many-after-transfer-follow-up/) |
| The same, without follow-up actions | [`collect-matching-many-after-transfer/`](../collect-matching-many-after-transfer/) |
| The same, but right now | [`collect-matching-many-now-follow-up/`](../collect-matching-many-now-follow-up/) |
| The same, but once at a set date and time | [`collect-matching-many-scheduled-follow-up/`](../collect-matching-many-scheduled-follow-up/) |
| The same, but every day / week / month | [`collect-matching-many-recurring-follow-up/`](../collect-matching-many-recurring-follow-up/) |
| The same, but started by an HTTP request | [`collect-matching-many-on-request-follow-up/`](../collect-matching-many-on-request-follow-up/) |
| The same, but to one device | [`send-matching-one-after-transfer-follow-up/`](../send-matching-one-after-transfer-follow-up/) |
| The same, but to several target devices | [`send-matching-many-after-transfer-follow-up/`](../send-matching-many-after-transfer-follow-up/) |

Full index of all examples: [repository README](../README.md#builder-directory-index).

---

## Links

- [Transfer Builder](https://innorix.com/en/builder/collect-matching-many-after-transfer-follow-up) — change the options and regenerate `.env`
- [Developer Center](https://innorix.com/en/developers) · [API Quickstart](https://innorix.com/en/developers#irxApiQuick) · [API Reference](https://innorix.com/en/docs/api)
- [Product Guide — Connect devices](https://innorix.com/en/product-guide#connect-devices)
