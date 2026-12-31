<p align="center">
  <img src="assets/banner.svg" alt="Awesome Workplace and SaaS Search — Curated Enterprise Search &amp; RAG Platforms" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔍 Awesome Workplace & SaaS Search

## 🚀 Top Enterprise Search, Workplace AI & Self-Hosted Knowledge Platforms

**Curated List of Commercial SaaS Products & Open-Source GitHub Projects**  
*Focused on Enterprise Search, Permission-Aware RAG, Hybrid Vector Retrieval & Self-Hosted Knowledge Platforms*  
**Last updated: March 2026**

This repository tracks the leading **commercial SaaS platforms** and **open-source projects** for **Workplace & Enterprise Search**. These tools index and search across company applications—docs, chat, tickets, code, email, and CRM—respecting granular source-system permissions, and increasingly offer AI-powered answers and agents grounded in internal company knowledge [citation:2].

**Notable SaaS leaders** include Notion AI, Elastic Workplace Search, Glean, Algolia, Coveo, Guru, Sinequa, GoSearch, Slite, and Dashworks.

**Open-source emphasis**: This category has a **strong open-source presence at the search-backbone and RAG layers**. **Onyx** (formerly Danswer) is the closest open-source Glean alternative—self-hosted, MIT-licensed community edition with 40+ connectors and permission-aware retrieval [citation:2][citation:3]. **RAGFlow**, **Meilisearch**, **Typesense**, **OpenSearch**, and **Vespa** provide high-performance search and vector backbones [citation:1]. The gap versus SaaS is **managed connector breadth and enterprise-grade permission sync**—Glean and Coveo offer sales-negotiated pricing and managed operations, while open-source tools require you to operate the infrastructure yourself [citation:3].

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global enterprise and workplace search market is estimated at **$7.0B–$7.8B in 2026** (growing at ~9–11% CAGR), driven by enterprise adoption of generative AI, RAG, and permission-aware knowledge agents. The sector is **moderately fragmented**: cloud hyperscalers and established platforms (Microsoft, Google, Elastic) anchor infrastructure deployments, while specialized AI-native search disruptors (such as Glean and open-source RAG engines) compete aggressively on cross-app connector breadth and answer accuracy.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Notion AI](https://www.notion.com/product/ai)** | AI-powered search and Q&A within Notion—answers questions grounded in your Notion workspace. | $20/user/mo (Business w/ AI, annual) | Free individual plan (unlimited pages/blocks, limited AI trial) | $11B valuation (~$750M ARR) | Organizations standardized on Notion wanting AI search within their workspace. |
| **[Elastic Workplace Search](https://www.elastic.co/workplace-search)** | Search across workplace content—connects to Google Drive, Slack, Jira, Salesforce, and more with unified relevance and permission enforcement. | $95/mo (Elastic Cloud Standard) | Free Basic tier (self-managed) or 14-day Cloud trial | $8.5B market cap ($1.87B TTM rev) | Organizations already on the Elastic stack wanting integrated workplace search. |
| **[Glean](https://www.glean.com/)** | Enterprise search and work assistant—indexes across company apps with permission-aware retrieval, AI answers, and agents. | ~$50/user/mo (est. $100K+/yr min) | Guided enterprise demo / POC only (no self-serve free tier) | $7.2B valuation ($300M+ ARR) | Enterprises wanting a managed, turnkey workplace search platform with broad connector coverage. |
| **[Algolia](https://www.algolia.com/)** | Search and discovery API—site and application search with typo tolerance, faceting, and relevance tuning. | $0.50/1K requests (Grow pay-as-you-go) | Build plan: 10K search requests/mo & 50K records free forever | $2.3B valuation ($75M+ ARR) | Developers wanting a hosted search API for application search. |
| **[Coveo](https://www.coveo.com/)** | AI-powered enterprise search—unified indexing across sources with relevance tuning and analytics. | ~$15K–$25K/yr est. entry | 30-day free trial / sandbox via sales (no permanent free tier) | $278M market cap ($156M TTM rev) | Enterprises needing advanced relevance tuning and analytics. |
| **[Guru](https://www.getguru.com/)** | Knowledge management with AI-powered search—centralizes verified company knowledge and surfaces answers in Slack, Teams, and browsers. | ~$10/user/mo (est. $7.4K/yr min) | 30-day free trial / tailored demo (no permanent free tier) | $150M+ valuation ($65M raised) | Teams wanting a curated knowledge base with search and verification workflows. |
| **[Sinequa](https://www.sinequa.com/)** | Enterprise search and analytics—cognitive search across structured and unstructured data. | ~$50K/yr est. entry | Guided enterprise POC only (no self-serve free tier) | $33.5M est. rev (ChapsVision) | Enterprises needing cognitive search with deep analytics. |
| **[GoSearch](https://www.gosearch.ai/)** | Enterprise search with AI answers—indexes across workplace apps with permission-aware retrieval. | $20/user/mo (Pro) | Free tier: personal connectors with daily search & AI query caps | $15M est. ARR (GoLinks, $27.2M raised) | Teams wanting a managed enterprise search assistant with personal free tier. |
| **[Slite](https://slite.com/)** | Knowledge base and collaborative docs—AI-powered search across internal documentation. | $10/user/mo (Basic, billed annually) | 14-day free trial, full features, no CC required | $3.6M est. rev ($15.5M raised) | Teams wanting a modern knowledge base with built-in AI search. |
| **[Dashworks](https://www.dashworks.ai/)** | AI-powered enterprise search—connects across apps with permission-aware answers (acquired by HubSpot). | $10/seat/mo (Team, annual) | 14-day free trial (no permanent free tier) | $1.4M est. rev (acq. by HubSpot) | Teams wanting a managed cross-app search assistant. |

## 🛠️ Open-Source GitHub Projects

- **[RAGFlow](https://github.com/infiniflow/ragflow)** [![GitHub stars](https://img.shields.io/github/stars/infiniflow/ragflow?style=social&color=white)](https://github.com/infiniflow/ragflow/stargazers)  
  **Open-source RAG engine based on deep document understanding**—fine-grained workplace search and grounding [citation:2]. **Best for**: teams wanting RAG with deep document understanding—not a full enterprise connector platform.

- **[Meilisearch](https://github.com/meilisearch/meilisearch)** [![GitHub stars](https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white)](https://github.com/meilisearch/meilisearch/stargazers)  
  **Lightning-fast, developer-friendly open-source search engine**—offers typo-tolerant full-text search, hybrid vector search, and faceted filtering out of the box. **Best for**: teams wanting a fast, self-hosted alternative to Algolia for internal portals and application search.

- **[Onyx (formerly Danswer)](https://github.com/onyx-dot-app/onyx)** [![GitHub stars](https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white)](https://github.com/onyx-dot-app/onyx/stargazers)  
  **The closest open-source Glean alternative**—self-hosted AI enterprise search with **40+ pre-built connectors** (Salesforce, GitHub, Google Drive, Confluence, Slack, Notion), permission-aware retrieval, AI chat with citations, agents, and deep research [citation:2][citation:3]. **Licensing nuance**: MIT Expat at the core, but every `ee` directory carries the Onyx Enterprise License—the open-source core stops where enterprise features start [citation:3]. **Pricing**: free community edition (self-hosted); managed cloud starts at **$20/user/month** on annual plan [citation:3]. **Best for**: teams with engineering capacity wanting open-source control and the option to self-host for free—accepting that you operate the infrastructure yourself [citation:3].

- **[Typesense](https://github.com/typesense/typesense)** [![GitHub stars](https://img.shields.io/github/stars/typesense/typesense?style=social&color=white)](https://github.com/typesense/typesense/stargazers)  
  **Open-source, typo-tolerant search engine**—built in C++ for sub-50ms instant search, semantic/vector search, and conversational RAG. **Best for**: teams wanting a low-latency, self-hosted search backend with built-in vector capabilities.

- **[DocsGPT](https://github.com/arc53/DocsGPT)** [![GitHub stars](https://img.shields.io/github/stars/arc53/DocsGPT?style=social&color=white)](https://github.com/arc53/DocsGPT/stargazers)  
  **Open-source AI platform for private RAG pipelines and document search**—connects internal documents and cloud storage to custom LLM search interfaces [citation:14]. **Best for**: teams wanting RAG over documents—not full workplace connector breadth.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  **Community-driven, Apache-2.0 search and analytics suite**—forked from Elasticsearch 7.10.2 under the Linux Foundation [citation:7][citation:13]. **Capabilities**: keyword, vector, and hybrid search; distributed indexing; OpenSearch Dashboards [citation:1][citation:13]. **Licensing advantage**: Apache 2.0—unrestricted for all uses, unlike Elasticsearch's SSPL [citation:13]. **Performance trade-off**: Elasticsearch benchmarks 40–140% faster for text search and 2–12× faster for vector search [citation:13]. **Best for**: teams wanting a permissively licensed search backbone with no licensing friction—accepting slower feature cadence than Elasticsearch [citation:13].

- **[Vespa](https://github.com/vespa-engine/vespa)** [![GitHub stars](https://img.shields.io/github/stars/vespa-engine/vespa?style=social&color=white)](https://github.com/vespa-engine/vespa/stargazers)  
  **Low-latency, high-throughput big data serving engine**—vector search, lexical search, and real-time AI retrieval at enterprise scale [citation:2]. **Performance**: recommended for maximum search relevance [citation:1]. **Best for**: teams needing the highest search relevance at scale—accepting operational complexity.

- **[PipesHub](https://github.com/pipeshub-ai/pipeshub-ai)** [![GitHub stars](https://img.shields.io/github/stars/pipeshub-ai/pipeshub-ai?style=social&color=white)](https://github.com/pipeshub-ai/pipeshub-ai/stargazers)  
  **Fully extensible and explainable workplace AI platform**—enterprise search with cited answers across workplace apps [citation:8][citation:9]. **Independent result**: ranked **first of 43 systems** on EnterpriseRAG-Bench with a score of **93.24** as of November 2026 [citation:9]. **Features**: knowledge graph backbone, source-level permissions, real-time or scheduled indexing, bring-your-own models, on-prem or cloud deployment [citation:8]. **Best for**: teams wanting an explainable, benchmark-leading workplace search platform with knowledge graph support.

- **[SWIRL Community](https://github.com/swirlai/swirl-search)** [![GitHub stars](https://img.shields.io/github/stars/swirlai/swirl-search?style=social&color=white)](https://github.com/swirlai/swirl-search/stargazers)  
  **Federated AI search and RAG without moving your data**—queries 100+ sources live using native user permissions—no vector DB required, no ETL [citation:14]. **Best for**: teams wanting zero-data-movement federated search across silos.

- **[Fess](https://github.com/codelibs/fess)** [![GitHub stars](https://img.shields.io/github/stars/codelibs/fess?style=social&color=white)](https://github.com/codelibs/fess/stargazers)  
  **Open-source enterprise search server built on OpenSearch**—crawls web, file systems, databases, and cloud services (SharePoint, Office 365, Box, Jira, Slack) with full-text faceting and RBAC filtering [citation:14]. **Best for**: teams wanting a crawler-based enterprise search server with broad source coverage.

- **[Omo](https://github.com/getomnico/omni)** [![GitHub stars](https://img.shields.io/github/stars/getomnico/omni?style=social&color=white)](https://github.com/getomnico/omni/stargazers)  
  **Open-source workplace search and chat built on Postgres** (ParadeDB + pgvector)—hybrid BM25 + vector retrieval with workplace app connectors [citation:2]. **Best for**: teams wanting a Postgres-native workplace search stack—accepting Postgres operational ownership.

- **[Xyne](https://github.com/xynehq/xyne)** [![GitHub stars](https://img.shields.io/github/stars/xynehq/xyne?style=social&color=white)](https://github.com/xynehq/xyne/stargazers)  
  **AI-first open-source search and answer engine for work**—connects to internal tools, indexes data with relationship graphs, and provides permission-aware workplace answers [citation:2]. **Best for**: teams wanting permission-aware search with relationship graphs.

- **[Datafari](https://github.com/francelabs/datafari)** [![GitHub stars](https://img.shields.io/github/stars/francelabs/datafari?style=social&color=white)](https://github.com/francelabs/datafari/stargazers)  
  **French open-source enterprise search solution**—combines Apache Solr, Apache ManifoldCF, and OCR extraction; optimized for GDPR compliance and sovereign European deployments [citation:7]. **Best for**: European organizations needing GDPR-compliant sovereign workplace search.

- **[Turing CE (Viglet)](https://github.com/openviglet/turing-ce)** [![GitHub stars](https://img.shields.io/github/stars/openviglet/turing-ce?style=social&color=white)](https://github.com/openviglet/turing-ce/stargazers)  
  **Apache-2.0 alternative to Algolia and Coveo**—faceted semantic search, hybrid BM25+vector ranking with Reciprocal Rank Fusion, RAG chat with citations, and MCP tools [citation:14]. **Connects**: Adobe AEM, WordPress, databases, and files [citation:14]. **Best for**: teams wanting a complete self-hosted search platform with AI answers—accepting that you run the search engine (Solr, Elasticsearch, or embedded Lucene).

- **[OpenBeam](https://github.com/kuluruvineeth/openbeam)** [![GitHub stars](https://img.shields.io/github/stars/kuluruvineeth/openbeam?style=social&color=white)](https://github.com/kuluruvineeth/openbeam/stargazers)  
  **Open-source enterprise AI search platform**—hybrid search, modular connectors, agents, and self-hosting for complete data sovereignty [citation:2][citation:14]. **Scale**: 87 connectors including Slack, Notion, GitHub, plus IoT (Samsara, AWS IoT) and industrial protocols (MQTT, OPC-UA) [citation:14]. **Best for**: teams wanting broad connector coverage with industrial/IoT support.

### 🧩 Additional Strong Open-Source Options

- **PragmaSearch** — Local-first semantic search engine—hybrid vector + BM25 ranking with typo tolerance, faceting, and multilingual support; no cloud, no API keys, $0 per search [citation:5]. **Best for**: small-to-mid catalogs (≤ ~50k items) wanting self-hosted application search—not enterprise cross-app search.

**Frameworks for building custom systems**: For **the closest open-source Glean alternative with permission-aware retrieval and 40+ connectors**, **Onyx** provides a self-hostable platform with a free community edition—accepting that enterprise features are separately licensed [citation:2][citation:3]. For **a permissively licensed search backbone**, **OpenSearch** (Apache 2.0) avoids Elasticsearch's SSPL restrictions—accepting slower feature cadence [citation:13]. For **maximum search relevance at scale**, **Vespa** is recommended [citation:1]. For **zero-data-movement federated search**, **SWIRL** queries 100+ sources live without ETL [citation:14]. For **benchmark-leading workplace AI search with knowledge graphs**, **PipesHub** ranked first on EnterpriseRAG-Bench [citation:9]. For **a complete self-hosted search platform with AI answers**, **Turing CE** provides an Apache-2.0 alternative to Algolia and Coveo [citation:14]. **No open-source project matches Glean's managed operations and sales-negotiated enterprise support**—open-source gives you the engine and connectors; commercial SaaS gives you the managed service [citation:3].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Search backbone vs. workplace search platform are distinct**: OpenSearch, Vespa, and Solr are **search engines**—they index and query data but do not provide pre-built workplace connectors or permission sync. Onyx, PipesHub, and Turing are **workplace search platforms**—they connect to company apps, enforce permissions, and provide AI answers [citation:1][citation:2][citation:14]. These solve different problems and are often combined.
- **Onyx's open-source core stops where enterprise features start**: The MIT Expat license covers the core, but every `ee` directory carries the Onyx Enterprise License [citation:3]. Verify which features you need before assuming the community edition covers them.
- **Elasticsearch's SSPL is not a practical restriction for most end-user deployments**: It targets SaaS providers offering Elasticsearch as a managed service. For organizations with strict open-source compliance policies, OpenSearch's Apache 2.0 is the simpler path [citation:13].
- **Glean and Coveo pricing is sales-negotiated, not published**: Both gate per-seat rates behind a sales call [citation:3]. Budget for a procurement conversation—and evaluate open-source alternatives if pricing transparency is a requirement.
- **PipesHub's benchmark ranking is independently maintained**: EnterpriseRAG-Bench is a public leaderboard maintained by Onyx (500 questions over 500,000+ company documents) [citation:9]. PipesHub ranked first with a score of 93.24 as of November 2026—verify current standings before citing.
- **PragmaSearch is built for small-to-mid catalogs**: It is optimized for ≤ ~50k items—for million-SKU real-time catalogs with deep analytics and A/B testing, hosted platforms still win [citation:5].

---

**Made for IT architects, search engineers, and platform teams evaluating workplace search and enterprise knowledge retrieval infrastructure.**  
Let's make workplace search choices more open, connector-aware, and honestly scoped.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Workplace-SAAS-Search&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Workplace-SAAS-Search&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Workplace & SaaS Search**! If you found this curated list helpful, please consider **starring, forking, and sharing** the repository with your team and network.

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-ff69b4?style=for-the-badge&logo=github" alt="Sponsor on GitHub" /></a>
