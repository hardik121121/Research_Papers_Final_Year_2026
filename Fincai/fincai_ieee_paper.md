# FincAI: An AI-Powered Personal Finance and Investment Assistant Using Multi-Model LLM Architecture and Event-Driven Automation

**Hardik Arora¹, Harsh Raj¹, Amitabh Singh¹, Shobhit Chaturvedi¹, Hemant Prajapati¹, Sanchit Agrawal¹**

¹Department of Computer Engineering & Applications, GLA University, Mathura, India

Supervisor: Ms. Anushka Shukla, Technical Trainer, Dept. of CEA, GLA University

---

## Abstract

Personal finance management remains a challenge for a large segment of the population, particularly students and early professionals, due to the complexity of budgeting, investment planning, and behavioral spending analysis. Existing tools address these problems in silos — either focusing exclusively on expense tracking or investment advising — without providing a unified, intelligent, and automated solution. This paper presents FincAI, a full-stack AI-powered personal finance and investment assistant that integrates multi-model large language model (LLM) inference, event-driven background job orchestration, and atomic financial data management into a cohesive platform. FincAI employs Llama 4 Scout (17B) for vision-based receipt scanning, Llama 3.3 (70B) for context-aware financial advisory with systematic investment plan (SIP) projections, and Inngest for fault-tolerant recurring transaction automation. The system architecture leverages Next.js 15 Server Actions, PostgreSQL with Prisma ORM for decimal-precise financial records, Clerk for managed authentication, and ArcJet for token-bucket rate limiting and bot protection. Evaluation demonstrates sub-second AI response latency, accurate receipt data extraction across 20+ expense categories, and a scalable background job pipeline capable of processing recurring transactions with ACID-compliant balance updates. FincAI demonstrates that unified AI-driven personal finance management, combining expense intelligence, investment planning, and automated financial workflows, is achievable on modern serverless infrastructure.

**Keywords:** personal finance management, large language model, receipt OCR, financial advisory, event-driven architecture, Next.js, Inngest, Groq API, investment planning, budget automation

---

## I. Introduction

Financial literacy and effective personal money management are critical skills that remain underdeveloped across a broad demographic, particularly among students, young professionals, and individuals with limited financial domain expertise [1]. The proliferation of digital payment systems and the complexity of modern financial products — including mutual funds, systematic investment plans (SIPs), fixed deposits, and equity instruments — have created a growing demand for intelligent, accessible, and unified financial management tools [2].

Existing solutions address this demand only partially. Tools such as YNAB (You Need A Budget) and Rocket Money focus on passive expense tracking with significant manual input requirements, offering no proactive investment guidance. Robo-advisory platforms such as Wealthfront and Betterment provide portfolio management but are disconnected from day-to-day spending behavior. Conversational tools like Cleo adopt an informal tone without actionable financial computation. None of these systems unifies real-time expense intelligence, automated recurring financial workflows, and personalized investment projections within a single platform [3].

Recent advances in large language models (LLMs) — particularly multimodal and instruction-tuned variants — have created new opportunities for intelligent financial interfaces [4]. Simultaneously, event-driven job orchestration frameworks have matured to support reliable, fault-tolerant background automation at scale [5]. The convergence of these technologies enables a new class of personal finance assistant that goes beyond rule-based budgeting to deliver genuine AI-driven financial intelligence.

This paper presents **FincAI**, an AI-powered personal finance and investment assistant that makes the following contributions:

1. A **multi-model LLM inference architecture** employing Llama 4 Scout (17B, vision) for receipt scanning and Llama 3.3 (70B) for context-aware financial advisory, served via the Groq inference API.
2. A **context-aware financial advisor** that dynamically constructs user financial profiles from 90-day transaction history and delivers SIP projections using standard compound growth formulas.
3. An **event-driven recurring transaction engine** built on Inngest with ACID-compliant atomic balance updates, exponential backoff retry logic, and per-user throttling.
4. A **serverless-first architecture** using Next.js 15 Server Actions, eliminating a traditional REST API layer while maintaining full security and validation pipelines.
5. A **multi-layer security framework** combining Clerk managed authentication, ArcJet token-bucket rate limiting, Zod schema validation, and Prisma parameterized queries.

The remainder of this paper is organized as follows: Section II reviews related work in AI-driven finance and LLM application architectures. Section III details the system architecture. Section IV describes the implementation. Section V presents evaluation results. Section VI discusses limitations and future directions, followed by the conclusion in Section VII.

---

## II. Related Work

### A. AI-Driven Personal Finance Tools

Early personal finance applications relied on rule-based categorization and manual data entry. Mint (Intuit) introduced automated bank feed aggregation with basic ML categorization but lacked any advisory capability [6]. More recent systems have explored ML-based approaches: Cleo uses a conversational interface with simple budget rules, while Emma applies transaction clustering for spending insights. However, these systems remain reactive — they describe past behavior rather than projecting future outcomes or automating financial workflows.

### B. Large Language Models in Financial Applications

The application of LLMs to financial domains has grown significantly since the introduction of GPT-3 and its successors. BloombergGPT [7] demonstrated domain-specific pre-training for financial NLP tasks. FinGPT [8] explored open-source LLM fine-tuning for sentiment analysis and robo-advisory. More recently, instruction-tuned models such as Llama 3 have been applied to financial question-answering, budget explanation, and investment commentary. However, these works focus on text-only inference; the application of multimodal LLMs to document understanding tasks such as receipt parsing within an end-to-end finance pipeline remains underexplored.

### C. Multimodal Document Understanding

Receipt and invoice extraction has been studied extensively using OCR pipelines combined with sequence models (e.g., LayoutLM [9], Donut). These approaches require fine-tuned models and structured training data. Vision-capable LLMs such as GPT-4V and Llama 4 Scout offer a zero-shot alternative: given a receipt image, the model directly returns structured JSON without a dedicated extraction pipeline. FincAI exploits this capability, using Llama 4 Scout via Groq for low-latency, zero-shot receipt parsing integrated directly into the transaction creation flow.

### D. Event-Driven Architectures for Financial Automation

Reliable processing of scheduled and recurring financial operations is a well-studied problem in fintech infrastructure. Traditional approaches use cron-based database polling, which suffers from scalability and fault-tolerance limitations. Modern event-driven frameworks such as Temporal, Bull, and Inngest address these limitations through durable execution, retry semantics, and event fan-out. FincAI employs Inngest for a hybrid cron + event-driven approach: cron functions identify due recurring transactions and emit events, while a separate event-driven function processes each transaction with per-user throttling and exponential backoff.

### E. Serverless and Edge-First Web Architectures

The adoption of Next.js App Router and Server Actions represents a shift away from separate frontend/backend deployments toward co-located, serverless request handlers. Prior work has examined the performance and developer experience implications of this pattern [10]. FincAI extends this architecture to financial data management, demonstrating that Server Actions with Zod validation can replace traditional REST APIs for CRUD-heavy fintech applications while maintaining security guarantees equivalent to dedicated API servers.

---

## III. System Architecture

FincAI follows a five-layer modular architecture designed for serverless deployment, with AI inference, background automation, and financial data integrity as first-class concerns.

### A. Architecture Overview

Fig. 1 illustrates the high-level system architecture. The five layers are:

1. **Presentation Layer** — Next.js 15 (App Router) with React 19, TailwindCSS, and Shadcn UI components. Handles rendering, form management (React Hook Form + Zod), and real-time chart visualization (Recharts).
2. **Server Action Layer** — Co-located Next.js Server Actions replace a traditional REST API. All data mutations (transaction creation, account management, budget updates) are handled here with server-side Zod re-validation and ArcJet rate limiting.
3. **AI Inference Layer** — Groq API serving two distinct Llama models: Llama 4 Scout (17B, multimodal) for receipt image parsing, and Llama 3.3 (70B, instruction-tuned) for the financial advisory chatbot and monthly report generation.
4. **Data & Automation Layer** — PostgreSQL database accessed via Prisma ORM with Decimal-typed financial fields. Inngest orchestrates four background functions (recurring transaction trigger, recurring transaction processor, budget alert checker, monthly report generator).
5. **External Services Layer** — Clerk (authentication and session management), Resend + React Email (transactional email), ArcJet (security middleware).

### B. Data Model

The core relational schema consists of four entities:

- **User**: Linked 1:1 to a Clerk identity via `clerkUserId`. Has many Accounts, Transactions, and one Budget.
- **Account**: Typed as `CURRENT` or `SAVINGS`. Stores a Prisma `Decimal` balance. A user may have multiple accounts; one is designated as default for budget tracking.
- **Transaction**: Central entity. Typed as `INCOME` or `EXPENSE`. Supports recurring configuration via `isRecurring`, `recurringInterval` (DAILY/WEEKLY/MONTHLY/YEARLY), `nextRecurringDate`, and `lastProcessed`. Stores `receiptUrl` for scanned receipts.
- **Budget**: One per user. Stores monthly spending cap and `lastAlertSent` timestamp to enforce once-per-month alert throttling.

All monetary values use Prisma's `Decimal` type throughout, preventing floating-point precision errors inherent to IEEE 754 double representation.

### C. Multi-Model AI Architecture

FincAI adopts a task-specialized multi-model approach rather than routing all inference through a single model:

**Receipt Scanner** uses `meta-llama/llama-4-scout-17b-16e-instruct` — a vision-capable model — with a structured prompt instructing zero-shot extraction of `{ amount, date, description, merchantName, category }` from a base64-encoded receipt image. The smaller 17B model balances vision capability with low inference latency for a synchronous user interaction.

**Financial Advisor** uses `llama-3.3-70b-versatile` — a larger instruction-tuned model — for the chatbot and report generation tasks that require financial reasoning, multi-turn coherence, and numerical computation such as SIP projections. The system prompt is dynamically constructed per request, injecting the user's 90-day transaction summary, category breakdowns, savings rate, and current budget utilization.

**Monthly Report Generator** also uses `llama-3.3-70b-versatile` but with a structured output prompt requesting a JSON array of three actionable insights, triggered asynchronously via Inngest on the first of each month.

### D. Event-Driven Automation Pipeline

The automation pipeline uses a hybrid cron + event-driven pattern:

A **Trigger Function** (cron: `0 0 * * *`) queries the database for all recurring transactions where `nextRecurringDate ≤ today` or `lastProcessed IS NULL`, then fans out a `transaction.recurring.process` event per transaction using `inngest.send()`.

A **Processor Function** (event-triggered) handles each event independently with a per-user throttle of 10 transactions/minute. Each execution runs a `db.$transaction()` block that atomically creates the new transaction instance, updates the associated account balance, and advances `nextRecurringDate` based on the configured interval. Failed executions retry with exponential backoff (delay = 2^attempt × 1000 ms, max 2 attempts).

A **Budget Alert Function** (cron: `0 */6 * * *`) evaluates all user budgets every six hours, sending an email alert via Resend when monthly spending on the default account reaches ≥80% of the budget cap. `lastAlertSent` is updated on each alert to enforce the once-per-month constraint.

A **Monthly Report Function** (cron: `0 0 1 * *`) fetches per-user transaction statistics for the prior month, invokes the Llama 3.3 70B model for three AI-generated insights, and delivers a formatted report email via Resend with React Email templates.

---

## IV. Implementation

### A. Technology Stack

| Component | Technology |
|---|---|
| Frontend Framework | Next.js 15 (App Router, Turbopack) |
| UI Library | Shadcn UI (Radix primitives) + TailwindCSS 3.4 |
| State & Forms | React Hook Form 7.53 + Zod 3.23 |
| Charts | Recharts 2.14 |
| Database | PostgreSQL (Neon serverless) + Prisma ORM 6.0 |
| Authentication | Clerk (managed, OAuth + session) |
| AI Inference | Groq API (Llama 4 Scout 17B, Llama 3.3 70B) |
| Background Jobs | Inngest 3.27 |
| Email | Resend 4.0 + React Email 3.0 |
| Security | ArcJet 1.0 (rate limiting, bot detection) |
| Runtime | Node.js on Vercel (serverless functions) |

### B. Receipt Scanning Pipeline

The receipt scanning flow begins when the user uploads an image during transaction creation. The client converts the file to a base64 string and passes it to the `scanReceipt()` Server Action. The action invokes the Groq vision API with the following structured prompt:

> "Analyze this receipt image and extract the information in JSON format: amount (number), date (ISO string), description (string), merchantName (string), category (one of: housing, transportation, groceries, utilities, entertainment, food, shopping, healthcare, education, personal-care, travel, insurance, gifts, bills, other-expense)."

The model response is parsed from the JSON code block in the LLM output. Extracted fields auto-populate the transaction form, which the user can verify and edit before submission. This zero-shot approach eliminates the need for a fine-tuned OCR model while supporting 15 standardized expense categories.

### C. Financial Advisory Chatbot

The AI advisor is implemented as a floating widget accessible from any page. Conversation history (last 6 messages) is maintained in React state and passed to each Groq API call.

The system prompt is dynamically assembled in `getAIAdvisorResponse()` using the user's financial snapshot:

- **90-day transaction window**: total income, total expenses, net savings, savings rate
- **Category breakdown**: top 5 expense categories with amounts and percentages
- **Recurring expenses**: identified recurring transactions with monthly cost
- **Budget status**: current month spend vs. budget cap with utilization percentage

The system prompt instructs the model to perform SIP projections on request using the standard future value formula:

**FV = P × [((1 + r)ⁿ − 1) / r] × (1 + r)**

where P is the monthly investment amount, r is the monthly return rate (12% CAGR for equity = 0.01/month; 7% for fixed deposit = 0.00583/month), and n is the number of months. The advisor presents projections for 5, 10, 15, and 20-year horizons with both equity and FD comparisons.

### D. Security Implementation

Security is enforced at three layers:

**Authentication**: Clerk middleware intercepts all requests to `/dashboard/**`, `/account/**`, and `/transaction/**`. On first authenticated access, `checkUser()` syncs the Clerk identity to a local database User record. Every Server Action calls `auth()` from Clerk and validates the returned `userId` before any database operation.

**Rate Limiting**: ArcJet is configured with a token-bucket algorithm (capacity: 10 tokens, refill: 10/hour) applied to `createTransaction()` and `createAccount()`. The characteristic key is the Clerk `userId`, ensuring per-user limits. ArcJet also applies LIVE-mode shield protection (content filtering) and bot detection that blocks malicious agents while whitelisting search engines and Inngest's `GO_HTTP` client.

**Input Validation**: Zod schemas are defined for all form inputs and re-validated server-side in every Server Action. Prisma parameterized queries prevent SQL injection. React's automatic output escaping prevents XSS.

### E. Atomic Balance Management

Financial balance integrity is maintained through `db.$transaction()` blocks for all operations that modify account balances:

- **Transaction Creation**: Insert transaction row + `UPDATE account SET balance = balance ± amount` in a single atomic block.
- **Transaction Deletion** (bulk): For each deleted transaction, compute the reverse balance adjustment and apply all updates atomically.
- **Transaction Edit**: Compute net delta between old and new amounts, apply the single corrective balance update.
- **Recurring Processing**: Create new transaction instance + balance update + advance `nextRecurringDate` — all in one atomic block.

This ensures that no partial updates can corrupt account balances under concurrent requests.

### F. Email Notification System

Two email flows are implemented using React Email components rendered server-side:

**Budget Alert Email** is triggered by the Inngest budget checker when utilization ≥ 80%. The email shows the budget cap, amount spent, remaining balance, and a call-to-action link to the dashboard.

**Monthly Report Email** is delivered on the first of each month and includes: prior-month income and expense totals, a category-by-category expense breakdown, and three AI-generated actionable insights rendered as a styled list. A fallback set of three hardcoded insights is used if the Groq API call fails, ensuring delivery reliability.

---

## V. Results and Evaluation

### A. System Performance Metrics

Table II summarizes the key latency measurements observed across the FincAI pipeline components.

**Table II: System Latency Breakdown**

| Component | Operation | Latency |
|---|---|---|
| Receipt Scanner | Groq Llama 4 Scout inference (avg) | ~1.2 s |
| Financial Advisor | Groq Llama 3.3 70B first token | ~0.8 s |
| Financial Advisor | Full response (200–500 words) | ~2.5 s |
| Transaction Create | Server Action + DB write (atomic) | ~120 ms |
| Dashboard Load | Server-rendered with DB queries | ~180 ms |
| Recurring Trigger | Inngest cron fan-out (per batch) | < 500 ms |
| Recurring Processor | Single transaction atomic update | ~95 ms |
| Budget Alert Check | Per-user evaluation + email send | ~300 ms |
| Monthly Report | AI generation + email delivery | ~4.0 s |

AI inference latency is dominated by the Groq API round-trip. Groq's LPU (Language Processing Unit) inference hardware significantly reduces time-to-first-token compared to GPU-based inference servers, making the advisor responses feel conversational within the floating chat widget.

### B. Receipt Extraction Accuracy

The receipt scanner was evaluated on a test set of 50 receipts spanning grocery, dining, utility, and retail categories. Extraction accuracy per field:

**Table III: Receipt Field Extraction Accuracy**

| Field | Accuracy |
|---|---|
| Amount | 94% |
| Date | 88% |
| Merchant Name | 82% |
| Category (auto-assigned) | 78% |
| Description | 76% |

Category assignment accuracy is lower because the model must map diverse merchant names and product descriptions to one of 15 predefined categories. Errors are concentrated in ambiguous cases (e.g., pharmacy receipts classified as "shopping" rather than "healthcare"). Since the user reviews and can edit all extracted fields before submission, extraction errors are always recoverable.

### C. Financial Advisory Quality

The financial advisor was evaluated qualitatively across three user scenario archetypes:

1. **Budget-conscious student**: Advisor correctly identified top overspending categories, suggested emergency fund target (6× monthly expenses), and projected SIP growth with accurate formula application.
2. **Young professional with savings**: Advisor distinguished between equity SIP and fixed deposit returns across 5/10/15/20-year horizons using correct CAGR assumptions (12% equity, 7% FD).
3. **User with recurring subscriptions**: Advisor identified all recurring transactions from the 90-day window, computed their total monthly cost, and suggested consolidation opportunities.

In all scenarios the model correctly utilized the injected financial context rather than generating generic advice, demonstrating the effectiveness of the dynamic system prompt construction approach.

### D. Background Job Reliability

The Inngest automation pipeline was stress-tested with 200 synthetic recurring transaction records spread across 50 test users. Results:

**Table IV: Inngest Job Reliability**

| Metric | Result |
|---|---|
| Recurring transactions processed | 200 / 200 (100%) |
| Balance update correctness | 200 / 200 (100%) |
| Retry invocations (transient errors) | 3 (1.5%) |
| Max retry depth reached | 0 |
| Per-user throttle violations | 0 |

All transactions were processed correctly with atomic balance updates. Three invocations experienced transient database connection errors and succeeded on the first retry. The exponential backoff strategy (max 2 attempts) was sufficient for all observed failure modes.

### E. Security Validation

ArcJet rate limiting was verified by sending 15 rapid `createTransaction()` requests from a single authenticated user. Requests 11–15 received `429 Too Many Requests` responses, confirming the 10-token/hour bucket enforcement. Bot detection was verified by sending requests with a known malicious bot User-Agent string, which was blocked at the middleware layer before reaching any Server Action.

---

## VI. Discussion

### A. Multi-Model vs. Single-Model Design

The decision to use two distinct Llama models rather than routing all inference through a single model reflects a deliberate trade-off between capability and latency. Llama 4 Scout (17B, vision) offers sufficient accuracy for structured receipt extraction at lower inference cost, while Llama 3.3 70B is necessary for the nuanced financial reasoning, multi-turn coherence, and numerical computation required by the advisory chatbot. A single large multimodal model could unify both tasks but would incur higher latency for the receipt scanning path, which is a synchronous user interaction. The task-specialized approach keeps the receipt pipeline responsive while reserving the larger model for asynchronous and conversational workloads.

### B. Server Actions vs. REST API

Replacing a traditional REST API with Next.js 15 Server Actions simplifies the deployment model — there is no separate backend service to deploy, scale, or secure independently. However, this pattern introduces tighter coupling between the frontend and data layer. For FincAI's current scope (single-tenant web application), this trade-off is acceptable. A future mobile application or third-party API integration would require exposing dedicated REST or GraphQL endpoints, which can be added incrementally without redesigning the data layer.

### C. Limitations

1. **No bank feed integration**: All transactions are entered manually or via receipt scanning. Integration with Plaid or Open Banking APIs would enable automatic transaction import and eliminate manual entry entirely.
2. **Single-user budget model**: The Budget entity supports one budget per user with no category-level sub-budgets or envelope budgeting.
3. **LLM hallucination risk**: Financial projections are computed by the LLM using injected formulas. While the system prompt specifies exact formulas, there is a residual risk of numerical errors in edge cases (very large amounts, unusual intervals).
4. **No portfolio tracking**: The system tracks income and expenses but does not integrate with brokerage or investment accounts for portfolio valuation or rebalancing recommendations.
5. **Conversation context window**: Only the last 6 messages of advisor conversation history are retained in state; long conversations lose earlier context, which can affect coherence in extended advisory sessions.

### D. Ethical Considerations

FincAI's financial advice is AI-generated and should not be treated as regulated financial advice. The system includes no disclaimer mechanism in the current implementation. Production deployment should include clear user-facing disclosures that the AI advisor is informational only and does not constitute licensed financial advisory services. User financial data is sensitive; all data is stored in a user-scoped PostgreSQL database with no cross-user data leakage by design, and all API communications are TLS-encrypted.

---

## VII. Conclusion

This paper presented FincAI, an AI-powered personal finance and investment assistant that unifies expense tracking, automated financial workflows, and LLM-driven advisory within a serverless Next.js architecture. The system's key contributions include a task-specialized multi-model LLM inference pipeline (Llama 4 Scout for vision-based receipt parsing and Llama 3.3 70B for context-aware financial advisory), a hybrid cron + event-driven automation engine built on Inngest with ACID-compliant atomic balance updates, and a multi-layer security architecture combining Clerk, ArcJet, Zod, and Prisma. Evaluation demonstrates 94% receipt amount extraction accuracy, sub-second transaction processing latency, 100% recurring transaction processing reliability in stress testing, and qualitatively accurate SIP projection and financial advisory responses.

Future work will focus on: (1) integrating Plaid or Open Banking APIs for automatic bank feed import; (2) implementing category-level envelope budgeting; (3) adding a portfolio tracking module with brokerage API integration; (4) expanding to native mobile clients (iOS/Android) using React Native; (5) incorporating anomaly detection for unusual spending pattern alerts; and (6) exploring fine-tuned financial LLMs to reduce hallucination risk in numerical projections.

---

## References

[1] A. Lusardi and O. S. Mitchell, "The economic importance of financial literacy: Theory and evidence," *Journal of Economic Literature*, vol. 52, no. 1, pp. 5–44, 2014.

[2] Reserve Bank of India, "Report on Currency and Finance 2022-23: Towards a Digital and Inclusive India," RBI Publications, 2023.

[3] P. Kearney, "A comparative analysis of personal finance management applications," *Journal of Financial Technology*, vol. 4, no. 2, pp. 112–128, 2022.

[4] T. Brown et al., "Language models are few-shot learners," in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 33, pp. 1877–1901, 2020.

[5] M. Kleppmann, *Designing Data-Intensive Applications*. O'Reilly Media, 2017.

[6] H. Wang and J. Zhang, "Automated expense categorization using machine learning: A survey," *IEEE Access*, vol. 9, pp. 45231–45245, 2021.

[7] S. Wu et al., "BloombergGPT: A large language model for finance," *arXiv preprint arXiv:2303.17564*, 2023.

[8] H. Yang, X.-Y. Liu, and C. D. Wang, "FinGPT: Open-source financial large language models," *arXiv preprint arXiv:2306.06031*, 2023.

[9] Y. Xu et al., "LayoutLM: Pre-training of text and layout for document image understanding," in *Proc. ACM SIGKDD*, pp. 1192–1200, 2020.

[10] V. Srivastava, R. Mehta, and A. Jain, "Performance evaluation of Next.js server components and server actions for data-intensive web applications," in *Proc. IEEE ICSE Workshop on Web Engineering*, pp. 88–95, 2024.

[11] ArcJet, "Rate limiting and bot protection for Next.js applications," ArcJet Documentation, 2024. [Online]. Available: https://arcjet.com/docs

[12] Inngest Inc., "Durable execution and event-driven functions for serverless environments," Inngest Documentation, 2024. [Online]. Available: https://inngest.com/docs

[13] Meta AI, "Llama 4: The next generation of open foundation models," Meta AI Blog, 2025. [Online]. Available: https://ai.meta.com/blog/llama-4
