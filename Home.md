# Welcome to the OpenLearn Wiki

**OpenLearn** is a local-first macOS AI study companion built natively with SwiftUI and a **Bring Your Own Key (BYOK)** architecture. 

This wiki covers everything you need to build OpenLearn from source, set up your Gemini API key, and troubleshoot common beta issues.

---

## Navigation

* **Getting Started & Build Guide** — Requirements, cloning the repo, and configuring Xcode Sandbox permissions.
* **API Key Setup (BYOK)** — How to generate a free Google Gemini API key and connect it locally.
* **Troubleshooting & Known Beta Issues** — Fixes for common Xcode errors (`DerivedData` executable missing, duplicate struct cleanup, and network sandbox blocks).
* **Roadmap & Upcoming Features** — What is working in `v1.0-beta` / `v1.1-beta` and what is coming next (PDF/PPT uploads, Study Sets, and Math/Graphing).

---

## Quick Status Overview

| Module | Status | Notes |
| :--- | :--- | :--- |
| **Onboarding & BYOK Storage** | Working | Stores profile & key locally via `@AppStorage` |
| **AI Chatbot (Gemini)** | Working | Uses `gemini-1.5-flash` via personal API key |
| **Study Sets** | In Progress | Placeholder UI present; local storage logic coming soon |
| **Math & Graphing** | Planned | Interactive equation & slope-intercept workspace |
| **PDF / PPT Study Uploads** | Planned | Core vision for future beta releases |

---

## Need Help or Found a Bug?

Head over to the **Discussions** tab to ask setup questions or share ideas, or open an **Issue** if you run into a compiler bug while testing!