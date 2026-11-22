<img src="assets/hero.svg" width="100%" alt="Vinay Prabhu, Senior Backend Engineer. Python, Go, AWS, distributed systems. Open to remote roles, remote since 2021." />

I build and run the systems where **revenue and reliability meet**: billing, fraud detection, hot-path performance, and the incident at 3am.

✅ **Open to remote Senior / Staff backend roles** → [vinayvprabhu67@gmail.com](mailto:vinayvprabhu67@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vinay-prabhu67/) · [notyaniv.github.io](https://notyaniv.github.io)

---

### Now

Senior Software Engineer at **Zeno**: the backend behind 2,000+ electric bikes, 7,000+ batteries and 180+ battery-swap stations across East Africa, 2,200+ swaps a day.

### Selected work

<img src="assets/impact.svg" width="100%" alt="Production impact: swap-auth CPU 40% to 1.1%, event-loop stall 7,659 ms to 16 ms, push sends 42.8x faster, device drift 51 to 1, batch job 60 to 15 min, SLA compliance 30% to 85%." />

- **97% less CPU** on the service that authorizes every battery swap (40% avg / 65% peak → 1.1% / 6.7%). Profiled for three days before touching code, then shipped in 3 risk tiers, each behind a kill switch.
- **Fraud detection from zero.** No labelled data to a production engine screening every swap fleet-wide, with every rule tested on production data before it touched a customer.
- **Closed a recurring billing leak.** Proved the billing formula 99.4% accurate, found the loophole that wasn't, wrote the CTO decision doc, shipped the fix behind a flag.
- **42.8× faster push notifications**; event-loop stalls cut from 7,659 ms to 16 ms.
- **Device-config drift 51 → 1.** Ended a split-brain between billing and the IoT command server; an automated repair worker has since applied 1,246 overrides in production.
- **Avoided an 80–85% higher cloud run-rate** by catching a cost flaw in a partner API before build, then rebuilt it in 3 days against a 3-week estimate.
- **Replaced Consul** in LiteFS with a custom Go leasing implementation for multi-region SQLite replication.
- **Introduced the org's first CI/CD**: GitHub Actions, Dev → QA → Prod, SHA promotion and one-step rollback.

Earlier, at Infuse: +40% platform throughput on a low-code test platform running thousands of daily executions.

### Path

<img src="assets/timeline.svg" width="100%" alt="Career: Feb 2021 Associate Engineer, Jul 2022 Software Engineer, Jul 2024 Senior Engineer and Lead at Infuse, Dec 2025 Senior Engineer at Zeno." />

### Range

| Area | What that looks like |
|---|---|
| Billing & revenue integrity | pricing engines, reconciliation, fraud detection |
| Performance | profiling, SQLite/WAL, async Python, hot-path rewrites |
| Reliability | RCAs, incident response, mTLS/nginx, kill switches, mutation testing |
| Platform | CI/CD, AWS CDK, Terraform, Docker, replication |
| AI engineering | agents with tool use and MCP; built one that root-caused a production file-descriptor leak |
| Leadership | promoted 3× from intern to lead, managed a team of 5, ran 70+ technical interviews |

### How I work

Size the problem on production data → ship behind a kill switch → prove it with numbers.

### Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,go,fastapi,aws,postgres,sqlite,redis,mongodb,docker,nginx,terraform,githubactions,linux,grafana&perline=7" alt="Python, Go, FastAPI, AWS, PostgreSQL, SQLite, Redis, MongoDB, Docker, nginx, Terraform, GitHub Actions, Linux, Grafana" />
</p>
