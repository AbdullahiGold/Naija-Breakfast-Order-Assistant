[README (10).md](https://github.com/user-attachments/files/31236811/README.10.md)
# Naija Breakfast Order Assistant

> A single-file, dependency-free chat ordering assistant for a Nigerian breakfast spot — pure vanilla JS, no backend.

A self-contained conversational ordering UI, built to demo a full order flow — menu browsing, item + quantity matching from natural text, pickup/delivery time collection, order confirmation — entirely client-side.

## What it does

The assistant runs as a simple chat window. A customer can:
- Type `menu` to see the full categorized menu with prices (in ₦)
- Type free-form text like `2 fried eggs and a boiled yam` — the parser matches item keywords and quantities (numeric or written out) directly from the sentence
- Say `that's all` / `done` to move to time and name collection
- Confirm or edit the order before it's finalized
- Say `restart` at any point to start over

All matching, state management, and the running order summary panel are handled with plain JavaScript — no frameworks, no build step, no server.

**Why I built it:** as a proof-of-concept for a lightweight, embeddable ordering assistant that a small food business could drop into a webpage without any backend infrastructure — a natural companion piece to the n8n workflows in this portfolio, which handle the automation side (alerts, logging, notifications) for the same kind of small-business use case.

## Try it

**Live demo:** https://abdullahigold.github.io/naija-breakfast-order-assistant/

Or just open [`index.html`](index.html) directly in a browser — no installation, no dependencies, no build process.

## Stack

- Vanilla HTML/CSS/JS (single file)
- Google Fonts (Playfair Display, Inter) loaded via CDN

---

Suggested repo topics: `chatbot, vanilla-javascript, order-management, no-framework, single-file-app, ui-demo, nigerian-food`
