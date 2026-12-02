# Notopia — Đồ án 2 presentation content

- **Course:** Đồ án 2 · SE122.R11.
- **Audience:** cô Yến; project progress, implementation choices, and learning outcomes.
- **Scope:** October–November 2026 development, with deployment status updated from the review.
- **Format:** English slide text; brief Vietnamese speaker notes in Markdown comments.
- **Length:** 24 slides · approximately 20–25 minutes.
- **Status:** content draft only. `slides.md`, `pages/`, and the exported deck are unchanged.
- **Inputs:** [review](review-content.md), [email thread](email.md), SE121 deck, and source references below.

## Presentation direction

- Continue the SE121 presentation; do not pitch a new commercial product.
- Introduce Notopia as a student project for organizing study and project notes.
- Recap existing features briefly; focus on what the team implemented and learned.
- Keep useful technical terms: entitlements, streaming, transactional outbox, Helm, GitOps.
- Use screenshots for features and dashboards; a compact gallery for the technology recap.
- No broad claims about productivity, user adoption, production readiness, or solved user pain.
- Remove the standalone everyday-UX/error-handling slide.
- Finish with “Thank You”, not a questions slide.

**Notes convention:** each slide's `<!-- ... -->` block is intended to become its
presenter notes when transferred to the deck. Keep bullets short; do not display
them on screen. Visual instructions are capture suggestions, not existing images.

## Slide 01 — Notopia

### On-screen content

**Đồ án 2 · SE122.R11**

Collaborative note-taking · Development progress

Trần Nguyễn Thái Bình · 23520161  
Nguyễn Thái Gia Nguyễn · 23521049

Supervisor: Trần Thị Hồng Yến

<!--
- Giới thiệu ngắn nhóm, đề tài.
- Tiếp nối Notopia từ SE121.
- Trọng tâm kỳ này: Billing, AI, triển khai và giám sát.
-->

## Slide 02 — Presentation Overview

### On-screen content

1. SE121 recap and Đồ án 2 objectives
2. Billing, subscriptions, and entitlement enforcement
3. AI assistant and document lifecycle
4. Kubernetes deployment and observability
5. Current status and next steps

<!--
- Nhắc nền tảng cũ, không trình bày lại toàn bộ.
- Tính năng đi kèm cách triển khai và kết quả kiểm thử.
-->

## Slide 03 — Continuing from SE121

### On-screen content

**Notopia: a collaborative note-taking project**

- Workspaces, folders, and rich-text notes
- Real-time collaborative editing
- Links, tags, search, and note graphs
- Workspace roles and permissions

Example use: organizing course notes and sharing project documentation.

### Visual / capture later

One workspace screenshot showing the note tree and collaborative editor.
Reuse a relevant SE121 screenshot if it still matches the application.

<!--
- SE121: ghi chú, tổ chức nội dung, cộng tác.
- Ví dụ: tài liệu môn học, ghi chú họp nhóm, tài liệu đồ án.
- Không khẳng định đã có nhiều người dùng hoặc đo hiệu quả.
-->

## Slide 04 — Đồ án 2 Objectives

### On-screen content

**Extend the existing project**

- Introduce workspace subscriptions and plan-based limits
- Integrate AI with notes, permissions, and usage control
- Improve revision retention and collaboration persistence
- Deploy a development environment with operational visibility

**Learning focus:** cross-service rules, external integrations, and deployment.

<!--
- Mục tiêu học tập và hoàn thiện đồ án.
- Billing không chỉ là màn hình giá; cần enforce ở các service.
- AI cần quyền truy cập, quota và xác nhận thay đổi.
- Triển khai development ≠ sẵn sàng production.
-->

## Slide 05 — Technology Recap

### On-screen content

| Area | Main technologies |
| --- | --- |
| Web client | Next.js, React, shadcn/ui |
| Collaborative editor | BlockNote, Yjs, Hocuspocus |
| Services and contracts | Go, NestJS, REST/OpenAPI, gRPC |
| Data and events | PostgreSQL, Meilisearch, Kafka/Redpanda, Redis/Valkey |
| New integrations and operations | Stripe sandbox, AI SDK, Helm, Flux, OpenTelemetry, Grafana |

### Visual / capture later

Reuse the SE121-style technology gallery (`components/TechstackGallery.vue`)
for a brief recap. Show only selected technologies; no dependency-version tour.
Stripe, AI SDK, Helm, and Flux may need separate labels in the eventual deck.

<!--
- Nhắc ngắn vai trò từng nhóm công nghệ.
- Giữ nền tảng SE121; bổ sung Billing, AI và vận hành.
- Không đi lại toàn bộ nội dung thư viện kỳ trước.
-->

## Slide 06 — Progress Through the Reporting Period

### On-screen content

| Report | Main progress |
| --- | --- |
| October 4 | Frontend refactor, inline AI and chat UI preparation |
| October 25 | Billing service, subscription enforcement, revision sweeper |
| November 3 | AI service integration, streaming, tools, and usage control |
| November 24 | Billing reliability, selected sandbox UAT, Helm and homelab preparation |
| Current update | Development environment deployed; monitoring dashboards available |

### Visual / capture later

A simple timeline; avoid screenshots of private email.

<!--
- Mốc theo email báo cáo, không phải ngày merge từng commit.
- Góp ý cô: streaming, quota, API key phía server, rate limit, container/Helm.
- Báo cáo 24/11 chưa triển khai; review hiện tại cập nhật đã có development.
- Phần AI đã báo cáo trước: tóm tắt tích hợp, không kể như mới hoàn thành sau 24/11.
-->

## Slide 07 — Workspace Billing

### On-screen content

**A subscription belongs to a workspace**

- Free, Plus, and Pro tiers
- Workspace owners manage billing; the payer must be an owner
- Stripe-hosted Checkout and Customer Portal
- Billing service owns subscriptions, prices, and entitlements

**Flow:** Workspace owner → Billing API → Stripe → Webhook → Subscription state

**Payment integration: sandbox only**

### Visual / capture later

A short flow diagram; optionally add a Stripe sandbox Checkout capture.

<!--
- Một workspace có một payer; owner quản lý billing.
- Stripe test mode, không nhận thanh toán thương mại thật.
- Checkout/Portal do Stripe host ≠ đã hoàn tất UI billing trong app.
-->

## Slide 08 — Plan Features and Limits

### On-screen content

**Default catalog — configurable by administrators**

| Capability / limit | Free | Plus | Pro |
| --- | --- | --- | --- |
| Workspace members | 3 | 10 | Unlimited |
| Workspace graph | No | Yes | Yes |
| Note graph depth | 5 | Unlimited | Unlimited |
| Automatic revision commits | No | ≥ 5 min interval | ≥ 1 min interval |
| Revision retention | 7 days | 30 days | Unlimited |
| Trash retention | 7 days | 30 days | 90 days |
| AI credits / calendar month | 0 | 200 | 2,000 |

Latest revision is retained even when older revisions expire.

<!--
- Theo billing design §3 và DefaultPlans trong source.
- Giá trị mặc định, không phải số cố định trên frontend.
- Auto-commit: khoảng cách tối thiểu, không đảm bảo đúng mỗi 5/1 phút.
- Catalog có published_notes nhưng publish chưa triển khai; không quảng bá.
-->

## Slide 09 — Subscription Options

### On-screen content

**Default sandbox prices · VND**

| Plan | Monthly | Yearly | Lifetime |
| --- | --- | --- | --- |
| Free | 0 | — | — |
| Plus | 49,000 | 470,400 | — |
| Pro | 99,000 | 950,400 | 2,490,000* |

- Yearly defaults are approximately 20% below twelve monthly payments
- Prices are administrator-configurable
- Existing recurring subscriptions retain their price when catalog prices change

*Lifetime amount is a design placeholder, not a commercial offer.*

<!--
- Giá theo spec và seed; không coi là giá đang bán.
- Tháng/năm: recurring subscription; lifetime: thanh toán một lần.
- Giá trên môi trường development cần đối chiếu catalog trước demo.
-->

## Slide 10 — Entitlement Enforcement Across Services

### On-screen content

**Authorization and subscription capabilities are separate checks**

| Service | Examples of enforced rules |
| --- | --- |
| Note | Member growth, workspace graph, note graph depth, trash retention |
| Document | Auto-commit interval and revision retention |
| AI | Workspace AI allowance and monthly credits |

- Billing resolves the plan's features and limits
- Services query Billing through gRPC
- Workspace permissions still apply to every protected operation

### Visual / capture later

Billing in the center, linked to Note, Document, and AI.

<!--
- Có quyền sửa note ≠ được dùng mọi tính năng trả phí.
- Kiểm tra entitlement qua gRPC, không cache tại service.
- Vượt member limit sau downgrade: chặn tăng thêm, vẫn cho giảm/quản lý.
- Không khẳng định Billing lỗi thì toàn bộ ứng dụng dừng.
-->

## Slide 11 — Making Billing State More Reliable

### On-screen content

- **Transactional outbox:** persist business changes and events in one DB transaction
- **Asynchronous actions:** provider cancellation and refunds follow internal events
- **Idempotency:** guard repeated provider requests and webhook processing
- **Reconciliation:** retry pending work and resynchronize provider state
- **Domain model:** explicit money, payment, subscription, and refund rules

**Goal:** handle retries and partial failures without relying on a single request.

<!--
- Cập nhật kỳ 24/11: outbox, immutable value objects, typed feature/limit.
- DB + outbox cùng transaction; Stripe vẫn là hệ thống bên ngoài.
- Không gọi đây là exactly-once hoặc transaction xuyên toàn hệ thống.
- Guard checkout trùng đã có code/test; UAT chưa hoàn tất.
-->

## Slide 12 — Payment Testing: Results and Gaps

### On-screen content

**Recorded manual tests · Scalar + Stripe sandbox**

| Recorded expected outcomes | Still incomplete |
| --- | --- |
| Catalog and Free entitlements | Duplicate checkout |
| Plus monthly purchase | Authorization scenarios |
| Immediate cancellation and refund | Interrupted webhook recovery |
| Plus monthly → Pro lifetime | Full recurring/yearly and plan-change coverage |

These are selected API-level results, not complete billing UI or production validation.

<!--
- Dựa báo cáo 24/11 và UAT đã ghi nhận; không phải vừa chạy lại.
- Không nói “thanh toán đã test đầy đủ”.
- Log nhạy cảm: cần xử lý, thu hồi session/token liên quan; chưa xác nhận đã xong.
- Không chụp log, token hoặc dữ liệu khách hàng để minh họa.
-->

## Slide 13 — AI Assistant Integrated with Notes

### On-screen content

**Workspace assistant**

- Search and read accessible notes
- Summarize selected course or project material
- Attach note references to a conversation
- Request changes to one existing target note per editing task

**Inline AI:** work with selected content inside the BlockNote editor.

**Integration:** AI SDK streaming + Note / Authorization / Billing + Meilisearch.

### Visual / capture later

Assistant with an attached note and visible tool activity; optional inline AI inset.

<!--
- UI đã báo cáo đầu tháng 10; backend tích hợp báo cáo đầu tháng 11.
- API key phía server, không đưa key vào browser.
- Search đọc nội dung đã Commit; không phải toàn bộ nội dung live chưa commit.
- Prompt ví dụ: “Tóm tắt ghi chú tuần 5 thành các ý ôn tập.”
-->

## Slide 14 — AI Changes Require Review

### On-screen content

**Request → Tool activity → Proposed edit → Accept / Discard**

- Editing uses the browser's authorized collaborative document
- **Accept:** merge the proposed change
- **Discard:** reject the proposal without restoring an old whole-document snapshot
- **Commit:** a separate revision action

Current scope: one existing target note per task, not autonomous workspace management.

### Visual / capture later

An AI edit proposal with Accept / Discard controls.

<!--
- Demo trên note mẫu: yêu cầu sửa một đoạn, kiểm tra rồi Accept/Discard.
- Không nói Discard hoàn tác mọi sửa đổi của cộng tác viên.
- Accept ≠ Commit; auto-commit phụ thuộc plan.
- Rehearse trước; không coi có source là demo đã chạy thành công.
-->

## Slide 15 — AI Quota and Guardrails

### On-screen content

- Verify workspace access and note permissions
- Apply plan allowance and UTC calendar-month credit limits
- Charge one credit per started generation/task, including its continuations
- Bound tool execution with request budgets and deadlines
- Apply throttling and concurrency controls

**Credits are task-level usage units, not provider tokens or Stripe billing cycles.**

<!--
- Liên hệ góp ý cô về kiểm soát chi phí và spam.
- Hiện thực dùng credit/task + budget; không gọi là quota token chính xác.
- Tool kiểm tra lại quyền; không tin workspace ID do model đưa.
- Provider cost khác credit; Free mặc định 0, Plus 200, Pro 2.000.
- Tiếp tục task không tính thành credit mới; lỗi trước khi bắt đầu có thể hoàn credit.
-->

## Slide 16 — Collaboration, Commit, and Retention

### On-screen content

**Live editing → Commit revision → Event → Search index / graph metadata**

- Real-time editing and persistence are separate from revision Commit
- Paid plans enable automatic revision commits
- Revision sweeper removes expired history while retaining the latest revision
- Collaboration fixes wait for queued saves and preserve peer modification state

**Uncommitted edits are not yet reflected in search; indexing is asynchronous.**

<!--
- Giải thích Commit vì liên quan search và AI, không chỉ thuật ngữ kỹ thuật.
- Sweeper tránh lịch sử tăng mãi khi auto-commit.
- Không nói chưa Commit thì nội dung live chưa được lưu.
- Document hiện giữ một replica: giới hạn phân phối business event, không phải Yjs.
-->

## Slide 17 — Kubernetes and GitOps

### On-screen content

- Shared Helm library and per-service charts
- Explicit migration and mandatory seed commands
- Readiness checks for service dependencies
- Flux-managed homelab configuration
- CI chart checks, release automation, and development releases

**Delivery path:** Source → CI / release → Images and charts → Flux → Kubernetes

### Visual / capture later

A compact deployment flow, not the full manifest tree.

<!--
- Tiếp nối góp ý cô về container, pnpm catalog, binary/migration và Helm.
- Migration, seed bắt buộc, fixtures demo là các bước khác nhau.
- Mô tả cấu trúc GitOps; không suy từ manifest ra mọi gate live đã được xác minh.
- Không dùng tên .sops.yaml làm bằng chứng secrets đã mã hóa.
-->

## Slide 18 — Development Environment

### On-screen content

**Deployed for development and project demonstration**

[notopia.kevinnitro.id.vn](https://notopia.kevinnitro.id.vn/)

- Homelab / Kubernetes development environment
- Integration and demonstration target for the project
- Monitoring through the Notopia Grafana folder

**Not a production deployment**

### Visual / capture later

Application running at the development URL; show no account credentials.
Optional QR code when the actual deck is updated.

<!--
- Trạng thái mới theo review: development đã triển khai.
- Email 24/11 là mốc lịch sử “đang chuẩn bị”, không phải trạng thái hiện tại.
- Không cam kết uptime, tải, bảo mật hoặc mọi luồng đã chạy end-to-end.
- Kiểm tra đăng nhập và kịch bản demo trước buổi báo cáo.
-->

## Slide 19 — Observability: Service Health

### On-screen content

**Notopia · Service Health**

- Kubernetes: available vs. desired replicas, container restarts
- Resources: CPU usage and memory working set
- HTTP / gRPC: observed request rate, error ratio, p95 duration
- Search worker: Kafka consumer span rate, error ratio, p95 duration

**Use:** identify a service with workload or request-processing problems.

### Visual / capture later

Service Health dashboard from the
[Notopia Grafana folder](https://grafana.kevinnitro.id.vn/dashboards/f/notopia/?orgId=1).
Select a relevant service and time range with actual traffic.

<!--
- Dashboard 1: workload, tài nguyên, server span và consumer span.
- Request metrics từ span; phụ thuộc instrumentation/sampling.
- Consumer span rate không phải số message/giây hoặc consumer lag.
- Không có dữ liệu ≠ không có lỗi; p95 không phải benchmark đã xác nhận.
-->

## Slide 20 — Observability: Logs & Traces

### On-screen content

**Notopia · Logs & Traces**

- Log events and error events per minute
- Application logs with service, severity, and text filters
- Recent traces and slow or failed traces
- Correlate logs and traces when a trace ID is available

**Use:** investigate a failure from service-level symptoms to a request's execution.

### Visual / capture later

Logs & Traces dashboard, with a safe example trace and matching log entries.
Redact authorization headers, tokens, request bodies, and private note content.

<!--
- Dashboard 2: Loki cho logs, Tempo cho traces.
- Web stdout và OTLP tách riêng để tránh cộng dữ liệu có thể trùng.
- Log có trace ID mới liên kết được; startup/stdout có thể không có.
- Chọn ví dụ đã làm sạch; không tạo lỗi trên dữ liệu thật để chụp.
-->

## Slide 21 — Supporting Engineering Work

### On-screen content

| Area | Selected improvements |
| --- | --- |
| API contracts | Separate creation request schemas from read-only response fields |
| Build and tooling | Environment-specific mise locks, updated code generation, type-aware lint |
| Telemetry | Align Go and Node OpenTelemetry dependencies |
| Documentation | Service-oriented docs, generated gRPC reference, pull-request previews |

**Learning outcome:** maintain consistency across services, contracts, and deployment.

<!--
- Chọn điểm tiêu biểu từ email, không đọc danh sách dependency.
- Schema request/response là sửa contract; không phải nâng OpenAPI 3.1.2.
- Công cụ và tài liệu hỗ trợ maintainability; không tự suy thành giảm lỗi định lượng.
-->

## Slide 22 — Current Status

### On-screen content

| Area | Status |
| --- | --- |
| Core collaboration | Existing SE121 foundation; persistence and retention improvements added |
| Billing | Service and enforcement implemented; selected sandbox API UAT recorded |
| AI | Assistant, inline integration, tools, review flow, and usage control implemented |
| Deployment | Development environment deployed; not production |
| Monitoring | Service Health and Logs & Traces dashboard definitions available |
| Remaining work | Broader UAT, billing UI completion, further AI tools, production hardening |

<!--
- Phân biệt: đã hiện thực / đã test một phần / trạng thái triển khai.
- Development deployed theo cập nhật người dùng; phiên soạn nội dung không test live.
- UI billing chưa được xác nhận hoàn thiện; không suy từ Stripe-hosted pages.
- Publish workspace vẫn là thiết kế; không liệt kê như tính năng đã có.
-->

## Slide 23 — Next Implementation Steps

### On-screen content

**Features**

1. Add a word counter to the note editor
2. Expand AI tools, including workspace-management actions
3. Require explicit user approval before AI applies workspace changes

**Completion and validation**

- Complete workspace billing UI and broader sandbox UAT
- Verify development deployment flows, upgrades, and recovery
- Address sensitive logging and continue security hardening

### Visual / capture later

A simple two-column list: feature work / validation work.

<!--
- Theo review: word counter và mở rộng AI tools là ưu tiên mới.
- Workspace tool: preview hành động → người dùng đồng ý → kiểm tra quyền → thực thi.
- Đây là kế hoạch, chưa có autonomous workspace management.
- UAT ưu tiên: checkout trùng, phân quyền, gián đoạn webhook.
- Nâng dependency/ESM/history demo: đánh giá riêng, không chiếm phần kế hoạch chính.
-->

## Slide 24 — Thank You

### On-screen content

**Thank You**

Notopia · Đồ án 2 · SE122.R11

Trần Nguyễn Thái Bình · Nguyễn Thái Gia Nguyễn

[Development environment](https://notopia.kevinnitro.id.vn/)

<!--
- Cảm ơn cô đã theo dõi và góp ý trong quá trình thực hiện.
- Dừng tại lời cảm ơn; không thêm slide Questions.
-->

## Presenter preparation — not additional slides

### Evidence and status boundaries

- **Current deployment:** review explicitly updates the status to development deployed.
  Do not reuse the November 24 “not yet deployed” sentence as the current status.
  No live application or cluster verification was performed while revising this file.
- **Local checkout:** `notopia/` remains at `aaf1d819`; its homelab guidance describes
  an older deferred/suspended state. Do not alter or deploy it as part of slide work.
- **Dashboards:** missing from that local snapshot; both definitions were inspected
  read-only on GitHub `main`. Capturing actual data still requires the user's Grafana session.
- **Secrets:** the November email mentions encrypted manifests, but the local snapshot
  contains plaintext review drafts. Avoid an encryption/readiness claim without current evidence.
- **Billing matrix/prices:** defaults from design §3, checked against local domain defaults
  and price seed. Deployed administrator-edited values may differ.
- **AI allowance:** the design's “future AI service” wording is historical; the service is
  now implemented. Current quota unit is credit/task, not a measured provider-token quota.
- **Publishing:** `published_notes` exists in the catalog, but publishing is not implemented.
  Exclude it from the implemented-feature matrix.
- **Verification:** historical sandbox results are selected manual API tests, not a fresh
  run, complete UI coverage, or proof of production readiness.
- **Demo:** rehearse assistant generation, Accept/Discard, Commit, and eventual search
  indexing on non-sensitive sample data.

### Capture checklist

1. Existing workspace, note tree, collaborative editor.
2. Optional Stripe sandbox Checkout; no customer/payment secrets.
3. Assistant with attached note and visible tool activity.
4. Proposed AI edit with Accept / Discard.
5. Optional inline AI selection.
6. Development environment at the supplied URL.
7. Service Health: a useful time window with observed traffic.
8. Logs & Traces: sanitized example with a trace ID if available.

### Sources

- [User review](review-content.md) and [teacher email thread](email.md)
- [SE121 entry](se121-slide/slides.md) and [technology recap](se121-slide/pages/technology.md)
- [Existing technology gallery](components/TechstackGallery.vue)
- [Billing design — plans, features, limits](notopia/docs/superpowers/specs/2026-10-11-billing-03-billing-service-design.md#3-plans-features-limits)
- [Implemented plan defaults](notopia/internal/billing/domain/plan.go)
- [Default sandbox prices](notopia/internal/billing/seed/seed.go)
- [Billing overview](notopia/docs/src/services/billing/index.md)
- [AI overview](notopia/docs/src/services/ai/index.md)
- [Document overview](notopia/docs/src/services/document/index.md)
- [November 24 report](notopia/docs/src/reports/2026-11-24.md)
- [November 24 detailed report](notopia/docs/src/reports/2026-11-24-detail.md)
- [Document replica limitation](notopia/docs/src/developer/limitations/document-replica-events.md)
- [Service Health dashboard source — GitHub main](https://github.com/notopia-uit/notopia/blob/main/deploy/k8s/clusters/homelab/grafana/dashboard/service-health.yaml)
- [Logs & Traces dashboard source — GitHub main](https://github.com/notopia-uit/notopia/blob/main/deploy/k8s/clusters/homelab/grafana/dashboard/logs-and-traces.yaml)
- [Development application](https://notopia.kevinnitro.id.vn/)
- [Notopia Grafana folder](https://grafana.kevinnitro.id.vn/dashboards/f/notopia/?orgId=1)
- [Earlier research brief](presentation-content.md) — historical evidence; use the review's updated deployment status.
