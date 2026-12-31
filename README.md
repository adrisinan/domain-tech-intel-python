# Domain Tech Stack, DNS, RDAP & AI-Readiness API (Python, JavaScript & cURL)

Run the hosted [Domain Tech Stack & AI Intel Actor on Apify](https://apify.com/adrisin/domain-tech-intel?utm_source=github&utm_medium=satellite_repo&utm_campaign=domain_tech_intel) to enrich company domains with 60+ tech signatures, MX/SPF/DMARC email provider classification, RDAP registrar/age and `robots.txt` / `llms.txt` AI-crawler directives — browserless and key-free.

## Pricing & $5 monthly free credit

- **Pay-Per-Event (tiered by Apify plan):** `$0.00005` one-time start + **`$0.0030` (Free)**, `$0.0025` (Starter/Bronze), `$0.0020` (Scale/Silver), or **`$0.0015` (Business/Gold/Platinum/Diamond)** per unique domain dossier.
- **10-domain test on Free:** `$0.03005` · **100 domains on Free:** `$0.30005`.
- Apify's Free plan provides **$5/month in prepaid usage** with no credit card required. Dossiers with non-fatal partial `warnings` (such as a blocked homepage where DNS/RDAP/AI checks still finish) are emitted and billed.

## Sample output

See [`data/sample-output.json`](data/sample-output.json) and [`data/sample-output.csv`](data/sample-output.csv).

## Run without code

Follow [`docs/no-code-guide.md`](docs/no-code-guide.md) to enrich a list of domains from the Apify web UI and export CSV or Excel.

## Quick start for developers

```bash
export APIFY_TOKEN="apify_api_..."
python3 examples/python/run_actor.py
node examples/javascript/run-actor.mjs
bash examples/curl/run-actor.sh
```
