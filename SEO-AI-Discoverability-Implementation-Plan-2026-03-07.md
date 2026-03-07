# SEO, Indexing, and AI Discoverability Plan (Saved 2026-03-07)

Improve **search visibility, indexing, and AI discoverability** for optimallearning.org.

Do NOT redesign the site or change its academic tone.
Focus on technical SEO, semantic clarity, structured data, and LLM-friendly content formatting.

Goal: make the site easy for

- search engines
- AI assistants (ChatGPT, Claude, Perplexity, Gemini)
- research crawlers
- knowledge graph systems

to crawl, understand, and cite.

Avoid marketing language or SEO spam. Maintain the credibility of an academic research site.

---

## SECTION 1 - METADATA

Ensure every page includes:

- title tag
- meta description
- canonical URL
- Open Graph metadata
- Twitter card metadata

Titles and descriptions must clearly reflect the topic of the page.

Important topic entities include:

- learning science
- spaced practice
- memory models
- educational data mining
- adaptive learning
- cognitive modeling
- MoFaCTS

Ensure the title, H1, and description align closely.

---

## SECTION 2 - STRUCTURED DATA

Add JSON-LD structured data to key pages.

Use appropriate Schema.org types such as:

- Organization
- Person
- ScholarlyArticle
- SoftwareSourceCode
- Dataset
- WebPage
- BreadcrumbList

Include structured entities for:

- Optimal Learning research project
- Philip Pavlik
- research publications
- MoFaCTS software
- datasets and experiments

Structured data must match visible page content.

---

## SECTION 3 - CRAWLABILITY

Create and maintain:

- XML sitemap
- robots.txt

Requirements:

- include research pages
- include publications
- include software pages
- include dataset pages if present

Ensure the sitemap updates automatically.

Confirm that crawlers are not blocked unnecessarily.

---

## SECTION 4 - SEMANTIC HTML

Improve semantic page structure using proper HTML elements.

Use:

- header
- nav
- main
- article
- section
- aside
- footer

Maintain proper heading hierarchy:

- H1
- H2
- H3

Avoid skipping levels.

Ensure sections clearly communicate topic structure.

---

## SECTION 5 - INTERNAL LINKING

Strengthen internal linking between related research content.

Examples:

- research papers -> related projects
- projects -> software tools
- software -> publications
- datasets -> research papers

Use descriptive anchor text.

Avoid generic anchors such as "click here".

---

## SECTION 6 - LLM-FRIENDLY CONTENT STRUCTURE

Structure important pages so AI systems can easily extract information.

Use clear sections such as:

- Overview
- Key Idea
- Explanation
- Evidence
- Related Publications
- References

Use short paragraphs and descriptive headings.

Avoid burying important explanations inside images or scripts.

---

## SECTION 7 - ENTITY CLARITY

Make entities explicit and consistent.

Clearly identify:

- researchers
- institutions
- projects
- software tools
- datasets

Use consistent naming across pages.

Example:

- MoFaCTS
- Mobile Fact and Concept Training System

This helps AI systems build knowledge graphs.

---

## SECTION 8 - PERFORMANCE

Maintain strong crawl efficiency.

Requirements:

- minimize JavaScript for core content
- ensure main content is server rendered
- keep page size reasonable
- preserve strong Core Web Vitals

Avoid hiding important content behind scripts.

---

## SECTION 9 - AI CRAWLER COMPATIBILITY

Ensure robots.txt allows major AI retrieval crawlers including:

- GPTBot
- ChatGPT-User
- PerplexityBot
- ClaudeBot
- Googlebot

Do not block these crawlers unless necessary.

---

## SECTION 10 - LLM CITATION PAGES

Create canonical "explanation pages" for key concepts that AI systems may quote.

Example URLs:

- /spaced-practice
- /memory-models
- /educational-data-mining
- /mofacts
- /adaptive-learning

Each page should follow this structure:

Title: Concept name

Definition
A concise 2-3 sentence definition.

Overview
Short explanation of the concept.

Detailed explanation
Clear paragraphs explaining the idea.

Example or application
How the concept is used in learning science.

Research connections
Links to relevant papers or experiments.

Related concepts
Links to other explanation pages.

References
Citations to relevant publications.

The writing should be clear, factual, and authoritative.

---

## SECTION 11 - AI MANIFEST FILES

Create AI-readable guidance files in the site root.

Files:

- /llms.txt
- /ai.txt

Purpose: help AI systems identify authoritative content.

These files should include:

- a short description of the site
- major research topics
- key authoritative pages
- explanation pages
- research publications
- software tools
- datasets

Example structure:

Site: OptimalLearning.org
Description: Research on learning science, memory models, and adaptive learning systems.

Key topics:

- spaced practice
- memory models
- adaptive learning
- educational data mining
- cognitive modeling

Authoritative pages:

- /spaced-practice
- /memory-models
- /mofacts
- /adaptive-learning

Publications:

- links to research pages

Software:

- /mofacts

Datasets:

- dataset pages if present

---

## SECTION 12 - DELIVERABLES

Implement:

- metadata improvements
- JSON-LD structured data
- XML sitemap
- robots.txt
- semantic HTML improvements
- internal linking improvements
- LLM-friendly explanation pages
- AI manifest files (llms.txt and ai.txt)

Provide a brief summary of changes.

---

## ACCEPTANCE CRITERIA

The site should:

- be easily crawlable by search engines
- expose structured data for key entities
- clearly describe research topics
- allow AI systems to extract information easily
- provide machine-readable guidance to AI systems
- remain visually unchanged
