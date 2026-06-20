# 🩺 Clinisight AI

An intelligent medical research and diagnostic agent that takes a patient's symptom description, extracts the relevant symptoms, suggests a possible diagnosis using GPT-4, and grounds that diagnosis in real, current research by pulling and summarizing relevant articles from PubMed. Available both as a FastAPI REST endpoint and as an MCP (Model Context Protocol) tool.

---

## 🧠 How It Works

1. **Symptom Extraction** — The patient's free-text description is scanned with a regex-based extractor to identify known symptom keywords (e.g. headache, fever, nausea, fatigue, pain).
2. **Diagnosis Suggestion** — The extracted symptoms are passed to GPT-4, which suggests a possible diagnosis and a potential cure.
3. **PubMed Research Lookup** — The same symptoms are used to query the PubMed E-utilities API (`esearch` + `efetch`), retrieving titles, abstracts, authors, publication dates, and article URLs for the most relevant research papers.
4. **Research Summarization** — The retrieved PubMed data is passed to GPT-4, which produces a concise, readable summary of the research findings.
5. **Unified Response** — All three outputs (symptoms, diagnosis, PubMed summary) are returned together as a single JSON response.

---

## 🗂️ Project Structure

```
├── app.py                          # FastAPI app — exposes the /diagnosis endpoint
├── mcp_tool.py                      # MCP server exposing the same pipeline as a tool (stdio transport)
├── main.py                          # Placeholder entry point (uv project scaffold)
├── functions/
│   ├── symptom_extractor.py         # Regex-based symptom extraction
│   ├── diagnosis_symptoms.py        # GPT-4 diagnosis + cure suggestion
│   ├── pubmed_articles.py           # PubMed search + metadata scraping (requests + BeautifulSoup)
│   └── summerize_pubmed.py          # GPT-4 summarization of PubMed research
├── demo.excalidraw                  # Architecture diagram (User → extract_symptoms → LLMs → fetch_pubmed → LLMs → summarize_text → FastAPI endpoint)
├── demo.ipynb                       # Notebook prototype of the PubMed fetch logic
├── pyproject.toml                   # Project metadata and dependencies (uv-managed)
└── requirements.txt
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **LLM** | OpenAI — `gpt-4` (diagnosis + summarization) |
| **Research Source** | [PubMed](https://pubmed.ncbi.nlm.nih.gov/) via NCBI E-utilities (`esearch`, `efetch`) |
| **HTML/XML Parsing** | BeautifulSoup4 + lxml |
| **API Framework** | FastAPI + Uvicorn |
| **Tool Protocol** | MCP (Model Context Protocol) — `FastMCP`, stdio transport |
| **Package Management** | uv |
| **Language** | Python 3.13 |

---

## ⚙️ Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Install Dependencies

Using `uv` (recommended):
```bash
uv sync
```

Or using standard `venv` + pip:
```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:
```env
OPENAI_API_KEY=your_openai_api_key
```

### 4. Run the FastAPI App
```bash
python app.py
```
The API will be available at `http://localhost:8080`.

### 5. Test the Diagnosis Endpoint
```bash
curl -X POST http://localhost:8080/diagnosis \
  -H "Content-Type: application/json" \
  -d '{"description": "I have a fever and a headache that won't go away"}'
```

---

## 🔌 MCP Server

The same diagnostic pipeline is also exposed as an MCP tool, allowing any MCP-compatible client (e.g. Claude Desktop) to call it directly.

### Run via MCP Dev Tools
```bash
uv run mcp dev mcp_tool.py
```

### Install into an MCP Client
```bash
mcp install mcp_tool.py
```

### Available Tool

| Tool | Parameters | Returns | Description |
|---|---|---|---|
| `clinisight_ai` | `symptom_text: str` | `{symptom, diagnosis, pubmed_summary}` | Runs the full extract → diagnose → research → summarize pipeline |

---

## ⚠️ Known Issues

- **PubMed summary input type mismatch**: In both `app.py` and `mcp_tool.py`, `summarize_text()` is called with `pubmed_article[:3000]`, where `pubmed_article` is a **list** of article dictionaries (from `fetch_pubmed_articles_with_metadata`), not a string. Slicing a 3-item list with `[:3000]` simply returns the same list, and `summarize_text()` expects a string for its prompt. Consider joining the abstracts into a single string first, e.g. `" ".join(a["abstract"] for a in pubmed_article)[:3000]`, before passing it to `summarize_text()`.
- **Symptom extraction is keyword-limited**: `extract_symptoms` currently matches only a fixed set of terms (`headache`, `fever`, `nausea`, `fatigue`, `pain`) via regex. Descriptions using other phrasing or symptoms outside this list won't be detected.
- **Mock data fallback**: `fetch_pubmed_articles_with_metadata` returns simulated mock data (a fabricated "Simulated Study on Fever") if no real PubMed results are found or an error occurs, unless `use_mock_if_empty=False` is passed. Be aware of this when interpreting results in a clinical or demo context.

---

## 🔑 Environment Variables Reference

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | OpenAI API key used for diagnosis suggestion and PubMed summarization (GPT-4) |

---

## 📌 Key Features

- ✅ End-to-end pipeline: symptom extraction → diagnosis → literature search → summarization
- ✅ Real-time PubMed integration via NCBI's official E-utilities API (no scraping of restricted pages)
- ✅ Dual interface: FastAPI REST endpoint **and** an MCP tool for AI-agent access
- ✅ Structured response combining clinical suggestion with grounded research context
- ✅ Architecture documented via an included Excalidraw diagram

---

## ⚠️ Disclaimer

This tool is built for educational and research demonstration purposes only. It is **not** a substitute for professional medical advice, diagnosis, or treatment, and should never be used to make real clinical decisions. Always consult a qualified healthcare provider for medical concerns.

---

## 📄 License

This project is for educational purposes.
