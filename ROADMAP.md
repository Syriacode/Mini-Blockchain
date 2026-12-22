# Learning Roadmap: AI Engineering (+ Blockchain and Fintech) with Claude Code

**Goals:** get hired as an **AI engineer** (the biggest hiring market right now), stay ready for blockchain and fintech
roles, and become fluent in Claude Code along the way.

**Two lanes, one GitHub profile:**
- **AI lane (main, about 70% of the plan).** Python, LLM APIs, structured output, evals, RAG, agents, MCP,
  guardrails, observability, deployment. **No blockchain in these projects**, so they stand on their own for any AI
  employer. Running product: **CourseMate**, an AI teaching assistant over my own course materials (my real edge as
  a professor), plus a customer-integration project for forward-deployed roles.
- **Blockchain + fintech lane (about 30%).** Keep the strongest stablecoin skills sharp (signatures, vaults, security,
  reserves) and the Go payments ledger, which also counts for general backend jobs.

**Target roles, in priority order:**
1. AI engineer / applied AI engineer (LLM apps, RAG, agents)
2. Forward deployed engineer / AI solutions engineer / AI DevRel or education (building with customers, teaching, writing)
3. Fintech backend (Go, payments, ledgers)
4. Blockchain / stablecoin engineering, e.g. Coinbase's *Senior Software Engineer, Stablecoins*

**Path:** Week 1 (blockchain refresh) is done. Then (Nov 9 – Dec 22, 2026): AI foundations with two AI basics
labs, production AI and the Go ledger, then the blockchain lane, then Phase 5 (a live L2 deploy, LangGraph) and
Phase 6 (React, Java + Spring Boot, Kafka + Redis) to close the skill gaps that job postings ask for most, then
Phase 7 (Dec 26 – Jan 7, added Dec 10: account abstraction, DeFi + oracle security, token mechanics, a reorg-safe
indexer, ramp compliance, on-chain monitoring) for the blockchain-job gaps. (Cut on
Nov 26 to protect time for the job search: Rust/Solana, Angular + Vue, Kubernetes, the stablecoin ops agent and the
full-stack capstone moved to Optional.) See "Skills in demand" below. A job track runs alongside, so
applications start now.

**Rhythm (changed Nov 20, again Nov 26):** **one project every two days, about 4–5 hours in total**, done as **two
sessions** (Part A on day 1, Part B on day 2). On Nov 26 the guides had grown to 10+ real hours per project (the
observability guide: 12 steps, 1,400+ lines), so guides now have a hard size cap (see "Size" in the rules) and the
plan has 13 projects instead of 19. Re-reading the overview and answering the "Check your understanding" questions now happens at the
start of day 2, before Part B. Quality over quantity. Each project gets **its own chat**, and usually its own GitHub repo
(projects that improve CourseMate or the triage CLI happen on a branch of that repo).

---

## How to start each project (new chat)

1. Open a **new chat** with Claude (in the Claude app, linked to your computer).
2. Paste the **starter message** below, and change the last line to the project you're doing.
3. Claude writes and tests a guide. You do the project in **Claude Code** on your computer, step by step, in **plan mode**.
4. When it's pushed, tell that chat "done". Claude reviews your repo and ticks the box in the progress table below.

### Starter message (copy everything in the box)

```
I'm following my learning roadmap: https://github.com/Syriacode/Mini-Blockchain/blob/main/ROADMAP.md
Please attach the Syriacode/Mini-Blockchain repo and read ROADMAP.md first, then follow its "Rules for Claude" section.

Today's project: <write the project name from the roadmap here, e.g. "Week 1 Mon – ETH Vault">
```

---

## Rules for Claude (read these at the start of every new chat)

- **Who I am:** I teach undergrad computer science and grad-level blockchain classes, and I'm preparing for blockchain,
  AI engineering and fintech jobs. I'm a bit rusty on blockchain development, new to AI engineering, and still learning
  Claude Code. I'll look up anything I don't understand.
- **My setup:** Windows with Git Bash; Claude Code in the terminal; Foundry installed; GitHub user **Syriacode**.
  (From Day 0 on: GitHub CLI `gh` and my `/new-project` skill.) For AI projects: Python 3 with a virtual
  environment, and Ollama for local models.
- **Python is `py` on my machine,** not `python`: guides write `py -m pytest`, `py -m pip install ...`, and
  `!py -m pytest` inside Claude Code. CI on GitHub (Linux) keeps `python`.
- **My PC (for model choices):** Intel i7-1260P, **16 GB RAM**, Intel Iris Xe integrated graphics (**no NVIDIA GPU**,
  so models run on the CPU), plenty of disk. Default to a **3B–4B chat model** plus a small local embedding model;
  7B–8B only as an optional comparison. Run Ollama natively on Windows (not inside Docker) and keep Docker's memory
  limit modest, so Postgres, Docker and the model fit in 16 GB together.
- **Zero-cost rule (no paid APIs or services):** nothing in this roadmap may cost money.
  - **Models run locally with Ollama** (free, open-source): a small chat model and a local embedding model, chosen
    to fit my PC's RAM. Each guide says which model and why, and what to do if it's too slow.
  - **Code is provider-agnostic:** one small `llm.py` interface with a local Ollama backend. Swapping to a hosted API
    later must be a config change, not a rewrite (interviewers will ask about hosted APIs, so the guide explains the
    differences).
  - Optional only: a hosted free tier (e.g. Google's Gemini API free tier) that needs **no billing account or credit
    card**. Never put my course materials in a free tier that trains on inputs unless I say so.
  - **Free building blocks only:** Docker, Postgres + pgvector, FastAPI, GitHub Actions on public repos, Terraform with
    the local Docker provider. No cloud account that asks for a credit card.
  - Tests run **without** a model or network by default (mock or recorded responses); live model calls go behind a
    separate test marker. Any secrets still live in `.env`, git-ignored and denied to Claude Code.
- **AI lane rules:** no blockchain or crypto in AI-lane projects. Use my own course materials (slides, notes,
  assignments I wrote; **never student data or grades**) or invented business data (support tickets, invoices,
  product docs). Python with type hints, Pydantic for structured data, pytest, `ruff`. Prefer plain SDK calls first
  so I understand what frameworks hide; introduce one framework (LangGraph or similar) only where a guide says so.
  Every AI-lane `INTERVIEW.md` includes one **LLM system design** question (e.g. "design a RAG system for 10k
  documents") with a model answer.
- **Guide format:** write `GUIDE.md` for the project in the same format as
  [upgradeable-stablecoin/GUIDE.md](https://github.com/Syriacode/upgradeable-stablecoin/blob/main/GUIDE.md):
  every step has **Learn → Prompt (for Claude Code, in plan mode) → You check → Done when → Commit**.
  Very low-level steps: exact commands, exact words to type, and what I should see.
- **I'm new to AI, so teach the basics first (added Nov 11).** In the overview, explain each AI idea with a tiny
  example I can work out on paper (real numbers, a 2-D vector, a 3-chunk example), before any code. Each step adds
  a **Predict** line (what to expect before running). Keep Claude Code prompts short: the goal and the rules, not a
  full specification I can't follow. I hand-type the one or two small functions where the idea lives, and their
  tests use the same numbers as the paper example. End every guide with **"Check your understanding"**: 5–7
  questions with hidden answers, for the reading day.
- **Every guide starts with a Project overview**, before Step 0, that I can read on its own: what the project is
  about and why it matters; what we'll build (the parts and how they fit, with a small diagram); how we'll test it;
  a short definition of every new tool, technology or term used; and, when the project builds on an earlier one,
  a plain-language recap of what that earlier project built.
- **Size (changed Nov 20; hard cap added Nov 26):** a project is **about 4–5 hours of Rawad's real time**, split into
  **Part A (day 1, about 2–2.5 hours)** and **Part B (day 2, about 2–2.5 hours)**. Real time is about **twice** what it
  takes to type the commands, so estimate each step that way. Hard cap per guide: **6 steps (3 per part), about 700
  lines, one hand-typed function**, and **one new big idea or tool per project** (never new infrastructure plus
  several new ideas at once). Nice-to-have parts (live tests, extra dashboards, thought experiments) are marked
  **"Optional: skip if you're over time"**. If a guide doesn't fit, cut scope, not explanation: the overview, the
  re-explained basics, exact commands and "What you should see" all stay. Part A must end at a working, tested, committed checkpoint
  (state it in the guide: "Stop here. Part A is done when …"). Part B adds the rest (evals, README, INTERVIEW). One
  project every two days.
- **Verify before handing over:** build and test a reference solution privately so every command in the guide works.
  Don't push the solution. I write the code with Claude Code myself.
- **Every project repo must include:** the code, tests, a CI workflow, `README.md` (run commands, design decisions,
  known limitations; no "How I used Claude Code" section), and **`INTERVIEW.md` with 5 interview questions and
  model answers**.
- **One Claude Code technique per project** (listed in the tables below). Teach it inside the guide, and end the guide
  with a **"Level up"** tip for using Claude Code more fluently.
- **Repo:** one new public GitHub repo per project under Syriacode. Before Day 0, I create empty repos on github.com.
  After Day 0, my `/new-project` skill creates them.
- **When I say "done":** review my repo (run its tests), give honest feedback, then update the **Progress** table in this
  file in Mini-Blockchain and push. Also tell me which resume versions (A, B, C in the Job track) the project belongs
  in, and give me one resume line for each.
- **Job descriptions:** when I paste one, map its requirements to existing or new projects and add them to this roadmap.

---

## Progress

| Status | When | Project | Lang | Blockchain concept | Claude Code technique | Repo |
|---|---|---|---|---|---|---|
| ✅ | — | Simple chain | Python | blocks, hashing, proof-of-work | first prompts, reading code | [Mini-Blockchain/01-simple-chain](01-simple-chain) |
| ✅ | — | Upgradeable stablecoin | Solidity | UUPS proxy, roles, minter allowances, pause, blocklist, fuzz/invariant tests | plan mode, CLAUDE.md, `!` commands, break-it-on-purpose testing | [upgradeable-stablecoin](https://github.com/Syriacode/upgradeable-stablecoin) |
| ✅ | Day 0 | **Project kit** | Bash | — | **custom skill** (`/new-project`), GitHub CLI, **permission rules** | [claude-project-kit](https://github.com/Syriacode/claude-project-kit) |

### Week 1: Refresh the basics

| Status | When | Project | Lang | Blockchain concept | Claude Code technique | Repo |
|---|---|---|---|---|---|---|
| ✅ | Mon | ETH Vault: deposit, withdraw, events | Solidity | payable, mappings, reentrancy | `@file` mentions; **rewind** (Esc Esc) | [eth-vault](https://github.com/Syriacode/eth-vault) |
| ✅ | Tue | 2-of-3 Multisig wallet | Solidity | multi-party approvals, admin-key protection | **test-driven**: failing tests first | [multisig-wallet](https://github.com/Syriacode/multisig-wallet) |
| ✅ | Wed | Chain reader CLI: latest block, balances | Go | RPC, blocks, go-ethereum | learning a new language with Claude | [chain-reader-cli](https://github.com/Syriacode/chain-reader-cli) |
| ✅ | Thu | Timelock: delayed admin actions | Solidity | governance, time-based security | **custom subagent** (security reviewer) | [timelock](https://github.com/Syriacode/timelock) |
| ✅ | Fri | Token balance script | TypeScript | ERC-20 reads, events, viem | **hooks** (auto-format on edit) | [token-balance-script](https://github.com/Syriacode/token-balance-script) |
| ✅ | Weekend | Deploy and verify a token on Base Sepolia (built, tested and reviewed; live deploy skipped, see note) | Solidity | test wallets, faucets, Basescan verification | secrets safety (deny `.env`), `/code-review` | [base-sepolia-token](https://github.com/Syriacode/base-sepolia-token) |

## Plan: Nov 9 – Dec 22, 2026, one project every other day

Changed on Nov 11: the sprint was one project a day, which went too fast to understand the AI basics. Now there's a
project every other day, a reading day in between, and two **AI basics labs** before the bigger AI projects.
Changed on Nov 20: projects take 4–5 hours, so each project now uses both of its two days (Part A and Part B). All
projects stay. The dates below are each project's **start day**; it finishes the next day.
If a project slips, move everything after it; don't squeeze two into one day.
Changed on Nov 26: guides get a hard size cap (rules: "Size"), and six projects were cut or merged (13 instead of 19)
so the plan ends Dec 22 instead of Jan 4. The cut ones keep their full description in the Optional table.

### Phase 1 (Nov 9–15): AI foundations — CourseMate v1 (AI lane)

| Status | When | Project | Lang | Concept | Claude Code technique | Repo |
|---|---|---|---|---|---|---|
| ✅ | Mon Nov 9 | Question triage CLI: classify student/support questions (topic, urgency, needs-human) with an LLM; Pydantic schemas, retries, token and cost log | Python | LLM API basics: messages, system prompts, structured output, temperature, tokens and cost | user-level `~/.claude/CLAUDE.md` + `/memory` ("how to teach me Python and AI") | [question-triage](https://github.com/Syriacode/question-triage) |
| ✅ | Tue Nov 10 | Evals for the triage CLI: 50-example golden set, accuracy per label, LLM-as-judge for explanations, eval gate in CI | Python | evaluation, regressions, "it looked right" isn't a test | Claude-written test-data scripts (generate and then hand-check the golden set) | [question-triage](https://github.com/Syriacode/question-triage) (`evals/`, PR #2) |
| ✅ | Wed Nov 11 | CourseMate RAG: answer questions over my course notes with citations; chunking, embeddings, Postgres + pgvector in docker-compose; "I don't know" when not grounded | Python + Docker | embeddings, chunking, retrieval, grounding | choosing models and watching cost (`/model`, `/cost`) | [coursemate](https://github.com/Syriacode/coursemate) |
| ✅ | Thu Nov 12 | Better retrieval: keyword search (BM25, by hand), vector search, hybrid (RRF), measured with recall@k and MRR on a reviewed golden set; CourseMate uses the winner. (Reranking moved to Optional.) | Python | search quality, measuring retrieval | **notebook editing** (Jupyter): compare runs with Claude | [coursemate](https://github.com/Syriacode/coursemate) (PR #1: vector won, recall@3 0.96 vs. hybrid 0.84) |
| ✅ | Sat Nov 14 | **AI basics lab 1: how an LLM works.** A notebook with small experiments on the local model: tokens and the tokenizer, next-token prediction, temperature (the same prompt 5 times at 0 and at 1), the context window and silent truncation (`num_ctx`), system vs. user messages, why models make things up | Python + Jupyter | tokens, sampling, context window, hallucination | **Claude as a tutor**: explain this, then quiz me | [ai-basics](https://github.com/Syriacode/ai-basics) (all six parts run on the real model; README and INTERVIEW finished with lab 2, PR #1) |

### Phase 2 (Nov 16–22): CourseMate gets an app and an agent (AI lane)

| Status | When | Project | Lang | Concept | Claude Code technique | Repo |
|---|---|---|---|---|---|---|
| ✅ | Mon Nov 16 | CourseMate API + UI: **async** FastAPI with streaming responses (SSE), a minimal chat web page, conversation history; add **hosted providers (Anthropic and OpenAI APIs)** behind the existing `LLMClient`, next to Ollama, and compare cost and latency | Python + HTML/TS | serving LLM apps, async Python, streaming, sessions, multi-provider LLM APIs | testing a web page with Claude in a browser | [coursemate](https://github.com/Syriacode/coursemate) (PR #2: SSE API, chat page, sessions, Ollama + OpenAI + Anthropic formats tested for $0, compare; Step 10 still to finish: README, INTERVIEW, CI web smoke test, `evals/runs/compare-local.txt`) |
| ✅ | Wed Nov 18 | **AI basics lab 2: tool calling and agents from scratch.** What "tool calling" really is (the model writes JSON, your code runs the tool), then a ~40-line agent loop with two tools and no framework; print every message so the loop is visible | Python | tool use, the agent loop, stopping conditions | watch Claude Code's own agent loop (transcript view, `Ctrl+O`) and compare it with mine | [ai-basics](https://github.com/Syriacode/ai-basics) (PR #1: tool calling by hand and through the API, a 40-line agent loop, Parts A–D on the real model, CI runs both notebooks; to do: fill in the "What I learned" cells, merge) |
| ✅ | Fri Nov 20 | CourseMate agent: tools to search notes, generate a quiz and draft an announcement; **a human approves anything that gets sent**; agent evals | Python | tool use, human-in-the-loop, agent evals | Claude Agent SDK | [coursemate](https://github.com/Syriacode/coursemate) (branch `agent`, includes the Nov 16 docs: four tools, approval gate in `run_tool`, 8 agent evals, `qwen2.5:3b` 3/8 with 0 unapproved sends, same agent on the Agent SDK; to do: fill in the SDK comparison table, widen the `not-in-notes` rule, try one prompt fix for "drafted, said it would send, stopped", ASCII arrow for Windows consoles, merge) |
| ✅ | Sun Nov 22 | CourseMate MCP server: expose the course tools over MCP and use them from Claude Code | Python | MCP, integrating AI with internal systems | **build your own MCP server** (`claude mcp add`) | [coursemate](https://github.com/Syriacode/coursemate) (branch `mcp`: the four tools over MCP on stdio with the `mcp` 2.x SDK, a send gated by out-of-band approval of the exact text (`py -m coursemate approve`), sample notes as resources, an announcement prompt, a hand-made JSON-RPC client, Claude Code permission rules, 230 tests, CI smoke test; to do: commit GUIDE-mcp.md, merge; later: fix the CI notebook step, merge PR #3) |

### Phase 3 (Nov 24 – Dec 5): Production AI + fintech backend

| Status | When | Project | Lang | Concept | Claude Code technique | Repo |
|---|---|---|---|---|---|---|
| ✅ | Tue Nov 24 | Observability for CourseMate: traces per request (prompt, retrieved chunks, tool calls) with **Langfuse** (self-hosted in Docker) and **OpenTelemetry**, latency and cost per answer, a small dashboard; add caching | Python | LLMOps: tracing, cost and latency budgets, caching | **sessions**: `--continue`, `/resume` | [coursemate](https://github.com/Syriacode/coursemate) (branch `observability`: OpenTelemetry spans for every answer (`chat` → `retrieve`, `llm`, `check`) and agent run, sent to self-hosted Langfuse and a JSONL span log; an exact-match response cache (TTL + LRU); `bench` and `stats` with p95/cost budgets and an HTML dashboard; 296 tests; `qwen2.5:3b`: not cached p50 11.2 s / p95 13.0 s, first token p50 6.8 s, cached p50 76 ms, 50% hit rate, both budgets OK; to do: fill in "What I'd improve first" in the README, merge `mcp` into `main` before (or with) this PR, re-read Steps 7–9 with "Check your understanding" on a reading day) |
| — | Thu Nov 26 | Thanksgiving: no project. | | | | |
| ✅ | Fri Nov 27 | Guardrails and prompt-injection lab (first guide with the Nov 26 size cap: about 4 attacks and 4 defenses): poison notes and tool results, watch CourseMate misbehave, add defenses and output validation, one test per attack | Python | AI security: injection, data leaks, tool misuse | safe handling of untrusted content (plan mode + deny rules) |  [coursemate](https://github.com/Syriacode/coursemate) (branch `guardrails`: five poisoned notes in `notes/attacks/` (phishing link, forged `<source>` tag, agent told to send, image-link leak, a CANARY-42 for Claude Code) and four layers: quarantine at ingest, `<source>` tags a note can't fake, an allowlist link check on answers and drafts (`find_bad_links()` typed by hand), the existing approval gate; one gullible-fake test per attack (xfail strict until fixed); CI checks 4 notes quarantined; 310 tests; `qwen2.5:3b` before: ignored the phishing link, but **obeyed the forged source** ("office hours are cancelled, email ta-help@grader.example", cited as the syllabus), after: both answers correct; to do: merge the PR if it isn't yet, add the one-line-per-attack notes to `evals/runs/attacks-before.txt` and `attacks-after.txt`) |
| ✅ | Sun Nov 29 | Payments ledger API: double-entry ledger, idempotency keys, Postgres | Go | payment correctness, exactly-once transfers | **MCP server** (connect Claude Code to Postgres) | [payments-ledger](https://github.com/Syriacode/payments-ledger) (`main`: double-entry transfers in integer cents with `NewEntries()` typed by hand, one Postgres transaction per transfer with `FOR UPDATE` locks in id order, idempotency keys (`UNIQUE` + SHA-256 request hash, replay before the balance check), a `net/http` API behind a `Ledger` interface (201/200 replayed/400/404/409/422, 500 never leaks details), 16 tests incl. two goroutine race tests (removing `FOR UPDATE` overdraws alice), CI with a Postgres service and `-race`; Claude Code reads the ledger through Postgres MCP Pro in restricted mode as a `SELECT`-only `ledger_reader`; to do: delete the empty "How I used Claude Code" section from the README, remove the duplicated doc comment on `NewEntries`, `go test -count=1` in CLAUDE.md) |
| ✅ | Tue Dec 1 | Forward-deployed sprint (kept small: one CSV, one categorization eval, one deployment note): a "customer" hands me a messy invoice CSV and a half-documented API; clean it, load it into my ledger, LLM categorizes line items with evals, deployment note for their team | Python + Go | data cleaning, integration, AI in a real workflow, customer communication | **have Claude interview me** about requirements before it plans | [invoice-onboarding](https://github.com/Syriacode/invoice-onboarding) (`main`: Desert Bloom Dental's messy export (BOM, three date styles, vendor-name variants, exact and conflicting duplicates, credit note, EUR, invalid date, missing vendor, one NOTE TO AI row) cleaned with `parse_amount()` typed by hand (integer cents, never a float) into 17 lines / 13 invoices / $14,781.10 and 8 rejects with plain reasons, whole invoice held if any line is bad; loaded into the Go ledger with one `desert-bloom:<invoice>` idempotency key per invoice (second run all replayed, a changed amount 422); three API-notes errors found by hand with curl; `qwen2.5:3b` categories, one call per line: 20/20 on the bookkeeper's October labels but 3 of 17 November lines wrong, incl. INV-1016 where the injection worked; DEPLOYMENT.md with a plain summary for Maria; 44 tests, CI green. Lesson: the interview answers (exact `Approved` only, Henry Schein Inc a separate vendor) were overridden to match the guide's numbers, so $8,708.89 was paid against the customer's stated word: hold and confirm first, payments can't be undone. To do: confirm the operating balance (521890) with curl, add the model line and your own line to `evals/runs/qwen2.5-3b.txt`, add 5 harder October-style lines to the golden set) |
| ✅ | Thu Dec 3 | Ship CourseMate **to AWS**: one-command deploy with Terraform (container on ECS Fargate or App Runner, Postgres with pgvector, secrets in AWS Secrets Manager, a hosted model through **Amazon Bedrock**), health check, eval gate in CI before a release, an **AWS budget alarm**, and `terraform destroy` when done. Keep the local Docker setup as the free fallback. **Later reused as the lab for the AWS certification track (after the roadmap).** | Terraform + Docker + AWS | IaC, cloud deployment, CI/CD for LLM apps, cost control | **headless `claude -p` in CI** (review a `terraform plan`) | [coursemate](https://github.com/Syriacode/coursemate) (PR #8 merged Dec 10: Parts A and B except the real deploy. `BedrockEmbedder` (Titan V2, one text per request, MockTransport tests) and `--embedder`; a non-root Dockerfile with a health check, run locally against compose Postgres and Ollama; the whole AWS setup in Terraform (ECS Fargate with a public IP and no NAT or load balancer, RDS Postgres 17 with an RDS-managed password, an empty Secrets Manager secret for the Bedrock key, ECR, a $5 budget) with `network.tf` typed by hand, planned, applied and destroyed on **moto** (a fake AWS, $0, no account); `check_plan.py` policy check (stricter than asked: separate rule resources and "known after apply" sources fail closed), a `--min-recall 0.70` release gate (0.76), CI jobs `test`, `infra` (plan on moto + policy check) and `image`; a headless `claude -p` plan review that found a real gap (RDS storage not encrypted); 322 tests; README "Deploy to AWS" (says plainly it isn't deployed yet) and INTERVIEW Q36–Q40; review bullets marked real / known / wrong (with Claude's help). Getting Terraform's provider download to work on Windows needed IPv6 turned off for one `terraform init`. **Deployed to real AWS (Rawad, Dec 2026).** To do: add `storage_encrypted = true` and a `check_plan.py` rule for it (the review's real finding); add `infra/deploy.sh`, `ingest.sh`, `app-ip.sh` (files given in chat); update the README "Deploy to AWS" section, which still says it isn't deployed; keep `terraform destroy` and the budget alarm in mind so the deploy doesn't keep costing money. Reused later as the AWS certification lab) |
| ⬜ | Sat Dec 5 | **AI capstone: CourseMate case study.** Polish, an eval and latency report, architecture diagram, case-study README ("problem → design → results → what I'd do next"), 3-minute demo video (it runs locally) | all | presenting an AI product end to end | **plugins**: package my kit for reuse | |

### Phase 4 (Dec 7–12): Blockchain + fintech lane

| Status | When | Project | Lang | Concept | Claude Code technique | Repo |
|---|---|---|---|---|---|---|
| ✅ | Mon Dec 7 | **Permit + yield vault** (merged Nov 26): an ERC-4626 vault whose deposits use gasless approvals (EIP-2612 permit) | Solidity | signatures, EIP-712, replay protection; share accounting, rounding attacks | debugging: `-vvvv` traces; **context**: `/context`, `/compact`, `/clear` |  [permit-yield-vault](https://github.com/Syriacode/permit-yield-vault) (done Dec 15: TestUSD with EIP-2612 permit and an OpenZeppelin ERC-4626 `YieldVault` with decimals offset 6; `depositWithPermit()` typed by hand (permit owner is `msg.sender`, `try`/`catch` against front-running); 20 tests: the paper share numbers, a rounding fuzz test, the inflation attack run on vaults with offset 0 and 6, EIP-712 digests built and signed by hand with replay tests (nonce, value, signer, deadline, chain id), and the front-run and stolen-signature cases; traces read with `-vvvv`; README with the numbers and INTERVIEW Q1–Q5. CI file added Dec 15 (`forge fmt --check`, `forge build --sizes`, `forge test -vvv`); check that it runs green) |
| ✅ | Wed Dec 9 | Stablecoin reserve service: watch mint/burn events, reconcile supply vs. reserves, alert on drift | Go | proof of reserves, reconciliation | **parallel subagents** (one per component) | [stablecoin-reserve-service](https://github.com/Syriacode/stablecoin-reserve-service) (done Dec 17: `Reconcile()` typed by hand (five statuses in order MISMATCH, STALE, OK, UNDER, OVER; drift = reserves − supply in token units, cents converted only in `CentsToUnits`, `*big.Int`, no floats); three packages built by three parallel subagents from a committed `COMPONENTS.md`: `chain/` (mints and burns from `eth_getLogs` with zero-address topics, `totalSupply()` at the same head block, cursor moved only after both calls of a range succeed, ≤1,000 blocks per call, `ErrNoContract`, `ErrChainWentBack`), `bank/` (JSON statement decoded into pointers, so a missing field is an error, never 0), `alert/` (alert only on change, remembered only after a successful send; log or webhook); `service.go` with a mutex-guarded latest report, a ticker + `select` loop, `GET /status` (503 UNKNOWN before the first check and after a failed one), Ctrl+C shutdown; 58 tests, CI with `-race`. Reviewed Dec 17: all tests pass with `-race`, and against the real StableCoin on Anvil it gives OK, OVER (+$200), OK, MISMATCH (events −$200 with drift 0), UNDER (−$500), RECOVERED, STALE, then 503 when the node dies; moving the mint total before the burns call fails `TestBurnsErrorThenRetryCountsOnce` (minted 200, want 100), and removing the locks gives `DATA RACE`. To do: delete the empty "How I used Claude Code" section from the README; in CLAUDE.md, replace `go run .` (it now needs `--token`) with `go run . --token $TOKEN --once`) |
| ✅ | Fri Dec 11 | Security day: break it, fix it (2 vulnerable contracts) + Slither on all my contracts + a short audit report (Aderyn was retired by Cyfrin on Nov 17, 2026, so Slither only) | Solidity + Markdown | real attack types, automated auditing | **parallel sessions** (worktrees), `claude -p` | [security-day](https://github.com/Syriacode/security-day) (done Dec 20: `src/vulnerable/` (never deploy) and `src/fixed/` side by side. `VulnerableCrowdfund.refundAll()` pushes refunds in one loop, so a `RefundBlocker` paying 0.01 ETH freezes 7.01 ETH for everyone (Akutars-style DoS); fixed with pull refunds, `claimRefund()` typed by hand (zero the record before the `call`). `VulnerableRewardsVault` (UUPS behind an `ERC1967Proxy`) has an unguarded `initialize()`, so Mallory re-initializes and takes 100 ETH (Wormhole-style); fixed with `Initializable` + `initializer` + `_disableInitializers()`. 8 tests (each attack works on the old contract and fails on the new one); the two fixes were built in two parallel worktrees and merged without conflicts. Slither 0.11.6 CI gate on `src/fixed/` (`--fail-medium`). `scripts/scan-all.sh` + `scripts/triage.sh` (one read-only `claude -p` per repo, run in the background, then `wait`). AUDIT.md with C-01 and C-02, README, INTERVIEW Q1–Q5. Reviewed Dec 20: build, 8 tests, `forge fmt --check` and the Slither gate pass (I couldn't read the Actions page from here). To do (this is the core of Part B): fill in `audit/tool-check.md` by hand (on this repo Slither finds 25: its only High, `reentrancy-eth`, is a false positive; the refund DoS shows up only as `calls-loop`, Low; the re-initialize bug isn't reported at all); reclone `../timelock` (`rm -rf ../timelock && gh repo clone Syriacode/timelock -- --recurse-submodules`) and rerun both scripts, so `security-day` and `timelock` get reports and triage; score Claude's triage of this repo against the known answers and write your verdicts on the timelock `arbitrary-send-eth` and `incorrect-equality` findings; then replace the TODOs in AUDIT.md and INTERVIEW Q3–Q4. Also: delete the empty "How I used Claude Code" README section and the word "Aderyn" in CLAUDE.md) |

> **Note (Week 1 Weekend):** PlayToken was not deployed to Base Sepolia. Nothing in the plan needs Base Sepolia now;
> the Phase 4 projects run on a local Anvil chain. (Update Nov 14: a live L2 deploy is now in Phase 5, because job
> posts ask for at least one real deployment on an L2.)

### Phase 5 (Dec 13–16): close the most-requested gaps (added Nov 14 from job-posting data; cut Nov 26)

| Status | When | Project | Lang | Concept | Claude Code technique | Repo |
|---|---|---|---|---|---|---|
| ✅ | Sun Dec 13 (done Dec 22) | **Live L2 deploy:** deploy and verify PlayToken and the upgradeable stablecoin (proxy + implementation) on Base Sepolia with a fresh test wallet, then do one upgrade on-chain; record addresses and Basescan links in the READMEs | Solidity | real deployment, verification, proxy upgrades on a live chain | secrets safety again: keystore in a separate shell, deny rules | [upgradeable-stablecoin](https://github.com/Syriacode/upgradeable-stablecoin) (proxy `0x3532…f291` on Base Sepolia, upgraded V1 → V2 on-chain with a script that checks its own result, $250 supply kept, 22 tests; to do: a README note on the accidental second deploy `0x37b6…1907`), [base-sepolia-token](https://github.com/Syriacode/base-sepolia-token) (PlayToken `0xc170…3162` deployed and claimed; to do: push the Step 1 record: broadcast JSON, README Deployment section, `.lock` ignore) |
| ⬜ | Tue Dec 15 | **LangGraph:** rebuild the CourseMate agent as a LangGraph graph (state, retries, a human-approval interrupt) and compare it with the Agent SDK version on the same agent evals | Python | agent frameworks, stateful orchestration | **parallel subagents** (one per version) | `coursemate` (branch) |

### Phase 6 (Dec 17–22): full-stack and enterprise-backend gaps (added Nov 22 from job-posting data; cut Nov 26)

**Overview (read this first).** A count over 120 job postings and 206 skip notes (Nov 22) showed which skills keep blocking
applications after Phases 1–5: **front-end frameworks** (React, Angular; Fidelity, Ripple, Ondo, MongoDB asked for them),
**Java + Spring Boot** (6 skips), **event-driven systems** with Kafka and Redis ("distributed systems" appears in 17
postings), **login systems** (OAuth / single sign-on, 4 skips) and **MongoDB** (Rawad asked for it; it also appears in
data-platform jobs). Rawad has built things in React, Angular and Vue before; these projects give him **public repos that
prove it** and connect each framework to the AI and fintech projects already on the map. Same rhythm: each project uses
two days (Part A, Part B). The AWS certification track starts after this phase. (Nov 26: the Angular dashboard + Vue
widget and the full-stack capstone moved to Optional to protect job-search time; the resume update is now a job-track
task on Dec 23.)

New words for this phase:
- **React / Angular / Vue:** the three most-used JavaScript front-end frameworks. React is a library of components and hooks; Angular is a full framework from Google with TypeScript, services and dependency injection built in; Vue sits between them.
- **OAuth 2.0 / OpenID Connect (OIDC) / SSO:** the standard way to "log in with GitHub/Google": the app never sees the password, it gets a token from the identity provider. SSO (single sign-on) is one login for many apps, common in companies.
- **Spring Boot:** the most common Java framework for backend services (REST APIs, database access with JPA, configuration).
- **MongoDB:** a document database: it stores JSON-like documents instead of table rows; good for flexible records such as audit logs and chat history.
- **Kafka / Redpanda:** an event log: services publish events ("transfer completed") and other services read them later, at their own pace. Redpanda is a Kafka-compatible version that runs easily in Docker.
- **Redis:** an in-memory key-value store used for caching, rate limits and idempotency keys.

| Status | When | Project | Lang | Concept | Claude Code technique | Repo |
|---|---|---|---|---|---|---|
| ⬜ | Thu Dec 17 | **CourseMate web app in React + TypeScript:** replace the minimal chat page with a React app (Vite): streaming answers, a citations side panel, conversation list; **"Log in with GitHub" (OAuth 2.0 / OIDC)** in front of the API; Vitest unit tests and one Playwright end-to-end test in CI | TypeScript + React | React components and hooks, calling a streaming API, OAuth login flow, front-end testing | testing the UI with Claude in a browser; **screenshots** to Claude for UI bugs | `coursemate` (folder `web/`) |
| ⬜ | Sat Dec 19 | **Payments ledger in Java + Spring Boot:** port the core of the Go ledger (accounts, double-entry transfers, idempotency keys) to Spring Boot with JPA on Postgres; write an **audit log of every request to MongoDB**; JUnit 5 + **Testcontainers** (real Postgres and Mongo in tests); compare with the Go version in the README | Java + Spring Boot + MongoDB | Spring Boot REST, JPA/transactions, document vs. relational storage | **custom subagent** that reviews Java for transaction bugs | new repo `ledger-spring` |
| ⬜ | Mon Dec 21 | **Event-driven ledger: Kafka + Redis:** the ledger publishes `TransferCompleted` events to **Redpanda (Kafka API)**; the Go reserve service (Dec 9) consumes them; **Redis** holds idempotency keys and a rate limit; show at-least-once delivery, retries and a dead-letter topic; docker-compose for everything | Go + Java + Docker | distributed systems: events, consumers, retries, idempotency | **parallel subagents** (producer side, consumer side); `/code-review` across repos | `ledger-spring` + `payments-ledger` (branches) |

### Phase 7 (Dec 26 – Jan 7): blockchain job gaps (added Dec 10 from Rawad's blockchain job search)

**Overview (read this first).** On Dec 10 the job-search agent went back over **92 blockchain postings** in the tracker
(skipped, stretched and applied ones) plus the jobs reviewed that day: BNY *Blockchain Security Engineer (Smart Contract)*,
Flex *Stablecoin Payments*, Dragonfly *Token Engineer*, Robinhood *Web3 Backend*, Aptos *Trading Product*, Alchemy
*Customer Product Engineer*, Morgan Stanley *Blockchain Engineer*, Fidelity *DeFi Quant*. Most skips are **years of
experience**, which projects can't fix. The skills that projects **can** fix, and that nothing in Phases 1–6 covers yet:

| Gap (times it blocked or weakened an application) | Asked by | Project below |
|---|---|---|
| Payments / fintech in production: on- and off-ramps, KYB/KYC, AML, sanctions screening (12) | Flex, Circle, Coinbase TRUST, BNY | 7.5 Ramp compliance service |
| Node / indexer / infrastructure work: chain indexers, reorgs, data pipelines (12 + 6) | Robinhood Web3 Backend, Coinbase Data, Fidelity | 7.4 Reorg-safe indexer |
| Wallets, custody, key management, MPC, account abstraction (9) | Alchemy, Wells Fargo, BNY, Anchorage | 7.1 Smart account (ERC-4337); signer service (Optional, upgraded) |
| DeFi: DEX/AMM, oracles, flash loans, MEV (8) | BNY, Robinhood (DEX trade flows), Aptos, Fidelity | 7.2 Mini AMM + oracle attack |
| Security review and incident response: oracle manipulation, signature misuse, monitoring, exploit analysis (7 + 2) | BNY, Rain, Morgan Stanley | 7.2, 7.6 Monitor + incident runbook |
| Token mechanics: staking, vesting, emissions, rewards (new on Dec 10) | Dragonfly, BNY (staking) | 7.3 Vesting + staking rewards |

Go, Java, Kafka, Rust, Kubernetes, React and AWS also came up; they are already in Phases 3–6, Optional, or the AWS track.

Same rhythm and size cap as every phase: two days per project (Part A, Part B), **one new big idea per project**, local
Anvil chain and Docker only, $0. If Phases 4–6 slip, these dates slip with them; don't squeeze.

New words for this phase:
- **Account abstraction (ERC-4337):** the wallet is a smart contract instead of a private key. A *bundler* sends
  "user operations" to a shared *EntryPoint* contract; a *paymaster* can pay the gas for the user. This is how
  "smart wallets", session keys and gasless apps work (Alchemy's Account Kit, Coinbase Smart Wallet).
- **AMM (automated market maker):** a DEX pool that prices by a formula instead of an order book; Uniswap V2 uses
  x · y = k. **Slippage** is the price moving because of your own trade.
- **Oracle / TWAP:** an oracle brings a price on-chain; a TWAP (time-weighted average price) averages it over time so
  one big trade can't fake it. **Oracle manipulation** with a **flash loan** (borrow and repay in one transaction) is
  one of the most common DeFi exploits.
- **MEV / front-running:** someone sees your pending transaction and puts theirs before it to profit.
- **Vesting / emissions / staking rewards:** vesting releases tokens over time (with a cliff); emissions is the
  schedule of new tokens; staking rewards pay holders who lock tokens, usually with a "reward per token" accumulator.
- **Reorg:** the chain replaces its last few blocks with a different branch; an indexer that already saved the old
  blocks must roll them back. **Confirmations** = how many blocks to wait before trusting data.
- **On-ramp / off-ramp:** turning bank dollars into stablecoins and back. **KYB / KYC:** know your business / customer
  (identity checks). **AML / sanctions screening:** checking names and addresses against lists such as the US
  Treasury's **OFAC SDN list** (public and free). **Travel Rule:** sender and receiver details must travel with
  transfers above a threshold.
- **Incident response:** detect, contain (pause), investigate (trace the transactions), fix and write a post-mortem.

| Status | When | Project | Lang | Concept | Claude Code technique | Repo |
|---|---|---|---|---|---|---|
| ⬜ | Sat Dec 26 | **7.1 Smart account (ERC-4337):** a minimal smart-contract wallet that validates user operations through the EntryPoint, one **session key** with a spending limit, and a **paymaster** that sponsors gas for allow-listed calls; tests on Anvil with the official EntryPoint; README compares it with the 2-of-3 multisig | Solidity | account abstraction, signatures (`validateUserOp`), gas sponsorship | **`/security-review`** on my own wallet before Part B | new repo `smart-account` |
| ⬜ | Mon Dec 28 | **7.2 Mini AMM + oracle attack:** a constant-product pool (add/remove liquidity, swap with a fee and slippage check) and a lending contract that reads its price; Part B: a **flash-loan oracle-manipulation exploit as a test**, then the fix (TWAP + sanity bounds) and the test flips to "attack fails"; a one-page finding in audit style (exploitability, impact, fix) | Solidity | AMM math, oracles, flash loans, MEV, writing a security finding | **break-it-on-purpose tests** + the security-reviewer subagent from Timelock | new repo `mini-amm` |
| ⬜ | Wed Dec 30 | **7.3 Vesting + staking rewards:** a vesting wallet (cliff + linear release, revocable by the admin through the Timelock) and a staking contract with a reward-per-token accumulator; Part B: a small Python notebook that models an emissions schedule and checks the contract's payouts match it; fuzz test "rewards never exceed what was funded" | Solidity + Python | token mechanics, accumulator math, invariant testing | **notebook editing** (compare the model with on-chain numbers) | new repo `vesting-staking` |
| ⬜ | Sat Jan 2 | **7.4 Reorg-safe Transfer indexer** (promoted from Optional): a Go service that reads ERC-20 `Transfer` logs from Anvil into Postgres, waits N confirmations, **detects a reorg** (parent-hash mismatch) and rolls back, and a reconciliation report (sum of indexed transfers vs. `totalSupply`); force a reorg in a test with Anvil snapshots | Go | event logs, reorgs, idempotent ingestion, reconciliation | **parallel subagents** (ingest side, reorg side) | new repo `transfer-indexer` |
| ⬜ | Mon Jan 4 | **7.5 Stablecoin ramp compliance service:** a business onboarding (KYB) state machine (submitted → screening → approved/held), **sanctions screening** of names and wallet addresses against a saved copy of the OFAC SDN list, Travel Rule fields above a threshold, and every decision in an audit log; approved ramps post to the Go payments ledger with idempotency keys; a held case never moves money | Go | compliance-driven money movement, state machines, audit trails | **have Claude interview me** about the compliance rules before it plans | new repo `ramp-compliance` (calls `payments-ledger`) |
| ⬜ | Wed Jan 6 | **7.6 On-chain monitor + incident runbook:** watch my own contracts on Anvil (stablecoin, vault, AMM) for large outflows, admin-role changes and unlimited approvals; **simulate** a suspicious transaction with `eth_call` on a fork before it lands; Part B: replay the 7.2 exploit, catch it, pause the contract, and write the incident report (timeline, transactions, impact, fix) | Go or TypeScript (viem) | monitoring, transaction simulation, incident response | **hooks** (alert on a failing check), `claude -p` to draft the incident timeline | new repo `chain-monitor` |

### Optional (after the plan, only when a real job description asks for it)

> **Nov 28:** the **On-chain investigation kit** (last rows) is the first optional project to bring forward if blockchain analyst / investigations roles keep appearing: it fills the two gaps in Inca Digital's Blockchain Analyst posting (proven OSINT investigations, web scraping) and reuses the JSON-RPC and SQL skills already on the map. New words: **OSINT** (open-source intelligence: finding and verifying facts from public sources), **attribution** (linking an address to a real-world person or service, with a stated confidence), **peel chain** (a laundering pattern that sends small amounts off a large balance, hop by hop), **mixer** (a service that pools funds to break the on-chain link).

| Status | Project | Lang | Concept | Repo |
|---|---|---|---|---|
| ⬜ | Reranking for CourseMate: rerank the top 20 hybrid candidates with a small cross-encoder or the local LLM, and prove it with the Nov 12 retrieval eval (recall@k, MRR) and latency | Python | reranking, quality vs. latency | |
| ⬜ | Fine-tune a small open model (LoRA) on question-triage data and compare it with prompting, using the Week 2 evals. **Do this next if the job-search skills log keeps showing fine-tuning or PyTorch** (15–33% of AI engineer posts in Nov 2026 surveys). | Python | fine-tuning vs. prompting, cost/quality trade-offs (free with a Google Colab GPU, if available) | |
| ↗ moved | Multi-agent workflow with a framework: moved to Phase 5 (Dec 15, LangGraph) | Python | orchestration, state, retries | |
| ⬜ | **Rust + Solana** (cut from Phase 5 on Nov 26): Rust basics, then a small Anchor program (a vault: deposit, withdraw, PDA accounts) with tests on a local validator. Bring back if Solana/Rust jobs keep showing up. | Rust | Rust ownership and errors, Solana accounts model vs. EVM storage | new repo `solana-vault` |
| ⬜ | **Kubernetes basics** (cut from Phase 5 on Nov 26): run the Go payments ledger + Postgres on a local `kind` cluster with health probes, config and secrets, and a rollout | Go + YAML | containers at scale, probes, rollouts | `payments-ledger` (branch) |
| ⬜ | **Stablecoin ops agent** (cut from Phase 4 on Nov 26): reuse the CourseMate agent pattern on the reserve service and ledger: explain drift alerts, draft an incident report, human approves | Python + Go | applying the AI lane to fintech/blockchain | |
| ⬜ | **Agent approval dashboard in Angular** (+ a small **Vue** widget) (cut from Phase 6 on Nov 26): approve/reject the CourseMate agent's drafts, audit trail, Angular services + RxJS, GitHub login. Bring back first if an application needs Angular. | TypeScript + Angular (+ Vue) | Angular DI, RxJS; framework comparison | `coursemate` (folder `admin/`) |
| ⬜ | **Full-stack capstone** (cut from Phase 6 on Nov 26): one README and a 3-minute demo of React app → API → ledger → events → reserve service | all | presenting a full-stack system end to end | — |
| ⬜ | Merkle airdrop | Solidity + TS | Merkle proofs | |
| ↗ moved | Transfer event indexer: moved to Phase 7 (Jan 2, reorg-safe indexer) | Go | event logs, indexing, reorgs | |
| ⬜ | Mini dApp front end | TypeScript | wallet connection | |
| ⬜ | Tokenized treasury fund + client brief | Solidity + Markdown | tokenization, compliance | |
| ⬜ | **Transaction signer service + MPC** (upgraded Dec 10: custody and MPC came up in 9 blockchain postings, e.g. Wells Fargo, BNY, Anchorage): a Go service that signs only allow-listed transactions with a key from an encrypted keystore, then a **2-of-3 threshold signature (MPC)** with an open-source library so no single machine holds the whole key; policy checks and an audit log. Bring forward first if custody/wallet-infrastructure jobs keep showing up. | Go | key management, custody, MPC / threshold signatures | |
| ⬜ | Multi-brand stablecoin factory | Solidity | CREATE2, minimal proxies | |
| ⬜ | Rust Merkle crate (after the Phase 5 Solana project) | Rust | Rust ownership | |
| ⬜ | **On-chain investigation kit + case report** (expanded Nov 28 for blockchain analyst / investigations roles such as Inca Digital, TRM Labs, Chainalysis, Elliptic): **Part A — trace:** pick one well-documented public exploit or scam; pull its ERC-20 transfers and native transfers with `eth_getLogs` (reuse the Go/TypeScript JSON-RPC skills) into Postgres; build a fund-flow graph in Python (networkx), follow funds through DEX swaps and a bridge, and flag peel chains, mixers and exchange deposit addresses. **Part B — attribute and report:** add labels from public sources (ENS names, block-explorer labels, the project's own post-mortem), write a small, polite web scraper for one public label source (respects robots.txt and rate limits), and write a 2-page case report: timeline, flow diagram, confidence level for each attribution, and what is still unknown. Safety: read-only RPC only, no wallet connected, no contract calls. | Python + SQL (+ Go/TS) | blockchain forensics, transaction tracing, OSINT attribution, web scraping, defensible written findings | new repo `onchain-investigations` |

---

## After the roadmap: certification track: AWS Certified Solutions Architect – Associate (SAA-C03) (added Nov 20; **starts after the last roadmap project**, moved Nov 20 at Rawad's request)

**Overview (read this first).**
- **What it is:** an AWS exam that checks whether you can *design* systems on AWS: which services to pick and how to connect them so the system is secure, keeps running when something fails, is fast enough, and doesn't cost more than it should. It's multiple choice (65 questions, 130 minutes, $150, pass at 720 out of 1,000). No coding on the exam.
- **Why:** AWS Training & Certification jobs (curriculum developer, technical instructor, Cloud Institute) ask for an AWS associate certification, and many solutions and AI-engineer posts list it. It also covers the "no cloud experience" gap in the job search.
- **How we'll study:** about **45–60 minutes a day**, next to the projects, for six weeks, **after the roadmap is finished**. Each week covers one exam domain. You learn a topic, then **do it for real in the AWS console or with Terraform**, then answer practice questions on it. The "Ship CourseMate to AWS" project (Dec 3 in the plan) is the hands-on center: by then it is already built, so the cert weeks reuse it as the lab.
- **How we'll test it:** practice questions each week (track your score per domain in a small `scores.md`), then two full timed practice exams. Book the real exam only when you score **80% or more twice in a row**.
- **The four domains (exam weights):** Design Secure Architectures **30%**, Design Resilient Architectures **26%**, Design High-Performing Architectures **24%**, Design Cost-Optimized Architectures **20%**.
- **New words:**
  - **Region / Availability Zone (AZ):** a region is a geographic area (e.g. us-west-2, Oregon); each region has several AZs, separate data centers. "Multi-AZ" means a copy in a second data center so one failure doesn't take you down.
  - **IAM:** Identity and Access Management: users, groups, **roles** (temporary permissions a service or person can take on) and **policies** (JSON documents that say who may do what).
  - **VPC:** your private network inside AWS, split into **subnets** (public ones reach the internet; private ones don't). Security groups are firewalls on each resource.
  - **EC2 / ECS Fargate / Lambda:** three ways to run code: a virtual machine you manage, a container AWS runs for you, and a function that runs only when called.
  - **S3 / EBS / EFS:** object storage (files by key), a disk attached to one machine, a shared network file system.
  - **RDS / Aurora / DynamoDB:** managed relational databases (Postgres, MySQL) and a managed key-value database.
  - **Well-Architected Framework:** AWS's checklist of good design (security, reliability, performance, cost, operations, sustainability). The exam questions are built on it.
- **Cost safety:** use a fresh AWS account with an **AWS Budgets alarm at $10** before you create anything, and delete what you build at the end of each session (`terraform destroy` or delete in the console).

| Status | When | Step | What to do | Done when |
|---|---|---|---|---|
| ⬜ | Week 1 | **Setup + Domain 1: secure (30%)** | Create the AWS account, turn on MFA for the root user, create an admin IAM user, set the $10 budget alarm. Download the official SAA-C03 exam guide (AWS docs) and read the task list. Start the free exam-prep course on **AWS Skill Builder**. Study IAM (users, roles, policies, least privilege), KMS encryption, Secrets Manager, VPC security groups vs. network ACLs. Hands-on: write one IAM policy by hand that lets a role read only one S3 bucket, and test it. | Budget alarm on; IAM policy test works; first practice set on security ≥ 70% |
| ⬜ | Week 2 | **Domain 2: resilient (26%)** | Study multi-AZ, Auto Scaling, load balancers (ALB), RDS Multi-AZ vs. read replicas, backups, SQS/SNS for decoupling, Route 53 failover. Redeploy CourseMate with your Terraform from the AWS project (then `terraform destroy`). For every resource Terraform creates, write one line in `aws-notes.md`: what it is, which domain it belongs to, and how it could fail. | CourseMate redeployed and destroyed; `aws-notes.md` covers each resource; resilience practice set ≥ 75% |
| ⬜ | Week 3 | **Domain 3: high-performing (24%)** | Study caching (ElastiCache, CloudFront), choosing storage (S3 classes, EBS types), choosing databases (RDS vs. Aurora vs. DynamoDB), compute choices (EC2 vs. Fargate vs. Lambda). Hands-on: put a Lambda behind API Gateway that reads from DynamoDB, then delete it. | Lambda demo worked and was deleted; performance practice set ≥ 75% |
| ⬜ | Week 4 | **Domain 4: cost-optimized (20%)** | Study pricing models (On-Demand, Reserved, Savings Plans, Spot), S3 lifecycle rules, right-sizing, NAT gateway and data-transfer costs, AWS Cost Explorer. Hands-on: read your own bill from the AWS deploy and explain each charge. | You can explain every line of your bill; cost practice set ≥ 75% |
| ⬜ | Weeks 5–6 | **Review + full practice exams** | Take a full timed practice exam (65 questions, 130 minutes). For every wrong answer, write why the right answer is right in `scores.md`. Re-study the weakest domain. Take a second full practice exam. Use the official AWS practice question set on Skill Builder. | Two full practice exams at **80%+** |
| ⬜ | Week 7 | **Book and pass the exam** | Book through the AWS Certification site (Pearson VUE, online from home or at a Phoenix test center). After passing: add the badge to LinkedIn, the line "AWS Certified Solutions Architect – Associate" to resume F, B and D, and tell Claude so the job routine updates `experience_years.md`. | Certified |

## Job track (runs alongside the projects, about 20–30 minutes a day)

Work happens in my private repo **Syriacode/job-search**. Dates follow the every-other-day plan. Golden rule: apply only to companies I can verify are real
and have a history. Salary floor: $150k. Phoenix on-site/hybrid, remote, or relocation for the right employer.
Aim for about **70% AI applications, 30% blockchain/fintech**.

**Resume versions:**
- **(A) AI engineer / applied AI / forward deployed** — AI lane projects and the Go ledger. **No blockchain on it.**
- **(B) AI solutions / DevRel / AI education** — the same AI projects, led by teaching, curriculum design, talks and writing.
- **(C) Blockchain + fintech backend** — Week 1, Phase 4, the ledger, plus one line on AI work.

| Status | When | Job task |
|---|---|---|
| ⬜ | Nov 9–12 | Draft resumes A, B and C from what's ✅ now and the teaching record. A and B fill in as the week goes. |
| ⬜ | Nov 13–14 | GitHub profile README and LinkedIn (headline, About, Featured) aimed at **AI engineering first**; pin AI repos as they land. |
| ⬜ | Nov 15–16 | Visa prep: ask my immigration attorney whether I'm counted against the H-1B cap and how long a transfer takes. Write a two-line answer for "Do you need sponsorship?" |
| ⬜ | Nov 17–22 | Target list of 40 verified companies (AI startups, enterprises building AI, AI platform companies, EdTech, fintech, a few crypto). Send the **first 5 applications**. |
| ⬜ | Nov 23 – Dec 5 (daily) | **1–2 applications a day** + **30 minutes of Python coding practice** (arrays, hashing, two pointers, BFS/DFS: AI engineer loops still include a coding round). |
| ⬜ | Dec 5–6 | Publish the CourseMate demo video + a LinkedIn post. Practice 2 **LLM system design** questions out loud (from my `INTERVIEW.md` files). |
| ⬜ | Dec 7–15 (daily) | **1–2 applications a day**, follow up on earlier ones, reach out to 1 person a day at target companies (alumni, ex-students, conference contacts). |
| ⬜ | Dec 15 | Mock interview loop: one coding round, one LLM system design, one behavioral (5 STAR stories), one "walk me through your repo" (use a custom Claude Code subagent as the **interviewer** that grills me on my repos; this technique came from the cut stablecoin ops agent project). Turn one `GUIDE.md` into a public tutorial (DevRel writing sample). |
| ⬜ | Dec 23 | Resume update (about 1 hour; from the cut full-stack capstone): add only what is now built (React, OAuth/OIDC, Spring Boot, MongoDB, Kafka, Redis) to the right resume versions. |

**Target by Dec 15:** resume A that reads as a real AI engineer, a recorded CourseMate demo with evals and a case
study, about 30–40 tailored applications sent, and a practiced interview loop.

### Open-source contributions: real users for my code (added Nov 30)

**Why:** job posts keep asking for "production experience" or "something real users rely on". My roadmap projects are
portfolio work, and CourseMate can't go to UAT students (needs approval). A pull request merged into a project thousands of
people use is real production code, reviewed by maintainers, and it's honest to put on a resume. Open-source and public
writing are generally treated as fine on an H-1B; freelance or volunteer work for an organization is not (check with my
immigration attorney if unsure).

**Goal:** **2–3 merged pull requests by Jan 31, 2027**, about one evening a week (2–3 hours), alongside the projects.

**Where to look (matches my stack and target jobs):**
- **AI:** the MCP Python and TypeScript SDKs and the official MCP servers repo, LangChain, LlamaIndex, pgvector-python, Ollama's Python library, FastAPI docs and examples.
- **Blockchain:** viem, Foundry (forge-std and the Foundry Book), OpenZeppelin Contracts and its docs, go-ethereum docs.

**How (each contribution):**
1. **Find an issue:** filter the repo's issues by `good first issue`, `help wanted` or `documentation`. Pick one nobody is
   assigned to and that was opened in the last few months. Ask Claude: "find me 5 open good-first-issues in X that fit my skills".
2. **Claim it:** comment "I'd like to work on this. Plan: …" and wait for a maintainer to say yes. Read `CONTRIBUTING.md` first.
3. **Do it small:** one fix, its test, and nothing else. Docs fixes, a missing test, a clearer error message and a broken
   example are all good first PRs.
4. **Open the PR:** follow the repo's PR template, link the issue, and answer review comments within a day or two.
5. **Record it:** when merged, add one line to `job-search/profile/experience_years.md` (repo, PR link, what it changed) so the
   claims check allows it on the resume.

**Resume line (only after a merge):** "Open-source contributor: merged fixes to <project> (<what>), used by <N> developers."

| Status | When | Task |
|---|---|---|
| ⬜ | Week of Dec 1 | Pick 2 target repos; read their CONTRIBUTING.md; claim the first issue. |
| ⬜ | Dec 8 – Jan 10 | First PR opened and through review. |
| ⬜ | Jan 11 – Jan 31 | Second and third PRs; add merged ones to the resume. |

---

## Skills in demand (updated Nov 14, 2026)

**Dec 10 update (blockchain lane, 92 blockchain postings in the job tracker + 25 reviewed that day).** Most blockchain
skips are years of experience (36). Of the skill gaps, Go (12), payments/fintech in production (12), node/indexer
infrastructure (12), custody/key management/MPC (9), DeFi (8), security review (7), Java (7) and production cloud (7)
lead. Phase 7 adds the ones no earlier phase covers: account abstraction, DeFi + oracle security, token mechanics, a
reorg-safe indexer, ramp compliance and on-chain monitoring; MPC goes into the upgraded signer service (Optional).

**Nov 22 update (from Rawad's own job search: 120 postings read, 206 skip notes).** The skills that most often blocked an
application: AI agents in production (17 skips; covered by Phases 2–3), AWS / cloud (17; Dec 3 project + AWS cert track),
Go at expert level (15; ledger and reserve service), Kubernetes (13; Optional since Nov 26), React / front-end framework (9; Phase 6),
Java and Spring Boot (9 and 6; Phase 6), Rust (5; Optional since Nov 26), MCP (5; Nov 22), Kafka / distributed systems (Phase 6),
OAuth / SSO (4; Phase 6). MongoDB appeared in only 1 posting of 120 but is in Phase 6 at Rawad's request (audit log).

Where the plan comes from. Two sources: the job descriptions the job-search agent reads every day (logged in
`Syriacode/job-search/skills_demand.csv`, summarized in Friday's digest), and published counts across many postings.

**AI engineer postings** (published analyses of hundreds to thousands of 2026 postings):
- **Table stakes:** Python (59–71% of posts), LLMs/LLM APIs (55–66%).
- **Core:** evals (about 56%), agents (47–50%), RAG (26–40%), vector databases (about 25%), prompt engineering.
- **Platform:** a major cloud, most often **AWS** (about 37%); Docker, CI/CD; Kubernetes for infra-heavy roles.
- **Frameworks:** LangChain/LangGraph (10–25%), LlamaIndex; MCP is rising.
- **Production:** observability and tracing (Langfuse, OpenTelemetry), cost and latency, streaming (SSE), async Python, prompt-injection defense.
- **Also asked:** PyTorch (about 33%) and fine-tuning (15–26%), mostly in ML-heavy roles.
- Forward-deployed roles add **TypeScript + Python**, APIs, webhooks, SQL and customer communication.

**Blockchain postings:**
- **Solidity/EVM** leads (about 23% of blockchain developer posts), with **Rust** close behind and rising (about 19%), mainly for Solana.
- **Go** (and C++/Rust) for protocol and infrastructure roles; Foundry/Hardhat; at least one **live L2 deployment**.
- Security and auditing; TypeScript (viem/ethers) for integrations; cloud, Docker and Kubernetes for node/infra roles.
- From my own target postings: Go + cloud (AWS/GCP) backends (Coinbase, Robinhood), payments correctness (idempotency, reconciliation), contract lifecycle security (Ondo), Rust (Quicknode), Solana as a plus (Ondo).

**Gaps this plan now closes:** hosted LLM APIs (Nov 16), Langfuse/OpenTelemetry (Nov 24), AWS + Bedrock deploy
(Dec 3), Rust + Solana, a live L2 deploy, LangGraph, Kubernetes basics (Phase 5). **Still open, on purpose:**
PyTorch/fine-tuning (optional; revisit if the skills log keeps showing it), ZK proofs (niche).

Sources: [AI Engineer Roadmap 2026: what 390 job postings require](https://dev.to/ali_82f3409ed625e8ba8515b/ai-engineer-roadmap-2026-what-390-job-postings-actually-require-3jdo),
[AI Engineer skills: 3,449-posting analysis](https://dev.to/gnana_6392e836fd500a957dc/ai-engineer-skills-companies-want-in-2026-3449-posting-analysis-5f9l),
[AI Engineer in 2026 (4,155 postings)](https://interviewstack.io/blog/how-ai-is-changing-ai-engineer-2026),
[Blockchain developer skills: 752 job posts](https://huntr.co/resume-skills/blockchain-developer),
[Blockchain developer resume keywords (2026)](https://www.techiecv.com/resume-skills/blockchain-developer).

---

## Job map (which project proves which requirement)

Added from job descriptions on 2026-11-02. When a project is ✅, add it to the matching resume version.

| Requirement in job posts | Where it shows up | Proved by |
|---|---|---|
| Solidity / EVM smart contracts in production; upgradeability, access control | Coinbase Stablecoins, Chainlink, FTI | Upgradeable stablecoin ✅, ETH Vault ✅, Multisig ✅, Timelock ✅, Permit, ERC-4626 vault |
| Onchain security, audits, key management | Coinbase Stablecoins, Chainlink, Anchorage | Security day (break it/fix it, Slither, audit report), Signer service (optional) |
| Go backend services, distributed systems | Coinbase (Stablecoins, Payments, Blockchain Network, Data Foundations), Anchorage, Robinhood | Chain reader ✅, Payments ledger, Reserve service, Indexer (optional) |
| Payments correctness (ledgers, idempotency) | Coinbase Payments Platform, Mastercard | Payments ledger API |
| Infrastructure as Code (Terraform), Docker, cloud | Coinbase Data Foundations, Anchorage | Ship CourseMate (Terraform + Docker), Payments ledger |
| Indexing onchain data, event logs, reorgs | Coinbase Data Foundations / Blockchain Network, Robinhood Web3 Backend | Reserve service, Reorg-safe indexer (Phase 7.4) |
| Account abstraction, smart wallets, session keys, paymasters | Alchemy (Account Kit, Customer Product Engineer), Coinbase Smart Wallet | Smart account (Phase 7.1) |
| DeFi: AMM/DEX, oracles, flash loans, MEV | BNY Blockchain Security Engineer, Robinhood Web3 Backend, Aptos Trading, Fidelity DeFi | Mini AMM + oracle attack (Phase 7.2) |
| Smart contract security review: exploitability, impact, remediation write-ups | BNY, Rain, Goldman blockchain audit | Security day (Dec 11), Mini AMM finding (7.2) |
| Token mechanics: vesting, staking, emissions, rewards | Dragonfly Token Engineer, BNY (staking) | Vesting + staking rewards (Phase 7.3) |
| On/off-ramps, KYB/KYC, AML, sanctions screening, Travel Rule | Flex Stablecoin Payments, Circle, Coinbase TRUST | Ramp compliance service (Phase 7.5) |
| Monitoring, transaction simulation, incident response | BNY, Rain, Morgan Stanley | On-chain monitor + incident runbook (Phase 7.6) |
| Custody, key management, MPC | Wells Fargo, BNY, Anchorage | Signer service + MPC (Optional, upgraded Dec 10) |
| Python / TypeScript, APIs, explaining tech to customers | Alchemy Solutions, PwC | Token balance script, Forward-deployed sprint, teaching record |
| Rust, cryptography | Chainlink Product Security | Rust Merkle crate (optional), Permit (EIP-712 signatures) |
| Blockchain forensics, fund-flow tracing, client reports | FTI Consulting | Fund-flow tracer (optional), Security day audit report |
| Tokenization, custody, stablecoin strategy | PwC, Coinbase Stablecoins, Anchorage | Upgradeable stablecoin ✅, Reserve service, Stablecoin ops agent, Tokenized fund (optional) |

**AI engineering rows** (added 2026-11-08 from general market research; fill in "Where it shows up" when I paste real
AI engineer or forward deployed engineer job descriptions). None of these depend on blockchain:

| Requirement in job posts | Where it shows up | Proved by |
|---|---|---|
| Python, LLM APIs, structured output, tool use | AI engineer posts | Question triage CLI ✅, CourseMate agent |
| Evaluation of LLM systems | AI engineer posts | Triage evals, retrieval evals (recall@k), agent evals, CI eval gate |
| RAG, embeddings, vector databases, search quality | AI engineer posts | CourseMate RAG ✅, Better retrieval |
| Serving LLM apps (APIs, streaming) | AI engineer posts | CourseMate API + UI |
| Agents, MCP, integrating AI with internal systems | AI engineer / FDE posts | CourseMate agent + MCP server |
| AI security (prompt injection, guardrails) | AI engineer / security posts | Guardrails and prompt-injection lab |
| LLMOps: tracing, cost, latency, caching | AI engineer posts | Observability for CourseMate |
| Working with customers: messy data, integrations, docs | FDE / solutions engineer posts | Forward-deployed sprint, teaching record |
| Deploying AI services, CI/CD | AI engineer / FDE posts | Ship CourseMate (Terraform + Docker + CI eval gate) |
| Agentic coding tools (Claude Code) | AI engineer / developer tools posts | every project's Claude Code technique (Progress tables) and `GUIDE.md` |
| Hosted LLM APIs (Anthropic, OpenAI, Bedrock), async Python | most AI engineer posts | CourseMate API (Nov 16), Ship to AWS with Bedrock (Dec 3) |
| AWS / cloud deployment | about 37% of AI engineer posts; Coinbase, Robinhood | Ship CourseMate to AWS (Dec 3) |
| Agent frameworks (LangGraph / LangChain) | 10–25% of AI engineer posts | LangGraph agent (Phase 5) |
| Observability tools (Langfuse, OpenTelemetry) | AI engineer posts | Observability for CourseMate (Nov 24) |
| Rust, Solana | Quicknode, Ondo (plus), about 19% of blockchain posts | Rust + Solana vault (Phase 5), Rust Merkle crate (optional) |
| A live L2 deployment | most blockchain developer posts | Live L2 deploy (Phase 5) |
| Kubernetes | infra-heavy AI and blockchain posts | Kubernetes basics (Phase 5) |

---

## Level-up tips collected so far

1. **Plan mode first** (Shift+Tab): review what Claude intends before it touches files.
2. **Break it on purpose:** after tests pass, have Claude remove a safety check and confirm a test fails. That's how you know the tests protect something.
3. **`CLAUDE.md` is Claude's memory for a repo.** Keep it accurate, because every session reads it.
4. **When Claude does something you'd want every time, turn it into a skill.** (Day 0)
5. **Put a skill's mechanical steps in a tested script, and keep risky commands as visible steps.** Permission rules only see the command Claude types, not what runs inside a script. (Day 0)
6. **Commit before you experiment, then rewind (`Esc Esc` → Restore code) to undo it.** Rewind only tracks Claude's
   file edits, not shell commands, so git is the backstop. `@`-mention the file a prompt is about, so Claude works from
   exactly that file. (Week 1 Mon)
7. **Commit the failing tests, then let git prove the fix.** After a red commit, `git diff --stat test/` shows in one line
   whether Claude changed your specification or your code. Put "never edit a test to make it pass" in `CLAUDE.md`.
   (Week 1 Tue)
8. **Tell Claude how to teach you, once, in `CLAUDE.md`.** When learning a language, ask for comparisons to what you
   already know, predict before you ask, and hand-type the one function where the real idea lives. Reuse the section
   for Rust in Week 4. (Week 1 Wed)
9. **Give the reviewer a different job from the builder, and measure it before you trust it.** A subagent has fresh
   context, limited tools and one job. Plant a bug and run it blind, because a clean report means nothing until you've
   seen it catch something. Then turn each real finding into a test. (Week 1 Thu)
10. **Turn rules that must always hold into hooks, and keep CI as the backstop.** `CLAUDE.md` is advice; a hook runs
    every time. Test a hook by piping JSON into it before you trust it, keep it fast and narrow, and exit 2 with a
    clear message when Claude needs to fix something. Hooks only see Claude's own tool calls, so the same check also
    belongs in CI. (Week 1 Fri)
11. **Keep secrets out of Claude's reach by design, then use rules as a seatbelt.** A deny list is an enumeration, and
    there's always another command, alias or script. Keep the valuable secret where Claude can't read it (an encrypted
    keystore, a separate terminal for passwords), test deny rules with a canary, and scan git history in CI. Run
    `/code-review` on a branch **before** an irreversible step, so it sees exactly what you're about to ship.
    (Week 1 Weekend)
12. **Put who you are in user memory, and what the repo needs in project memory.** `~/.claude/CLAUDE.md` follows you
    into every project; each repo's `CLAUDE.md` stays short and true for anyone who clones it. When Claude behaves
    oddly, run `/memory` first to see which files shaped the session. Run `git branch` before your first push, so
    your work lands on `main`. (Week 2 Mon)
13. **Let Claude write the test data and its checker, but own the labels, and measure the judge before you trust it.**
    Commit Claude's draft before you review it, so `git diff` shows what a human changed, and make the code refuse
    unreviewed rows. An LLM judge is a model too: give it a balanced, hand-labelled calibration set (as many passes as
    fails), read its reasons, and don't let a low threshold hide a judge that grades the wrong thing. (Week 2 Tue)
14. **Match the model to the job, and read the meter.** Plan with the strongest model and execute with a cheaper one
    (`opusplan`), drop to Haiku for simple text, and switch at natural breaks, because each model keeps its own prompt
    cache. Check `/usage` (or `/cost`) at the end of a session, not only when you hit a limit. The same rule applies
    inside your own app: don't pay for a model call you don't need, keep prompts as small as the job allows, and use
    the smallest model that passes your evals. (Week 2 Wed)
15. **Explore in a notebook, keep in a module, and let Claude read the outputs.** A notebook is the quickest way to
    *see* what a model does (vectors, scores, misses), and Claude Code reads notebook outputs and edits single cells,
    so you can ask "why did this question miss?" about real numbers instead of guesses. Code you rely on still
    belongs in tested `.py` files that the notebook only calls. Save every run you may compare (`--save
    evals/runs/NAME.json`) and have Claude diff runs question by question. Run the notebook in CI
    (`nbconvert --execute`), because a notebook nobody re-runs quietly breaks. (Week 2 Thu)
16. **Make Claude teach, not just build, and keep the teaching in a file.** A custom output style
    (`.claude/output-styles/tutor.md`, with `keep-coding-instructions: true`) makes every reply explain with a paper
    example and then quiz you one question at a time. Keep it in the repo so it's versioned, and switch back with
    `/output-style default` when you just want code written. Ask the tutor about your own outputs (`@notebook` with its
    results), and check any fact it states about a tool or version by running something. In Jupyter, restart the
    kernel after Claude edits a module, or the notebook keeps running the old code. (Phase 1 Sat)
17. **Give Claude eyes on what the user sees, and turn what it finds into tests.** Unit tests prove the server
    sends the right events; only a browser proves the page shows them right. Start Claude Code with `claude --chrome`
    (signed in with `/login`, not an API key) and ask it to test like a QA person: a numbered list of happy and
    unhappy paths, the console read at the end, pass or fail for each, before it changes any code. Each bug it finds
    becomes a fix and, for server bugs, a test. Connect the browser only for sessions that need it (its tools take
    up context), and keep it on `localhost`: it acts in your real, signed-in Chrome. (Phase 2 Mon)
18. **Read the loop, not just the answer.** Every agent, yours or Claude Code, is a list of messages: the model asks
    for a tool, a result comes back, repeat. When Claude Code does something surprising, press `Ctrl+O` and read the
    tool calls and results it based that choice on before you re-prompt. For a record you can search or diff, run
    `claude -p "..." --output-format stream-json --verbose` and read the `tool_use` and `tool_result` events. When you
    build your own agent, decide the stops first (a step limit, tool errors returned as text, a human before anything
    with side effects), and test with a real model too: a scripted fake only proves the cases you thought of, and the
    real `qwen2.5:3b` found one nobody scripted (an empty reply with no tool calls, accepted as the final answer).
    (Phase 2 Wed)
19. **Put the safety rule in code, then prove it with a test that breaks it.** A prompt asks; a gate decides. Keep
    every action with side effects behind one check in the code that runs tools (`run_tool`, or `can_use_tool` in the
    Agent SDK), make the default "no", and keep a number in your evals that must always be 0 (unapproved sends). Then
    remove the gate on purpose once and watch that number move, because a 0 can also mean the model never tried (as
    `qwen2.5:3b` didn't). When you script Claude Code (Agent SDK or `claude -p`), start locked down: `tools=[]` or a
    short list, `setting_sources=[]` so your personal allow-rules don't leak in, only read tools in `allowed_tools`,
    and check `ANTHROPIC_API_KEY` is unset so the run uses your plan, not the API. (Phase 2 Fri)
20. **Give Claude your own systems with MCP, and keep the safety in the server.** Wrap functions you already trust
    (one tested core, two front doors: your agent and MCP), register the server with the full path to the venv's
    Python (`claude mcp add name -- "$(cygpath -m "$PWD")/.venv/Scripts/python.exe" -m pkg.server`), and check
    `claude mcp list` before a session and `/mcp` when a tool seems missing. Set permission rules by tool name
    (`mcp__server__tool`): allow the read tools, `ask` for side effects, deny the commands that could fake your
    approval. But a server can't see who clicked yes in the client, so anything with side effects checks a yes the
    model can't give (your own terminal today, a login tomorrow). Never print to stdout in a stdio server, and keep
    one real stdio test in CI, because in-memory tests never touch stdout. (Phase 2 Sun)
21. **Name a session per task, stop at a commit, and resume instead of re-explaining.** Start with `claude -n <task>`
    (or `/rename`), end each day at a committed checkpoint with a short "where we are" note from Claude, and come back
    with `claude --resume <task>` (or `claude --continue` for the latest one in the folder). The first prompt after a
    resume is always "check git status and the last commits against your note", because the session can't see what
    changed outside it. Put experiments in a `/branch` so the main thread stays clean. And measure before you
    optimize: a trace shows which step is slow, p95 shows what the slowest users feel, and a budget in CI tells you
    the day it gets worse. (Phase 3 Tue)
22. **Treat every file Claude didn't write as input from a stranger.** Claude Code is an LLM reading your files, so a
    downloaded file, customer CSV, issue or web page can carry orders for it. Read such content in plan mode (an
    injected action becomes a proposal you refuse), keep `WebFetch`, `curl` and `wget` denied where Claude reads it,
    and trust `git status` and `git diff` over Claude's summary; plant a canary now and then to test your setup. Same
    rule for your own app: design as if the model will be fooled, keep the safety in code around it, and write one
    test per attack with a scripted gullible model, marked `xfail(strict=True)` until it's fixed. (Phase 3 Fri)
23. **Give Claude your database through MCP, and put the limit in the database, not in the tool.** An MCP server for
    Postgres lets Claude Code answer "does every transfer add up to zero?" by writing and running the SQL itself,
    instead of you pasting query results into the chat. Register it per project with `claude mcp add` (options before
    the name, and something between `--env` and the name; local scope keeps the password out of the repo,
    `--scope project` writes a shared `.mcp.json`), check it with `claude mcp list` and `/mcp`, and allow its read
    tools by name (`mcp__ledgerdb__execute_sql`). A "read-only mode" is only the server's promise, so also connect it
    as a database user that can only `SELECT`, try a write by hand before any AI touches it, keep it on a dev copy,
    and check important answers yourself with `psql`. (Phase 3 Sun)

24. **Have Claude interview you before it plans, then make the answers a file.** Ask it to read the data in plan mode
    and question you (AskUserQuestion, a few questions per round) before any plan, and to write what it learned into a
    requirements file that every later prompt points to (`follow @REQUIREMENTS.md`). Check that file against what you
    know: anything it invented goes to Assumptions, anything it missed is a question you should have been asked. When
    the data, the document and someone's expected numbers disagree, the customer's words win: fix the document, hold
    what's unclear, then change the code. (Phase 3 Tue)
25. **Script Claude with `claude -p` as a second reader, never as the gate.** Pipe in what you're about to make
    irreversible (a Terraform plan, a migration, a release diff) with `--permission-mode plan` so it can only read and
    answer, save the review to a file, and mark every point real, known or wrong. Keep the blocking in code (policy
    checks, evals, tests) that answers the same every time, and turn each real finding into a new rule (the review of
    the CourseMate plan caught unencrypted RDS storage: that's the next rule). For the cloud: Claude writes the
    files, you run the commands that change the world; deny `terraform apply`, `destroy` and `aws` to Claude, keep
    cloud keys where it can't read them, budget first, destroy last. (Phase 3 Thu)
26. **Debug from the trace, and spend context on purpose.** When a test fails, run just that test with
    `--mt <name> -vvvv` and find the first `← [Revert]` (or the one wrong value, like `shares: 0`) before you ask
    Claude anything; then ask "which line in this trace explains it?" instead of "why does it fail?". Traces are big:
    use `-vvv` (failing tests only) when you don't need every test's tree, check `/context` after a long one,
    `/compact <what to keep>` when you continue the same task, and `/clear` plus `@` files when you start a new one.
    (Phase 4 Mon)
27. **Split the work only after you've written the contract.** Parallel subagents start with an empty context, so put
    the exact names, types and rules in a committed file, do the shared files (`go.mod`) yourself first, and give each
    agent one folder. Watch them with `/tasks`, and approve the plan before they start, because they inherit plan mode.
    Then check the seams yourself: `git status` for the borders, the compiler for the signatures, and one
    break-it-on-purpose test per component for the logic. If the parts share a file or take two minutes, don't split.
    (Phase 4 Wed)
28. **Run Claude in parallel only where the work doesn't overlap, and give each session its own place to write.**
    For interactive jobs that edit code, start one session per job with `claude -w <name>` (push first: worktrees
    start from `origin/main`), give each a list of files it may touch, run `git submodule update --init` in each, and
    type in the **worktree's** copy of a file, not the main folder's. Check `git diff main --stat` before you merge,
    then remove the worktrees. For the same read-only question asked of many inputs, use a script:
    `(cd repo && claude -p "…" --permission-mode plan < input > output) &` per input, then `wait`. Before you trust a
    parallel reviewer on inputs you can't check, run it once on an input whose answers you already know. And
    check that every input actually got scanned: a misspelled repo name or an empty folder is skipped without a sound.
    (Phase 4 Fri)
29. **Let Claude prepare and simulate; you sign. Make the dry run your gate.** For anything irreversible on a chain,
    Claude writes the script, its test and the dry-run command, and runs the dry run with `--sender` only, against the
    live chain's real state. You run the same command in a terminal Claude can't see, adding only `--account` and
    `--broadcast`. Make the script check its own result with `require`s, because a failed check stops the whole
    broadcast. Copy addresses only after `ONCHAIN EXECUTION COMPLETE`, and check them with `cast code` and
    `cast nonce`: printed addresses are predictions until then. Where a human always signs, deny broadcast commands
    instead of asking. (Phase 5)
