# Notopia — Next-term presentation content review

Reviewed on **30 November 2026**. This is a content brief, not a slide deck.
No slide files, layouts, components, or images have been created or changed.

## 1. Scope and date verification

- Previous presentation: `se121-slide/slides.md` and its imported `pages/*.md`.
  Its latest commit is `1eb4ebf`, dated **9 June 2026**.
- Working reporting period: **2 October–30 November 2026**, inclusive.
- Baseline immediately before this period: `61d1c4c33df963956677189603128db6def780a3`,
  dated **29 September 2026**.
- First commit in the period: `9f7a0bbc`, **2 October 2026**:
  frontend/shared-UI error handling and component decoupling.
- Reviewed endpoint: `aaf1d8193b5a389a58a56bafff43323443cbe6bd`,
  **30 November 2026**.

**Conclusion:** October 2 is a defensible Git reporting cutoff, but Git does not
establish the official start of the academic term. Present this as “development
since October 2,” not a confirmed university calendar date.

The intervening June–September history also contains maintenance and tooling
changes. Consequently, “since the previous presentation” and “since October 2”
are not identical periods.

### Evidence standard

This review combines commit history, current implementation, tests present in the
repository, service documentation, deployment guidance, and the November 24 reports.
It does **not** include running the application, rerunning test suites, verifying
live infrastructure, or independently reproducing the recorded Stripe UAT.

Use these distinctions throughout the presentation:

- **Implemented:** present in the reviewed source.
- **Recorded manual validation:** documented results, with the stated test scope.
- **Prepared:** configuration or deployment artifacts exist; live operation is unproven.
- **Planned:** design or future work only.

The November reports cover October 25–November 24 and explicitly omit AI because
it had been reported previously. They are useful evidence, but are **not** a complete
inventory for this longer October 2–November 30 presentation.

## 2. Recommended central message

> **From collaborative notes toward an AI-assisted, subscription-aware knowledge workspace.**

The previous term established collaborative editing, workspace management, graph
navigation, search, and the microservice foundation. This term adds two substantial
capabilities—billing and AI—and prepares the system for Kubernetes deployment.

Do not describe this as a finished commercial SaaS or production-ready platform.
The strongest story is **new capabilities plus the engineering required to integrate
them safely**, with remaining validation clearly identified.

### Proposed opening content

- Notopia combines collaborative notes, linked knowledge, and workspace management.
- This term extends the existing system with subscription plans and AI-assisted workflows.
- Work also improves document lifecycle management, failure handling, API contracts,
  and deployment preparation.

## 3. What to retain or replace from the previous deck

| Previous material | Recommendation for the next presentation |
| --- | --- |
| Product introduction | Retain briefly so the new work has context. |
| Prior-term progress | Replace old completion percentages with a before/now/status comparison. |
| OT versus CRDT theory | Reduce to a short reminder or appendix; not a new achievement. |
| Yjs → ProseMirror → Tiptap → BlockNote walkthrough | Keep only enough to explain AI review and collaborative commits. |
| shadcn/UI component introduction | Omit as a standalone topic; mention improvements to error recovery instead. |
| Tree-view implementation | Omit unless needed during the product recap or questions. |
| D3/Pixi graph implementation | Treat as existing capability; explain new plan-based access/depth rules. |
| Health endpoint JSON dumps | Replace with operational readiness, migrations, and concrete deployment limits. |
| Technology gallery | Update around Billing, AI, and deployment responsibilities; avoid a wall of logos. |
| UI showcase | Focus on new AI interactions and API-based billing evidence, not every old screen. |
| “What achieved” and future directions | Rewrite using the verified status below. |

Avoid carrying forward the old “90% complete,” “backend done,” “blazing fast,” or
“25 minutes to 30 seconds” claims without current measurements and a defined scope.

## 4. Content priority

### Essential

1. Previous foundation versus this term's additions.
2. Billing: plans, subscriptions, Stripe sandbox, and entitlement enforcement.
3. Document lifecycle: collaborative persistence versus Commit, automatic commits,
   and retention.
4. AI assistant and editor integration, including human review and access control.
5. Kubernetes/Helm/GitOps preparation, explicitly separated from live deployment.
6. Validation, known limitations, and next steps.

### Supporting

- Frontend error handling and navigation decoupling.
- Contract-first API improvements and unified documentation.
- Repeatable tooling and CI/release improvements.
- One or two engineering challenges with a clear problem/solution/tradeoff.

### Appendix or omit

- Exhaustive dependency updates and generated-code changes.
- Editor/library tutorials already covered last term.
- Detailed protobuf fields, every endpoint, every environment variable, and Helm values.
- Commit counts or lines changed as substitutes for product outcomes.

## 5. Proposed presentation content

These are thematic content blocks, **not fixed slide boundaries or a final slide count**.
The ordering follows the dependency story: billing defines capabilities, document
work makes content available reliably, and AI uses both.

### A. Previous foundation → this term's progress

**Main point:** This is an extension of an existing working project, not a new rewrite.

**Suggested visible content**

| Area | Previous presentation | Progress this term |
| --- | --- | --- |
| Knowledge workspace | Notes, folders, members, search, graphs | Better failure handling and plan-aware capabilities |
| Collaborative editor | Real-time editing and revisions | Automatic commits, retention policies, and persistence fixes |
| AI | Future direction | Workspace assistant and reviewed note editing implemented |
| Commercialization | Future direction | Billing backend and cross-service plan enforcement implemented |
| Cloud-native deployment | Future direction | Helm charts, GitOps configuration, and release automation prepared |

**Speaking emphasis:** “Implemented” is not the same as “fully validated” or
“deployed.” In particular, billing UI and live homelab readiness remain separate work.

### B. Billing and subscription management

**Main point:** Plans now affect application behavior, rather than existing only as pricing labels.

**Suggested visible content**

- Free, Plus, and Pro plan tiers with configurable features and limits.
- Stripe-hosted Checkout and Customer Portal in sandbox mode.
- Subscription synchronization, cancellation, and refund workflows.
- Workspace payer management and administrative plan/price APIs.
- Internal services resolve workspace entitlements through gRPC.

**Speaking emphasis**

Billing separates “what the workspace has paid for” from “what this user is
authorized to do.” Users still need the appropriate workspace permissions.
Monthly/yearly prices and a Pro lifetime option exist, but avoid making pricing
the focus of a technical progress report.

The backend has workflows and hosted Stripe pages; the recorded UAT did **not**
establish a complete in-app billing UI flow.

**Evidence:** `db74ce1a` (October 17), `internal/billing/`,
`api/billing/`, `proto/billing/billing.proto`,
`notopia/docs/src/services/billing/index.md`.

### C. Enforcing plans across services

**Main point:** Billing is integrated into Note, Document, and AI, not isolated in one service.

**Suggested visible content**

| Service | Examples of implemented enforcement |
| --- | --- |
| Note | Member growth limit, workspace graph access, note-graph depth |
| Document | Automatic commit entitlement/interval, revision retention |
| Note background jobs | Trash retention |
| AI | Monthly workspace generation allowance |

**Speaking emphasis**

- An over-limit workspace can still reduce membership after a downgrade.
- Note graph depth is clamped; workspace graph access can be denied by the plan.
- Revision cleanup keeps the latest revision.
- Billing unavailability is handled explicitly; document editing can continue while
  automatic commit/cleanup work is skipped.
- Published-note quota exists in billing, but publishing is not implemented.
  Do not present every catalog field as an enforced product feature.

**Evidence:** `7cc7a11e` (October 18),
`internal/note/app/billinggate.go`, `internal/note/app/plan.go`,
`apps/document/src/billing/`, `apps/document/src/cron/`,
`apps/ai/src/billing/`.
Implementation paths here and below are relative to `notopia/`.

### D. Reliable payment state and events

**Main point:** Distributed payment processing must tolerate retries and partial failures.

**Suggested visible content**

- Transactional outbox stores billing changes and outgoing events in one database transaction.
- Asynchronous workers perform provider cancellation and refund submission.
- Provider writes use idempotency keys; processed webhooks are deduplicated.
- Reconciliation retries pending provider operations.

**Speaking emphasis**

The outbox reduces the “database committed but event lost” failure window.
It does not make the database, Kafka, and Stripe one atomic transaction, nor prove
exactly-once delivery. Retries, idempotency, and reconciliation are still necessary.

**Evidence:** `d78e47a3` (November 1),
`internal/billing/infra/outbox/`,
`internal/billing/controller/http/webhook.go`,
`internal/billing/app/cmd_reconcilesubscriptions.go`.

### E. Collaborative persistence versus Commit

**Main point:** Synchronizing edits and creating a searchable revision are different operations.

**Suggested visible content**

- Live edits synchronize through the existing Yjs/Hocuspocus collaboration session.
- Collaborative document state is stored independently of a committed revision.
- Commit creates a revision and triggers downstream note metadata/search updates.
- Plan-aware automatic commits reduce reliance on manual Commit.
- Retention jobs manage revision history and trash according to the workspace plan.

**Speaking emphasis**

This distinction explains both a backend design choice and a user-visible behavior:
uncommitted text can exist in the editor without appearing in search or the graph.
The same distinction matters when AI reads indexed content.

October 31 fixes make flush wait for queued stores and preserve peer modification
state on load. These are reliability fixes, not a new collaboration algorithm.

**Evidence:** `7cc7a11e`, `c11d7019`, `2273ca38`,
`apps/document/src/document/document.service.ts`,
`apps/document/src/document/commit-policy.ts`,
`apps/document/src/hocuspocus/auto-commit.extension.ts`.

### F. AI assistant and editor workflows

**Main point:** AI is connected to authorized workspace content and the collaborative editor.

**Suggested visible content**

- Ask the workspace assistant to find and summarize committed notes.
- Attach workspace-note references to a conversation.
- Generate or edit content from the note editor.
- Ask chat to open one existing note for editing beside the conversation.
- Review proposed changes with **Accept / Discard**, then **Commit** when appropriate.

**Speaking emphasis**

AI is no longer only a future direction from the previous presentation.
The implementation includes both backend orchestration and browser UI.
One assistant task edits one existing target note; other notes may be references.
Do not imply autonomous multi-note editing, note creation, or publishing.

Accept applies suggestions to the collaborative document. It does not itself create
a committed revision; automatic commits depend on the plan/settings.

**Evidence:** `6edb5872` (November 9),
`apps/ai/`,
`apps/web/app/(workspace)/workspace/[workspaceId]/assistant/page.tsx`,
`packages/ui/src/components/assistant-view.tsx`,
`packages/ui/src/components/assistant-note-editor.tsx`.

### G. AI architecture, access control, and usage

**Main point:** Notopia controls access and editing; the model is not trusted to decide permissions.

**Suggested visible content**

- AI service connects an OpenAI-compatible model to authorized note tools.
- Server tools recheck workspace access and exclude unavailable or trashed notes.
- Browser-side editing waits for an authorized, synchronized document session.
- Suggestions use a fork-based review flow instead of overwriting the live document.
- Redis tracks workspace credits, duplicate requests, throttling, and continuations.

**Speaking emphasis**

Distinguish indexed reads from live editing: search tools read committed content;
editing uses the opened note's synchronized editor state.

One started generation/task consumes one Notopia credit, including its tool
continuations—not one credit per token or tool call. Monthly usage resets on the
UTC calendar month, independently of Stripe renewal. Model-provider charges are separate.

The implementation bounds duration and model steps, and continuation tokens are
one-shot. These are meaningful controls, not proof of complete AI security or accuracy.
Real-provider quality and concurrent editing still require demo/runtime validation.

**Evidence:** `apps/ai/src/ai/ai.service.ts`,
`apps/ai/src/ai/tools/`, `apps/ai/src/usage/`,
`packages/ui/src/lib/assistant-session.ts`,
`packages/ui/src/lib/assistant-ai.ts`,
`notopia/docs/src/services/ai/index.md`.

### H. Kubernetes and GitOps preparation

**Main point:** Deployment artifacts have progressed substantially, but live deployment remains deferred.

**Suggested visible content**

- Shared Helm library, application service charts, and an authenticated edge chart.
- Explicit migration/seed jobs and improved health/readiness checks.
- Flux configuration for application and infrastructure releases.
- CI chart validation and service/chart release automation.
- Homelab rollout and security validation remain pending.

**Speaking emphasis**

Local development uses Traefik; the Kubernetes preparation includes Istio-based
edge/policy resources. Do not conflate local routing with a verified live service mesh.

Current homelab guidance states that HelmReleases remain suspended. Files named
`*.secret.sops.yaml` are **plaintext review drafts**, not proof of encrypted
production secrets. Do not claim secure secrets provisioning is complete.

Keep Document at one replica: shared Kafka consumer groups do not broadcast access
revocation/deletion events to every pod. Redis document synchronization alone does
not resolve this limitation.

**Evidence:** `72beeadf` (November 7), `3af652e4` (November 8),
`8c90e9bb` (November 21), `6e9f301f` (November 24),
`deploy/k8s/charts/`, `deploy/k8s/clusters/homelab/AGENTS.md`,
`notopia/docs/src/developer/limitations/kubernetes-deployment.md`,
`notopia/docs/src/developer/limitations/document-replica-events.md`.

### I. Supporting engineering improvements

**Main point:** Integration work also improves maintainability and failure recovery.

**Suggested visible content**

- Shared typed errors, retry fallbacks, and page/component error boundaries.
- Navigation context reduces framework coupling in shared UI components.
- Contract-first APIs upgraded to OpenAPI 3.1.2; creation inputs separated from response schemas.
- Unified REST/gRPC documentation and pull-request documentation previews.
- Environment-specific tool locks, type-aware linting, and cached web typechecking.

**Speaking emphasis**

Choose two or three examples rather than listing every tool.
OpenAPI 3.1.2 was introduced on October 18; the November 22 request-schema correction
was a separate change, not another OpenAPI upgrade.

Unified API reference work landed November 28, after the existing November report.
CI/release improvements are implemented, but no fresh build-speed benchmark was
collected for this review.

**Evidence:** `9f7a0bbc`, `4b241094`, `234f7efa`, `251bab99`,
`711a6384`, `891cecbe`, `50aea593`, `f203f840`.

### J. Validation and honest current status

**Suggested visible content**

| Area | What the evidence supports | Remaining gap |
| --- | --- | --- |
| Billing | Implemented backend; recorded Scalar + Stripe sandbox checks for catalog/free entitlements, Plus monthly purchase, immediate cancellation/refund, and Plus monthly → Pro lifetime | Full billing UI; duplicate checkout, permission boundaries, and webhook interruption/recovery UAT |
| AI | Backend, UI, authorization/usage logic, and test code are present | This review did not rerun tests or a real-model end-to-end demo |
| Document | Automatic commit/retention logic and persistence fixes are present | Multi-replica event delivery and race safety remain unresolved |
| Kubernetes | Charts, manifests, validation code, and release automation are present | Suspended releases, credential provisioning, encryption, and live-cluster verification |
| Publishing | Design and stubs | Not an implemented user workflow |

**Speaking emphasis**

The UAT results come from the November 24 report and its linked test record;
they were not reproduced here. Some other scenarios were partial, skipped, or deferred.
The current homelab instructions also record validation blockers, so do not claim
the full current suite passes.

The report identifies sensitive data in diagnostic logs and a token/session
follow-up. Do not claim remediation without checking it; never expose those logs
or credentials in screenshots.

### K. Next steps and conclusion

**Suggested visible content**

1. Complete billing UI integration and high-risk payment/permission/recovery tests.
2. Rehearse AI search → reviewed edit → Commit with a real provider and collaborators.
3. Resolve sensitive logging and verify affected token/session remediation.
4. Provision and encrypt deployment inputs, then verify routing, identity boundaries,
   migrations, persistence, and recovery before enabling releases.
5. Fix Document cross-replica event handling before scale-out.
6. Implement workspace publication and evaluate further editor/version-history improvements.

**Suggested closing statement**

> This term moves Notopia beyond its original collaborative-note foundation:
> billing now governs capabilities, AI assists authorized knowledge workflows,
> and cloud-native deployment artifacts are in place. The next milestone is
> end-to-end validation and deployment—not claiming production readiness early.

## 6. Demo and screenshot capture checklist

Capture these later; no images are needed during content approval.
Use a consistent demo workspace and redact emails, tokens, cookies, keys,
payment identifiers, and private note content.

| Priority | Capture | What it should demonstrate |
| --- | --- | --- |
| Essential | Existing workspace/editor or graph overview | A quick reminder of the prior foundation; one old image may suffice if still accurate |
| Essential | Assistant conversation with visible note/tool context | Workspace-aware retrieval rather than a generic chatbot |
| Essential | Assistant with target note open and pending suggestions | Chat-to-editor workflow and Accept/Discard controls |
| Essential | Accepted result and separate Commit action | Review versus committed/indexed state |
| Essential | Scalar billing catalog/entitlements response | Implemented billing API, explicitly labeled local/sandbox |
| Essential | Stripe sandbox checkout or subscription/refund result | Recorded payment workflow, not live commercial payments |
| Optional | Editor's inline AI interaction | Second AI entry point |
| Optional | Plan limit or AI allowance error | User-facing explanation of backend enforcement |
| Optional | Retry/error fallback | Concrete UX reliability improvement |
| Optional | Unified API reference | Contract/documentation improvement |
| Optional | CI chart/release check from an actual run | Build-time deployment evidence, not live-cluster success |

**Do not prepare a “live homelab success” screenshot unless deployment really
happens and is verified before the presentation.**

### Demo sequence to rehearse later

1. Open a prepared workspace and an already committed note.
2. Ask the assistant to locate/summarize it.
3. Request a small edit to that same note.
4. Show suggestions; Accept or Discard.
5. If accepted, Commit and wait for asynchronous indexing before searching again.
6. Demonstrate billing separately through Scalar and Stripe sandbox.

Use a workspace with real test entitlements/AI allowance. Fake billing fixture
provider IDs are suitable for entitlement checks, not genuine Stripe checkout/refund tests.
Do not make successful external-model access or instant search indexing an
unrehearsed assumption.

## 7. Claims to avoid

| Avoid | Prefer |
| --- | --- |
| “October 2 was definitely the term start” | “Changes reviewed from October 2 onward” |
| “AI and subscriptions are still just future work” | “Implemented, with the following validation gaps” |
| “Complete SaaS / production ready” | “Expanded university project with sandbox billing and deployment preparation” |
| “Billing is fully tested” | “Selected API-based Stripe sandbox scenarios have recorded results” |
| “Exactly-once payments/events” | “Outbox, idempotency, deduplication, and reconciliation reduce failure risk” |
| “AI always reads the latest document” | “Indexed tools read committed content; editing uses the live target editor” |
| “Accept means saved/indexed” | “Accept applies suggestions; Commit creates the revision used downstream” |
| “Hybrid/vector search is delivered” | “AI uses the existing committed-content Meilisearch integration” |
| “Kubernetes/Istio deployment completed” | “Charts and GitOps prepared; releases suspended and live checks pending” |
| “Secrets are encrypted because filenames contain SOPS” | “Current files are plaintext review drafts awaiting provisioning/encryption” |
| “Document scales horizontally safely” | “One replica until event-delivery and deletion races are resolved” |
| “Publishing is available” | “Publication remains design/stub work” |
| “Tests pass / performance improved by X%” | “Test code exists; report execution results or measurements only when obtained” |

## 8. Source guide for later slide creation

- Previous deck: [entry](se121-slide/slides.md),
  [progress](se121-slide/pages/dev-process.md),
  [achievements and future directions](se121-slide/pages/what-achived.md).
- Billing: [overview](notopia/docs/src/services/billing/index.md),
  [flows](notopia/docs/src/services/billing/flows.md).
- AI: [overview](notopia/docs/src/services/ai/index.md),
  [flows](notopia/docs/src/services/ai/flows.md).
- Document: [overview](notopia/docs/src/services/document/index.md),
  [flows](notopia/docs/src/services/document/flows.md).
- Recorded validation: [November summary](notopia/docs/src/reports/2026-11-24.md),
  [detailed report](notopia/docs/src/reports/2026-11-24-detail.md).
- Deployment truth: [homelab guidance](notopia/deploy/k8s/clusters/homelab/AGENTS.md),
  [operator runbook](notopia/deploy/k8s/clusters/homelab/README.md),
  [deployment limitations](notopia/docs/src/developer/limitations/kubernetes-deployment.md),
  [Document replica limitations](notopia/docs/src/developer/limitations/document-replica-events.md).

Before creating the deck, confirm the course/audience, presentation duration,
preferred language, and whether any runtime/deployment status has changed.
The old deck has English visible text and Vietnamese speaking notes; this brief
uses English for content review without committing to the final presentation language.
