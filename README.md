# 🌿 Paperless Office System

> **Reduce paper. Save trees. Work digitally.**

The **Paperless Office System** is a modern, privacy-focused, web-based digital document management workspace designed to help offices, small businesses, and individuals eliminate paper waste, organize digital records, and track their positive environmental impact in real time.

![Paperless Office System Banner](https://img.shields.io/badge/Eco--Friendly-100%25-green.svg)
![Client Side Only](https://img.shields.io/badge/Privacy-100%25%20Client--Side-blue.svg)
![License](https://img.shields.io/badge/License-MIT-emerald.svg)

---

## ✨ Features

- 🌳 **Real-Time Eco-Impact Tracker**: Live counter displaying documents saved, estimated paper sheets saved, trees preserved, and CO₂ offset.
- 📁 **Complete Document Management**: Organize invoices, contracts, receipts, reports, notes, and personal documents with titles, categories, and tags.
- 📎 **Drag-and-Drop File Attachments**: Attach images, PDFs, and text files (up to 5 MB per file) directly to document records stored locally in your browser.
- 🔍 **Instant Search & Multi-Filter**: Filter by categories, tags, or search across document names and notes instantly.
- 📌 **Pinning, Sorting & View Modes**: Pin important documents to the top, sort by date, title, or file size, and switch between Grid and List views.
- 🖼️ **Interactive Document Preview**: View documents, read notes, and preview attached images or download files directly from modal overlays.
- 📦 **Data Backup & Restore**: Export all office data to JSON backups and restore them seamlessly anytime.
- 🌓 **Dark & Light Themes**: Built-in eco-friendly dark and light UI themes with instant persistence.
- 🔒 **100% Client-Side Privacy**: All data is stored in your browser's `localStorage`. No external server, no data tracking, zero third-party transmission.

---

## 🛠️ Technology Stack

- **HTML5**: Semantic markup with responsive design.
- **CSS3 (Vanilla CSS)**: Design tokens, glassmorphic UI cards, flexbox/grid layouts, micro-animations, and full dark/light theme support.
- **JavaScript (ES6+)**: Pure client-side logic using Web Storage (`localStorage`) and File API (`FileReader` Base64 encoding).
- **Google Fonts**: Plus Jakarta Sans for crisp, modern typography.

---

## 🚀 Quick Start & Usage

### 1. Running the Application

Simply open [`index.html`](index.html) or [`h1.html`](h1.html) in any modern web browser. No server setup, database configuration, or build steps required!

```bash
# Option 1: Open in default browser (Windows)
start index.html

# Option 2: Run local web server (optional)
npx serve .
```

### 2. Digitizing Your First Document

1. Fill out the **Document Title** (e.g., *Q3 Financial Audit Report*).
2. Select a **Category** (e.g., *Report*, *Invoice*, *Contract*).
3. Add **Tags** separated by commas (e.g., *audit, 2026, finance*).
4. Enter document notes or text content.
5. (Optional) Drag and drop an attached file (image, PDF, or text up to 5 MB) into the upload area.
6. Click **🌱 Save & Digitize**.

> **Note:** On first launch, the workspace is pre-populated with three sample eco-documents so you can explore filtering, pinning, and impact tracking right away.

---

## 🧮 Environmental Impact Math

The environmental metrics are computed based on standard ecological conservation data:

- **1 Digitized Document Record** ≈ **4 Paper Sheets Saved** (on average).
- **8,333 Paper Sheets Saved** = **1 Full Tree Preserved**.
- **1 Paper Sheet** = **~5 grams (0.005 kg) of CO₂ avoided** during paper production and processing.

---

## 🔒 Privacy & Security

Your privacy is built directly into the system architecture:
- **Zero Server Infrastructure**: All files and notes remain on your local device.
- **LocalStorage Storage**: Data stays strictly inside your browser profile.
- **Data Portability**: You can export your dataset as JSON at any time using the **Export** button.

Read our full [`PRIVACY_POLICY.md`](PRIVACY_POLICY.md) or visit [`privacy.html`](privacy.html) for detailed information.

---

## 📂 Project Structure

```text
Paperless Office System/
├── index.html          # Main application interface & dashboard
├── h1.html             # Legacy entry point (redirects to index.html)
├── style.css           # Eco glassmorphism design system & styles
├── script.js           # Core client-side application logic & state
├── privacy.html        # Web page version of the Privacy Policy
├── PRIVACY_POLICY.md   # Markdown version of Privacy Policy
├── PRD.md              # Product Requirements Document
├── TRD.md              # Technical Requirements Document
├── implementation_plan.md # Architecture & implementation plan
├── walkthrough.md      # Feature walkthrough & verification notes
└── README.md           # Project documentation & guide
```

---

## 📄 License

This project is licensed under the **MIT License**. Free to use, modify, and distribute for personal or commercial eco-initiatives.

---

*Together, let's reduce paper waste and protect our forests! 🌿*
