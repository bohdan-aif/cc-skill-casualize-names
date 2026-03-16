---
name: casualize-names
description: Batch casualize first names, company names, and cities in a Google Sheet for cold email personalization. Use when the user asks to casualize names, make names friendly, personalize lead data, or prepare leads for cold outreach.
argument-hint: [sheet-url]
disable-model-invocation: true
---

# Casualize Names

Convert formal names to casual, friendly versions for cold email personalization. Processes first names, company names, and cities in a single API call for maximum efficiency.

## Inputs

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `sheet-url` | Yes | - | Google Sheet URL containing leads (must have `first_name`, `company_name`, `city`, and `email` columns) |
| `--overwrite` | No | false | Re-process existing casual names |
| `--workers` | No | 5 | Number of parallel workers (1-10) |

## Prerequisites

1. **ANTHROPIC_API_KEY** environment variable set in `.env`
2. **Google OAuth** configured via `gspread.oauth()`
3. **Required columns** in Google Sheet:
   - `email` (only processes rows with emails)
   - `first_name`
   - `company_name`
   - `city`

## Process

1. **Open Google Sheet** and identify required columns (`first_name`, `company_name`, `city`, `email`)
2. **Collect rows** that need processing (have email, missing casual versions unless `--overwrite` flag used)
3. **Process in batches** of 50 records using Claude Haiku — all 3 fields in one API call
4. **Run parallel workers** — 5 workers sending batches simultaneously for maximum throughput
5. **Batch update** Google Sheet with 3 new columns containing casualized versions

## Casualization Rules

### First Names
Use common, widely-accepted nicknames. Keep original if no common nickname exists.

**Examples:**
- William → Will
- Jennifer → Jen
- Michael → Mike
- Elizabeth → Liz
- John → John (already casual)

### Company Names
Remove:
- "The" at the beginning
- Legal suffixes: LLC, Inc, Corp, Ltd
- Generic words: Realty, Real Estate, Group, Healthcare, Solutions, Services, Associates, Company, Family, Center, Clinic

Keep core brand name. Use "you guys" as fallback for overly generic names.

**Examples:**
- Keller Williams Realty Inc → Keller Williams
- Berkshire Hathaway Homeservices → Berkshire Hathaway
- The Teal Umbrella Family Dental Healthcare → Teal Umbrella
- Realtor → you guys (too generic)

### City Names
Use common local nicknames and abbreviations that locals use. Keep original if no common nickname exists.

**Examples:**
- San Francisco → SF
- Philadelphia → Philly
- New York → NYC
- Los Angeles → LA
- Washington → DC
- Boston → Boston (already casual)

## Output Columns

Creates 3 new columns in the Google Sheet:
- `casual_first_name`
- `casual_company_name`
- `casual_city_name`

## Cost & Performance

- **Speed**: ~35 records/sec (3,684 records in 105 seconds)
- **Efficiency**: 3x faster than processing each field separately
- **Model**: Claude 3.5 Haiku (cost-efficient)
- **Batch size**: 50 records per API call
- **Parallel workers**: 5 simultaneous batches

## Error Handling

- **Rate limit retry**: Exponential backoff (2s, 4s, 8s) with max 3 retries
- **Skips rows**: Without emails (no need for casual names)
- **Fallback**: Returns original values if casualization fails
- **Padding**: If API returns fewer results than inputs, pads with originals
- **Chunked updates**: Google Sheets API limit handled (1000 updates per batch)

## Output

Updated Google Sheet with 3 new columns containing casualized versions of all fields. Only rows with emails are processed.

## Usage

### Basic Usage
```bash
python3 -u ~/Projects/agency/outreach/workflows/Executions/casualize_batch.py "GOOGLE_SHEET_URL"
```

### Re-process Existing Names
```bash
python3 -u ~/Projects/agency/outreach/workflows/Executions/casualize_batch.py "GOOGLE_SHEET_URL" --overwrite
```

### Custom Worker Count
```bash
python3 -u ~/Projects/agency/outreach/workflows/Executions/casualize_batch.py "GOOGLE_SHEET_URL" --workers 8
```

**Note**: Use `-u` flag for unbuffered output to see real-time progress.

## Complete Code Template

```python
import os
import sys
import gspread
import argparse
import anthropic
import json
import concurrent.futures
import time
from dotenv import load_dotenv
from urllib.parse import urlparse

# Load environment variables
load_dotenv()

ANTHROPIC_API_KEY = os.getenv("ANTHROPIC_API_KEY")
BATCH_SIZE = 50  # Sweet spot - balances speed vs reliability
MAX_WORKERS = 5  # Reduced to avoid rate limits
MAX_RETRIES = 3  # Retry failed batches

def get_sheet_id_from_url(url):
    """Extract spreadsheet ID from URL."""
    parsed = urlparse(url)
    if "docs.google.com" in parsed.netloc:
        path_parts = parsed.path.split("/")
        if "d" in path_parts:
            return path_parts[path_parts.index("d") + 1]
    return url

def column_letter(n):
    """Convert column index (0-based) to Excel-style column letter (A, B, ... Z, AA, AB, ...)."""
    result = ""
    while n >= 0:
        result = chr(65 + (n % 26)) + result
        n = n // 26 - 1
    return result

def casualize_batch(records, client, batch_num, total_batches, retry_count=0):
    """Use Claude to casualize first names, company names, and cities in one call."""
    if not records:
        return []

    # Format records as compact JSON (no indent for speed)
    records_list = []
    for i, record in enumerate(records):
        records_list.append({
            "id": i + 1,
            "first_name": record['first_name'],
            "company_name": record['company_name'],
            "city": record['city']
        })

    records_json = json.dumps(records_list)

    prompt = f"""Convert to casual forms for cold emails. Return ONLY valid JSON array.

Rules:
- first_name: Common nicknames (William→Will, Jennifer→Jen), keep if no nickname
- company_name: Remove "The", legal suffixes (LLC/Inc/Corp/Ltd), generic words (Realty/Real Estate/Group/Services). Use "you guys" if too generic
- city: Local nicknames (San Francisco→SF, Philadelphia→Philly), keep if none

Input: {records_json}

Output JSON only (no markdown, no explanations):"""

    try:
        message = client.messages.create(
            model="claude-haiku-4-5-20251001",
            max_tokens=6000,  # Increased to handle 50 records reliably
            messages=[{"role": "user", "content": prompt}]
        )
        response_text = message.content[0].text.strip()

        # Remove markdown code blocks if present
        if response_text.startswith("```"):
            lines = response_text.split('\n')
            response_text = '\n'.join(lines[1:-1])

        # Parse JSON response
        results = json.loads(response_text)

        # Ensure we have the same number of results as inputs
        if len(results) != len(records):
            print(f"  ⚠️  Batch {batch_num}/{total_batches}: Got {len(results)} results for {len(records)} inputs, padding...")
            while len(results) < len(records):
                idx = len(results)
                results.append({
                    "id": idx + 1,
                    "casual_first_name": records[idx]['first_name'],
                    "casual_company_name": records[idx]['company_name'],
                    "casual_city_name": records[idx]['city']
                })

        print(f"  ✓ Batch {batch_num}/{total_batches} complete ({len(records)} records)")
        return results
    except anthropic.RateLimitError as e:
        if retry_count < MAX_RETRIES:
            wait_time = (2 ** retry_count) * 2  # Exponential backoff: 2s, 4s, 8s
            print(f"  ⏸️  Batch {batch_num}/{total_batches} rate limited, retrying in {wait_time}s...")
            time.sleep(wait_time)
            return casualize_batch(records, client, batch_num, total_batches, retry_count + 1)
        else:
            print(f"  ✗ Batch {batch_num}/{total_batches} failed after {MAX_RETRIES} retries")
            # Return originals
            return [{
                "id": i + 1,
                "casual_first_name": record['first_name'],
                "casual_company_name": record['company_name'],
                "casual_city_name": record['city']
            } for i, record in enumerate(records)]
    except Exception as e:
        print(f"  ✗ Batch {batch_num}/{total_batches} error: {str(e)[:100]}")
        # Return originals if error
        return [{
            "id": i + 1,
            "casual_first_name": record['first_name'],
            "casual_company_name": record['company_name'],
            "casual_city_name": record['city']
        } for i, record in enumerate(records)]

def main():
    parser = argparse.ArgumentParser(description="Casualize first names, company names, and cities in one pass")
    parser.add_argument("sheet_url", help="URL of the Google Sheet")
    parser.add_argument("--overwrite", action="store_true", help="Overwrite existing casual names")
    parser.add_argument("--workers", type=int, default=MAX_WORKERS, help=f"Number of parallel workers (default: {MAX_WORKERS})")
    args = parser.parse_args()

    if not ANTHROPIC_API_KEY:
        print("Error: ANTHROPIC_API_KEY not set in .env")
        sys.exit(1)

    start_time = time.time()

    print(f"Connecting to Google Sheet...")
    try:
        gc = gspread.oauth()
        sheet_id = get_sheet_id_from_url(args.sheet_url)
        spreadsheet = gc.open_by_key(sheet_id)
        worksheet = spreadsheet.sheet1
    except Exception as e:
        print(f"Error connecting to sheet: {e}")
        sys.exit(1)

    # Get all values at once
    print("Reading sheet data...")
    rows = worksheet.get_all_values()
    if not rows:
        print("Sheet is empty")
        sys.exit(0)

    headers = rows[0]

    # Find column indices
    try:
        email_idx = headers.index("email")
        first_name_idx = headers.index("first_name")
        company_name_idx = headers.index("company_name")
        city_idx = headers.index("city")
    except ValueError as e:
        print(f"Error: Missing required column: {e}")
        print(f"Available columns: {headers}")
        sys.exit(1)

    # Find or create casual columns (batch create all at once)
    casual_columns = {}
    columns_to_create = []

    for field in ['casual_first_name', 'casual_company_name', 'casual_city_name']:
        if field in headers:
            casual_columns[field] = headers.index(field)
        else:
            columns_to_create.append(field)
            casual_idx = len(headers)
            casual_columns[field] = casual_idx
            headers.append(field)

    if columns_to_create:
        print(f"Creating {len(columns_to_create)} new columns...")
        current_cols = worksheet.col_count
        needed_cols = len(headers)
        if needed_cols > current_cols:
            worksheet.resize(cols=needed_cols)

        # Batch create all headers at once
        header_updates = [{'range': f'{column_letter(casual_columns[field])}1', 'values': [[field]]}
                          for field in columns_to_create]
        if header_updates:
            worksheet.batch_update(header_updates)

    # Collect rows to process
    print(f"\nScanning {len(rows)-1} rows...")
    rows_to_process = []

    for i in range(1, len(rows)):
        row = rows[i]

        if len(row) <= email_idx or not row[email_idx].strip():
            continue

        first_name = row[first_name_idx].strip() if len(row) > first_name_idx else ""
        company_name = row[company_name_idx].strip() if len(row) > company_name_idx else ""
        city = row[city_idx].strip() if len(row) > city_idx else ""

        if not first_name or not company_name or not city:
            continue

        # Check if already casualized
        if not args.overwrite:
            already_done = True
            for field in ['casual_first_name', 'casual_company_name', 'casual_city_name']:
                idx = casual_columns[field]
                if len(row) <= idx or not row[idx].strip():
                    already_done = False
                    break
            if already_done:
                continue

        rows_to_process.append({
            'row_num': i,
            'first_name': first_name,
            'company_name': company_name,
            'city': city
        })

    total_to_process = len(rows_to_process)
    print(f"Found {total_to_process} records to casualize")

    if total_to_process == 0:
        print("Nothing to process!")
        sys.exit(0)

    # Split into batches
    batches = []
    for batch_start in range(0, total_to_process, BATCH_SIZE):
        batch_end = min(batch_start + BATCH_SIZE, total_to_process)
        batches.append(rows_to_process[batch_start:batch_end])

    total_batches = len(batches)
    print(f"\nProcessing {total_batches} batches of up to {BATCH_SIZE} records using {args.workers} parallel workers...")

    # Process batches in parallel
    all_results = []
    client = anthropic.Anthropic(api_key=ANTHROPIC_API_KEY)

    with concurrent.futures.ThreadPoolExecutor(max_workers=args.workers) as executor:
        future_to_batch = {
            executor.submit(casualize_batch, batch, client, i+1, total_batches): (i, batch)
            for i, batch in enumerate(batches)
        }

        for future in concurrent.futures.as_completed(future_to_batch):
            batch_idx, batch = future_to_batch[future]
            try:
                results = future.result()
                all_results.append((batch_idx, batch, results))
            except Exception as e:
                print(f"  ✗ Batch {batch_idx+1} failed: {e}")
                # Add fallback results
                results = [{
                    "id": i + 1,
                    "casual_first_name": record['first_name'],
                    "casual_company_name": record['company_name'],
                    "casual_city_name": record['city']
                } for i, record in enumerate(batch)]
                all_results.append((batch_idx, batch, results))

    # Sort results by original batch order
    all_results.sort(key=lambda x: x[0])

    # Prepare all updates
    print(f"\nPreparing updates...")
    updates = []
    processed = 0

    for batch_idx, batch, results in all_results:
        for i, item in enumerate(batch):
            result = results[i] if i < len(results) else {
                "casual_first_name": item['first_name'],
                "casual_company_name": item['company_name'],
                "casual_city_name": item['city']
            }

            casual_first = result.get('casual_first_name', item['first_name'])
            casual_company = result.get('casual_company_name', item['company_name'])
            casual_city = result.get('casual_city_name', item['city'])

            row_num = item['row_num'] + 1
            updates.append({
                'range': f'{column_letter(casual_columns["casual_first_name"])}{row_num}',
                'values': [[casual_first]]
            })
            updates.append({
                'range': f'{column_letter(casual_columns["casual_company_name"])}{row_num}',
                'values': [[casual_company]]
            })
            updates.append({
                'range': f'{column_letter(casual_columns["casual_city_name"])}{row_num}',
                'values': [[casual_city]]
            })

        processed += len(batch)

    # Batch update all cells at once
    print(f"Updating {len(updates)} cells in Google Sheet...")
    if updates:
        # Google Sheets API has a limit of ~1000 updates per batch
        # Split into chunks if needed
        chunk_size = 1000
        for i in range(0, len(updates), chunk_size):
            chunk = updates[i:i+chunk_size]
            worksheet.batch_update(chunk)
            if len(updates) > chunk_size:
                print(f"  Updated {min(i+chunk_size, len(updates))}/{len(updates)} cells...")

    elapsed = time.time() - start_time
    print(f"\n✅ Done! Casualized {processed} records in {elapsed:.1f}s ({processed/elapsed:.1f} records/sec)")

if __name__ == "__main__":
    main()
```

## Performance Notes

- **Batch size**: 50 is the sweet spot balancing speed vs reliability
- **Max workers**: 5 prevents rate limiting while maintaining throughput
- **Max retries**: 3 attempts with exponential backoff (2s, 4s, 8s)
- **Max tokens**: 6000 to handle 50 records reliably
- **Update chunking**: 1000 cells per batch update to respect Google Sheets API limits

## Legacy Scripts

For backwards compatibility, individual casualization scripts still exist:
- `casualize_first_names_batch.py`
- `casualize_company_names_batch.py`
- `casualize_city_names_batch.py`

However, `casualize_batch.py` is 3x faster and should be used for all new workflows.
