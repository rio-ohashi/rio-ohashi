# 大橋 良平 / Ryohei Ohashi

14年以上の開発経験（日本・カナダ）を持つシニアバックエンド・AIシステムエンジニアです。**Go** / **Python** / **Google Cloud** / **AWS** / **Cloudflare** を軸に、高信頼API・無停止DB移行・セキュリティ刷新・AI協調開発ワークフローの設計・実装を行っています。

**Senior Backend & AI Systems Engineer** with **14+ years of software engineering experience** across Japan and Canada.  
Specialized in **Go**, **Python**, **Google Cloud**, **AWS**, and **Cloudflare Workers**, focusing on high-reliability backend architectures, zero-downtime database migrations, and verification-driven AI-assisted engineering workflows.

## What I Work On / 主な領域
- **Backend & Distributed Systems**: High-reliability Go (Gin, gRPC) / Python (FastAPI, Django, Flask) APIs, zero-downtime DB migrations (`MySQL → PostgreSQL`), distributed locking, and asynchronous queue pipelines.
- **Cloud, Edge & Multi-Tenant Automation**: Production workloads on **Google Cloud** (Cloud Run, Cloud SQL, BigQuery, GCS, Spanner), **AWS** (Lambda, SQS, DynamoDB, RDS, S3), and **Cloudflare Workers** (D1, R2, Zero Trust Access, Remote MCP).
- **Verification-Driven AI Engineering Harness**: Deterministic Python/SQLite monitoring, adversarial multi-agent code reviews, 5-type mutation testing, prompt-cache optimization, and strict secret isolation.

## Selected Highlights / 主な定量実績
- **Zero-Downtime DB Migration & Domain Validation**: Designed an **OpenFeature** switching layer and unified SQL architecture (`MySQL → PostgreSQL`) with **1,080+ unit tests** passing and **~9M production records** validated (**<0.0001% mismatch**).
- **Performance & Reliability**: Cut external API writes by **96%** (`27 → 1` calls) and reads by **~76%** via cache rewiring and GCS distributed locking; compressed structured INFO logs (**104 → 43 lines/req**) and sped up real-MySQL integration tests (**~124s → ~0.6s**).
- **Security & Runtime Modernization**: Eliminated **103 → 0** reachable vulnerabilities across public Go gateways and internal gRPC APIs (`govulncheck`), and completed **Python 3.14 / Django 5.2 LTS / Flask 3.1** upgrades with two-stage approval gates.

## Core Technical Stack
- **Languages**: Go, Python, TypeScript / JavaScript, PHP, Java, C#
- **Cloud & Edge**: Google Cloud, AWS, Cloudflare Workers / D1 / R2 / Access, Azure, Docker, Linux
- **Data & Observability**: PostgreSQL, MySQL, SQLite, DynamoDB, MongoDB, Elasticsearch, OpenFeature, OpenTelemetry, GitHub Actions

## Links
- Portfolio & Technical Architecture: [tars-works.com](https://tars-works.com/)
- LinkedIn: [linkedin.com/in/rio-ohashi](https://www.linkedin.com/in/rio-ohashi/)
