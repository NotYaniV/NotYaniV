<img src="assets/hero.svg" width="100%" alt="Vinay Prabhu, Senior Software Engineer, Platform. Python, Go, Java, AWS, Kubernetes, distributed systems. Open to remote roles as a contractor or through an EOR." />

I design, build and run the systems where **revenue and reliability meet**: platform architecture, payments and billing, fraud detection, hot-path performance, and the incident at 3am.

✅ **Open to remote senior platform and backend roles**, as an independent contractor (USD invoicing) or an employee through an EOR. Overlaps US Eastern until 12pm ET and the full EU workday.

→ [vinayvprabhu67@gmail.com](mailto:vinayvprabhu67@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vinay-prabhu67/) · [notyaniv.github.io](https://notyaniv.github.io)

---

### Now

Senior Software Engineer, Platform at **Zeno**: the backend behind 2,000+ electric bikes, 7,000+ batteries and 180+ battery-swap stations across East Africa, 2,500+ swaps a day.

### Selected work

<img src="assets/impact.svg" width="100%" alt="Production impact: swap-auth CPU 40% to 1.1%, event-loop stall 7,659 ms to 16 ms, push sends 42.8x faster, device drift 51 to 1, batch job 60 to 15 min, SLA compliance 30% to 85%." />

- **New platform, MVP in 5 days.** Co-architected Zeno's V3: 16 single-responsibility Java/Spring Boot services on PostgreSQL and Kubernetes (AWS EKS). Built its identity service end to end in 4 days with Keycloak.
- **97% less CPU** on the service that authorizes every battery swap (40% avg / 65% peak → 1.1% / 6.7%). Profiled for three days before touching code, then shipped in 3 risk tiers, each behind a kill switch.
- **Fraud detection from zero.** No labeled data to a production engine that screened 33,000+ swaps in its first two weeks and confirmed 30+ fraud cases.
- **Closed a recurring billing leak.** Proved the billing formula 99.4% accurate, found a loophole riders could game, wrote the CTO decision doc, shipped the fix behind a flag.
- **M-Pesa payments and wallets.** Own the integration; fixed 6 wallet defects behind a monthly revenue loss.
- **42.8× faster push notifications**; event-loop stalls cut from 7,659 ms to 16 ms.
- **Device-config drift 51 → 1.** Ended a split-brain between billing and the IoT command server; an automated repair worker has since applied 1,246 overrides in production.
- **Avoided an 80–85% higher cloud run-rate** by catching a cost flaw in a partner API before build, then rebuilt it in 3 days against a 3-week estimate.
- **Replaced Consul** in LiteFS with a custom Go leasing implementation for multi-region SQLite replication.
- **Introduced the org's first CI/CD**: GitHub Actions, Dev → QA → Prod, SHA promotion and one-step rollback.

Earlier, at Infuse: +40% platform throughput on a low-code test platform running thousands of daily executions.

### Open source

- **[oxidrain](https://github.com/NotYaniV/oxidrain)** ([PyPI](https://pypi.org/project/oxidrain/)): a Rust core for the Drain3 log-template miner. 25× faster per line, up to 110× in multi-core batches, with output verified identical to drain3 across 16 datasets and 13 configurations.
- **[Railgun](https://github.com/NotYaniV/RailGun)**: an HTTP reverse proxy, first in Go, now in Rust on a thread-per-core io_uring data plane. 400+ tests, fuzzed parsers, 47/47 stress checks passed. NGINX benchmark next.

### Path

<img src="assets/timeline.svg" width="100%" alt="Career: Feb 2021 Associate Engineer, Jul 2022 Software Engineer, Jul 2024 Senior Engineer and Lead at Infuse, Dec 2025 Senior Software Engineer, Platform at Zeno." />

### Range

| Area | What that looks like |
|---|---|
| Architecture | microservices decomposition, event-driven design, state machines, OpenAPI and gRPC APIs |
| Payments, billing & revenue integrity | M-Pesa, Razorpay, PhonePe, RevenueCat, pricing engines, reconciliation, fraud detection |
| Performance | profiling, SQLite/WAL, async Python, hot-path rewrites |
| Reliability | RCAs, incident response, mTLS/nginx, kill switches, mutation testing |
| Platform | Kubernetes (EKS), CI/CD, AWS CDK, Terraform, Docker, replication |
| AI engineering | agents with tool use and MCP; built one that root-caused a production file-descriptor leak |
| Leadership | promoted 3× from intern to lead, managed a team of 5, ran 70+ technical interviews |

### How I work

Size the problem on production data → ship behind a kill switch → prove it with numbers.

### Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,go,java,rust,spring,fastapi,aws,kubernetes,postgres,sqlite,redis,mongodb,docker,nginx,terraform,githubactions,linux,grafana&perline=9" alt="Python, Go, Java, Rust, Spring Boot, FastAPI, AWS, Kubernetes, PostgreSQL, SQLite, Redis, MongoDB, Docker, nginx, Terraform, GitHub Actions, Linux, Grafana" />
</p>
