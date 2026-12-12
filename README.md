<div align="center">

# 📊 Customer Feedback Sentiment Analyzer
**Automated E-Commerce Product Review Summarization, Sentiment Classification & Actionable Insights with Langflow**

![Langflow](https://img.shields.io/badge/Langflow-v1.13.4-6E40C9?style=for-the-badge&logo=langchain&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Google_Gemini-3.5_&_3.6_Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Status](https://img.shields.io/badge/Capstone_Project-Completed-2EA44F?style=for-the-badge)

</div>

---

## 📌 Overview

**Customer Feedback Sentiment Analyzer** adalah alur kerja (*workflow*) berbasis AI yang dibangun menggunakan **Langflow** untuk mengotomatisasi analisis ulasan pelanggan pada platform e-commerce. Proyek ini dirancang untuk membantu tim produk, manajer, dan *customer experience* dalam memahami ribuan ulasan produk laptop secara cepat—mulai dari merangkum opini pelanggan, mengklasifikasikan polaritas sentimen, hingga menghasilkan rekomendasi bisnis (*action items*) yang siap ditindaklanjuti.

---

## 🏗️ System Architecture (Prompt Chaining Workflow)

Alur sistem ini menerapkan metode **Two-Stage Prompt Chaining** yang membagi proses analisis menjadi dua tahap terstruktur:

```text
┌───────────────────┐     ┌───────────────────────┐     ┌───────────────────────────────┐
│     Read File     │────▶│   Prompt Template 1   │────▶│        Language Model 1       │
│  (CSV Reviews)    │     │  (Summary & Sentiment)│     │   (gemini-3.5-flash-lite)     │
└───────────────────┘     └───────────────────────┘     └───────────────┬───────────────┘
                                                                        │
┌───────────────────┐     ┌───────────────────────┐     ┌───────────────▼───────────────┐
│    Chat Output    │◀────│   Language Model 2    │◀────│       Prompt Template 2       │
│  (Final Insights) │     │  (gemini-3.6-flash)   │     │ (Business Action Items)       │
└───────────────────┘     └───────────────────────┘     └───────────────────────────────┘
