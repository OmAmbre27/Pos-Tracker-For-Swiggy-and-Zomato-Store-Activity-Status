# Store Status Tracker

A lightweight Python tool for tracking store/POS status from aggregator pages (Swiggy/Zomato) and logging statuses into Google Sheets. Parallel scraping within each sheet tab is supported.

## Features
- Parse and monitor aggregator pages to assess store status (Closed / Not accepting orders / Opens at / Available)
- Extract ETA when present and count sold-out occurrences on Swiggy
- Parallel scraping per tab for faster updates
- Logs results horizontally into Google Sheets with Date (row 1) and Time (row 2)

## Requirements
- Python 3.8+
- Pip

## Quickstart (Windows / PowerShell)
```powershell
# 1) Navigate to the project
cd "C:\Users\Om Ambre\Downloads\pos_tracker"

# 2) Create and activate a virtual environment
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3) Install dependencies
pip install -r requirements.txt

# 4) Run the tracker
python monitor_parallel_tabs.py
```

## Configuration (.env)
Create a `.env` file in the project root to store environment variables. The tracker reads these at runtime.

Example:
```
# Google credentials and sheet selection
GCP_SA_JSON_PATH=service_account.json
SHEET_ID=your-google-sheet-id
# Comma-separated list of worksheet/tab names to process. If empty, all tabs are processed.
INPUT_TABS=Tab A,Tab B

# Scraper behavior
HEADLESS=true
TIMEZONE=Asia/Kolkata
UC_VERSION_MAIN=  # e.g., 124 (optional); leave blank to auto-detect
PAGELOAD_TIMEOUT=45
AFTER_LOAD_WAIT=10
BETWEEN_STORES_SECONDS=1
MAX_WORKERS=5
```

## Google Service Account Setup
Follow these steps if your workflow requires Google APIs (e.g., Drive, Sheets, Cloud Storage). Adapt API enablement and roles to your needs.

1) Create/select a Google Cloud project
- Go to the Google Cloud Console and sign in.
- Create a new project (or select an existing one).

2) Enable required APIs
- Open “APIs & Services” → “Enable APIs and Services”.
- Enable:
  - Google Sheets API

3) Create a Service Account & key (JSON)
- Go to “IAM & Admin” → “Service Accounts” → “Create service account”.
- Create and continue with minimal roles needed (Sheets read/write happens via direct share; no special project role required for Sheets).
- Open the new service account → “Keys” tab → “Add key” → “Create new key” → JSON. Download it.

4) Secure the key
- Do not commit the JSON to version control.
- Put the path in `.env` as `GCP_SA_JSON_PATH`.

5) Share the Google Sheet with the service account
- Copy the service account email (ends with `iam.gserviceaccount.com`).
- In Google Sheets, click Share → add that email with Editor access.

## Google Sheets Structure and Setup
The tracker expects each worksheet (tab) to contain store rows with these headers (case-insensitive):
- Brand
- Location
- Aggregator
- Link
- Latitude
- Longitude

Recommended layout:
- Put the header row at row 1 or row 2. Data rows should start at row 3.
- The tracker writes a new log column each run, starting at the first empty column to the right of `Longitude`.
  - Row 1 of that log column will contain the Date (YYYY-MM-DD)
  - Row 2 of that log column will contain the Time (HH:MM:SS)
  - From row 3 downward, each cell contains the compact status for that store

Example table (first six columns):

| Brand | Location | Aggregator | Link | Latitude | Longitude |
|---|---|---|---|---|---|
| My Brand | City X | Swiggy | https://www.swiggy.com/restaurants/... | 19.076 | 72.8777 |
| My Brand | City Y | Zomato | https://www.zomato.com/... | 28.6139 | 77.2090 |

Notes:
- `Aggregator` accepted values include `Swiggy` or `Zomato` (case-insensitive).
- `Link` should be a full URL with `https://` (if missing, the script attempts to prefix it).
- `Latitude`/`Longitude` are optional; when provided, the browser will emulate that geolocation for the page.
- If a row is missing `Aggregator` or `Link`, the script writes “Missing link/aggregator” for that row.

How logging works per run:
- The script finds the next empty column to the right of `Longitude` by checking that both row 1 and row 2 are blank.
- It writes Date in row 1 and Time in row 2 of that column, then fills statuses for each store row.
- Swiggy statuses may include ETA (e.g., `Available | 25 mins`) and a sold-out count suffix like `| SO:3`.

Selecting tabs to process:
- Set `INPUT_TABS` in `.env` to a comma-separated list (e.g., `Tab A,Tab B`).
- If `INPUT_TABS` is empty, the script processes all tabs in the sheet.

## VS Code Debugging
This repo includes `.vscode/launch.json` configured for the new Python Debugger (debugpy).
- Configuration name: "Run Tracker"
- Program: you can set it to `monitor_parallel_tabs.py` to debug this script.

To debug:
1. Open the project in VS Code
2. Go to Run and Debug (Ctrl+Shift+D)
3. Choose "Run Tracker" and press F5

## Automating runs every 15 minutes (optional)
Use the helper script to run on a 15-minute cadence and write logs per execution.
```powershell
python run_every_15m.py
```
- Creates simple lock and daily log file(s) under `logs/`.
- Adjust interval/jitter inside `run_every_15m.py` if needed.

## Project Structure
```
pos_tracker/
├─ monitor_parallel_tabs.py
├─ run_every_15m.py
├─ requirements.txt
├─ logs/
└─ .vscode/
   └─ launch.json
```

## Contributing
Issues and PRs are welcome. Please:
- Create a feature branch
- Run and test locally before submitting
- Keep changes focused and clearly described

## License
Store Status Tracker Commercial License v1.0

- You must pay **$15 USD per Use** (each execution/deployment per user, device, or automated process in any 24-hour period).
- Pay prior to use, or aggregate and pay monthly by the 5th of the following month.
- Include this license when redistributing; downstream users must also pay per Use.
- Non-payment is not permitted and terminates your rights.

Payment instructions:
- Send $15 USD per Use via a method specified here or contact: `omambre27@gmail.com` for an invoice/payment link.
- Keep a simple record of date, number of Uses, and transaction IDs.

See the full terms in [`LICENSE`](LICENSE). 