# invoiceproof

Invoices and receipts in, verified accounting entries out, with fraud checks built in.

> Status: in development (January 2027). Numbers below are targets until the eval suite reports them.

## What it does

1. **Extracts** every field from PDFs, scans and phone photos, with a calibrated confidence score per field.
2. **Matches** each invoice to bank transactions, including partial payments and one payment for several invoices.
3. **Proposes** the accounting entry and explains why.
4. **Flags** anomalies: changed supplier bank details, duplicates, unusual amounts, look-alike supplier names.
5. **Routes** anything uncertain to a human review queue. Every correction becomes training data.

A change to a supplier's bank details is never auto-approved, whatever the model says.

## Results

| Metric | Target | Current |
|---|---|---|
| Field-level F1 (extraction) | ≥ 0.95 | – |
| Reconciliation accuracy | ≥ 95% | – |
| Fraud recall / precision | ≥ 90% / ≥ 90% | – |
| Automation rate at 99% accuracy | ≥ 60% | – |
| Prompt-injection attack success | ≤ 2% | – |
| Cost per 1,000 documents | – | – |
| p95 latency per document | – | – |

Results are reported separately for clean PDFs, phone photos and old scans.

## Architecture

```
upload → extract (fine-tuned VLM, frontier fallback) → supplier memory → reconciliation agent
       → anomaly checks → auto-approve or review queue → export (CSV, QuickBooks/Xero)
                    ↑                                            |
                    └──────── corrections → training data ───────┘
```

## Repository layout

```
src/invoiceproof/
  ingest/       PDF, scan and photo loading, OCR baselines
  extract/      field extraction, confidence calibration
  suppliers/    supplier memory and matching
  reconcile/    bank matching agent and its tools
  guardrails/   fraud rules, prompt-injection defense, PII redaction
  router/       model routing (small model first, frontier fallback)   ← reused in later projects
  tracing/      Langfuse instrumentation                                ← reused in later projects
evals/          eval suites and harness (runs in CI)                    ← reused in later projects
training/       synthetic data generator, LoRA fine-tuning scripts
serving/        vLLM config, load tests
apps/api/       FastAPI backend
apps/web/       review queue UI
docs/adr/       architecture decision records
tests/
```

## Data

Real invoices are never committed. They are versioned with DVC in a private remote, with personal data redacted on the images themselves. The repo contains only the synthetic generator and public datasets' download scripts.

## Quickstart

```bash
git clone https://github.com/Heythaam/invoiceproof
cd invoiceproof
docker compose up
```

## License

MIT
