# Inmem — Local-First Agent Memory, Progressive Recall, Guards & Auditor

**Inmem** is Incord's Rust memory, retrieval, deterministic guard, and auditing engine powering Watchman and Incord Cloud. It captures sessions and code edits automatically, serves low-token progressive recall (`recall_index` / `recall_get`), enforces secret & private-boundary guards before commit, and exposes zero-MCP REST tools at **-97.7% tool-schema token overhead**.

> This public repository hosts **documentation, public issue tracking, and SDK integration guides** for Inmem. Core engine source remains private (`Inmem-core`); install Watchman Desktop or connect via the official thin SDK below.

---

## Install via Official SDK

### TypeScript / Node.js (`@incordai/sdk`)
```bash
npm install @incordai/sdk
```

```ts
import { IncordClient } from "@incordai/sdk";

// Keyless local loopback (http://127.0.0.1:9180) or Incord Cloud (baseUrl + apiKey)
const incord = new IncordClient();

// 1. Progressive recall (compact index first, fetch full content only for hits you pick)
const index = await incord.inmem.recallIndex({ query: "auth migration", cwd: process.cwd(), top_k: 5 });
const full = await incord.inmem.recallGet(
  index.hits.slice(0, 2).map((h) => ({ conv_id: h.conv_id, idx: h.idx })),
);

// 2. Deterministic secret & private-boundary scan on staged files
const scan = await incord.inmem.commitScan(process.cwd());

// 3. One-call task context & zero-MCP tool catalogue
const ctx = await incord.inmem.context({ query: "deploy script", cwd: process.cwd() });
const tools = await incord.inmem.listTools({ compact: true });
```

### Python (`incord-sdk`)
```bash
pip install incord-sdk
```

```python
from incord import IncordClient

incord = IncordClient()
hits = incord.inmem.recall_index("auth migration", cwd=".", top_k=5)
scan = incord.inmem.commit_scan(".")
```

---

## Key Capabilities
- **Hybrid vector + keyword + Metal/CUDA reranking** — 276 ms p50 fast hybrid (100% R@3) on Apple Metal GPU, 6.77 ms p50 ingest.
- **Symbol-pinned 10-session compaction** — -70.1% tokens vs. uncompacted history with 100% fact retention (0% loss).
- **Zero-MCP REST tool dispatch** — 41-token on-demand index vs. 2,743 tokens/turn eager MCP (-97.7%).
- **Deterministic Guards + 3-Stage Pre-Audit Pipeline** — 22.5 µs p95 secret/private-boundary guards (0% FPR), configurable guard escalation limits, headless `owner-approval off` mode, activity-heartbeat stall detection, and cheap-checks → Insi → independent LLM auditing.

## Links
- **Official SDK v0.2.2 (TypeScript & Python):** https://github.com/incordai/incord-sdk
- **npm:** https://www.npmjs.com/package/@incordai/sdk
- **PyPI:** https://pypi.org/project/incord-sdk/
- **Documentation:** https://incord.ai/docs
- **Benchmarks:** https://incord.ai/benchmarks · https://github.com/incordai/watchman-benchmarks
- **Watchman v1.0.8 (Desktop + Linux Headless CLI bundling Inmem + Insi + Inveda + Incode + Inbrowse + Inagent):** https://incord.ai/download
- **Security & Vulnerability Reports:** security@incord.ai
