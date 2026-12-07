# Weld County Industrial EPA Facilities v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Industrial EPA Regulated Facilities v2 Directory** (1,401,859 total rows across 73K US EPA industrial facility lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Weld County Industrial EPA Facilities v2 2026"
```

## Sample Schema

Columns: `name`, `frs_id`, `program`, `major`, `compliance`, `inspections`, `city`, `county`, `state`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-industrial-epa-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
