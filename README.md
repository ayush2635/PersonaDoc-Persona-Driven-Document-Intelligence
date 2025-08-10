# PersonaDoc: Persona‑Driven Document Intelligence

A compact, CPU‑only system that analyzes PDFs and extracts the most relevant sections for a given persona and job-to-be-done. This README consolidates the approach explanation and execution instructions into one GitHub-friendly document.

## Table of Contents
- [Overview](#overview)
- [Core Architecture](#core-architecture)
  - [Enhanced PDF Processing](#enhanced-pdf-processing)
  - [Semantic Analysis Engine](#semantic-analysis-engine)
  - [Multi-Factor Relevance Scoring](#multi-factor-relevance-scoring)
  - [Intelligent Content Extraction](#intelligent-content-extraction)
- [Optimization Strategies](#optimization-strategies)
- [Evaluation-Focused Design](#evaluation-focused-design)
- [Key Innovation](#key-innovation)
- [Prerequisites](#prerequisites)
- [Prepare Your Input](#prepare-your-input)
- [Run the Solution](#run-the-solution)
- [Output & Results](#output--results)

---

## Overview
PersonaDoc implements a multi-layered, persona-driven document intelligence pipeline that extracts and ranks document sections based on specific job requirements. It combines efficient NLP techniques with targeted semantic analysis to deliver strong relevance while staying lightweight for fast, constrained deployments.

---

## Core Architecture

### Enhanced PDF Processing
Font- and structure-aware section detection using multiple signals:
- Font size analysis to distinguish headers vs. content
- Regex-based pattern matching for section titles
- Content quality checks to filter generic intros
- Actionable keyword detection to prioritize practical content

### Semantic Analysis Engine
A lightweight analyzer that blends:
- spaCy-based NLP (entities, sentence segmentation, linguistics)
- Lightweight embeddings via spaCy vectors (no heavy transformers)
- Job-specific pattern matching (e.g., "4 days", "group of 10")

### Multi-Factor Relevance Scoring
Weighted scoring to rank sections:
- Exact Job Match (35%): Direct matches to job requirements
- Critical Keywords (25%): Persona-specific essential terms
- Semantic Similarity (20%): Context via embeddings
- Actionable Content (10%): Practical, implementable info
- Section Quality (10%): Structure and completeness

### Intelligent Content Extraction
Sentence-level correlation scoring:
- Sentence segmentation with spaCy
- Per-sentence scoring vs. job requirements
- Generic content avoidance (e.g., introduction/overview)
- Quality thresholds to retain meaningful excerpts

---

## Optimization Strategies

### Performance
- Lightweight deps only; avoids heavy ML libs (scikit-learn, transformers)
- CPU-only execution using spaCy word vectors
- Offline/cached local models to minimize downloads

### Accuracy
- Job-specific boosting: +50% for exact requirement matches
- Audience targeting: penalties for persona mismatches
- Minimum content-quality thresholds
- Duplicate detection to avoid redundant sections

---

## Evaluation-Focused Design
Built to prioritize Section Relevance (60 pts) and Sub-section Relevance (40 pts):
- Importance-ranked output lists most relevant content first
- Precise line-level subsection extraction
- Timestamps support processing time evaluation
- Strict JSON formatting for submission compliance

---

## Key Innovation
A pragmatic balance of efficiency and semantic understanding: traditional NLP + targeted semantic scoring achieves competitive accuracy without large models or GPUs.

---

## Prerequisites
- Docker Desktop installed and running
- 8 GB RAM minimum (16 GB recommended)
- ~2 GB free disk space
- Your PDF documents to analyze

Quick check:
```bash
docker --version
```
You should see a version string (e.g., Docker version 20.10.x).

---

## Prepare Your Input
Organize files like this:
```
project-root/
├─ input/
│  ├─ pdf/                  ← Put ALL your PDF files here
│  └─ challenge_config.json ← Configuration file (see below)
└─ (other project files...)
```

Create `input/challenge_config.json`:
```json
{
  "challenge_info": {
  "challenge_id": "personadoc_XXX",
    "test_case_name": "your_test_case_name",
    "description": "Brief description of your test case"
  },
  "documents": [
    { "filename": "your_first_document.pdf", "title": "First Document Title" },
    { "filename": "your_second_document.pdf", "title": "Second Document Title" }
  ],
  "persona": { "role": "Travel Planner" },
  "job_to_be_done": { "task": "Plan a trip of 4 days for a group of 10 college friends." }
}
```
Notes:
- filename must exactly match files in `input/pdf/` (case-sensitive)
- title is a human-friendly label

Alternative example:
```json
{
  "challenge_info": {
  "challenge_id": "personadoc_003",
  "test_case_name": "business_analysis_demo",
    "description": "Market Research Analysis"
  },
  "documents": [
    { "filename": "Market_Report_2024.pdf", "title": "Annual Market Report" },
    { "filename": "Competitor_Analysis.pdf", "title": "Competitor Analysis" },
    { "filename": "Customer_Survey.pdf", "title": "Customer Survey Results" }
  ],
  "persona": { "role": "Business Analyst" },
  "job_to_be_done": {
    "task": "Analyze market trends and provide recommendations for product launch strategy."
  }
}
```

---

## Run the Solution
Open a terminal in the project root.

Build the image (amd64 for portability):
```bash
docker build --platform linux/amd64 -t personadoc:latest .
```

Check image size (optional):
```bash
docker images personadoc:latest
```

Run the analysis:

- macOS/Linux
```bash
docker run --rm --platform linux/amd64 \
  -v "$(pwd)/input:/app/input" \
  -v "$(pwd)/output:/app/output" \
  --network none \
  personadoc:latest
```

- Windows PowerShell
```powershell
docker run --rm --platform linux/amd64 \
  -v ${PWD}/input:/app/input \
  -v ${PWD}/output:/app/output \
  --network none \
  personadoc:latest
```

- Windows Command Prompt (cmd)
```cmd
docker run --rm --platform linux/amd64 -v %cd%/input:/app/input -v %cd%/output:/app/output --network none personadoc:latest
```

Verify inputs (optional):
- macOS/Linux
```bash
ls input/pdf/
cat input/challenge_config.json
```
- Windows PowerShell
```powershell
ls input/pdf
Get-Content input/challenge_config.json
```
- Windows Command Prompt (cmd)
```cmd
dir input\pdf
type input\challenge_config.json
```

Expected console output (example):
```
🚀 Starting Document Intelligence Pipeline
✅ Models loaded in 3.2s
📄 Processing PDFs...
📊 Target Output Ranking:
💾 Generating target output...
✅ Results saved to /app/output/results.json
```

---

## Output & Results
Results are written to `output/results.json`:
```json
{
  "metadata": {
    "input_documents": ["doc1.pdf", "doc2.pdf"],
    "persona": "Travel Planner",
    "job_to_be_done": "Plan a trip...",
    "processing_timestamp": "2025-01-27T22:30:45.123456"
  },
  "extracted_sections": [
    {
      "document": "document1.pdf",
      "section_title": "Planning Multi-Day Group Itineraries",
      "importance_rank": 1,
      "page_number": 3
    }
  ],
  "subsection_analysis": [
    {
      "document": "document1.pdf",
      "refined_text": "Specific advice for your task...",
      "page_number": 3
    }
  ]
}
```

---

If you run into issues, confirm Docker is running, double-check file names in `input/pdf/`, and ensure the config matches your PDFs and persona/task.
