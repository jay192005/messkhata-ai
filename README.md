# MessKhata AI

MessKhata AI reads photos of handwritten mess and tiffin attendance registers and turns them into itemized monthly bills with one-tap Marathi, Hindi, or English WhatsApp payment reminders and UPI links.

- **Event:** Build with Gemini — Pune Metro Edition (GDG Pune & Maha Metro)
- **Track:** Track 04 — Local Business and Creator Tools
- **Developer:** Jay Gavali ([@jay192005](https://github.com/jay192005))
- **Repository Status:** Stage 1 Architecture & Design Documentation *(Prototype code will be committed live during the December 5 Metro sprint)*

---

## Why We Are Building This

Around Pune's student neighborhoods and IT hubs—from Savitribai Phule Pune University (SPPU) and Aundh to Balewadi, Wakad, and Hinjewadi—thousands of local messes and tiffin services track daily meals in ruled paper notebooks. During busy lunch and dinner hours, owners do not have time to type entries into accounting apps. Instead, they mark rows using quick shorthand:

| Symbol | Meaning | Billing Rule |
| :--- | :--- | :--- |
| `✓`, `P`, `1`, `F` | Full Meal | Charged at full plate rate |
| `H`, `½` | Half Meal | Charged at half plate rate |
| `+1`, `G`, `2` | Guest / Extra Plate | Charged at guest/extra rate |
| `✗`, `A`, `-`, `0` | Absent | No charge |

At the end of the month, counting 30 columns across dozens of pages takes hours. Overwritten ticks, smudged ink, and manual addition errors lead to frequent billing arguments with regulars and delayed UPI collections.

---

## How It Works

1. **Snap & Set Rates:** The mess owner takes a photo of a register page on their phone, confirms per-meal rates (for example, Full: `₹80`, Half: `₹50`, Guest: `₹90`), adds an optional UPI ID, and picks a language (`Marathi`, `Hindi`, or `English`).
2. **Grid Parsing & Confidence Audit:** The FastAPI backend sends the image to **Gemini 2.5 Flash** using structured JSON outputs. Gemini reads customer names row by row, tallies each symbol across the date columns, and flags unclear or scratched-out cells with a short explanation instead of guessing silently.
3. **Verify & Collect via WhatsApp + UPI:** The owner reviews the digital bill table, adjusts any flagged meal count with `+` or `-` buttons, exports a CSV copy, and taps **Send on WhatsApp** to open a pre-filled message containing the itemized bill and a clickable `upi://pay` link.

---

## System Architecture & Data Flow

![System Architecture and Data Flow](system_architecture_flow_diagram.png)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff' }}}%%
flowchart LR
    Owner(["Mess Owner<br/>(Mobile / Desktop)"])

    subgraph Client["«boundary» Frontend Web App (index.html)"]
        UI["• captureRegisterPhoto()<br/>• setMealRates(full, half, guest)<br/>• editFlaggedCounts()<br/>• triggerWhatsAppUPI()"]
    end

    subgraph CloudRun["«executionEnvironment» Google Cloud Run (asia-south1)"]
        API["«component»<br/>FastAPI Server (main.py)<br/>• POST /api/scan-ledger<br/>• buildSystemPrompt()"]
        Schema["«artifact»<br/>Pydantic JSON Schema<br/>• LedgerScanResult<br/>• CustomerBill"]
    end

    subgraph ExternalAI["«external» Google Gemini API"]
        Gemini["«component»<br/>Gemini 2.5 Flash<br/>• parseHandwrittenGrid()<br/>• decodeSymbols(✓, H, X, +1)<br/>• auditAmbiguity()"]
    end

    WA["«external»<br/>WhatsApp & NPCI UPI<br/>(wa.me + upi://pay)"]
    CSV["«artifact»<br/>Local CSV Export<br/>(messkhata_bill.csv)"]

    Owner -->|"1. Snap Photo & Rates"| UI
    UI -->|"2. Multipart Image + Config"| API
    API -.->|"3. Validate Schema"| Schema
    API -->|"4. Image + Prompt + Schema"| Gemini
    Gemini -.->|"5. Structured Ledger JSON"| API
    API -.->|"6. Bills & Confidence Flags"| UI
    UI -->|"7. Send Localized Reminder"| WA
    UI -.->|"8. Download Ledger"| CSV
```

---

## Use Case & User Workflow

![Use Case and Workflow Diagram](use_case_diagram.png)

* **Primary Actor:** Mess Owner / Tiffin Vendor
* **External Services:** Google Gemini 2.5 Flash API, WhatsApp Deep Links (`wa.me`), NPCI UPI URI (`upi://pay`)
* **Human-in-the-Loop Control:** Any row marked `Medium` or `Low` confidence highlights the exact date column in question so the owner can verify and edit counts before sending a bill.

---

## Tech Stack

* **AI Model & SDK:** `gemini-2.5-flash` via the official `google-genai` Python SDK with Pydantic `response_json_schema`
* **Backend:** Python 3.11, FastAPI, Uvicorn, Pydantic
* **Frontend:** Single-page HTML5, Tailwind CSS (CDN), Vanilla JavaScript (zero build step)
* **Deployment:** Single Docker container hosted on Google Cloud Run (`asia-south1`)

---

## Repository Structure

```text
messkhata-ai/
├── templates/
│   └── index.html                        # Mobile-first ledger scanner & bill editor UI (Dec 5 sprint)
├── main.py                               # FastAPI routes & Gemini 2.5 Flash vision pipeline (Dec 5 sprint)
├── requirements.txt                      # Python dependencies (Dec 5 sprint)
├── Dockerfile                            # Cloud Run container configuration (Dec 5 sprint)
├── .env.example                          # Environment variable template (GEMINI_API_KEY)
├── system_architecture_flow_diagram.png  # StarUML Component & Data Flow Diagram
├── use_case_diagram.png                  # StarUML Use Case & Workflow Diagram
└── README.md
```

---

## Local Run & Cloud Run Deployment

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Set your Gemini API key
export GEMINI_API_KEY="your_api_key_here"

# 3. Start the FastAPI server locally
uvicorn main:app --reload --port 8080

# 4. Deploy directly to Google Cloud Run
gcloud run deploy messkhata-ai \
  --source . \
  --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars GEMINI_API_KEY="your_api_key_here"
```
