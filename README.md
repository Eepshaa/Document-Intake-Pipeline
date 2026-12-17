# Private Document Intake Pipeline

A fully local pipeline that turns unstructured invoice text into validated, structured data using open-weight LLMs served by [Ollama](https://ollama.com). No document data leaves the machine.

> **Status:** working prototype, evaluated on 20 synthetic invoices. Not production software.

## Why this project

Consultants and finance teams often cannot send client documents to a cloud AI service. This project explores how far a small local model can get on a routine extraction task, and how to measure it instead of guessing.

## How it works

```
data/inbox/*.txt
      |
      v
Ollama (local model, JSON-schema constrained output)
      |
      v
Pydantic validation  --(invalid)-->  retry once with the error message
      |                                      |
      | valid                                | still invalid
      v                                      v
SQLite (data/invoices.db)             data/needs_review/
      |
      v
results/report.xlsx
```

| Component | Role |
|---|---|
| `src/schemas.py` | Pydantic model of the fields to extract (vendor, invoice number, date, total, currency) |
| `src/extractor.py` | Calls Ollama, validates the output, retries once with feedback |
| `src/pipeline.py` | Processes the inbox, writes SQLite and the Excel report, moves failures to review |
| `scripts/generate_test_data.py` | Creates 20 synthetic invoices and a file with the correct answers |
| `scripts/evaluate.py` | Scores one or more models per field |

## Setup

Requirements: Python 3.10+, the Ollama app running, and at least one model.

```bash
ollama pull llama3.1:8b
ollama pull qwen2.5:7b

python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

Process documents:

```bash
python scripts/generate_test_data.py        # creates data/test_docs/
copy data\test_docs\invoice_01.txt data\inbox\   # macOS/Linux: cp
python -m src.pipeline
```

Evaluate models:

```bash
python scripts/evaluate.py llama3.1:8b qwen2.5:7b
```

Results are saved in `results/`.

## Results

Test set: 20 synthetic invoices with mixed date formats, number formats (`1,234.50` vs `1.234,50`), and currency notation (symbol or code).
Hardware: *[fill in: CPU / GPU / RAM]*.

| Model | Vendor | Invoice no. | Date | Total | Currency | All fields correct | Sent to review | Sec / doc |
|---|---|---|---|---|---|---|---|---|
| llama3.1:8b | 100% | 100% | 100% | 100% | 100% | **100%** | 0% | 14.0 |
| qwen2.5:7b | 100% | 100% | 100% | 100% | 75% | **75%** | 0% | 15.9 |

**Findings**

- llama3.1:8b was fully accurate on this set; qwen2.5:7b made all of its errors on currency (5 of 20 documents).
- A wrong value that is still a valid ISO code (for example `EUR` instead of `GBP`) passes schema validation, so schema checks alone do not catch it.
- 100% on 20 generated documents does not show 100% in general. The set is small and cleaner than real invoices.

## Limitations

- Synthetic data only; real documents are noisier.
- Plain `.txt` input only (no PDF or scanned documents yet).
- Small test set, so differences between models are indicative, not statistically strong.
- Prompt injection cannot be fully prevented. A malicious document could try to steer the model.
- Timing depends heavily on hardware.

## Roadmap

- [ ] Check that the extracted currency appears in the source document, and rerun the evaluation
- [ ] Input hardening: value-range validation, input size and timeout limits
- [ ] Neutralise spreadsheet formulas in exported Excel cells
- [ ] Harder test set (noisy layouts, missing fields, multiple currencies, injected instructions)
- [ ] PDF input
- [ ] Optional folder-watch automation (n8n)

## Security notes

- Runs locally; Ollama listens on `127.0.0.1` by default. Do not expose it to the network.
- All queries use parameterised SQL; no model output is executed or used to build file paths.
- Use synthetic or non-sensitive data. The SQLite file and Excel report are not encrypted.

## License

*[choose one, e.g. MIT]*
