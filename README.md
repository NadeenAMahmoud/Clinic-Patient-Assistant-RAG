[README.md](https://github.com/user-attachments/files/36269008/README.md)# Clinic Patient Assistant (RAG)

A compact retrieval-augmented generation pipeline that answers patient questions from a clinic's policy document and declines questions the document does not cover. Written from first principles, with no RAG framework, so that each stage (extraction, chunking, embedding, retrieval, grounded prompting) is explicit and easy to inspect.

**Status:** complete command-line prototype. "HealthFirst Clinic" and its policies are fictional sample data.

---

## Problem

A general-purpose chat model will answer a question such as "What is the late-cancellation fee?" fluently, and possibly wrongly. A clinic assistant must answer **only** from the clinic's own policies and say so when the answer is not there.

## Pipeline

```mermaid
flowchart LR
    P["clinic_policies.pdf"] --> E["Text extraction<br/>pypdf"]
    E --> C["Sentence-aware chunking<br/>≤150 words, 50-word overlap"]
    C --> V["Embeddings<br/>all-MiniLM-L6-v2 (384-d)"]
    V --> I[("FAISS IndexFlatL2")]
    Q["Patient question"] --> QV["Query embedding"] --> I
    I -- "top-3 chunks" --> G["Grounded prompt<br/>answer only from context,<br/>otherwise refer to reception"]
    G --> L["LLM via OpenRouter<br/>(openrouter/auto)"] --> A["Answer"]
```

| Stage | Implementation ([`app.py`](app.py)) |
|:--|:--|
| Chunking | Splits on sentence boundaries and packs whole sentences up to the word budget, carrying the last 50 words into the next chunk so a rule split across a boundary is still retrievable |
| Retrieval | Exact L2 search over MiniLM sentence embeddings; top 3 chunks are numbered and placed in the system prompt |
| Grounding | The system prompt restricts answers to the supplied context and gives a fixed fallback ("I don't have that information. Please call …") |
| Generation | One OpenRouter chat-completions call; the router selects the model |

## Installation

```bash
git clone https://github.com/NadeenMahmoud-DSAI/Clinic-Patient-Assistant-RAG.git
cd Clinic-Patient-Assistant-RAG
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # then put your own key in .env, or:
export OPENROUTER_API_KEY="your-key"
```

`app.py` reads `OPENROUTER_API_KEY` from the environment. Never commit a key: `.env` is git-ignored.

## Usage

```bash
python app.py
```

```text
--- HealthFirst Clinic Assistant (Type 'quit' to exit) ---
Patient: What happens if I cancel the day before?
```

To use your own documents, replace `clinic_policies.pdf` (or change `PDF_FILE` in `app.py`).

## Limitations

- **Scale:** the sample policy is two pages (about 280 words), so top-3 retrieval returns most of the document. The design is meant for larger corpora but has not been tested on one.
- **No evaluation:** there is no question set with reference answers, so retrieval hit rate, answer faithfulness and refusal accuracy are unmeasured.
- **In-memory index:** the index is rebuilt on every start; it is not persisted.
- **Model routing:** `openrouter/auto` can select different models between runs, which affects reproducibility. Pin a model for experiments.
- `opentest.py` is a scratch script for testing the OpenRouter API and is not part of the pipeline.

## Next steps

1. A 30–50 question evaluation set covering answerable, partially answerable and unanswerable questions, scored for retrieval recall@k and answer faithfulness.
2. Persist the FAISS index and add source citations (chunk IDs) to answers.
3. Tune chunk size, overlap and k against that evaluation set.
