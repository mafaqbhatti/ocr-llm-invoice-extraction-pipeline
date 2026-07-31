# Invoice Extraction Pipeline

An OCR and LLM pipeline that converts real-world invoices and bills into structured JSON, then measures extraction accuracy and routes low-confidence fields to human review.

Most extraction demos stop once the model returns JSON. This project treats the model as one component in a larger system: hybrid document ingestion, an evidence-backed extraction contract, field-level evaluation against labeled ground truth, a hallucination metric, failure analysis, and a calibrated confidence layer for human-in-the-loop review.

## Results

Evaluated on 30 real documents (Amazon, Flipkart, Myntra, electricity bills, hospital bills, and others), with hand-labeled ground truth across 9 scalar fields per document.

| Metric | Result |
|---|---|
| Precision | 91.6% |
| Recall | 92.0% |
| F1 | 91.8% |
| Hallucination rate | 3.3% |

**By document type.** Amazon and Myntra reach 100% precision and recall, and Flipkart reaches 95.3% F1. The weakest groups by F1 are electricity bills (74.1%), hospital bills (80.0%), and scanned documents (80.0%). These groups contain only 2 to 4 documents each, so treat the per-type numbers as indicative rather than definitive.

**Human-review layer (threshold 0.85).** 74.1% of fields are auto-accepted, the error rate among accepted fields is 5.5%, and 59.3% of all incorrect fields are caught and routed to review.

*Definitions.* Precision is correct predictions divided by non-null predictions. Recall is correct predictions divided by fields that exist in ground truth. Hallucination rate is fields where the model invented a value absent from ground truth, divided by all field evaluations.

## Architecture

```
invoices/ (PDFs)
   |
   v
ocr_pipeline.py         digital PDF -> pdftotext   |   scanned PDF -> Tesseract (eng+ori)
   |                    -> outputs/*.json (raw text + metadata) + inventory.csv
   v
extraction.py           Gemini + extraction_prompt.py -> structured JSON with an evidence span per field
   |                    -> schema validation, currency normalization, model fallback on quota limits
   v                    -> extractions/*.json
evaluate.py             compare against ground truth -> precision / recall / F1 / hallucination rate
   |
   +-> failure_analysis.py   groups every failure by document type and field
   +-> confidence.py         per-field confidence score -> review threshold calibration
```

### Design decisions

- **Evidence-backed extraction.** Every non-null field must include the exact source text it was extracted from. Fields with a value but no evidence are flagged during validation.
- **Null over guessing.** The prompt requires `null` when a value is missing or the OCR is corrupted, and the evaluator counts invented values as hallucinations.
- **Hybrid ingestion.** The pipeline checks for a text layer first, so clean digital PDFs skip OCR and only scans go through Tesseract.
- **Observable confidence, not self-reported.** The LLM's own confidence is not a calibrated probability. The score combines evidence presence, validation warnings, a `subtotal + tax ~= total` cross-check, and source quality (digital vs OCR).
- **Resumable batch runs with model fallback.** Extraction skips documents that already have results and switches to the next Gemini model when a free-tier quota is exhausted.

### Schema

The contract is defined in [`schema/schema.json`](schema/schema.json). Extracted fields are `vendor_name`, `invoice_number`, `invoice_date`, `due_date`, `customer_name`, `subtotal`, `tax_amount`, `total_amount`, `currency`, and `line_items`. Each scalar field is returned as `{"value": ..., "evidence": ...}`.

## Project structure

```
.
├── src/
│   └── invoice_extraction/
│       ├── __init__.py
│       ├── ocr_pipeline.py        # OCR and digital text extraction
│       ├── extraction.py          # LLM extraction, validation, normalization
│       ├── extraction_prompt.py   # extraction prompt and schema instructions
│       ├── evaluate.py            # evaluation harness
│       ├── failure_analysis.py    # failure grouping and taxonomy
│       └── confidence.py          # confidence scoring and calibration
├── schema/
│   └── schema.json                # field schema contract
├── pyproject.toml
├── requirements.txt
└── README.md
```

## Failure analysis highlights

- **Marketplace vs seller.** Models tended to extract the platform (Flipkart, Amazon) as the vendor instead of the actual seller. This was fixed with an explicit prompt rule.
- **Subtotal confusion.** Shipping charges and multiple tables caused incorrect subtotals. This was addressed with a prompt instruction to verify that tax plus subtotal equals the total.
- **Currency encoding.** A mojibake bug (`â‚¹` instead of `₹`) caused false mismatches and was fixed in normalization.
- **Scanned regional-language bills.** These were the weakest category because of OCR noise on Odia text. Extraction quality depends heavily on OCR quality.

## Limitations

- The evaluation set is small (30 documents), and the confidence threshold was selected on the same set used for evaluation, so the reported numbers are likely optimistic.
- `line_items` are extracted but not evaluated; only scalar fields are scored.
- Matching is exact after normalization, so a vendor written two different ways counts as a miss.
- At threshold 0.85 the score behaves partly as a rule: fields from scanned documents score about 0.845 even with evidence and no warnings, so they are routed to review. Coverage therefore reflects the digital/scanned split as much as a graded score.
- A failed total cross-check lowers a field's score but does not by itself force review.

## Setup

**Requirements:** Python 3.10+, [Tesseract](https://github.com/UB-Mannheim/tesseract/wiki) (install the Odia `ori` language data for scanned regional documents), and [Poppler](https://github.com/oschwartz10612/poppler-windows).

Install the package and its dependencies in editable mode:

```bash
python -m pip install -r requirements.txt
python -m pip install -e .
```

`ocr_pipeline.py` contains Windows paths for Tesseract and Poppler near the top of the module. Edit `POPPLER_BIN` and the Tesseract path to match your machine.

Set your Gemini API key as an environment variable (never commit it):

```powershell
# Windows PowerShell
$env:GEMINI_API_KEY="your-key"
```

```bash
# macOS / Linux
export GEMINI_API_KEY="your-key"
```

## Usage

Run the pipeline from the repository root so that relative input and output directories resolve correctly:

```bash
python -m invoice_extraction.ocr_pipeline invoices   # 1. OCR / text extraction      -> outputs/
python -m invoice_extraction.extraction              # 2. LLM extraction             -> extractions/
python -m invoice_extraction.evaluate                # 3. metrics (needs ground_truth.xlsx or .csv)
python -m invoice_extraction.failure_analysis        # 4. failure report
python -m invoice_extraction.confidence              # 5. confidence + review calibration
```

The evaluation and confidence stages expect a `ground_truth.csv` or `ground_truth.xlsx` file in the working directory. See `evaluate.py` for the expected column layout.

## Data and privacy

The original invoices, extracted outputs, and ground-truth labels contain real personal information and are **not included** in this repository. Generated reports (`evaluation_report.json`, `confidence_report.json`, `failure_analysis_report.txt`) are excluded for the same reason. To reproduce the results, add your own PDFs to `invoices/` and label them using the column layout described in `evaluate.py`.

## Tech stack

Python 3.10+, Tesseract OCR, Poppler, Google Gemini API, openpyxl.
