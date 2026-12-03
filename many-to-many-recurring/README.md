# Send Files from Many Devices to Many Devices on a Recurring Schedule

> There is no Builder page for this pattern. It is the transfer that **Get code** gives for a simulated design with several sending and several receiving devices (for example Inter-Site).
> Pattern: **Many to many** · **All files** · **Recurring schedule** · **No follow-up actions**

Run it once, and INNORIX registers a recurring job: every hour, day, week or month at the time you set, the files in a folder on each **source** device are sent to every **target** device, one transfer per pair (2 sources and 2 targets = 4 transfers). The script exits right after registering, and the PC you ran it on can be off.

You do not write any code. The script in each language folder is written for this pattern; everything you need to supply lives in one `.env` file next to it.

---

## 1. What this example does

| Choice | This example | In `.env` |
|---|---|---|
| Transfer type | Every source device → every target device | `SOURCE_IDS`, `SOURCE_PATHS` → `TARGET_IDS`, `TARGET_PATHS` |
| Files | Every file in each source folder | no filter keys; `SAVE_PATH`, `DUPLICATE_ACTION`, `INTEGRITY` still apply |
| Start | Repeatedly: every hour, day, week or month | `REPEAT_EVERY`, `REPEAT_HOUR`, `REPEAT_MINUTE`, `REPEAT_AMPM`, `REPEAT_WEEKDAY`, `REPEAT_DAY_OF_MONTH`, `REPEAT_RUN_NOW` |
| After transfer | Nothing. The transfer just runs | none |
| Mode | Real transfer, or only show the plan | `INNORIX_EXECUTION_MODE` |

The script reads `.env`, signs in to the INNORIX Public API, creates one automation with a schedule (`POST /api/automations`) and exits. The INNORIX server starts the transfers. All device pairs go into one automation.

If you want more or less than this, see [Related examples](#related-examples).

---

## 2. What you need before you start

Tick these off first. Everything below is done in the INNORIX Platform console (<https://app.innorix.com>), not in code.

1. **An INNORIX Platform account.** Sign up for free at <https://innorix.com/en/> if you do not have one.
2. **Your API key.** In the console, open the profile menu at the bottom-left → **Developer** → copy the **API Key**. The same dialog shows your **Workspace ID**.
3. **At least two source devices and two target devices**, all connected. Go to **Devices → Connect Device** for each one. A PC or server needs the INNORIX Agent installed; object storage (S3, Azure Blob, …) is connected with its own credentials. Every device must show as **online**.
4. **The device IDs.** In **Devices**, select a device; its ID is at the top-right. You need the ID of every source and every target.
5. **A source folder with a few test files** on each source, and a **target folder path** that is valid on every target (the same path for all, or one path per device). Two sources with the same file name write to the same target folder: set `SAVE_PATH=device` to keep them apart.
6. **The cadence you want:** every hour, every day at a time, every week on given weekdays, or every month on given days.
7. **One runtime**, whichever language you prefer:

   | Language | Needs |
   |---|---|
   | Python | Python 3.8+ and `pip install requests` |
   | Node.js | Node.js 18+ (no packages to install) |
   | Java | Java 11+ (no build tool needed) |
   | C# | .NET 8 SDK or later |

---

## 3. Files in this folder

```text
many-to-many-recurring/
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
INNORIX_EXECUTION_MODE=live   # live = real transfer | simulation = print the plan only (no server call, no API key needed)

# ── Devices ─────────────────────────────────────────────────────────────
# Use each device's deviceId (in the product: Devices -> select the device -> the ID at the top-right).
SOURCE_IDS=<source-1>,<source-2>   # every source device, comma separated
SOURCE_PATHS=C:/data/out      # one path for every source, or one per source in the same order
TARGET_IDS=<target-1>,<target-2>   # every target device, comma separated
TARGET_PATHS=C:/incoming,/data/incoming   # one path for every target, or one per target in the same order
# TARGET_PATHS=["C:/Data, 2026/in","/data/incoming"]   # JSON array form when a path contains a comma
SOURCE_IS_DIR=true            # false when the source path is a single file
NAME=                         # automation name: unique in the workspace, 30 characters max (blank = builder-<yymmddHHMMSS>, new every run)

# ── When it runs ────────────────────────────────────────────────────────
# Recurring.
REPEAT_EVERY=week             # hour | day | week | month
REPEAT_WEEKDAY=monday         # week  : sunday..saturday, or a list: mon,wed,fri
REPEAT_DAY_OF_MONTH=1         # month : 1-31, or a list: 1,15  (last = last day)
REPEAT_HOUR=09                # day / week / month (ignored for hour)
REPEAT_MINUTE=00
REPEAT_AMPM=am                # am | pm
REPEAT_RUN_NOW=false          # false = first run at the next occurrence; true = also run once now
REPEAT_START_AT=              # optional: exact first-run time (ISO), overrides REPEAT_RUN_NOW
SCHEDULE_TZ=Asia/Seoul        # timezone of the automation

# ── File options ────────────────────────────────────────────────────────
SAVE_PATH=root                # root (no subfolder) | date (run-date subfolder) | device (subfolder per source device name)
DUPLICATE_ACTION=overwrite    # overwrite | rename | skip   (same file name at the target)
INTEGRITY=true                # verify each file after the transfer
```

### Where each value comes from

| Key | Put here | Where to find it |
|---|---|---|
| `INNORIX_API_KEY` | Your personal API key | Console → profile menu (bottom-left) → **Developer** |
| `INNORIX_WORKSPACE_ID` | Your workspace ID (optional) | Same dialog. Set it if your account has more than one workspace |
| `SOURCE_IDS` | All source device IDs, comma-separated | Console → **Devices** → select device → ID at top-right |
| `SOURCE_PATHS` | One folder path for all sources, or one per source | Any existing folder; same order as `SOURCE_IDS`; use `/` even on Windows |
| `TARGET_IDS` | All target device IDs, comma-separated | Same place, one per target |
| `TARGET_PATHS` | One folder path for all targets, or one per target | Must be valid on each target; same order as `TARGET_IDS` |
| `REPEAT_EVERY` + clock keys | The cadence and the time of day | `hour` ignores the clock; `week` reads `REPEAT_WEEKDAY`; `month` reads `REPEAT_DAY_OF_MONTH` |
| `SCHEDULE_TZ` | IANA time-zone name | The zone the clock is written in |

Tips:

- `INNORIX_API_KEY` is the easiest way to authenticate. The file also accepts `INNORIX_ACCESS_TOKEN`, or `INNORIX_EMAIL` + `INNORIX_PASSWORD`; set only one.
- `.env` holds secrets. Never commit it or paste it into a ticket.
- Coming from **Get code**? The `.env` you downloaded there also works here. Its `TRANSFER_TYPE` and `START_WHEN` lines are ignored, so pick the folder that matches them. Rename `SOURCE_PATH` to `SOURCE_PATHS` and `TARGET_PATH` to `TARGET_PATHS`.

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

### Check the plan first

Set `INNORIX_EXECUTION_MODE=simulation` and run the script. It prints which device sends to which and stops. Nothing is created or sent, and no API key is needed.

```text
[many-to-many-recurring]  4 device pair(s)
  name: builder-261203…
  <source-1>  C:/data/out  ->  <target-1>  C:/incoming
  <source-1>  C:/data/out  ->  <target-2>  /data/incoming
  <source-2>  C:/data/out  ->  <target-1>  C:/incoming
  <source-2>  C:/data/out  ->  <target-2>  /data/incoming
simulation: nothing was created or sent. Set INNORIX_EXECUTION_MODE=live to run a real transfer.
```

### What you should see

With `INNORIX_EXECUTION_MODE=live`:

```text
[many-to-many-recurring]  4 device pair(s)
  first run at 2026-12-07T09:00:00 (Asia/Seoul); no immediate run
automation created: A2026…  (name: builder-261203…)
  repeat: every week {"type": "week", "hour": "09", "minute": "00", "ampm": "am", "timezone": "Asia/Seoul", "dayInWeek": ["monday"]}
```

### Confirm the result

1. **Right away, in the console:** open **Automations**; the new automation (`builder-<yymmddHHMMSS>`, or your `NAME`) is listed with its next run. If the time looks wrong, `SCHEDULE_TZ` does not match the zone you meant.
2. **At that time:** the run appears under **Transfers**, then **History** once complete, and the files are in `TARGET_PATHS` on **every** target device.
3. **Afterwards:** The same happens on each occurrence until you pause or delete it.

---

## 6. Something went wrong?

| What you see | What to do |
|---|---|
| `missing required setting in .env: …` | Fill in the key named in the message. Check you ran the command inside the language folder. |
| `set INNORIX_API_KEY or INNORIX_ACCESS_TOKEN, or …` | No credential is set. Paste your API key into `INNORIX_API_KEY`. |
| `API error 401` | The key is wrong or expired. Regenerate it in **Developer**; if you have several workspaces, set `INNORIX_WORKSPACE_ID`. |
| `API error 404` / device not found | A device ID is wrong or belongs to another workspace. Copy it again from **Devices**. |
| `INNORIX_EXECUTION_MODE must be simulation\|live` | Use one of the two values exactly as written. |
| `SOURCE_PATHS` / `TARGET_PATHS must have 1 entry (same for all) or exactly N` | Give one path, or exactly one path per ID, in the same order. |
| `there is no device pair` | The only source and the only target are the same device. |
| `REPEAT_WEEKDAY: invalid weekday` / `REPEAT_DAY_OF_MONTH: invalid day` | Use `monday`…`sunday` (or `mon,wed,fri`) and `1`-`31` or `last`. |
| It runs at the wrong hour | `REPEAT_AMPM` or `SCHEDULE_TZ` is off. `REPEAT_HOUR` is a 12-hour clock: `02` + `pm` = 14:00. |
| `cannot reach https://app.innorix.com` | Network or proxy. Node.js behind a proxy: `NODE_USE_ENV_PROXY=1 node combo_builder.js` (Node 22.21+ / 24+). |
| Anything else | Set `DEBUG=true` in `.env` and run again: every request and response is printed (secrets masked). |

---

## 7. Change it without touching the code

Everything below is a small change in `.env`. Anything beyond these keys is a different example: pick it from the table.

- **Different folder per device:** `SOURCE_PATHS=C:/out,/data/out`, one per ID in `SOURCE_IDS`, same order. `TARGET_PATHS` works the same way.
- **Not every source to every target?** Run the script once per group of devices that belong together.
- **Daily:** `REPEAT_EVERY=day`. **Several weekdays:** `REPEAT_EVERY=week` and `REPEAT_WEEKDAY=mon,wed,fri`.
- **Monthly on the 1st and 15th, or the last day:** `REPEAT_EVERY=month` and `REPEAT_DAY_OF_MONTH=1,15` (or `last`).
- **Keep the files in a subfolder:** `SAVE_PATH=date` or `SAVE_PATH=device`.
- **What to do with a file that already exists:** `DUPLICATE_ACTION=overwrite|rename|skip`.

### Related examples

| If you want… | Use |
|---|---|
| The same, but right now | [`many-to-many-now/`](../many-to-many-now/) |
| The same, but once at a set date and time | [`many-to-many-scheduled/`](../many-to-many-scheduled/) |
| One source device to several targets | [`send-many-recurring/`](../send-many-recurring/) |
| Several source devices to one target | [`collect-many-recurring/`](../collect-many-recurring/) |
| Device groups one after another | [`multi-stage-recurring/`](../multi-stage-recurring/) |

Full index of all examples: [repository README](../README.md#builder-directory-index).

---

## Links

- [Developer Center](https://innorix.com/en/developers) · [API Quickstart](https://innorix.com/en/developers#irxApiQuick) · [API Reference](https://innorix.com/en/docs/api)
- [Product Guide — Connect devices](https://innorix.com/en/product-guide#connect-devices)
