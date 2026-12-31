# Awesome-Workplace-SAAS-Search

## Top Workplace & SaaS Search Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Enterprise Search, Permission-Aware Retrieval & Self-Hosted Knowledge Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workplace & SaaS Search**. These tools index and search across company applications—docs, chat, tickets, code, email, CRM—respecting granular source-system permissions, and increasingly offer AI-powered answers and agents grounded in internal company knowledge [citation:2].

**Examples** include Glean, Elastic Workplace Search, Guru, Coveo, Slite, Notion AI, Dashworks, GoSearch, Algolia, Sinequa, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the search-backbone and RAG layers**. **Onyx** (formerly Danswer) is the closest open-source Glean alternative—self-hosted, MIT-licensed community edition with 40+ connectors and permission-aware retrieval [citation:2][citation:3]. **OpenSearch** and **Vespa** provide the search backbone, while **Qdrant** and **Milvus** handle vector search [citation:1]. The gap versus SaaS is **managed connector breadth and enterprise-grade permission sync**—Glean and Coveo offer sales-negotiated pricing and managed operations, while open-source tools require you to operate the infrastructure yourself [citation:3].

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Glean](https://www.glean.com/)**  
  **Enterprise search and work assistant**—indexes across company apps with permission-aware retrieval, AI answers, and agents. **Pricing**: sales-negotiated, not published [citation:3]. **Best for**: enterprises wanting a managed, turnkey workplace search platform with broad connector coverage—accepting opaque pricing and vendor-managed operations.

- **[Elastic Workplace Search](https://www.elastic.co/workplace-search)**  
  **Search across workplace content**—connects to Google Drive, Slack, Jira, Salesforce, and more with unified relevance and permission enforcement. **Best for**: organizations already on the Elastic stack wanting workplace search integrated with their existing Elasticsearch deployment.

- **[Coveo](https://www.coveo.com/)**  
  **AI-powered enterprise search**—unified indexing across sources with relevance tuning and analytics. **Pricing**: sales-negotiated, not published [citation:3]. **Best for**: enterprises needing advanced relevance tuning and analytics—accepting enterprise pricing.

- **[Guru](https://www.getguru.com/)**  
  **Knowledge management with AI-powered search**—centralizes verified company knowledge and surfaces answers in workflows (Slack, Teams, browsers). **Best for**: teams wanting a curated knowledge base with search and verification workflows—not a full cross-app indexer.

- **[Slite](https://slite.com/)**  
  **Knowledge base and collaborative docs**—AI-powered search across internal documentation. **Best for**: teams wanting a modern knowledge base with built-in search—not a cross-application indexer.

- **[Notion AI](https://www.notion.com/product/ai)**  
  **AI-powered search and Q&A within Notion**—answers questions grounded in your Notion workspace. **Best for**: organizations already standardized on Notion wanting AI search within their workspace—accepting that it searches Notion, not external apps.

- **[Dashworks](https://www.dashworks.ai/)**  
  **AI-powered enterprise search**—connects across apps with permission-aware answers. **Best for**: teams wanting a managed cross-app search assistant.

- **[GoSearch](https://www.gosearch.ai/)**  
  **Enterprise search with AI answers**—indexes across workplace apps with permission-aware retrieval. **Best for**: teams wanting a managed enterprise search assistant.

- **[Algolia](https://www.algolia.com/)**  
  **Search and discovery API**—site and application search with typo tolerance, faceting, and relevance tuning. **Pricing**: metered by records, queries, or seats . **Best for**: developers wanting a hosted search API for application search—not workplace/enterprise search across company apps.

- **[Sinequa](https://www.sinequa.com/)**  
  **Enterprise search and analytics**—cognitive search across structured and unstructured data. **Best for**: enterprises needing cognitive search with analytics—accepting enterprise pricing.

## Open-Source GitHub Projects

- **[Onyx (formerly Danswer)](https://github.com/onyx-dot-app/onyx)**  
  **The closest open-source Glean alternative**—self-hosted AI enterprise search with **40+ pre-built connectors** (Salesforce, GitHub, Google Drive, Confluence, Slack, Notion), permission-aware retrieval, AI chat with citations, agents, and deep research [citation:2][citation:3]. **Licensing nuance**: MIT Expat at the core, but every `ee` directory carries the Onyx Enterprise License—the open-source core stops where enterprise features start [citation:3]. **Pricing**: free community edition (self-hosted); managed cloud starts at **$20/user/month** on annual plan [citation:3]. **Best for**: teams with engineering capacity wanting open-source control and the option to self-host for free—accepting that you operate the infrastructure yourself [citation:3].

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)**  
  **Community-driven, Apache-2.0 search and analytics suite**—forked from Elasticsearch 7.10.2 under the Linux Foundation [citation:7][citation:13]. **Capabilities**: keyword, vector, and hybrid search; distributed indexing; OpenSearch Dashboards [citation:1][citation:13]. **Licensing advantage**: Apache 2.0—unrestricted for all uses, unlike Elasticsearch's SSPL [citation:13]. **Performance trade-off**: Elasticsearch benchmarks 40–140% faster for text search and 2–12× faster for vector search [citation:13]. **Best for**: teams wanting a permissively licensed search backbone with no licensing friction—accepting slower feature cadence than Elasticsearch [citation:13].

- **[Vespa](https://github.com/vespa-engine/vespa)**  
  **Low-latency, high-throughput big data serving engine**—vector search, lexical search, and real-time AI retrieval at enterprise scale [citation:2]. **Performance**: recommended for maximum search relevance [citation:1]. **Best for**: teams needing the highest search relevance at scale—accepting operational complexity.

- **[RAGFlow](https://github.com/infiniflow/ragflow)**  
  **Open-source RAG engine based on deep document understanding**—fine-grained workplace search and grounding [citation:2]. **Best for**: teams wanting RAG with deep document understanding—not a full enterprise connector platform.

- **[Omo](https://github.com/getomnico/omni)**  
  **Open-source workplace search and chat built on Postgres** (ParadeDB + pgvector)—hybrid BM25 + vector retrieval with workplace app connectors [citation:2]. **Best for**: teams wanting a Postgres-native workplace search stack—accepting Postgres operational ownership.

- **[Xyne](https://github.com/xynehq/xyne)**  
  **AI-first open-source search and answer engine for work**—connects to internal tools, indexes data with relationship graphs, and provides permission-aware workplace answers [citation:2]. **Best for**: teams wanting permission-aware search with relationship graphs.

- **[OpenBeam](https://github.com/kuluruvineeth/openbeam)**  
  **Open-source enterprise AI search platform**—hybrid search, modular connectors, agents, and self-hosting for complete data sovereignty [citation:2][citation:14]. **Scale**: 87 connectors including Slack, Notion, GitHub, plus IoT (Samsara, AWS IoT) and industrial protocols (MQTT, OPC-UA) [citation:14]. **Best for**: teams wanting broad connector coverage with industrial/IoT support.

- **[SWIRL Community](https://github.com/swirlai/swirl-search)**  
  **Federated AI search and RAG without moving your data**—queries 100+ sources live using native user permissions—no vector DB required, no ETL [citation:14]. **Best for**: teams wanting zero-data-movement federated search across silos.

- **[PipesHub](https://github.com/pipeshub-ai/pipeshub-ai)**  
  **Fully extensible and explainable workplace AI platform**—enterprise search with cited answers across workplace apps [citation:8][citation:9]. **Independent result**: ranked **first of 43 systems** on EnterpriseRAG-Bench with a score of **93.24** as of November 2026 [citation:9]. **Features**: knowledge graph backbone, source-level permissions, real-time or scheduled indexing, bring-your-own models, on-prem or cloud deployment [citation:8]. **Best for**: teams wanting an explainable, benchmark-leading workplace search platform with knowledge graph support.

- **[Turing CE (Viglet)](https://github.com/openviglet/turing-ce)**  
  **Apache-2.0 alternative to Algolia and Coveo**—faceted semantic search, hybrid BM25+vector ranking with Reciprocal Rank Fusion, RAG chat with citations, and MCP tools [citation:14]. **Connects**: Adobe AEM, WordPress, databases, and files [citation:14]. **Best for**: teams wanting a complete self-hosted search platform with AI answers—accepting that you run the search engine (Solr, Elasticsearch, or embedded Lucene) .

- **[Datafari](https://github.com/francelabs/datafari)**  
  **French open-source enterprise search solution**—combines Apache Solr, Apache ManifoldCF, and OCR extraction; optimized for GDPR compliance and sovereign European deployments [citation:7]. **Best for**: European organizations needing GDPR-compliant sovereign workplace search.

### Additional Strong Open-Source Options

- **PragmaSearch** — Local-first semantic search engine—hybrid vector + BM25 ranking with typo tolerance, faceting, and multilingual support; no cloud, no API keys, $0 per search [citation:5]. **Best for**: small-to-mid catalogs (≤ ~50k items) wanting self-hosted application search—not enterprise cross-app search.
- **DocsGPT** — Open-source AI platform for private RAG pipelines and document search—connects internal documents and cloud storage to custom LLM search interfaces [citation:14]. **Best for**: teams wanting RAG over documents—not full workplace connector breadth.
- **Fess** — Open-source enterprise search server built on OpenSearch—crawls web, file systems, databases, and cloud services (SharePoint, Office 365, Box, Jira, Slack) with full-text faceting and RBAC filtering [citation:14]. **Best for**: teams wanting a crawler-based enterprise search server with broad source coverage.

**Frameworks for building custom systems**: For **the closest open-source Glean alternative with permission-aware retrieval and 40+ connectors**, **Onyx** provides a self-hostable platform with a free community edition—accepting that enterprise features are separately licensed [citation:2][citation:3]. For **a permissively licensed search backbone**, **OpenSearch** (Apache 2.0) avoids Elasticsearch's SSPL restrictions—accepting slower feature cadence [citation:13]. For **maximum search relevance at scale**, **Vespa** is recommended [citation:1]. For **zero-data-movement federated search**, **SWIRL** queries 100+ sources live without ETL [citation:14]. For **benchmark-leading workplace AI search with knowledge graphs**, **PipesHub** ranked first on EnterpriseRAG-Bench [citation:9]. For **a complete self-hosted search platform with AI answers**, **Turing CE** provides an Apache-2.0 alternative to Algolia and Coveo [citation:14]. **No open-source project matches Glean's managed operations and sales-negotiated enterprise support**—open-source gives you the engine and connectors; commercial SaaS gives you the managed service [citation:3].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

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
