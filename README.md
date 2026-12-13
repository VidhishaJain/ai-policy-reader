# AI Policy Reader

Status: in progress (started December 2026)

A Python project that reads AI policy documents from four countries, asks each one the same set of questions, and lays the answers side by side in one table, so you can see where the countries agree, differ or say nothing.

## Planned approach

- Documents: official AI policy texts from the EU, India, the UK and Singapore
- Questions: the same five for every document, for example how risk is defined and whether the rules are binding
- Rules for the AI: answer only from the document, say "Not addressed" when a document is silent, and point to where each answer came from
- Output: one comparison table

Built with Python, Jupyter and the Gemini API. Part of a series: AI Law Explainer, then AI Policy Reader, then a test of how far the reader's answers can be trusted.
