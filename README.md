<h1 align="center">🤖 Agents Simplified</h1>

<p align="center"><b>How to build different AI agents at a production-ready level, in a simplified way.</b><br>Ten picture-packed PDF guides for builders, architects and business leaders.</p>

<p align="center">
<img src="https://img.shields.io/badge/agents-10-6f42c1?style=for-the-badge" alt="10 agents">
<img src="https://img.shields.io/badge/guides-10%20pages%20each-0969da?style=for-the-badge" alt="10 pages each">
<img src="https://img.shields.io/badge/format-PDF-d1242f?style=for-the-badge" alt="PDF">
<img src="https://img.shields.io/badge/edition-November%202026-1a7f37?style=for-the-badge" alt="November 2026">
</p>

## ✨ About

This course walks through ten AI agents that cover the customer and revenue lifecycle: support, sales, marketing, commerce, onboarding, retention and deal approval. Every agent is explained with the same four-layer architecture (channels, agent runtime, tools and actions, systems and data) and always keeps a human one step away. Start with Agent 1, because it teaches the core patterns (intent routing, RAG, tool calls, memory, guardrails and human handoff) that the other nine reuse.

## 📚 What is inside every guide

| Section | What you learn |
|---|---|
| **The job** | What the agent does and does not do, with a real-life analogy |
| **Architecture** | The four-layer big picture and how the pieces connect |
| **Data, inputs and outputs** | What goes in, what comes out, and where the truth lives |
| **Memory and context** | What the agent remembers, and for how long |
| **Orchestration** | How the agent loop, triggers and routing work |
| **Prompting** | Instructions that keep the agent accurate and on-brand |
| **Tools and integrations** | Small, well-named actions the agent can call |
| **Guardrails and human handoff** | Safety rules, approvals and when a person steps in |
| **Evals, launch and cheat sheet** | Metrics with starter targets, test sets and a three-step rollout |

## 🗂️ The ten agents at a glance

| # | Agent | Area | Autonomy | Top KPI | Tech stack to learn | Guide |
|:-:|---|---|---|---|---|:-:|
| 1 | **Customer Help Desk Agent** | Service | Medium: acts on low-risk tasks, asks before risky ones | Resolution rate without a human | Python, LangChain / LangGraph, AWS Bedrock + Lex + Connect, Salesforce Service Cloud, pgvector | [📄 Open](https://srinipusuluri.github.io/agents_simplified/01_Customer_Help_Desk_Agent.pdf) |
| 2 | **Knowledge Deflection Agent** | Service | Low risk: read-only | Deflection rate (no ticket needed) | Python, LangChain RAG, OpenSearch or Pinecone, AWS Bedrock Knowledge Bases, Salesforce Knowledge | [📄 Open](https://srinipusuluri.github.io/agents_simplified/02_Knowledge_Deflection_Agent.pdf) |
| 3 | **Customer Case Management Agent** | Service back office | Medium: auto-triage, drafts for human send | Time to resolution, first-time-right routing | Salesforce Cases + Flow + Apex, Python, LangChain classifier, AWS Lambda + EventBridge | [📄 Open](https://srinipusuluri.github.io/agents_simplified/03_Customer_Case_Management_Agent.pdf) |
| 4 | **Human Escalation Agent** | Safety and routing | Decides and routes, never refuses a human | Handoff success with no repeats | Python rules, LangGraph, Salesforce Omni-Channel, Amazon Connect, workforce data | [📄 Open](https://srinipusuluri.github.io/agents_simplified/04_Human_Escalation_Agent.pdf) |
| 5 | **Lead Conversion Agent** | Sales | Medium: emails and books within approved rules | Lead-to-meeting rate, speed to first touch | Python, LangChain, Salesforce Leads + Marketing Cloud, enrichment APIs, calendar API | [📄 Open](https://srinipusuluri.github.io/agents_simplified/05_Lead_Conversion_Agent.pdf) |
| 6 | **Marketing Campaign Agent** | Marketing | Drafts everything, launches only with approval | Campaign build time, conversion lift | Python, LangGraph multi-agent, Salesforce Marketing Cloud, customer data platform, AWS S3 | [📄 Open](https://srinipusuluri.github.io/agents_simplified/06_Marketing_Campaign_Agent.pdf) |
| 7 | **Product Purchase Agent** | Commerce | Builds carts, customer confirms payment | Conversion rate, average order value | Python + FastAPI, catalog search + vector DB, Salesforce Commerce Cloud or Shopify, Stripe checkout, Redis | [📄 Open](https://srinipusuluri.github.io/agents_simplified/07_Product_Purchase_Agent.pdf) |
| 8 | **Customer and Employee Onboarding Agent** | Customer success and HR | Runs checklist tasks, asks owners to approve | Time to first value or productivity | Python scheduler, AWS Step Functions, Salesforce Flow, Workday + ServiceNow, Slack | [📄 Open](https://srinipusuluri.github.io/agents_simplified/08_Customer_and_Employee_Onboarding_Agent.pdf) |
| 9 | **Renewal Risk Agent** | Customer success | Analyzes and recommends, humans act | Gross revenue retention, early-warning lead time | Python (scikit-learn, XGBoost), AWS SageMaker, Snowflake or Databricks data, dbt, Salesforce | [📄 Open](https://srinipusuluri.github.io/agents_simplified/09_Renewal_Risk_Agent.pdf) |
| 10 | **Deal Desk Agent** | Sales ops | Builds and checks, humans approve | Quote turnaround, approval accuracy | Salesforce CPQ, Python rules engine, LangGraph, AWS Textract document AI, audit logging | [📄 Open](https://srinipusuluri.github.io/agents_simplified/10_Deal_Desk_Agent.pdf) |

## 🔍 Agent summaries

Click any agent to expand its summary. The "Tech stack to learn" rows are suggested tooling for building each agent; the PDFs themselves are vendor-neutral.

<details>
<summary><b>1 · Customer Help Desk Agent</b> — <i>the front door of customer service: answers, actions and a smooth handoff, 24/7</i></summary>

| | |
|---|---|
| 🎯 **The job** | Greets every customer, works out what they need, then answers from trusted knowledge, takes a simple action (check an order, reset a password, update an address) or hands off with a clean summary. |
| 👥 **Users** | Customers on web chat, app, email, SMS and voice |
| 🧰 **Typical stack** | LLM + RAG + 5 to 10 tools + handoff to a live agent |
| 🧪 **Tech stack to learn** | Python, LangChain / LangGraph, AWS Bedrock + Lex + Connect, Salesforce Service Cloud, pgvector |
| ✅ **Does** | Answers how-to and policy questions with sources<br>Looks up orders, accounts, cases and bills<br>Opens a case with a summary when it cannot finish |
| 🚫 **Does not** | Make up policies or promise refunds it cannot give<br>Handle legal threats, safety issues or angry VIPs alone<br>Change payment details without strong identity checks |
| 💡 **Analogy** | A great hotel concierge who knows the building and walks you to the right person |
| 🏁 **Launch targets** | Resolution rate 40 to 60%, groundedness above 95%, first token under 2 seconds |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/01_Customer_Help_Desk_Agent.pdf)
</details>

<details>
<summary><b>2 · Knowledge Deflection Agent</b> — <i>answer the question before it becomes a ticket, with trusted sources every time</i></summary>

| | |
|---|---|
| 🎯 **The job** | Sits on the help center, the contact form and inside the product, finds the right article and explains it clearly so the customer never needs a ticket. The purest example of RAG, and read-only, so the safest agent to launch. |
| 👥 **Users** | Customers, partners and employees searching for help |
| 🧰 **Typical stack** | Embeddings + vector index + reranker + LLM, with hybrid (keyword + vector) search |
| 🧪 **Tech stack to learn** | Python, LangChain RAG, OpenSearch or Pinecone, AWS Bedrock Knowledge Bases, Salesforce Knowledge |
| ✅ **Does** | Answers how-to, policy and troubleshooting questions with source links<br>Suggests answers while a customer types a case form<br>Spots missing or outdated articles for the content team |
| 🚫 **Does not** | Take actions on accounts<br>Answer from its own memory when no article fits<br>Show internal-only articles to customers |
| 💡 **Analogy** | A brilliant school librarian who always tells you which book the answer came from |
| 🏁 **Launch targets** | Deflection rate 30 to 50%, retrieval hit rate above 90%, faithfulness above 97% |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/02_Knowledge_Deflection_Agent.pdf)
</details>

<details>
<summary><b>3 · Customer Case Management Agent</b> — <i>triage, route, summarize and drive every case to closure, with humans in charge</i></summary>

| | |
|---|---|
| 🎯 **The job** | Does the quiet background work on a case: classifies and prioritizes it, routes it, summarizes long threads, finds similar solved cases, drafts replies and closing notes. Event-driven, so it reacts to new cases, emails and SLA timers instead of chat. |
| 👥 **Users** | Support reps, team leads, and customers via email |
| 🧰 **Typical stack** | Event triggers + LLM classifier + drafting + CRM tools |
| 🧪 **Tech stack to learn** | Salesforce Cases + Flow + Apex, Python, LangChain classifier, AWS Lambda + EventBridge |
| ✅ **Does** | Classifies, prioritizes and routes new cases<br>Summarizes long email threads in 5 lines<br>Drafts replies for reps to approve, tagged "set by AI" |
| 🚫 **Does not** | Close a case without confirmation the issue is fixed<br>Send sensitive replies without human review at first<br>Override entitlements or delete customer records |
| 💡 **Analogy** | A hospital triage nurse plus a medical scribe |
| 🏁 **Launch targets** | Triage accuracy above 90%, SLA breaches down 30%, handle time down 20% |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/03_Customer_Case_Management_Agent.pdf)
</details>

<details>
<summary><b>4 · Human Escalation Agent</b> — <i>know when AI should step back, and hand over to the right person with full context</i></summary>

| | |
|---|---|
| 🎯 **The job** | Watches for moments an agent should not handle alone (an angry customer, a legal threat, a big exception, or a plain "I want a person"), picks the right human and sends a handoff packet so the customer never repeats themselves. A shared service used by the Help Desk, Case, Purchase and Renewal agents. |
| 👥 **Users** | Customers in any channel, plus the humans receiving them |
| 🧰 **Typical stack** | Signals + rules + LLM judge + routing engine |
| 🧪 **Tech stack to learn** | Python rules, LangGraph, Salesforce Omni-Channel, Amazon Connect, workforce data |
| ✅ **Does** | Spots escalation signals across every conversation<br>Picks the best queue or person by skill, tier and availability<br>Writes a packet: who, what, tried, ask, mood |
| 🚫 **Does not** | Argue with or delay a customer who asks for a person<br>Pretend to be a human<br>Escalate everything and flood the team |
| 💡 **Analogy** | A relay race baton pass: match speed, then place the baton firmly in the next runner's hand |
| 🏁 **Launch targets** | Explicit requests escalated 100%, precision above 80%, missed escalations under 2% |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/04_Human_Escalation_Agent.pdf)
</details>

<details>
<summary><b>5 · Lead Conversion Agent</b> — <i>respond to every lead in minutes, qualify it honestly and book the meeting</i></summary>

| | |
|---|---|
| 🎯 **The job** | An AI sales development rep: replies to new leads within minutes, researches the company, asks qualifying questions (need, timing, size, role), books the meeting and writes the rep a briefing. |
| 👥 **Users** | Prospects; sales reps receive the meetings |
| 🧰 **Typical stack** | LLM + enrichment + scoring + email and chat + calendar |
| 🧪 **Tech stack to learn** | Python, LangChain, Salesforce Leads + Marketing Cloud, enrichment APIs, calendar API |
| ✅ **Does** | Replies to new leads day or night<br>Researches the company and role from approved data<br>Books meetings and briefs the rep |
| 🚫 **Does not** | Quote custom prices or promise discounts<br>Email people who did not opt in or who unsubscribed<br>Send unlimited follow-ups (fixed cadence only) |
| 💡 **Analogy** | A friendly host at a busy restaurant who seats every guest at the right table |
| 🏁 **Launch targets** | First touch under 5 minutes, meeting held rate above 75%, claim accuracy 100% |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/05_Lead_Conversion_Agent.pdf)
</details>

<details>
<summary><b>6 · Marketing Campaign Agent</b> — <i>from brief to audience, content, launch and learning, with marketers approving every step</i></summary>

| | |
|---|---|
| 🎯 **The job** | Turns a one-paragraph brief into a full campaign plan in hours instead of weeks. The first multi-agent design in the course: a planner hands work to audience, content and analytics specialists, and the marketer approves at each gate. |
| 👥 **Users** | Marketers and campaign managers |
| 🧰 **Typical stack** | Planner agent + 3 specialists + brand rules + approvals |
| 🧪 **Tech stack to learn** | Python, LangGraph multi-agent, Salesforce Marketing Cloud, customer data platform, AWS S3 |
| ✅ **Does** | Builds audience segments from customer data<br>Drafts emails, ads and landing copy in brand voice<br>Suggests A/B tests and reports what worked |
| 🚫 **Does not** | Launch or spend budget without approval<br>Make claims legal has not approved<br>Target by sensitive traits like health or religion |
| 💡 **Analogy** | A film director with a crew, where the marketer is the producer who approves release |
| 🏁 **Launch targets** | Brand compliance above 90%, build time down 50%, conversion lift of +10% |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/06_Marketing_Campaign_Agent.pdf)
</details>

<details>
<summary><b>7 · Product Purchase Agent</b> — <i>a personal shopper that helps customers choose, configure and buy, safely</i></summary>

| | |
|---|---|
| 🎯 **The job** | Takes a customer from "I need something for..." to a confirmed order: asks about needs, recommends and compares products, checks stock and price, builds the cart and applies valid promotions. The final purchase is always confirmed on a secure checkout step the AI cannot fake or skip. |
| 👥 **Users** | Shoppers on web, app, chat and messaging |
| 🧰 **Typical stack** | LLM + catalog search + recommender + cart tools |
| 🧪 **Tech stack to learn** | Python + FastAPI, catalog search + vector DB, Salesforce Commerce Cloud or Shopify, Stripe checkout, Redis |
| ✅ **Does** | Recommends and compares products with real specs<br>Checks live price, stock and delivery dates<br>Builds the cart and hands off to secure checkout |
| 🚫 **Does not** | Invent prices, specs, stock or discounts<br>Take card numbers in the chat<br>Place an order without explicit confirmation |
| 💡 **Analogy** | A knowledgeable shop assistant who walks you to the till, but you hand over the payment yourself |
| 🏁 **Launch targets** | Price accuracy 100%, recommendation fit above 85%, time to cart under 3 minutes |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/07_Product_Purchase_Agent.pdf)
</details>

<details>
<summary><b>8 · Customer and Employee Onboarding Agent</b> — <i>a friendly guide for day one to day ninety, for new customers and new hires</i></summary>

| | |
|---|---|
| 🎯 **The job** | Turns onboarding into a personal step-by-step plan, does the setup tasks it is allowed to, answers questions and nudges people forward. One architecture serves both customers and employees; only the data and tools change. The first long-running agent, working over weeks, not minutes. |
| 👥 **Users** | New customers and admins; new hires and their managers |
| 🧰 **Typical stack** | Plan templates + scheduler + LLM + task tools |
| 🧪 **Tech stack to learn** | Python scheduler, AWS Step Functions, Salesforce Flow, Workday + ServiceNow, Slack |
| ✅ **Does** | Builds a personal plan from a template<br>Completes setup tasks: accounts, access, data import<br>Tells owners when someone is stuck |
| 🚫 **Does not** | Grant admin or sensitive access without approval<br>Share HR or salary details beyond policy<br>Mark training complete for the person |
| 💡 **Analogy** | A friendly first-day buddy who checks in each week and flags blockers to your manager |
| 🏁 **Launch targets** | Time to first value down 30%, setup accuracy above 98%, plan completion above 80% |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/08_Customer_and_Employee_Onboarding_Agent.pdf)
</details>

<details>
<summary><b>9 · Renewal Risk Agent</b> — <i>spot at-risk customers early, explain why, and launch the right save plan</i></summary>

| | |
|---|---|
| 🎯 **The job** | Watches usage, support cases, survey scores, billing and stakeholder changes, predicts which accounts may not renew, explains why in plain language and proposes a save plan. The first proactive agent: nobody asks it a question, it wakes on a schedule and raises its hand. |
| 👥 **Users** | CSMs, account managers and CS leaders |
| 🧰 **Typical stack** | Churn ML model + signal pipeline + LLM explainer |
| 🧪 **Tech stack to learn** | Python (scikit-learn, XGBoost), AWS SageMaker, Snowflake or Databricks data, dbt, Salesforce |
| ✅ **Does** | Scores every account's renewal risk weekly<br>Explains the top reasons with evidence<br>Drafts outreach and creates tasks for the CSM |
| 🚫 **Does not** | Contact customers about risk on its own<br>Offer discounts or contract changes<br>Treat the risk score as a certainty |
| 💡 **Analogy** | A weather forecaster for customers: it cannot stop the storm, but it says three weeks ahead which windows to board up |
| 🏁 **Launch targets** | Model accuracy (AUC) above 0.75, early warning above 90 days, save rate +15% |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/09_Renewal_Risk_Agent.pdf)
</details>

<details>
<summary><b>10 · Deal Desk Agent</b> — <i>faster, compliant quotes and approvals: pricing, terms and paperwork done right</i></summary>

| | |
|---|---|
| 🎯 **The job** | Helps reps build a compliant quote, checks it against pricing and discount policy, reviews non-standard contract terms, routes approvals and prepares the paperwork. The most advanced agent: structured data, policy reasoning, documents, multi-step approvals and real money. The agent prepares and checks; people with authority approve. |
| 👥 **Users** | Sales reps, deal desk analysts, finance and legal |
| 🧰 **Typical stack** | LLM + rules engine + CPQ tools + document AI |
| 🧪 **Tech stack to learn** | Salesforce CPQ, Python rules engine, LangGraph, AWS Textract document AI, audit logging |
| ✅ **Does** | Builds quotes from the price book and product rules<br>Routes approvals to the right people with a summary<br>Reviews redlines and flags non-standard clauses |
| 🚫 **Does not** | Approve discounts or terms itself<br>Change list prices or the price book<br>Send contracts to customers without sign-off |
| 💡 **Analogy** | A careful paralegal and pricing analyst in one, who highlights every unusual clause for the right partner |
| 🏁 **Launch targets** | Number accuracy 100%, clause detection above 95%, quote turnaround down 50% |

[📄 Read the full guide](https://srinipusuluri.github.io/agents_simplified/10_Deal_Desk_Agent.pdf)
</details>

## 🚀 How to roll out any agent

Every guide ends with the same three-step plan: **Crawl** (shadow mode: the agent drafts or suggests and humans decide), **Walk** (limited launch: one channel or one team, with hard guardrails) and **Run** (scale up while evals stay green). Build golden, red-team, edge-case and regression test sets before launch, and rerun them on every prompt, tool or model change.

## 🧭 Getting started

Open the PDF for the agent you care about, or read them in order from Agent 1 to Agent 10, since each guide builds on the patterns from the ones before it.

## 👤 Author

**Srini Pusuluri** · [GitHub](https://github.com/srinipusuluri)

---

## 📬 Connect with me

Suggestions, questions or job opportunities? Reach me on LinkedIn: **[Srinivasa Pusuluri](https://www.linkedin.com/in/pusulurisrinivasa/)**
