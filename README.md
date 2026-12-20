# EduChat PH — Student, Scholarship & Learning Resource Advisor

- **Selected SDG:** UN SDG 4 — Quality Education
- **Target Audience:** Filipino learners across elementary, junior/senior high school, incoming college, undergraduate, graduate, TVET, and Alternative Learning System (ALS) / adult education.
- **Purpose:** Help students discover Philippine scholarships, financial aid, study programs, and free online learning platforms with nationwide directory listings, alongside practical application guidance.
- **Scope:** Read-only advisory over curated Philippine and global education resources. Does not submit applications, verify live scholarship slots/deadlines, or answer non-education requests.

## First setup

Use Python 3.11 or 3.12. Open a terminal in the folder with `main.py`. Create a private `.env` as described below before starting the server. If a copied virtual environment points to an unavailable interpreter, create a fresh environment under a different name and substitute that name in every command.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

Open http://127.0.0.1:8000/. Ensure `agent/prompt.py` is configured and your `GEMINI_API_KEY` is added to `.env`, then restart to enable model responses.

## Where to build

- `agent/prompt.py` defines the purpose, SDG 4 scope, plain-text formatting, memory rules, guardrails, and instructions for all four tools.
- `knowledge/` holds the curated Philippine resources (`ph_resources.json`) and guides (`ph_guides.md`).
- `tools/retrieval.py` implements page-aware keyword and concept-vector retrieval (`search_knowledge`) over PDFs, Markdown, and text guides in `knowledge/`.
- `tools/resources.py` implements structured filtering (`find_resources`) and side-by-side comparison (`compare_programs`) over `knowledge/ph_resources.json`.
- `tools/eligibility.py` implements preliminary scholarship eligibility checking (`check_scholarship_eligibility`).
- `tools/registry.py` registers all four tool descriptions, Pydantic-validated inputs (`extra="forbid"`), and functions.
- `agent/controller.py` obtains model decisions and supplies recent context (`max_output_tokens=1000`).
- `agent/workflow.py` runs the bounded LangGraph loop (`decide -> tool -> decide`, `MAX_DECISIONS = 4`).
- `agent/memory.py` keeps up to 10 recent messages per browser session in memory.
- `main.py` connects browser messages to the workflow.
- `web/` contains the page (`index.html`), UN SDG 4 styling (`style.css`), and message handling (`chat.js`) with an academic guidance workspace, quick actions, a guided preliminary eligibility form, clickable answer URLs, and Enter-to-send.

## Required Environment Variables

Create a `.env` file in the project root (keep this file private):

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Your Google Gemini API key |
| `GEMINI_MODEL` | Optional | Gemini model ID (defaults to `gemini-3.1-flash-lite` in `agent/controller.py`) |

## Project Documentation

### Design and branding

Students often need to compare requirements scattered across several agencies. EduChat PH supports SDG 4 by helping Filipino learners find educational funding and free study resources. It acts as a friendly student guide. Short questions, clear next steps, and conditional eligibility language help first-time applicants understand what to verify.

The open book and speech bubble connect learning with conversation. The same mark identifies assistant replies. The graduation cap opens the freshman scholarship search, the checklist opens a preliminary screening form, the scales compare Free Higher Education and CHED CMSP, and the book opens a learning resource search. Each shortcut also has a written label. Students can ask other questions directly. The navy sidebar separates agency links from the chat, and the red SDG 4 marker identifies the project's education focus.

### Workflow

```mermaid
flowchart TD
    A[Student message] --> B[FastAPI and browser session]
    B --> C[Recent history and current question]
    C --> M{Override or live slot count?}
    M -->|Yes| E
    M -->|No| D{Gemini decision in LangGraph}
    D -->|Answer or clarify| E[Return answer and remember turn]
    D -->|Action| F[Validate tool name and arguments]
    F --> G[Search PDF or Markdown passages]
    F --> H[Find or compare JSON records]
    F --> I[Apply preliminary eligibility rules]
    G --> J[Bounded result or error]
    H --> J
    I --> J
    J --> D
    D -->|Decision limit reached| K[Ask for a narrower question]
    K --> E
    E --> L[Show answer and clickable URLs]
```

### Sources and evidence boundaries

The three included editions have 96 physical pages. Keep the two `.pdf.ocr.json` transcriptions beside their scans in `knowledge/pdfs/`. They were made with Windows English OCR. Only sidecars with the correct SHA-256 and page count are used. Scans can misread names, numbers and tables. Always check the linked page. Rebuild from the same editions using Windows PowerShell 5.1 with English OCR installed (`.\scripts\ocr.ps1`). The optional downloader `python scripts/download_pdfs.py` also attempts an additional TESDA circular. TESDA remains directory-only for screening. Review any new edition, check its page mapping and update the rules and tests before use.

| Source | Role |
|---|---|
| RA10931.pdf | 7 scanned pages, original law |
| RA10931_IRR.pdf | 51 text pages, Free Higher Education pp. 16–17, TES pp. 26–27 and 31 |
| CHED_CMSP_2025.pdf | 38 scanned pages, CMO 13 (2025) pp. 1–3 for CMSP |
| ph_resources.json | 16 curated entries, 3 partial screening records and 13 directory referrals |
| ph_guides.md | Two project-authored advice sections |
| pdf_sources.json | Source titles, URLs and document allowlist |

The crawler reads approved PDFs on startup. Each 120-word passage overlaps its neighbor by 25 words and stays on one page. Ranking combines inverse document frequency weights with cosine similarity over 13 hand-defined concepts. This is a small local vocabulary, not a pretrained language model. Optional `python -m pip install -r requirements-vector.txt` enables FAISS IndexFlatIP for the same normalized vectors. Default Python scoring needs no external embedding requests. Program filters, section bonuses, a relative score cutoff, and one result per page reduce irrelevant repeats. By default up to three passages fit into a 3,800-character JSON budget. A single passage may omit part of a checklist. Read the full section before applying. The archived guide is only a test fixture.

The catalog and eligibility tool share the same thresholds. CMSP screening uses the Grade 12 GWA and year. The 2025 order’s PHP 500,000 combined annual gross income ceiling for parents or legal guardians is shown for private verification. No income is collected by the form. Admission, school recognition, priority courses, conflicting awards and current slots require provider confirmation. Regional questions may return national referrals only. Each session retains ten messages for up to one idle hour, subject to reset, server restart or capacity eviction. Avoid identifiers and private documents. Submitted text can reach Gemini.

### Tool checks and constraints

The workflow passes recent history and current observations to Gemini, executes one validated tool per decision, and stops after four decisions. Each observation is limited to 4,000 characters. The finder returns at most six complete records. A tool call alone does not establish successful retrieval.

| Offline input | Expected behavior | Observed result |
|---|---|---|
| RA 10931 free higher education | Return a traceable reference | IRR p. 16 first, with physical page link |
| Grade 12 scholarship search | Include incoming options | CMSP, FHE, TES and two DOST directory listings |
| Grade 12 GWA of 92 then 93 | Evaluate stored cutoff | Below threshold then conditional review |
| Third-year college | Exclude first-year CMSP | Finder and screener both excluded it |
| Free Higher Education and CHED CMSP | Resolve both records | Both returned |
| Mars Scholarship and DOST-SEI | Avoid guessing | Unknown name and three DOST candidates |
| Six exchanges then reset | Keep ten messages and clear session | Ten retained, reset empty |

### Testing

Run these commands from the project root with the virtual environment active.

```powershell
python -m unittest discover -s tests -v
python -m scripts.live_checks
```

The first command runs 24 offline tests. The second uses your configured Gemini quota and sends only synthetic examples from the script. It records answer text and observed tool names in a timestamped file under `docs/`. Review each result before citing it, especially routing, the 92% follow-up, scope and page references. The local audit did not verify live Gemini behavior. Open `docs/EduChat_PH_Report.html` for the full design, workflow, test evidence, and references. Keep the screenshots beside the HTML.

### Contributions

The starter supplies the web server, chat interface and agent scaffolding. Project customizations include the EduChat PH design, local source catalog, page retrieval, four education tools, screening form, safety instructions and tests. Individual authorship has not been confirmed.
