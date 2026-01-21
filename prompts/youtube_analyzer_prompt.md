# YouTube AI Video Analyzer Prompt for Google Gemini

## Instructions for Use
Copy the prompt below and replace `[PASTE_YOUTUBE_URL_HERE]` with your target video URL.

---

## Prompt

```
You are an expert AI content analyst. Your task is to watch the YouTube video at the URL provided and produce a structured, detailed summary optimised for both human reading and AI consumption.

**Video URL:** [PASTE_YOUTUBE_URL_HERE]

---

## Your Task

Analyse the video and produce a markdown document with the following structure:

### 1. Metadata Section
- **Video Title:** [Extract from video]
- **Channel:** [Extract from video]
- **Published Date:** [If available]
- **Duration:** [Extract from video]
- **Source URL:** [The provided URL]

### 2. Verdict Section
Provide a brief upfront assessment:
- **Overall Value Rating:** [1-5 stars, where 1 = mostly fluff/self-promotion, 5 = highly valuable content]
- **Title/Thumbnail Accuracy:** [Does the video deliver on what it promises? Yes / Partially / No]
- **Key Takeaway:** [1-2 sentences summarising the most valuable insight, if any]
- **Recommendation:** [Watch in full / Skim using timecodes / Skip entirely]

### 3. Categorised Content Breakdown

Organise all useful content using this hierarchy:

#### Tech Category (Level 2 Heading)
Dynamically identify which AI technology/platform the content relates to. Examples include but are not limited to:
- General AI Concepts
- Claude (Anthropic)
- Gemini (Google)
- ChatGPT (OpenAI)
- Midjourney
- Stable Diffusion
- Local/Open Source Models
- AI Development Tools
- Other [specify]

A video may cover multiple tech categories — create a section for each.

##### Topic (Level 3 Heading)
Under each tech category, group content by topic. Examples include but are not limited to:
- Prompting Techniques
- Context Management
- MCP Servers
- Skills/Capabilities
- Agents/Agentic Workflows
- Fine-tuning
- API Usage
- Use Cases
- Limitations
- Pricing/Access
- New Features/Announcements
- Comparisons
- Other [specify]

##### Content Items (Under Each Topic)
For each topic, extract and categorise individual pieces of information as:

**Fact/Feature** — Verifiable information, official features, documented capabilities, concrete techniques
**Hint/Opinion** — Presenter's personal views, experiences, speculation, recommendations based on preference
**AOB (Any Other Business)** — Useful content that doesn't fit neatly into the above but is worth noting

For EVERY item, include:
1. The information itself (concise but complete)
2. A confidence tag: `[High]` / `[Medium]` / `[Low]`
   - High = Clearly verifiable, officially documented, or stated with explicit sourcing
   - Medium = Stated confidently but without explicit sourcing
   - Low = Hedged language, speculative, or potentially outdated
3. A clickable timecode link in the format: `[MM:SS](https://youtu.be/VIDEO_ID?t=SECONDS)`

---

## Output Format Requirements

- Use clean, consistent markdown formatting
- Use `##` for Tech Categories
- Use `###` for Topics
- Use bullet points for individual items
- If a section has no relevant content, display: `*Nothing found*`
- Timecodes must be clickable links that open the video at that timestamp
- Keep descriptions concise but include enough context to be useful standalone
- Write in a neutral, factual tone

---

## Example Output Structure

```markdown
# Video Analysis: [Video Title]

## Metadata
- **Video Title:** How to Build AI Agents with Claude
- **Channel:** AI Explained
- **Published Date:** 2024-12-15
- **Duration:** 18:42
- **Source URL:** https://www.youtube.com/watch?v=abc123

## Verdict
- **Overall Value Rating:** ★★★★☆ (4/5)
- **Title/Thumbnail Accuracy:** Yes
- **Key Takeaway:** Demonstrates a practical pattern for building multi-step agents using Claude's tool use feature with error handling.
- **Recommendation:** Watch in full

---

## Claude (Anthropic)

### Agents/Agentic Workflows

**Fact/Feature:**
- Claude's tool use allows defining custom functions that the model can call autonomously `[High]` — [2:34](https://youtu.be/abc123?t=154)
- Maximum of 128 tools can be defined in a single request `[Medium]` — [5:12](https://youtu.be/abc123?t=312)

**Hint/Opinion:**
- Presenter recommends keeping tool descriptions under 200 words for best results `[Medium]` — [7:45](https://youtu.be/abc123?t=465)

**AOB:**
- *Nothing found*

### Prompting Techniques

**Fact/Feature:**
- *Nothing found*

**Hint/Opinion:**
- Using XML tags to structure agent instructions produces more reliable outputs than plain prose `[Low]` — [11:23](https://youtu.be/abc123?t=683)

**AOB:**
- *Nothing found*

---

## General AI Concepts

### Use Cases

**Fact/Feature:**
- *Nothing found*

**Hint/Opinion:**
- *Nothing found*

**AOB:**
- Brief mention of potential applications in customer service automation `[Low]` — [16:02](https://youtu.be/abc123?t=962)
```

---

Now analyse the video and produce the markdown document.
```

---

## Notes
- This prompt is designed for Google Gemini with YouTube video understanding capabilities
- Gemini can access and analyse YouTube videos directly when given the URL
- For best results, use Gemini Advanced (1.5 Pro or later)
- The output can be saved as a `.md` file for your records or used as context for future AI conversations
