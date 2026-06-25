# healthcare-triage

NHS 111-style triage chatbot powered by LangChain and GPT-4. Guides users through symptom assessment and recommends appropriate care pathways.

Built by [Yug Solutions Ltd](https://yugsolutions.co.uk).

## Stack

| Layer | Technology |
|-------|-----------|
| LLM | OpenAI GPT-4 |
| Orchestration | LangChain |
| Vector Store | Chroma DB |
| API | FastAPI |
| Embeddings | OpenAI text-embedding-ada-002 |

## Features

- Conversational triage flow based on NHS 111 decision logic
- Symptom extraction and severity classification
- Vector search over medical knowledge base
- REST API for integration with frontend clients
- Escalation detection for emergency referral

## Setup

```bash
pip install -r requirements.txt
`````n
## Status

In development.

## Licence

Private — © 2026 Yug Solutions Ltd. All rights reserved.
