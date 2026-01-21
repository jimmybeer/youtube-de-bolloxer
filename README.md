# YouTube De-Bolloxer

## Project Overview
The **YouTube De-Bolloxer** is a project aimed at creating reusable AI prompts and skills to efficiently process YouTube videos. The primary goal is to extract useful, high-value information while stripping out unnecessary filler and "self-flagulating bollox."

## System Workflow

The system operates in two main phases:

### 1. Single Video Processing (Ingestion)
**Trigger:** A YouTube URL is passed to the system.
**Prompt Action:**
- Summarizes the video content, organized by technology and platform.
- Classifies information into:
  - **Fact/Technical:** Concrete, verifiable technical details.
  - **Opinion/Hint:** Best practices, heuristics, or subjective advice.
  - **AOB:** "Any Other Business" for ambiguous items.
- **Traceability:** All extracted information is timestamped and includes direct links back to the relevant section of the video.
- **Output:** A new markdown file is generated and saved in the `to-review/` folder.

### 2. Knowledge Consolidation (Review & Merge)
**Trigger:** Batch process (TBD).
**Prompt Action:**
- Scans all files in the `to-review/` folder.
- Reviews and validates the extracted content.
- Merges the insights into a **Master Markdown File**, creating a single source of truth for useful info.
- **Cleanup:** Moves the processed individual files from `to-review/` to the `archive/` folder.

## Directory Structure
- **`prompts/`**: specialized prompts/skills used by the system.
- **`to-review/`**: Staging area for newly processed video summaries.
- **`archive/`**: Storage for processed summary files after they have been merged.

## Roadmap & Future Goals
- **Automation:** Enable video processing triggers via external inputs such as a webpage, email, or text message.
- **Skill Conversion:** Formalize the reusable prompts into distinct Agents or Skills.
