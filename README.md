# Subscription Trimmer — "What Am I Paying For?"

Scans your Gmail for recurring charges, classifies them with a local LLM, and identifies ghost subscriptions you forgot about. Everything runs on your hardware. No cloud. No API keys. Sovereign.

## What It Does

1. **Scans** Gmail via OAuth for receipts, invoices, and payment confirmations
2. **Classifies** each email with a local LLM (structured JSON extraction: service name, amount, frequency, category)
3. **Identifies ghosts** — services that charged you but you haven't engaged with in 30+ days
4. **Shows your burn** — total monthly cost, per-service cards, savings estimate

## Live Demo

**[ganuda.us/trimmer](https://ganuda.us/trimmer)** — real data from a real email account.

## Tech Stack

- **Scanner**: Gmail API (OAuth, read-only)
- **Classifier**: Local vLLM (Qwen2.5-72B or any OpenAI-compatible endpoint)
- **Dashboard**: FastAPI + vanilla HTML/CSS/JS
- **Storage**: None — scans on demand, caches results locally

## Quick Start

```bash
# Clone
git clone https://github.com/dereadi/subscription-trimmer
cd subscription-trimmer

# Install deps
pip install fastapi uvicorn google-auth google-api-python-client requests

# Set up Gmail OAuth token (see Gmail API docs)
# Token expected at ~/.gmail_credentials/token.pickle

# Run
uvicorn api:app --host 0.0.0.0 --port 8501
# Visit http://localhost:8501
```

## Privacy

- Your email is scanned **locally**. Nothing is sent to any external service.
- The LLM runs on **your hardware** (or any local OpenAI-compatible endpoint).
- No accounts. No cloud. No tracking. No third-party APIs.
- Email content is never logged or stored — only extracted subscription metadata.

## How It Works

The scanner searches Gmail for subscription-related emails using targeted queries (receipts, invoices, payment confirmations). Each email is sent to a local LLM with a structured extraction prompt that returns JSON: service name, amount, frequency, category, confidence.

The aggregator deduplicates by service, calculates monthly and annual totals, and identifies ghost subscriptions by checking whether you've received non-billing emails from the same sender in the last 30 days.

## Built With

Part of the [Cherokee AI Federation](https://ganuda.us) — a sovereign AI infrastructure running on consumer hardware. The scanner uses the same LLM inference, the same deployment patterns, and the same governance architecture as the federation's 96,000+ thermal memory system.

## License

MIT

---

*For Seven Generations.*
