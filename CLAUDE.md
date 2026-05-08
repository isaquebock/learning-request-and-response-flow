# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a learning/reference repository containing a single technical document in Portuguese: `REQUEST_RESPONSE_FLOW.md`. It covers the complete HTTP request/response cycle — DNS resolution, TCP/TLS handshakes, HTTP anatomy, status codes, headers, cookies, caching, CORS, and HTTP version differences (1.1 / 2 / 3).

The target audience is a **frontend developer**. Explanations and examples should be framed around browser behavior, client-side concerns, and how these concepts affect frontend work (e.g., CORS errors, cache strategies for assets, cookie attributes relevant to XSS/CSRF, HTTP/2 multiplexing benefits for page load).

## Content Structure

The document is organized as a self-contained reference guide with ASCII diagrams illustrating each phase of the flow. Sections follow the chronological order of a real browser request:

1. URL parsing → DNS → TCP handshake → TLS handshake → HTTP request/response → browser rendering
2. Reference tables for HTTP methods, status codes, and headers
3. Deep-dives into Cookies/Sessions, HTTP versions, Cache, and CORS

## Working with This Repo

There are no build steps, dependencies, or test suites — the sole artifact is the markdown document. Edits should preserve the existing style: Portuguese prose, ASCII art diagrams, and markdown tables.
