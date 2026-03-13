# DDR Report Generator

AI-powered system that converts raw building inspection PDFs and thermal reports into structured, client-ready Detailed Diagnostic Reports (DDR).

## What it does
- Accepts Inspection Report PDF + Thermal Report PDF
- Extracts text and images from both documents client-side (PDF.js)
- Sends both to Claude AI for intelligent analysis
- Generates a 7-section DDR with images placed under the correct area observations
- Shows "Image Not Available" only when a document references an image that couldn't be extracted

## How to run
Just open `index.html` in any browser. No installation, no dependencies.

## Tech Stack
- Vanilla HTML / CSS / JavaScript
- PDF.js for client-side PDF image extraction
- Anthropic Claude API (claude-sonnet-4) for document analysis

## Files
- `index.html` — the main application
- `DDR_Technical_Documentation.pdf` — full architecture and design document
