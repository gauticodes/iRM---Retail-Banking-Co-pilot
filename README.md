# Bank Executive Co-Pilot (RAG Prototype)

A Retrieval-Augmented Generation (RAG) prototype built on Google Colab and the `google-genai` SDK to assist newly onboarded retail banking executives with account-related queries, intent routing, and safety/escalation guardrails[cite: 1, 2, 4].

## Repository Contents
* `*.ipynb` — Google Colab notebook indexing the knowledge base via File Search and running grounded + guardrail test queries[cite: 1].
* `ICICI_Bank_Personal_Banking_Knowledge_Base.txt` — Personal-banking product/service rules, terminology, caveats, and escalation guidance (2 December 2026 training draft)[cite: 4].
* `ICICI_Bank_Customer_Intent_Library.txt` — Structured customer intents, slots, priority tiers (`P0`–`P3`), and negative intents (`OUT-001`–`OUT-007`) (2 December 2026 training draft)[cite: 2].
* `ICICI_Bank_Customer_Service_Probable_Transcript.txt` — Role-play customer–executive interactions and plain-language response examples (2 December 2026 training draft)[cite: 3].

## Setup & Usage (Google Colab)
1. Upload the three `.txt` knowledge-base files to your Google Drive folder (e.g., `/content/drive/MyDrive/Google AI Studio`)[cite: 1].
2. Create a Gemini API key in Google AI Studio and save it in Colab **Secrets** as `GEMINI_API_KEY` (with notebook access enabled)[cite: 1].
3. Open the `.ipynb` notebook in Google Colab and run the cells in order to create the File Search store, index the files, and test queries[cite: 1].

## Disclaimer & Scope
* The included knowledge-base files are **training drafts** prepared from personal-banking FAQ sources and are not live bank policies, current tariffs, or production customer-servicing scripts[cite: 2, 3, 4].
* Never commit real API keys, credentials, or sensitive customer data to this repository.
