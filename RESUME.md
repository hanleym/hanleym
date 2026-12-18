# Michael Hanley

[me@hanleym.com](mailto:me@hanleym.com) | [GitHub](https://github.com/hanleym/) | [LinkedIn](https://www.linkedin.com/in/hanleym1/)

Principal Engineer with 16+ years of experience operating across software, platform/SRE, and security engineering.
Deep expertise in Rust and Go distributed systems, NixOS, Kubernetes, and zero-trust infrastructure across cloud, on-prem, and hybrid environments.
Hands-on architect embracing safe agentic development to ship end-to-end systems without cross-team handoffs, with a proven record of cutting costs 10x and hardening multi-thousand-host fleets.

## Skills

- **Languages:** Rust, Go, C#, TypeScript/JavaScript, Python
- **Data Systems:** PostgreSQL, MySQL/TiDB, SurrealDB, TiKV, DynamoDB, ClickHouse, Prometheus, Redis
- **Protocols & Messaging:** HTTP, GraphQL, gRPC/Protobuf, OpenTelemetry, Kafka, MQTT, NATS/JetStream, mTLS/PKI, OAuth2/OIDC, JSON, Syslog, SQS, SNS
- **Infrastructure & DevOps:** Nix/NixOS, Kubernetes, Docker, Terraform/OpenTofu, Ansible, ArgoCD, Istio/Envoy, HashiCorp Vault, AWS, GCP, Linux


## Experience

### Kaseya - Remote

#### Staff Software Engineer - January 2026 to Present


- Designed and built a centralized Rust + NixOS credential broker with mandatory TLS 1.3 mTLS (Vault PKI), default-deny Vault authz, and zero-restart cert rotation, eliminating on-disk cloud credentials across 3,366 SaaS Protection hosts (with ongoing adoption by additional teams).
  - Serves ~4.14M token requests/day (<1.8% host CPU) at 99.999% availability.
- Pioneered Nix across Kaseya (presented to the R&D Architecture Council; adopted as chief architect best practice) and built the company's shared Nix platform and CI/CD infrastructure.
  - Architected an internal capability-graph Nix platform framework generating Terraform/OpenTofu, Kubernetes, and GitHub Actions pipelines across multiple production platforms, alongside bare-metal NixOS/GKE infrastructure (k3s ARC runners, Attic/Harmonia caches, NetBird, Authentik, Envoy Gateway).
  - Built a NixOS security compliance engine implementing 103/103 STIG V1R3 and Kaseya rules (including post-quantum ML-KEM SSH KEX), enforced via build-time evaluation assertions and 97 automated NixOS VM checks.
- Built declarative Nix/Terraform/ArgoCD infrastructure for KOS (multi-tenant M365, Azure, Salesforce backup platform) across 12 environments and 8 production GCP regions (Istio, Managed Kafka/KEDA, ClickHouse HA, Cloud SQL, OTel, Calico/PSA).
  - Part of a 6-engineer team that shipped the platform, including a trillion-scale distributed search engine, to production in under 7 weeks.
- Modernized legacy SaaS Protection CI/CD from GitLab + AWX to reproducible Nix builds, GitHub Actions, Nushell, and an mTLS pull-through release cache.
  - Cut cached tag-to-release times from ~70-90+ min to ~5-21 min and unified 3,300+ host rollouts from ~4-10 hours in AWX to ~1.2 hours without GitHub credentials on fleet nodes.

### Calamu - Remote

#### Principal Software Engineer - November 2023 to October 2025


- Built a fully declarative Nix-based CI/CD system for cloud and on-prem deployments using NixOS self-hosted GitHub runners, distributed binary caches, and remote builds to generate and deploy NixOS configurations, Docker images, Terraform, and Kubernetes YAML.
- Discovered, demonstrated, and responsibly disclosed a critical vulnerability, then led a complete architectural redesign in Rust and C# that eliminated the flaw and improved cross-platform throughput.


- Built a Rust TUI with Nix-based deployment for provisioning on-prem clusters, cutting provisioning time from ~3 hours to under 15 minutes.


- Built a C# distributed execution engine with durable queuing, retries, and agent coordination, powering seamless data migration and purge across AWS S3, GCP, Azure Blob, and S3-compatible storage.
- Built a Rust benchmarking suite comparing S3-compatible storage services for regression tracking and product validation.
- Re-architected infrastructure from an expensive, fragmented AWS stack (Fargate, Lambda, DynamoDB, Neptune) to Kubernetes and SurrealDB/TiKV, cutting costs 10x and enabling multi-cloud/on-prem portability.
  - Featured in SurrealDB's case study: [Storing cybersecurity data at scale with SurrealDB](https://surrealdb.com/customer/calamu)

### Tably - Remote

#### Senior Software Engineer - August 2022 to May 2023

- Built a Notion-style collaborative block editor in Rust (Sycamore + proprietary operational transform engine) for an interactive web-based computing platform, delivering real-time multi-user synchronization.


### KnowBe4 - Hybrid (Clearwater, FL)

#### Senior Software Engineer - November 2017 to July 2022


- Proposed and led Rust adoption to replace an OOM-prone open-source SCIM provisioning system with a serverless Lambda + DynamoDB service handling 2.5M requests/day and >7K/min bursts, isolating tenant failures and cutting AWS costs 10x.
  - Featured in: [Software Architecture and the Art of Doing it Right the First Time](https://www.knowbe4.com/careers/blogs/engineering/software-architecture-and-the-art-of-doing-it-right-the-first-time)


- Took over and delivered the Python/GraphQL backend (API Gateway, Lambda, S3) for [CARA](https://www.knowbe4.com/compliance-audit-readiness-assessment), a [CMMC](https://www.acq.osd.mil/cmmc/) compliance readiness tool, meeting a hard deadline and establishing the team's microservice foundation.


- Built Go integration microservices (Step Functions, Lambda, SNS, S3) running ~67K state machines/month to continuously scan 130K+ customer domains via [EEC](https://www.knowbe4.com/email-exposure-check/) and feed product/data pipelines.


- Rebuilt [PhishER](https://www.knowbe4.com/products/phisher)'s VirusTotal integration in Go (Lambda, DynamoDB) to handle complex upstream rate limits, processing >3M requests and 8M invocations/month.


- Led the MySQL-to-PostgreSQL migration for the company-wide Go email delivery platform (Fargate, Aurora, SQS) sending >40M emails/month, resolving transactional and performance bottlenecks.


- Created the [PhishER: Threat Map](https://map.knowbe4.com/) full stack in Go and VueJS/Canvas (Fargate, SQS, WebSockets), visualizing live global phishing activity across >3M subscriptions.


- Engineered core [PhishER](https://www.knowbe4.com/products/phisher) backend services in Go (gRPC/Protobuf, libyara, Fargate, ELB/NLB, consistent hashing), including a rule evaluation engine, YARA scanner, and Syslog integration.
  - Co-inventor on U.S. Patents [US10812507B2](https://patents.google.com/patent/US10812507B2/), [US11108791B2](https://patents.google.com/patent/US11108791B2/), and [US11902302B2](https://patents.google.com/patent/US11902302B2/) (Systems and methods for efficient combining of characteristic detection rules).


- Built Go backend services (Fargate, ELB/NLB, gRPC/Protobuf) for six public security tools: [Email Exposure Check](https://www.knowbe4.com/email-exposure-check/), [Weak Password Test](https://www.knowbe4.com/weak-password-test), [Breached Password Test](https://www.knowbe4.com/breached-password-test), [Password Exposure Test](https://www.knowbe4.com/password-exposure-test), [Second Chance](https://www.knowbe4.com/second-chance), and [MFA Security Assessment](https://www.knowbe4.com/multi-factor-authentication-security-assessment).

### nThrive - Remote

#### Senior Systems & Software Engineer - June 2012 to November 2017

- Created a proprietary interactive lesson format in React/Redux (SCORM, xAPI) used in 1.6K+ lessons taken by millions of healthcare professionals.
- Built a Go content-packaging pipeline (ffmpeg, ImageMagick, Ghostscript, inotify) that produced 1K+ lessons with 3.6K+ interactive elements.
- Built a cross-platform mobile medical-code search app (iOS/Android, JavaScript/Titanium) that ranked #67 overall and #1 in Medical on the App Store for several months.
- Scaled an existing LMS to hundreds of thousands of learners by migrating from PHP to Go microservices with Redis caching, HAProxy/Nginx load balancing, and Ceph distributed storage.
- Built a live and on-demand medical seminar streaming platform (AngularJS/VideoJS/xAPI frontend; Go/RethinkDB/ffmpeg/Authorize.net backend).

### Focus School Software - St. Petersburg, Florida

#### Software Engineer - March 2010 to June 2012

- Optimized core data manipulation functions, replacing inefficient and insecure eval() logic with recursion for an application-wide ~16% performance gain.
- Fixed critical SQL injection vulnerabilities by replacing regex-based escaping with parameterized database calls.
- Automated generation of Department of Education reports in PHP, simplifying compliance workflows.
- Integrated memcached caching to cut query load and reduce page times by up to 35%.

