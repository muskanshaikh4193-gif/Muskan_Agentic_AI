
# AI-Powered Gap Analysis Agent

## Overview
This project implements an AI-powered Gap Analysis Agent that compares regulatory policy documents
with internal organizational policies to identify compliance gaps, inconsistencies, and risks.

The system leverages Large Language Models (LLMs) and semantic similarity techniques to automate
compliance analysis and generate actionable insights.

## Features
- Supports PDF, DOCX, TXT, and Markdown documents
- Intelligent chunking for large documents (100+ pages)
- Regulatory requirement extraction using LLMs
- Semantic mapping between regulatory and internal policies
- Gap detection with severity and confidence scoring
- Structured JSON and human-readable reports

## Tech Stack
- Python
- OpenAI LLMs
- Embeddings + Cosine Similarity
- Modular Agent Architecture

## How to Run
```bash
pip install -r requirements.txt
python app/main.py --reg regulatory.txt --internal internal.txt
```

## Output
- compliance_report.json
- compliance_report.md

## Future Enhancements
- RAG integration
- Web UI
- Version comparison


python app/main.py \
  --regulatory sample_docs/regulatory_policy.txt \
  --internal sample_docs/internal_policy.txt