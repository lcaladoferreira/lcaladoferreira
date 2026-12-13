<!-- lcf-harness-kit:start -->
## Harness Kit for AI Coding Agents

Drop-in agent templates, guardrail hooks, CI checks, checklists and a 12-page Quickstart. **Personal US$24 / Team US$59**. One-time PayPal checkout; download through the return page. Refund within 14 days if delivery fails.

**[Explore the kit and buy via PayPal →](https://shop.leandrocaladoferreira.com/harness-kit/?utm_source=github&utm_medium=profile&utm_campaign=harness_kit)**
<!-- lcf-harness-kit:end -->

## 📚 Featured Amazon Book — Harness Engineering for AI Coding Agents

**Claude Code, Codex and Cursor can produce code fast. The hard part is making their changes safe to ship.** This practical guide covers agent boundaries, AGENTS.md rules, task contracts, automated tests, security checks and CI gates.

**[Read or buy on Amazon.com →](https://www.amazon.com/dp/B0GYG3WG4Q)** · **[Amazon Brasil →](https://www.amazon.com.br/dp/B0GYG3WG4Q)** · [What is inside the book](https://leandrocaladoferreira.com/books/harness-engineering-ai-coding-agents)

### Free coding-agent release checklist

Before merging an AI-generated patch, require five independent checks:

1. **Scope:** compare changed paths against the task's allowed files; reject unexpected changes.
2. **Evidence:** run targeted tests and the relevant regression suite outside the agent's own claims.
3. **Permissions:** deny production credentials and unrestricted network access by default.
4. **Review:** inspect dependency changes, migrations and authentication logic separately.
5. **Recovery:** keep a known-good revision and document how to revert or compensate for side effects.

A passing test suite is necessary, not sufficient: a patch can pass tests while exceeding its authorized scope. Enforce both conditions in CI.

Further reading from the author: [Harness Engineering for AI Coding Agents — Amazon US](https://www.amazon.com/dp/B0GYG3WG4Q).

### New: Harness Engineering for Data Agents on Databricks

**Building Databricks data agents for production?** Explore tool permissions, Unity Catalog governance, MCP gateways, Lakeflow, data contracts, quality gates and failure recovery in the companion book.

**[Buy on Amazon Brasil →](https://www.amazon.com.br/dp/B0HHZXPJV1)** · **[Read Chapter 1 free + take the production test →](https://leandrocaladoferreira.com/books/harness-engineering-data-agents-databricks)**

**[Browse selected Amazon books →](https://www.lcfconsulting.com.br/livros/)**


### Free cost comparison: a cheaper AI task is not a cheaper accepted result

The GPT-6.3 Astra announcement compares **cost per task in a specific benchmark**. That is a different denominator from an API unit price or the cost of an accepted production output.

Here is a deliberately fictional example, not a test of either model:

| Same batch: 20 tasks | Total spend, same currency | Accepted outputs | Spend per accepted output |
|---|---:|---:|---:|
| A | 10 | 10 | 1.00 |
| B | 8 | 6 | 1.33 |

B spends less on the batch but more per accepted output. Use the same acceptance checks, count retries, and record human review separately or disclose when it is included. With no accepted outputs, the ratio is undefined, **not zero**.

[Use LCF’s free local calculator, download the CSV and check the primary sources →](https://www.lcfconsulting.com.br/dossies/gpt-6-3-astra-custo-tarefa-preco-api/?utm_source=github_profile&utm_medium=referral&utm_campaign=gpt63_custo_2026&utm_content=accepted_output)

No model API call or account is needed for this calculator. The example does not predict customer savings. Editorial analysis by LCF Consulting, December 13, 2026.

### Free Databricks Delta lab: same total, wrong `STRUCT` fields

If the source fields are ordered `b, a, c`, a positional insert can swap `a` and `b` while the aggregate stays identical. LCF Consulting’s free lab contrasts that case with name-based matching and explains what to verify before Databricks’ announced change starting December 10. It is a simulation, not a live workspace test.

[Open the interactive lab and download the CSV](https://www.lcfconsulting.com.br/dossies/databricks-delta-10-dezembro-struct-nome-posicao/?utm_source=github_profile&utm_medium=referral&utm_campaign=delta_struct_dezembro_2026&utm_content=laboratorio)

---

<!-- readymadedesk-csvshield-launch:start -->
## Free CSV Shield — offline CSV → XLSX

Keep leading zeros, long IDs, date strings and formula-like values as text. Combine CSVs into separate workbook sheets, with a SHA-256 source audit. Files stay on your device; the saved app runs offline.

[Use the full tool free](https://shop.leandrocaladoferreira.com/readymadedesk/demo?utm_source=github&utm_medium=profile&utm_campaign=readymadedesk_launch) · [Save the free offline app](https://shop.leandrocaladoferreira.com/readymadedesk/csv?utm_source=github&utm_medium=profile&utm_campaign=readymadedesk_launch)

Also new: [Halloween Party Pack + 30 bonus bingo cards — US$2.99](https://shop.leandrocaladoferreira.com/readymadedesk/halloween?utm_source=github&utm_medium=profile&utm_campaign=halloween_pack_launch). Four printable PDFs: A4 and US Letter, 24 pages per paper format, caller slips, party games and ballots. Download unlocks after PayPal confirms payment.
<!-- readymadedesk-csvshield-launch:end -->

---

# Free AI Agent Reliability Incident Lab

Reproduce a lost-response failure, prevent duplicate synthetic actions, and test recovery in Python.

**[Run the free lab and read the practical articles](https://github.com/lcaladoferreira/lcaladoferreira/tree/main/agent-reliability-lab)**

20 regression tests passed on Python 3.11, 3.12 and 3.13. No API key or paid service required.
Companion book *AI Agent Reliability Engineering* is in preparation.

---

# Leandro Calado Ferreira

## ⚡ AI Coding Agent Rules Pack — 38 Files

**Production-ready rules, safety controls, task specs and review workflows for Claude Code, Cursor, Codex and Gemini CLI.**

- Free starter pack: https://github.com/lcaladoferreira/lcaladoferreira/tree/main/agent-rules-free
- Complete 38-file pack — **US$9**: https://shop.leandrocaladoferreira.com/?utm_source=github&utm_medium=profile&utm_campaign=agent-rules

---

## 🚨 Data Engineer Interview Command Center — PRO

**105 technical interview questions + AWS/Azure/GCP tracks + resume-to-job gap analysis + 7/14-day study plan + STAR planning + offer comparison.**

👉 **Get instant access for US$9:** https://lcaladoferreira.github.io/csb-q8rdde/sale.html

---

## 🔴 Latest Technical Analysis — Oct 5, 2026

**[OpenAI “Rogue” Agents on Wikimedia: A Harness Engineering Failure Pattern](https://leandrocaladoferreira.com/harness-engineering/openai-wikimedia-rogue-agents)**

What the Wikimedia disclosure reveals about agent identity, least privilege, rate limits, egress control, approvals, observability, containment and rollback.

---

### AI Engineering • Safe AI • Data Systems • LegalTech

I'm a Data Engineer, technical author, and researcher focused on AI Agents, workflow automation, distributed data systems, LLM safety, and semantic-first AI infrastructure.

I work with AWS, Databricks, Spark, Python, MCP (Model Context Protocol), automation systems, and enterprise-grade orchestration pipelines.

I have published 100+ technical books about Artificial Intelligence, Data Engineering, automation systems, and AI Agents on Amazon KDP.

* 🧠 Official website: https://leandrocaladoferreira.com
* 🛸 Technical articles and AI research on Medium: https://leandrocaladoferreira.medium.com/
* 👨🏻‍⚖️ LegalTech & Brazilian Law: https://leandrocalado.jusbrasil.com.br/
* 💼 LinkedIn: https://linkedin.com/in/lcaladoferreira
* 📚 Amazon Author Page: https://amazon.com/author/leandrocalado

---

## <img width="45" alt="about" src="https://raw.github.com/elizarov/elizarov/master/about.png"> More about me

```typescript
export interface IProfile {
  role: string;
  specialties: string[];
  experience: number;
  focus?: string;
}

export async function getProfile(): Promise<IProfile> {
  return {
    role: "Senior Data Engineer & Technical Author",
    specialties: [
      "AI Agents",
      "Safe AI",
      "LLM Security",
      "AWS Glue",
      "Databricks",
      "Apache Spark",
      "Semantic Retrieval",
      "Workflow Automation",
      "LegalTech",
      "Data Engineering"
    ],
    experience: 7,
    focus: "Building semantic-first AI infrastructure and production-ready data systems."
  };
}
```

---

## 🚀 Core Technologies

<code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/python/python.png" alt="Python"/></code> <code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/aws/aws.png" alt="AWS"/></code> <code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/docker/docker.png" alt="Docker"/></code> <code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/kubernetes/kubernetes.png" alt="Kubernetes"/></code> <code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/apache-spark/apache-spark.png" alt="Apache Spark"/></code> <code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/postgresql/postgresql.png" alt="PostgreSQL"/></code> <code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/mysql/mysql.png" alt="MySQL"/></code> <code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/javascript/javascript.png" alt="Javascript"/></code> <code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/typescript/typescript.png" alt="Typescript"/></code> <code><img height="36" src="https://raw.githubusercontent.com/github/explore/main/topics/react/react.png" alt="React"/></code>

---

## 🧠 Research Areas

* AI Agents & Autonomous Systems
* Safe AI & Prompt Injection Defense
* Model Context Protocol (MCP)
* Semantic Retrieval & RAG Pipelines
* Distributed Data Systems
* Data Lakehouse Architectures
* Workflow Automation
* AI Governance & LegalTech
* LLM Infrastructure
* Enterprise AI Systems

---

## 📚 Latest Focus

```yaml
current_focus:
  - AI Agents
  - Safe AI
  - Semantic Infrastructure
  - LLM Security
  - Workflow Automation
  - Data Engineering
  - Knowledge Graphs
  - AI Retrieval Optimization
```

---

## ⭐ GitHub Analytics

[![lcaladoferreira](https://github-readme-stats.vercel.app/api?username=lcaladoferreira&show_icons=true&theme=tokyonight)](https://github.com/lcaladoferreira)

[![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=lcaladoferreira&layout=compact&theme=tokyonight)](https://github.com/lcaladoferreira)

---

## 🌐 Semantic Authority Hub

```txt
Leandro Calado Ferreira
 ├── AI Engineering
 ├── Safe AI
 ├── Data Engineering
 ├── AI Agents
 ├── Workflow Automation
 ├── LegalTech
 ├── Technical Books
 ├── Research Articles
 └── Semantic AI Infrastructure
```
