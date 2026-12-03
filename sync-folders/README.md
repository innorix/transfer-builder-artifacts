# Keep a Folder on Two Devices in Sync

> There is no Builder page for this pattern. It is the transfer that **Get code** gives for a simulated design whose transfer keeps a folder in sync.
> Pattern: **Folder sync** · **All files** · **On file changes** · **No follow-up actions**

Run it once, and INNORIX keeps a folder on one device (the **source**) and a folder on another device (the **target**) in sync. New or changed files are sent as they appear. The script exits right after it creates the sync; the sync keeps running on its own.

You do not write any code. The script in each language folder is written for this pattern; everything you need to supply lives in one `.env` file next to it.

---

## 1. What this example does

| Choice | This example | In `.env` |
|---|---|---|
| Transfer type | A folder on the source device ↔ a folder on the target device | `SOURCE_ID`, `SOURCE_PATH` → `TARGET_ID`, `TARGET_PATH` |
| Files | The new or changed files of the folder | no filter keys; `SAVE_PATH`, `DUPLICATE_ACTION`, `INTEGRITY` still apply |
| Start | When it is created, then on every change in the watched folder | `SYNC_DIRECTION`, `SYNC_WATCH` |
| After transfer | Nothing. The transfer just runs | none |
| Mode | Real transfer, or only show the plan | `INNORIX_EXECUTION_MODE` |

The script reads `.env`, signs in to the INNORIX Public API, creates one sync automation (`POST /api/automations`) and exits. The INNORIX server and the agents do the rest.

If you want more or less than this, see [Related examples](#related-examples).

---

## 2. What you need before you start

Tick these off first. Everything below is done in the INNORIX Platform console (<https://app.innorix.com>), not in code.

1. **An INNORIX Platform account.** Sign up for free at <https://innorix.com/en/> if you do not have one.
2. **Your API key.** In the console, open the profile menu at the bottom-left → **Developer** → copy the **API Key**. The same dialog shows your **Workspace ID**.
3. **Two connected devices**: the one that has the folder to watch (source) and the one that keeps the copy (target). Go to **Devices → Connect Device** for each one. A PC or server needs the INNORIX Agent installed; object storage (S3, Azure Blob, …) is connected with its own credentials. Every device must show as **online**.
4. **The two device IDs.** In **Devices**, select a device; its ID is at the top-right.
5. **A folder on each device.** Try it with a small test folder first.
6. **One runtime**, whichever language you prefer:

   | Language | Needs |
   |---|---|
   | Python | Python 3.8+ and `pip install requests` |
   | Node.js | Node.js 18+ (no packages to install) |
   | Java | Java 11+ (no build tool needed) |
   | C# | .NET 8 SDK or later |

---

## 3. Files in this folder

```text
sync-folders/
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
SOURCE_ID=<deviceId>
SOURCE_PATH=/data/out
TARGET_ID=<deviceId>
TARGET_PATH=/data/incoming
NAME=                         # automation name: unique in the workspace, 30 characters max (blank = builder-<yymmddHHMMSS>, new every run)

# ── Sync ────────────────────────────────────────────────────────────────
# Starts when the script creates it, then runs on every change until you pause or delete the automation.
SYNC_DIRECTION=one_way        # one_way (source -> target) | two_way (both folders)
SYNC_WATCH=file_created       # file_created | file_modified | both
SCHEDULE_TZ=Asia/Seoul        # timezone of the automation

# ── File options ────────────────────────────────────────────────────────
SAVE_PATH=root                # root (no subfolder) | date (run-date subfolder) | device (subfolder per source device name); keep root for two_way
DUPLICATE_ACTION=overwrite    # overwrite | rename | skip   (same file name at the target)
INTEGRITY=true                # verify each file after the transfer
```

### Where each value comes from

| Key | Put here | Where to find it |
|---|---|---|
| `INNORIX_API_KEY` | Your personal API key | Console → profile menu (bottom-left) → **Developer** |
| `INNORIX_WORKSPACE_ID` | Your workspace ID (optional) | Same dialog. Set it if your account has more than one workspace |
| `SOURCE_ID` / `TARGET_ID` | The two device IDs | Console → **Devices** → select device → ID at top-right |
| `SOURCE_PATH` / `TARGET_PATH` | The folder on each device | Any valid folder; use `/` even on Windows |
| `SYNC_DIRECTION` | `one_way` or `two_way` | `two_way` also sends changes of the target folder back |
| `SYNC_WATCH` | `file_created`, `file_modified` or `both` | Which changes are sent |

Tips:

- `INNORIX_API_KEY` is the easiest way to authenticate. The file also accepts `INNORIX_ACCESS_TOKEN`, or `INNORIX_EMAIL` + `INNORIX_PASSWORD`; set only one.
- `.env` holds secrets. Never commit it or paste it into a ticket.
- Coming from **Get code**? The `.env` you downloaded there also works here. Its `TRANSFER_TYPE` and `START_WHEN` lines are ignored, so pick the folder that matches them.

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
[sync-folders]  1 device pair(s)
  name: builder-261203…
  sync: one_way, file_created
  <deviceId>  /data/out  ->  <deviceId>  /data/incoming
simulation: nothing was created or sent. Set INNORIX_EXECUTION_MODE=live to run a real transfer.
```

### What you should see

With `INNORIX_EXECUTION_MODE=live`:

```text
[sync-folders]  1 device pair(s)
automation created: A2026…  (name: builder-261203…)
  sync: one_way, file_created
```

### Confirm the result

1. **Right away, in the console:** open **Automations**; the new automation (`builder-<yymmddHHMMSS>`, or your `NAME`) is listed.
2. **Add a file** to the source folder. A run appears under **Transfers**, then **History**, and the file is in `TARGET_PATH`.
3. **To stop the sync:** pause or delete the automation in the console. Running the script again creates a second one.

---

## 6. Something went wrong?

| What you see | What to do |
|---|---|
| `missing required setting in .env: …` | Fill in the key named in the message. Check you ran the command inside the language folder. |
| `set INNORIX_API_KEY or INNORIX_ACCESS_TOKEN, or …` | No credential is set. Paste your API key into `INNORIX_API_KEY`. |
| `API error 401` | The key is wrong or expired. Regenerate it in **Developer**; if you have several workspaces, set `INNORIX_WORKSPACE_ID`. |
| `API error 404` / device not found | A device ID is wrong or belongs to another workspace. Copy it again from **Devices**. |
| `INNORIX_EXECUTION_MODE must be simulation\|live` | Use one of the two values exactly as written. |
| `SYNC_DIRECTION must be …` / `SYNC_WATCH must be …` | Use one of the listed values exactly as written. |
| A changed file is not sent | `SYNC_WATCH=file_created` sends new files only. Use `file_modified` or `both`. |
| `cannot reach https://app.innorix.com` | Network or proxy. Node.js behind a proxy: `NODE_USE_ENV_PROXY=1 node combo_builder.js` (Node 22.21+ / 24+). |
| Anything else | Set `DEBUG=true` in `.env` and run again: every request and response is printed (secrets masked). |

---

## 7. Change it without touching the code

Everything below is a small change in `.env`. Anything beyond these keys is a different example: pick it from the table.

- **Both directions:** `SYNC_DIRECTION=two_way`. Keep `SAVE_PATH=root`, so both folders have the same structure.
- **New and changed files:** `SYNC_WATCH=both`.
- **What to do with a file that already exists:** `DUPLICATE_ACTION=overwrite|rename|skip`.

### Related examples

| If you want… | Use |
|---|---|
| One transfer now, without watching the folder | [`send-one-now/`](../send-one-now/) |
| The same folder sent on a fixed schedule | [`send-one-recurring/`](../send-one-recurring/) |

Full index of all examples: [repository README](../README.md#builder-directory-index).

---

## Links

- [Developer Center](https://innorix.com/en/developers) · [API Quickstart](https://innorix.com/en/developers#irxApiQuick) · [API Reference](https://innorix.com/en/docs/api)
- [Product Guide — Connect devices](https://innorix.com/en/product-guide#connect-devices)
