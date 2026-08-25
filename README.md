# CleanFetch

> A security-focused web-fetching tool designed to safely retrieve and sanitize untrusted web content before it reaches an AI agent.

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue.svg)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Sandbox-2496ED.svg)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-See%20LICENSE-green.svg)](LICENSE)

---

## 📌 Overview

Modern AI agents frequently need to access information from the web.

However, webpages are **untrusted input**. A webpage can contain hidden text, prompt injections, encoded instructions, malicious URLs, or other content designed to manipulate an AI agent.

CleanFetch provides a security boundary between the **web** and the **AI agent**.

Instead of allowing an AI agent to directly consume raw webpage content, CleanFetch:

1. Receives a URL or search request.
2. Starts an isolated Docker sandbox.
3. Fetches the webpage inside the sandbox.
4. Parses the HTML.
5. Removes unwanted and potentially dangerous content.
6. Detects suspicious patterns and encoded payloads.
7. Sanitizes the resulting text.
8. Returns only the cleaned content to the host application.

```text
                 UNTRUSTED INTERNET
                         │
                         ▼
                ┌─────────────────┐
                │    Web Page     │
                │                 │
                │ Prompt Injection│
                │ Hidden Content  │
                │ Encoded Payloads│
                └────────┬────────┘
                         │
                         ▼
                ┌─────────────────┐
                │ Docker Sandbox  │
                │                 │
                │ Fetch           │
                │ Parse           │
                │ Sanitize        │
                └────────┬────────┘
                         │
                         ▼
                  Clean Content
                         │
                         ▼
                    AI Agent
