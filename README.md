# Architecting Entity Consensus: The GEO Operating Model

Welcome to the repository for the Generative Engine Optimization (GEO) framework. This project outlines the transition from traditional SEO (focusing on vanity metrics like raw traffic) to a modern GEO operating model designed for the AI-first search landscape. 

Included in this repository is the complete strategic slide deck detailing the execution and technical infrastructure required to win in zero-click environments.

## 📊 The Context: The "Zero-Click" Crisis
This framework originated from a strategic pilot project developed during my tenure at Polestar. As traditional keyword rankings held steady but top-of-funnel organic traffic plateaued, it became clear that users were getting answers directly from AI overviews (like Google SGE and ChatGPT) without clicking through to the site. 

The objective of this project was not to "win traffic back," but to structure data so that our brand became the **Entity Source of Truth** that Large Language Models (LLMs) actively cite.

## 🧠 Core Philosophy: AI as an Operating Model
Most organizations treat AI simply as a technology deployment. However, true AI adoption requires a complete operating model redesign. To generate actual AI-driven revenue, this framework is built on four pillars:
* Embedding AI directly into daily workflows, rather than isolating it in dashboards.
* Funding and building robust data infrastructure before running experiments.
* Establishing data governance early in the process.
* Tying all AI and GEO outputs directly to revenue, margin, or cost metrics.

## 🛠️ The Tech Stack & Infrastructure
To execute this behavior change and operationalize AI into daily execution, the following tech stack was leveraged:
* **Data Layer:** Azure Databricks for housing and processing large datasets of search query logs and user behavior.
* **Automation:** Python and JavaScript scripts to automate the scraping of AI-generated answers (Perplexity, Google AI) to monitor brand citations.
* **Structuring:** Advanced JSON-LD/Schema.org to build a custom Knowledge Graph, enabling seamless LLM data extraction via Retrieval-Augmented Generation (RAG).
* **Measurement:** GA4 and Google Search Console (GSC) APIs integrated to track behavioral signals and funnel progression.

## 📈 Success Metrics: Moving Beyond Vanity
Raw traffic volume is increasingly becoming a vanity metric. This framework redefines success using the following KPIs:
* **Entity Consensus Score (AI Share of Voice):** The frequency at which the brand is cited as the primary source by LLMs for target commercial queries.
* **Organic Pipeline Velocity (Revenue Impact):** Tracking the conversion rate and funnel velocity of highly-qualified users who click through from AI citations.
* **Information Gain Index:** Measuring the injection of proprietary data into high-trust networks to force LLM training weight updates.

## 📂 Repository Contents
* `GEO_Operating_Model_Presentation.pdf` - The full strategic presentation slide deck.
* `scripts/` - Directory for Python automation scripts used for AI answer scraping and query intent clustering.
* `schema/` - Examples of advanced JSON-LD Knowledge Graph structuring.

---
*Built by Vaibhav Vesmaker | Bridging Data Science and Search Strategy*
