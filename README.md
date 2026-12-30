# Karmendra Pandey

**Practice Architect, AI & ML Practice — TEKsystems Global Services**

I build production AI agent systems on AWS, and I publish what I learn in the open. Most of my work is about the problems that show up after the demo works: securing model traffic, knowing what an agent run actually cost, and testing a change before it ships.

## Open-source tools

- **[Argus](https://github.com/karmendra8386/argus)** — a policy-enforcing gateway for LLM traffic: allow, redact, block, or flag every call against YAML policy profiles. On PyPI as `argus-gateway`; software DOI [10.5281/zenodo.24136670](https://doi.org/10.5281/zenodo.24136670).
- **Argus Lens** — the browser companion to Argus: a Chrome extension ("AI Prompt Guard"), live on the Chrome Web Store (v0.1.3), that checks prompts before they leave the browser.
- **[tokenecon](https://github.com/karmendra8386/agentic-ai-token-economics)** — prices live Strands agent runs per task, so a run comes with a receipt instead of a surprise. On PyPI as `tokenecon`; software DOI [10.5281/zenodo.23746441](https://doi.org/10.5281/zenodo.23746441).
- **[agent-cost-mcp-server](https://github.com/karmendra8386/agent-cost-mcp-server)** — an MCP server that puts agent cost data inside the tools agents already use. Built from my design proposal in awslabs/mcp (RFC [#4772](https://github.com/awslabs/mcp/issues/4772)); on PyPI and the official MCP Registry; software deposit DOI [10.5281/zenodo.23680824](https://doi.org/10.5281/zenodo.23680824).
- **[agentic-ai-aws-reference](https://github.com/karmendra8386/agentic-ai-aws-reference)** — a production reference architecture for agentic AI on AWS: CDK skeleton, architecture docs, and tests (MIT).

In the last month, these packages were downloaded from PyPI more than 500 times combined.

## Benchmarks and datasets

- **Argus-Bench** — a 264-case benchmark (204 attack cases, 60 benign controls) for testing whether LLM security controls actually hold. On [Kaggle](https://www.kaggle.com/benchmarks/karmendra8386) (115 views) and Zenodo (about 125 downloads).
- **[PersistAIBench](https://github.com/karmendra8386/persistbench-bench)** — an evaluation corpus for a quieter failure: agents writing false memories that later sessions believe.
- **Cost Per Correct** — a public benchmark and open dataset (CC BY 4.0) for what a correct agent answer costs. [Kaggle benchmark](https://www.kaggle.com/benchmarks/karmendra8386/cost-per-correct) · [Hugging Face dataset](https://huggingface.co/datasets/karmendra8386/cost-per-correct) (114 downloads last month) · Zenodo DOI [10.5281/zenodo.23439614](https://doi.org/10.5281/zenodo.23439614).

## Upstream contributions

My fixes have merged into projects other teams build on:

- **AWS Strands Agents SDK** — three merged PRs in [harness-sdk](https://github.com/strands-agents/harness-sdk/pulls?q=is%3Apr+author%3Akarmendra8386+is%3Amerged) ([#4853](https://github.com/strands-agents/harness-sdk/pull/4853), [#4936](https://github.com/strands-agents/harness-sdk/pull/4936), [#6405](https://github.com/strands-agents/harness-sdk/pull/6405)), plus a merged [samples PR](https://github.com/strands-agents/samples/pull/325), with more open ([#5931](https://github.com/strands-agents/harness-sdk/pull/5931) and [#5060](https://github.com/strands-agents/harness-sdk/pull/5060) in harness-sdk; [#328](https://github.com/strands-agents/samples/pull/328) and [#329](https://github.com/strands-agents/samples/pull/329) in samples).
- **AWS Labs** — a merged fix in [agentcore-samples](https://github.com/awslabs/agentcore-samples/pull/2235) (Amazon Bedrock AgentCore), the agent-cost RFC in [awslabs/mcp](https://github.com/awslabs/mcp/issues/4772), and the server implementation under review there ([#4807](https://github.com/awslabs/mcp/pull/4807)).
- **Apache Gravitino** — three merged PRs ([#14544](https://github.com/apache/gravitino/pull/14544), [#14623](https://github.com/apache/gravitino/pull/14623), [#14806](https://github.com/apache/gravitino/pull/14806)).
- **AVE (OWASP MCP Security)** — merged [PR #506](https://github.com/aveproject/ave/pull/506) (Dec 13, 2026), an AVE-to-OWASP-MCP crosswalk fix.

Also open and under review: [EleutherAI/lm-evaluation-harness #4794](https://github.com/EleutherAI/lm-evaluation-harness/pull/4794) (Argus-Bench model-as-detector tasks), [IBM/mcp-context-forge #7644](https://github.com/IBM/mcp-context-forge/pull/7644), [BerriAI/litellm-docs #3492](https://github.com/BerriAI/litellm-docs/pull/3492) (which also lists Argus as a guardrail provider), and a draft conformance-schema PR ([#85](https://github.com/abisheakp197/nti-spec/pull/85)) in the NTI spec, tied to the Linux Foundation Lab NTI project.

## Current build: IDO

**[IDO — Intelligent Data Operations](https://github.com/karmendra8386/ido-agentic-web)** is an agentic system for data-operations incidents, built on AWS Lambda, EventBridge, and DynamoDB, with Claude on Amazon Bedrock at runtime through Strands Agents, and human approval built into the loop. It is my entry in the AWS MSP AI Hackathon ([Devpost](https://devpost.com/software/intelligent-data-operations-ido)), with judging in January 2027. The public repo documents the architecture; the submission source stays private while judging runs, as the hackathon requires.

## Writing

Three hands-on articles on **AWS Builder Center**, each linked to the citable work behind it:

1. [Every LLM Call Should Pass Through a Security Layer — Here's the Pattern](https://builder.aws.com/content/3KT003C7DNJxr4m20Bu4Teoqm2U/every-llm-call-should-pass-through-a-security-layer-heres-the-pattern) — the Argus pattern.
2. [Every Agent Run Should Come With a Receipt](https://builder.aws.com/content/3KexbQmMtjr4M9sB12oke2knKeL/every-agent-run-should-come-with-a-receipt) — agent cost, per task.
3. [Don't Ship an Agent Change You Haven't Tested](https://builder.aws.com/content/3KnRkIiOTPg8zzo9IIJLNXpi6va/dont-ship-an-agent-change-you-havent-tested) — eval-gated deployment.

I also write on [dev.to](https://dev.to/karmendra_pandey_43ac6983) (15 articles) about running agents in production.

## Standards and papers

- **IETF** — author of two Internet-Drafts on AI agents in the WIMSE working-group area: [draft-pandey-agent-identity](https://datatracker.ietf.org/doc/draft-pandey-agent-identity/) (version -03, December 2026), on identity and authorization for AI agents, and [draft-pandey-agent-autonomy](https://datatracker.ietf.org/doc/draft-pandey-agent-autonomy/) (version -00, December 2026), on graduated autonomy. I also review other WIMSE drafts.
- **OWASP AIVSS** — contributor to the AIVSS (AI Vulnerability Scoring System) project: my mitigation-factor proposal survives in the published v1.0 specification as required evidence fields, and the v1.0 key contributors table (Table 1) lists "Karmendra Pandey | TEKsystems Global Services." The AEI v1.1 release (scheduled Jan 2, 2027) will thank me by full name in its acknowledgements.
- **OWASP Agent Control Standard** — posted issue #148 (October 2026) and contributed to issue #296.
- **Preprints** — research papers on Zenodo with DOIs, including [Guarded at the Door, Honest in Memory](https://doi.org/10.5281/zenodo.24269170), [Your AI Agent Is Now an IAM Principal](https://doi.org/10.5281/zenodo.23199764), [Graduated Autonomy for AI Agents](https://doi.org/10.5281/zenodo.25062288), AEGIS-Sat, and the Argus-Bench and Cost Per Correct papers behind the tools above.
- **Book chapter (accepted)** — "Verifying Agentic AI in Public Institutions," accepted for IGI Global's *Learning Governance for Adaptive Public Policy in the Age of AI*; the full chapter is due Feb 24, 2027.

## Judging and peer review

- **Judge — HackOHI/O 2026**, Ohio State's hackathon (October 2026).
- **Peer reviewer with PREreview** — 28 preprints reviewed (32 review entries).
- **Upstream PR reviews** — I review other contributors' pull requests, including Apache Gravitino, where my review findings on #14343 were addressed by the author, my review of #14372 was approved by the maintainer, and I reviewed the row-filter validation fix #15780 (all December 2026).
- Judging-pool applications submitted in 2026 to lablab.ai (AI hackathon mentor), the Tech in Motion Timmy Awards (judge), and Major League Hacking (central judging pool).

## Recognition

- **DevOps Dozen 2026** — finalist in three categories (public vote closes Dec 31, 2026).
- **HW Foundation 50 Under 50 in AI** — 2026 Honoree (inaugural class).
- Talk proposals under review for 2027 (PyCon US, AGNTCon, DevOpsDays, FinOps X/Tokenomicon, VS Live!, Code for America Summit).

## Certifications

- AWS Certified Solutions Architect — Professional
- AWS Certified AI Practitioner
- Claude Certified Architect — Foundations

---

*Everything linked here is public. If you are building agents for production and any of this is useful, the repos are the fastest way to reach the work.*
