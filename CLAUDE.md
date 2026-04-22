# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static HTML educational resource — 37 self-contained interactive modules for AI architects. There is no build system, package manager, or test infrastructure. All files open directly in a browser.

## Viewing

Open any `.html` file directly in a browser. The entry point is `ai_architects_roadmap.html`, which links to all 37 topic modules.

## Architecture

**Hub-and-spoke navigation model:**
- `ai_architects_roadmap.html` — central hub organizing all 37 topics into 6 pillars with depth indicators (core / deep / edge)
- Each topic file is fully self-contained (embedded CSS + JavaScript, no external dependencies)

**The 6 pillars:**
1. **Foundations** — linear algebra, probability/stats, calculus, information theory, numerical computing, complexity theory
2. **Model Knowledge** — neural networks, transformers, LLM internals, fine-tuning/RLHF, multimodal, emerging architectures
3. **Systems Design** — ML serving/inference, cloud/GPU infra, MLOps/CI-CD, distributed training, RAG/vector search, agents/orchestration
4. **Data Engineering** — pipelines, feature engineering, data quality, storage formats, synthetic data, evaluation datasets
5. **Product & Strategy** — use case scoping, prompt engineering, evals/metrics, cost optimization, stakeholder comms, AI roadmapping
6. **Safety & Ethics** — bias/fairness, privacy/security, AI alignment, regulatory landscape, model auditing, long-horizon risks

## Module Structure

Each HTML file follows the same pattern:
- **Embedded CSS** in `<style>` block — dark mode via `@media (prefers-color-scheme: dark)`, CSS Grid layout
- **Embedded JavaScript** for interactive visualizations (SVG-based charts, sliders, live calculations)
- **Tabs/buttons** for navigating sections within a topic
- **Insight boxes** for production gotchas and key takeaways
- **Python code examples** with inline syntax highlighting (color-coded keywords via `<span>` tags)

## Conventions

- Color scheme: dark navy background (`#0f172a`), accent blue (`#3b82f6`), green highlights for "core" depth, yellow for "deep", orange for "edge"
- Code examples target Python (ML/AI focus) — syntax-highlighted without external libraries
- All interactivity is vanilla JS — no frameworks, no imports
- Links from content to Claude for deeper explanation use the pattern `href="https://claude.ai/..."`
