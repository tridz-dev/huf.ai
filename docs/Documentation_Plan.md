# Documentation Gap Analysis & Planning List
*Last Updated: YYYY-MM-DD (Date of execution)*

This document compiles features and architectural decisions observed in recent merges, that require corresponding documentation (Next.js/MDX within `@huf.ai`). This list is structured to allow for small, manageable documentation updates.

## 🎯 I. Agent API Features (Target Location: e.g., `/docs/agent-api/`)
The following features were identified and documented in source code/API docs but require dedicated user guides or explicit endpoint definitions in the main Next.js site.

1.  **Guest Access Implementation:**
    *   **Gap:** Needs clear consumer guide on enabling, usage flow (via `huf.ai.agent_integration.run_agent_sync`), and detailed security warnings for clients implementing this externally.
2.  **Structured Outputs / JSON Mode Enforcement:**
    *   **Gap:** Develop a comprehensive tutorial demonstrating how to pass the full JSON schema payload. Must include example code snippets for multiple common languages (Python, JS).

## 🧠 II. Knowledge System (`KnowledgeBackend`) Features (Target Location: e.g., `/docs/knowledge-system/`)
The core architecture introduces advanced patterns that need explicit documentation for developers implementing or integrating with the system.

1.  **SQLite FTS5 as Primary Index:**
    *   **Gap:** Requires a "How it works" guide explaining why FTS5 is used, how sources are siloed (per file), and the limitations compared to vector stores (Hybrid Search preview).
2.  **Knowledge Modes (Optional vs Mandatory):**
    *   **Gap:** Write usage examples distinguishing when an Agent should use (or not use) knowledge tools based on its intent/prompt structure, covering token budget considerations for mandatory modes.
3.  **Ingestion Pipeline Lifecycle:**
    *   **Gap:** Detailed flow chart and guide covering the background job status transitions: `Pending` -> `Indexing` -> `Error`. How to manually trigger/retry index runs, and how Redis locking works under the hood (for debugging/advanced usage).

## ✨ III. User View / Landing Page Discoveries (Target Location: `huf-landing`)
Based on recent file changes observed in `huf-landing`, these areas might need dedicated quick-start guides or conceptual pages.

1.  **General Product Onboarding Flow:** Requires a high-level overview page that ties together API features and Knowledge System capabilities for new users accessing the public site.

---
*This list consolidates findings and transitions discovered technical knowledge into actionable documentation items.*