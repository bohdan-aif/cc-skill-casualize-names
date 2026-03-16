# Casualize Names

> A Claude Code skill for batch-converting formal names, company names, and cities to casual forms for cold email personalization

## What This Does

Processes a Google Sheet of leads and converts formal names to casual, friendly versions. Handles first names (William -> Will), company names (Keller Williams Realty Inc -> Keller Williams), and cities (San Francisco -> SF) in parallel batches.

- Processes ~35 records/second
- 5 parallel workers with rate limit handling
- Creates 3 new columns: `casual_first_name`, `casual_company_name`, `casual_city_name`

## Installation

```bash
git clone https://github.com/bohdan-aif/cc-skill-casualize-names.git ~/.claude/skills/casualize-names
```

Then invoke with `/casualize-names [sheet-url]` in Claude Code.

## Prerequisites

```bash
pip install gspread anthropic python-dotenv
```

Google OAuth must be configured via `gspread.oauth()`.

## Required API Keys

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | Claude Haiku for name conversion |

## Usage Examples

```bash
# Basic usage
/casualize-names "https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID"

# Re-process existing names
/casualize-names "https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID" --overwrite

# Custom worker count
/casualize-names "https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID" --workers 8
```

## Google Sheet Requirements

Your sheet must have these columns:
- `email` (only rows with emails are processed)
- `first_name`
- `company_name`
- `city`

## License

MIT
