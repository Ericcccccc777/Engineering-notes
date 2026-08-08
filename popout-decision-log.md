# PopOut Market — Engineering Decision Log

PopOut Market is a hyperlocal consumer-to-consumer marketplace app for Australia, live on the App Store and Google Play. It now has **600+ users, 1,000+ live listings and 200+ completed sales**, having reached 400+ users in its first 35 days. It is built in React Native and TypeScript on a PostgreSQL backend, with Google Vertex AI in production and a companion Next.js site.

I was the technical build lead, working with one co-founder. Much of the code was written with AI assistance — which is precisely why several of the decisions below are about **making AI-generated code safe to ship** rather than about writing it faster.

This document records five decisions, each with the problem, the options I considered, what I chose, what it cost, and how it turned out. I have tried to be honest about the trade-offs, including the ones I got wrong.

---

## 1. Enforce a response schema on every model call

**Problem.** The app calls Gemini for two user-facing features: generating a listing from a photo, and translating chat messages in real time across eight languages. A language model is non-deterministic. Roughly a few percent of calls come back malformed — extra prose around the JSON, a missing field, a field of the wrong type, or a refusal. If any of that reaches the database, it corrupts a listing or breaks a conversation for a real person.

**Options.**

- *Parse defensively at the call site.* Cheap to start, but the validation logic ends up duplicated and slightly different everywhere, and it drifts.
- *Trust the model and add retries on parse failure.* Simple, but "retry until it parses" still lets a structurally valid but semantically wrong response through.
- *Enforce a schema at the boundary.* Every model response is validated against an explicit schema before anything downstream sees it. Invalid responses are rejected, not repaired.

**Decision.** Schema enforcement at the boundary, plus explicit timeouts and bounded retries around every call.

**What it cost.** More upfront work per feature, and a real design question each time: what should the app do when the model simply cannot produce a valid answer? That question cannot be deferred, which is uncomfortable but correct — it forces you to design the failure path instead of discovering it in production.

**Outcome.** Malformed model output stopped being a class of bug. It became a handled case with a defined user experience: the listing form falls back to manual entry, and an untranslated message is shown as-is rather than blocking the chat. The wider lesson generalised — the hard part of putting a model in production is not getting an answer, it is deciding what happens on the calls that go wrong.

> **Note on types versus schemas.** TypeScript gave me no protection here. Types are erased at compile time; a model response arrives at runtime. The two solve different problems and I needed both.

---

## 2. Enforce authorisation in the database, not in the application

**Problem.** A marketplace is almost entirely rules about who may see and change what. A buyer must not read another buyer's messages. A seller must not edit someone else's listing. With a mobile client talking to the backend, the client cannot be trusted — it can be decompiled, and its requests can be replayed by hand.

**Options.**

- *Check permissions in the API layer.* The conventional approach. It works, but every new endpoint is a new opportunity to forget a check, and the checks are scattered across the code that also does the business logic.
- *Check permissions in the client.* Not a real option, but worth stating explicitly: client-side checks are user experience, never security.
- *Enforce at the database kernel with Row Level Security.* Policies live next to the data. A query that should return nothing returns nothing, regardless of which code path issued it.

**Decision.** Row Level Security across 46 tables with 103 policies, plus `SECURITY DEFINER` RPCs for the small number of operations that legitimately need elevated privilege through a deliberately narrow interface.

**What it cost.** This was the most expensive decision on the list. RLS is unforgiving to learn, policies are harder to debug than an `if` statement, and there is a real performance cost if a policy cannot use an index — I had to rewrite several. It also demands discipline: the moment you add a table without a policy, you have a hole, so table creation and policy creation have to be the same step.

**Outcome.** Worth it. The security property became structural rather than procedural: a reverse-engineered client still cannot read data that is not its own, because the rule is not in the client or the API — it is in the database. It also made the AI-assisted workflow safer. Generated code that forgot an authorisation check simply returned no rows rather than leaking data, which converted an entire category of security defect into a visible functional bug.

---

## 3. Keep search consistent with a transactional outbox

**Problem.** Listings live in PostgreSQL. Search runs on a self-hosted Meilisearch index, because users expect typo-tolerant results in well under a hundred milliseconds and Postgres full-text search was not good enough for the multilingual case. Two systems now hold the same data, and they must not disagree — a sold item that still appears in search is a bad experience and, in a marketplace, an argument.

**Options.**

- *Dual write.* Write to Postgres, then write to Meilisearch. Simple and wrong: the two writes are not atomic, so any crash or network failure between them leaves the index permanently stale, silently.
- *Rebuild the index periodically.* Reliable but slow to reflect changes, and increasingly expensive as the catalogue grows.
- *Change data capture.* Powerful and correct, but heavy operational machinery for a product at this stage.
- *Transactional outbox.* The database write and an event row are written in the **same transaction**. A separate worker reads the outbox and updates the index.

**Decision.** Transactional outbox.

**What it cost.** The system became eventually consistent rather than immediately consistent, and I had to accept that and design for it — a listing can be a second or two out of date in search. The worker also has to be idempotent, because at-least-once delivery means an event will occasionally be processed twice.

**Outcome.** The failure mode changed from *silently wrong forever* to *briefly behind*, which is the trade I wanted. If the worker dies, events queue up and are processed when it returns; nothing is lost. Sub-50ms search with no dual-write divergence.

---

## 4. Forward-only migrations

**Problem.** 227 schema migrations across the life of the project, against a database with live users and their real transaction history.

**Options.**

- *Reversible migrations with `down` scripts.* Standard practice, and it feels safer.
- *Forward-only.* Every change is a new migration. Fixing a mistake means writing another migration.

**Decision.** Forward-only.

**Reasoning.** A `down` script is code that is almost never run and therefore almost never tested — it is most likely to be wrong at the exact moment you are relying on it. Worse, most real rollbacks are not reversible anyway: once you have dropped a column, the `down` script cannot bring the data back. Forward-only makes that honesty explicit rather than hiding it behind a script that gives false comfort.

**What it cost.** More migrations, and no comforting rollback button. It requires the discipline to make changes additive and to expand before you contract — add the new column, backfill, switch reads, then remove the old column in a later migration.

**Outcome.** The migration history became an accurate, append-only record of how the schema actually evolved. It also proved to be the right choice for AI-assisted work specifically: a generated migration is reviewed on its own merits as a forward change, and there is no second generated artefact — the `down` script — that nobody reads and everybody trusts.

---

## 5. Have a second model review the first

**Problem.** Most of this codebase was written with AI assistance. AI-generated code fails differently from human code. It is rarely nonsense; it is usually plausible. It invents APIs that ought to exist, drops an edge case without mentioning it, handles an error path incorrectly while looking correct, and quietly introduces a second way of doing something that already had a convention. Reviewing every line by hand would have removed the speed advantage entirely, and reviewing none of it was not an option.

**Options.**

- *Human review only.* Highest quality, and it does not scale for a very small team.
- *Trust the tooling and rely on tests.* Tests catch what you thought to test. The characteristic AI failure is the case nobody thought about.
- *Layer the review.* Use each mechanism for the defect class it is actually good at.

**Decision.** Three layers, deliberately different in kind.

| Layer | What it catches | Why this layer |
|---|---|---|
| Independent model, **different vendor** | Intent errors, missed edge cases, inconsistency with existing patterns | It has no stake in defending the original output |
| Deterministic pre-commit gates | Type errors, banned patterns, circular dependencies | A model will confidently mis-answer these; a compiler will not |
| Human judgement (me) | Architecture fit, product intent, "should this exist at all" | Neither of the above has any opinion about what we are building |

The vendor diversity is the part I would argue for hardest. Asking the same model to review its own output tends to produce agreement rather than scrutiny — it is invested in the answer it just gave. A model from a different vendor approaches the diff as an artefact to be judged.

**What it cost.** Slower per change, and the automated gates needed tuning — an over-strict banned-pattern rule generates noise, and noisy gates get ignored, which is worse than not having them.

**Outcome.** This is the decision I would most want to bring to a team. It let a very small team move at AI speed without accumulating the mess that people reasonably expect from AI-assisted work. The general principle transfers: **do not review AI output with more of the same kind of attention — review it with a different kind.**

---

## What I would do differently

**Introduce Row Level Security earlier.** I retrofitted policies onto tables that already existed, which was significantly harder than writing the policy alongside the table would have been. Policy creation should have been part of the definition of "table created" from the first migration.

**Tune the automated gates sooner.** I initially set banned-pattern detection too broadly. The false positives trained me to skim the output, which is exactly the failure mode a gate is supposed to prevent. A gate is only as good as your willingness to read it.

**Write the specification before the prompt, consistently.** When I wrote a clear specification first, the generated code was better and — more importantly — reviewable, because I already knew what it was supposed to do. When I prompted loosely, I got something plausible that took longer to review than it would have taken to specify properly. In an AI-assisted workflow the specification *is* the leverage.

---

*Written August 2026. Happy to walk through any of these in more detail, including the parts that did not work.*
