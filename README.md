# Narrative Consistency Verification System
**Team GENESISKDSH2026 | KDSH 2026 Track A**

## Overview

We built an AI system to verify whether character backstories are consistent with their portrayal in full-length novels (100k+ words). The challenge was detecting logical contradictions across long narratives - something humans struggle with too!

Our approach combines character-aware context extraction, semantic retrieval, and Natural Language Inference to achieve this.

## The Challenge

Given:
- A complete novel (e.g., "The Count of Monte Cristo")
- A character backstory claim (e.g., "Edmond always valued loyalty above all")

Task: Determine if the claim is **consistent** or **contradictory** with the novel.

Why it's hard:
- Novels are too long for standard NLI models (100k words >> 512 token limit)
- Surface similarity ≠ logical consistency
- Evidence is scattered across chapters

## Our Solution

### 4-Stage Pipeline

**Stage 1: Character Context Extraction**
- Use spaCy to identify all character mentions
- Extract windowed contexts (±2 sentences) around each mention
- Creates a searchable character-specific database (~150-400 contexts per character)

**Stage 2: Evidence Retrieval**
- Embed backstory claim using sentence-transformers
- Semantic search to find top-10 most relevant contexts
- Reduces 100k words → 10 targeted evidence chunks

**Stage 3: NLI Scoring**
- Use CrossEncoder (nli-deberta-v3-small) to score each evidence chunk
- Three-way classification: Entailment, Neutral, Contradiction
- Hybrid aggregation: `mean(entailment) - mean(contradiction) + 0.5 * mean(neutral)`

**Stage 4: Threshold Optimization**
- Calibrate decision threshold on training set
- Apply to test set for final predictions

### Key Technical Decisions

**Why hybrid aggregation?**  
After testing multiple formulas, this balanced approach gave best class separation between consistent vs contradictory backstories.

**Why windowed contexts?**  
Preserves narrative flow (causality, temporal relationships) that gets lost in random chunking.

**Why Pathway?**  
Track A requirement. We used Pathway for data ingestion - production deployment on Linux would leverage its full streaming capabilities. Current implementation works on Windows with documented limitations.

## Installation

```bash
# Create environment
conda create -n kdsh python=3.10
conda activate kdsh

# Install dependencies
pip install -r requirements.txt

# Download spaCy model
python -m spacy download en_core_web_sm
