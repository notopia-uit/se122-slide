# Notopia — Đồ án 2 presentation content

- **Course:** Đồ án 2 · SE122.R11.
- **Audience:** cô Yến; project progress, implementation choices, and learning outcomes.
- **Scope:** October–November development plus the current subscription UI merge (`0fb540bf`, #443).
- **Format:** English slide text; brief Vietnamese speaker notes in Markdown comments.
- **Length:** 30 slides · approximately 25–30 minutes including selected short recordings.
- **Status:** implemented in `slides.md` and `pages/da2-*.md`, with supplied screenshots, six playable recordings, and PDF poster frames.
- **Inputs:** [review](review-content.md), [email thread](email.md), SE121 deck, and source references below.

## Presentation direction

- Continue the SE121 presentation; do not pitch a new commercial product.
- Introduce Notopia as a student project for organizing study and project notes.
- Recap existing features briefly; focus on what the team implemented and learned.
- Keep useful technical terms: entitlements, streaming, transactional outbox, Helm, GitOps.
- Use screenshots for features and dashboards; a compact gallery for the technology recap.
- Introduce new technologies before their implementation details: what they are, why used, and their role in Notopia.
- Use the recorded AI and subscription flows as demonstrations, not as proof of complete UAT.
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

1. SE121 recap, objectives, and new technologies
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
| New integrations and operations | Stripe sandbox, Vercel AI SDK, Helm, Flux, OpenTelemetry, Grafana |

### Visual / capture later

Reuse the SE121-style technology gallery (`components/TechstackGallery.vue`)
for a brief recap. Show only selected technologies; no dependency-version tour.
Introduce the new technologies on the following three slides before discussing implementation.

<!--
- Nhắc ngắn vai trò từng nhóm công nghệ.
- Giữ nền tảng SE121; bổ sung Billing, AI và vận hành.
- Không đi lại toàn bộ nội dung thư viện kỳ trước.
-->

## Slide 06 — New Technology: Vercel AI SDK

### On-screen content

**A TypeScript toolkit for building AI-powered applications**

| Concept | What it provides | Use in Notopia |
| --- | --- | --- |
| Provider interface | A common API for different model providers | Connect to an OpenAI-compatible model endpoint |
| Streaming | Deliver output incrementally | Show the assistant's response as it is generated |
| Tool calling | Let a model request application-defined actions | Search notes, read indexed content, request a note edit |
| Core and UI | Server generation APIs and client chat integration | NestJS AI service and React assistant |

**The SDK is not the AI model; Notopia still implements permissions, quotas, and review.**

### Visual / capture later

Simple diagram: React assistant ↔ NestJS + AI SDK ↔ Model provider.
Add a branch from the AI service to permission-checked note tools.

<!--
- Vercel AI SDK v6: bộ công cụ tích hợp, không phải model do nhóm tự huấn luyện.
- Streaming: nhận kết quả dần; tool calling: model đề nghị gọi chức năng do nhóm định nghĩa.
- Backend dùng streamText và provider OpenAI-compatible; frontend tích hợp chat.
- Dùng SDK của Vercel không có nghĩa ứng dụng đang host trên Vercel.
- BlockNote AI hỗ trợ thao tác editor; phân quyền, quota và review vẫn do ứng dụng kiểm soát.
-->

## Slide 07 — New Technology: Stripe Billing

### On-screen content

**Payment infrastructure integrated with workspace subscriptions**

| Building block | Responsibility |
| --- | --- |
| Checkout | Stripe-hosted purchase page |
| Customer Portal | Manage recurring subscriptions and payment details |
| Webhooks | Notify the backend about payment and subscription changes |
| Notopia Billing | Resolve workspace subscription state and plan entitlements |

**Notopia UI → Stripe payment flow → Backend confirmation → Updated workspace access**

**Project environment: Stripe sandbox · no live charges**

<!--
- Phân biệt UI trong Notopia với trang Checkout/Portal do Stripe host.
- Webhook là thông báo server-to-server; trang redirect thành công không đủ xác nhận đã thanh toán.
- Entitlement là quyền lợi theo gói do Billing của Notopia quản lý, không phải thay thế role.
- Đây là tích hợp học tập trong sandbox, không phải sản phẩm đang thu tiền thật.
-->

## Slide 08 — New Technologies: Delivery and Observability

### On-screen content

| Technology | Basic role | Use in this project |
| --- | --- | --- |
| Kubernetes | Run and manage container workloads | Homelab development environment |
| Helm | Package parameterized Kubernetes resources | Shared library and service charts |
| Flux / GitOps | Reconcile declared configuration from sources such as Git | Version-controlled deployment configuration |
| OpenTelemetry | Instrument and export telemetry | Go and Node service signals |
| Grafana stack | Query and visualize operational signals | Prometheus metrics, Loki logs, Tempo traces |

**Deployment describes how the system runs; observability helps explain what it is doing.**

<!--
- Giới thiệu vai trò, chưa đi vào YAML hoặc danh sách dependency.
- GitOps: lưu trạng thái mong muốn trong Git; controller đối chiếu và áp dụng cấu hình.
- Grafana hiển thị; Prometheus/Loki/Tempo đảm nhận dữ liệu metrics/logs/traces.
- Phần sau minh họa bằng môi trường development và hai dashboard thực tế.
-->

## Slide 09 — Progress Through the Reporting Period

### On-screen content

| Report | Main progress |
| --- | --- |
| October 4 | Frontend refactor, inline AI and chat UI preparation |
| October 25 | Billing service, subscription enforcement, revision sweeper |
| November 3 | AI service integration, streaming, tools, and usage control |
| November 24 | Billing reliability, selected sandbox UAT, Helm and homelab preparation |
| Current update | Development deployed; dashboards available; subscription UI merged and demo flows recorded |

### Visual / capture later

A simple timeline; avoid screenshots of private email.

<!--
- Mốc theo email báo cáo, không phải ngày merge từng commit.
- Góp ý cô: streaming, quota, API key phía server, rate limit, container/Helm.
- Báo cáo 24/11 chưa triển khai; review hiện tại cập nhật đã có development.
- Phần AI đã báo cáo trước: tóm tắt tích hợp, không kể như mới hoàn thành sau 24/11.
- Merge #443 bổ sung UI subscription; các video mới là minh họa tính năng.
-->

## Slide 10 — Workspace Plans & Billing

### On-screen content

**A subscription belongs to a workspace**

- Free, Plus, and Pro tiers
- Workspace owners manage billing; the payer must be an owner
- In-app plan comparison, subscription status, and payment responsibility
- Stripe-hosted Checkout and Customer Portal
- Billing service owns subscriptions, prices, and entitlements

**Flow:** Workspace owner → Billing API → Stripe → Webhook → Subscription state

**Payment integration: sandbox only**

### Visual / capture later

Use a cropped Plans & Billing screenshot.
The existing `assets/plan-comparison.jpeg` is a candidate; check it against the current catalog before use.

<!--
- Một workspace có một payer; owner quản lý billing.
- Stripe test mode, không nhận thanh toán thương mại thật.
- Merge #443 đã có UI trong app, không còn chỉ có API và trang Stripe.
- Member xem/so sánh plan; owner mới thực hiện thay đổi và xem thông tin billing riêng.
- UI có Become payer khi owner khác cần nhận trách nhiệm thanh toán.
-->

## Slide 11 — Demo: Manage a Workspace Subscription

### On-screen content

**View the active plan → Manage billing → Stripe Customer Portal → Return to Notopia**

- View the workspace's active Pro subscription
- Open Manage billing in Stripe sandbox
- Inspect the Customer Portal and return to the workspace
- New purchases use Checkout; existing recurring changes use the portal

**Workspace billing in Notopia, payment management in Stripe.**

### Recorded demonstration

**ShowManageSubscription** — the supplied clip demonstrates billing management, not an upgrade or new Checkout purchase.

<!--
- Video bắt đầu từ Pro đang active, mở Manage billing rồi quay lại app.
- Không gọi clip này là bằng chứng đã demo upgrade hoặc Checkout.
- Free → paid dùng Checkout; đổi recurring đang có thường chuyển qua Portal.
-->

## Slide 12 — Demo: Cancel a Subscription

### On-screen content

**Preview refund → Review the impact → Confirm cancellation → Refresh billing**

- **Cancel now:** paid access ends immediately for the workspace
- Show an estimated refund before confirmation
- Recalculate the final amount when the user confirms
- Request any eligible refund asynchronously
- **End-of-period cancellation:** use Manage billing / Stripe Customer Portal

**Cancellation confirmed ≠ refund already settled.**

### Recorded demonstration

**CancelSubscription** — the supplied clip shows Cancel now, the refund estimate, and the workspace returning to Free. It does not prove the refund has settled.

<!--
- Hai kiểu hủy khác nhau: Cancel now trong app và hủy cuối kỳ qua Portal.
- Cancel now tác động paid access của mọi người trong workspace, không xóa workspace/note.
- Refund là ước tính trước xác nhận; xử lý hoàn tiền bất đồng bộ.
- Không gọi video hủy cuối kỳ là bằng chứng đã kiểm thử hủy ngay hoặc ngược lại.
-->

## Slide 13 — Plan Features and Limits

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

## Slide 14 — Subscription Options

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

## Slide 15 — Entitlement Enforcement Across Services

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
- The UI explains plan restrictions and offers a plan comparison / upgrade entry point

### Visual / capture later

Billing in the center, linked to Note, Document, and AI.

<!--
- Có quyền sửa note ≠ được dùng mọi tính năng trả phí.
- Kiểm tra entitlement qua gRPC, không cache tại service.
- Vượt member limit sau downgrade: chặn tăng thêm, vẫn cho giảm/quản lý.
- Không khẳng định Billing lỗi thì toàn bộ ứng dụng dừng.
- Graph, members, revisions, trash và AI có thông tin/notice theo plan; backend vẫn enforce.
- Catalog/UI hiện có nhãn published notes nhưng publish chưa hiện thực; không đưa vào tính năng đã làm.
-->

## Slide 16 — Making Billing State More Reliable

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

## Slide 17 — Billing Validation: Evidence and Gaps

### On-screen content

**Recorded manual tests · Scalar + Stripe sandbox**

| Recorded expected outcomes | Still incomplete |
| --- | --- |
| Catalog and Free entitlements | Duplicate checkout |
| Plus monthly purchase | Authorization scenarios |
| Immediate cancellation and refund | Interrupted webhook recovery |
| Plus monthly → Pro lifetime | Full recurring/yearly and plan-change coverage |

**Current UI demonstrations:** subscription management and immediate cancellation recordings.

Selected API results and recorded UI paths are different evidence; neither establishes complete billing coverage.

<!--
- Dựa báo cáo 24/11 và UAT đã ghi nhận; không phải vừa chạy lại.
- Không nói “thanh toán đã test đầy đủ”.
- UI đã merge và có video theo cập nhật người dùng; chưa xem file hoặc chạy lại luồng.
- Cần kiểm tra thêm pending confirmation, checkout bị hủy, member không có quyền, Portal và lỗi thanh toán.
- Log nhạy cảm: cần xử lý, thu hồi session/token liên quan; chưa xác nhận đã xong.
- Không chụp log, token hoặc dữ liệu khách hàng để minh họa.
-->

## Slide 18 — Demo: Find and Attach Notes

### On-screen content

**Two ways to provide note context**

| Flow | User action | Assistant behavior |
| --- | --- | --- |
| FindNote | Ask the assistant to find a note by topic | Search accessible notes in the current workspace |
| AttachNote | Select a workspace note in the composer | Include an explicit note reference with the request |

- Read indexed, committed content to answer or summarize
- Keep tool activity visible alongside the streamed response
- Attachments reference workspace notes; they are not arbitrary file uploads

**Integration:** Vercel AI SDK + Note / Authorization / Billing + Meilisearch.

### Recorded demonstrations

**FindNote** — request → search tool activity → relevant note result.
**AttachNote** — select note → visible reference → contextual request and response.
Use two short excerpts rather than replaying the same conversation twice.

<!--
- UI đã báo cáo đầu tháng 10; backend tích hợp báo cáo đầu tháng 11.
- API key phía server, không đưa key vào browser.
- Search đọc nội dung đã Commit; không phải toàn bộ nội dung live chưa commit.
- Prompt ví dụ: “Tóm tắt ghi chú tuần 5 thành các ý ôn tập.”
- FindNote là model gọi search tool; AttachNote là người dùng chỉ định note tham chiếu.
- Chỉ đính kèm note không chứng minh đã đọc toàn bộ nội dung live; có thể cần tool đọc bản indexed.
-->

## Slide 19 — Demo: Review an AI Note Edit

### On-screen content

**Request → Tool activity → Proposed edit → Accept / Discard**

- Editing uses the browser's authorized collaborative document
- **Accept:** merge the proposed change
- **Discard:** reject the proposal without restoring an old whole-document snapshot
- **Commit:** a separate revision action

Current scope: one existing target note per task, not autonomous workspace management.

### Recorded demonstration

**AIEditFile** — show the existing target note, requested edit, proposal, and the review action recorded.
If the clip shows only Accept, explain Discard without claiming it was demonstrated.

<!--
- Demo trên note mẫu: yêu cầu sửa một đoạn, kiểm tra rồi Accept/Discard.
- Không nói Discard hoàn tác mọi sửa đổi của cộng tác viên.
- Accept ≠ Commit; auto-commit phụ thuộc plan.
- AIEditFile là tên video/demo, không phải quyền sửa file tùy ý trên server.
- Video đã quay theo cập nhật; kiểm tra nội dung và cắt đoạn phù hợp trước khi đưa vào deck.
-->

## Slide 20 — Demo: Inline AI in the Editor

### On-screen content

**Open an inline AI prompt → Request text → Watch generation → Review before Commit**

- Work directly with selected content in the BlockNote editor
- Use the available inline action for the writing task
- Keep the user in control of the proposed change
- Apply the same workspace access and AI usage controls

**Inline editing complements the workspace assistant; it is not a separate unrestricted AI service.**

### Recorded demonstration

**AIInlineEdit** — show the selection, actual action label, generated suggestion, and recorded review outcome.
Use the action visible in the clip rather than promising unverified commands.

<!--
- Khác assistant: thao tác ngay trong ngữ cảnh editor.
- BlockNote AI cung cấp tích hợp editor; backend AI dùng SDK và kiểm tra quota/quyền.
- Dùng đúng tên lệnh trong video, không tự thêm translate/rewrite nếu chưa thấy.
- Kết quả apply vẫn khác revision Commit và cập nhật search.
-->

## Slide 21 — AI Quota and Guardrails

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

## Slide 22 — Collaboration, Commit, and Retention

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

## Slide 23 — Kubernetes and GitOps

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

## Slide 24 — Development Environment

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

## Slide 25 — Observability: Service Health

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

## Slide 26 — Observability: Logs & Traces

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

## Slide 27 — Supporting Engineering Work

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

## Slide 28 — Current Status

### On-screen content

| Area | Status |
| --- | --- |
| Core collaboration | Existing SE121 foundation; persistence and retention improvements added |
| Billing | Service, enforcement, and in-app subscription UI implemented; Upgrade / Cancel recordings reported |
| AI | Assistant, inline editing, tools, review, and usage control implemented; four feature recordings reported |
| Deployment | Development environment deployed; not production |
| Monitoring | Service Health and Logs & Traces dashboard definitions available |
| Remaining work | Broader UI / API UAT, further AI tools, deployment verification, production hardening |

<!--
- Phân biệt: đã hiện thực / đã test một phần / trạng thái triển khai.
- Development deployed theo cập nhật người dùng; phiên soạn nội dung không test live.
- UI billing đã merge #443; còn cần kiểm thử rộng, không đồng nghĩa mọi nhánh đều đúng.
- Video theo thông tin người dùng; chưa có file trong workspace để kiểm tra trực tiếp.
- Publish workspace vẫn là thiết kế; không liệt kê như tính năng đã có.
-->

## Slide 29 — Next Implementation Steps

### On-screen content

**Features**

1. Add a word counter to the note editor
2. Expand AI tools, including workspace-management actions
3. Require explicit user approval before AI applies workspace changes

**Completion and validation**

- Validate the merged billing UI: owner/member access, pending payments, cancellation, Portal changes, and retries
- Broaden sandbox UAT: duplicate checkout, yearly/recurring changes, and interrupted webhook recovery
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

## Slide 30 — Thank You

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
- **Local checkout:** inspected `0fb540bf` (`feat: add subscription, billing-related UI`, #443).
  Source inspection establishes implementation, not live correctness. Do not change or deploy it for slide work.
- **Dashboards:** both definitions exist locally. The supplied screenshots show Service Health workload/resource panels and one document/PostgreSQL trace in Tempo Explore, not the complete Logs & Traces dashboard.
- **Deployment guidance:** local homelab AGENTS still describes suspended releases and
  plaintext secret drafts; that is not a live-cluster status check. Keep the user's
  development-deployed update, but make no encryption or production-readiness claim.
- **Subscription UI:** inspected billing route, catalog comparison, owner/member behavior,
  checkout confirmation, payer controls, immediate cancellation/refund preview, and plan notices.
  Existing recurring changes route to Portal; immediate cancellation is distinct from period-end cancellation.
- **Recorded media:** six supplied clips have been inspected and integrated as derived files in `public/demos/`, with poster frames. They demonstrate AI editing, note attachment, note search, inline generation, billing management, and immediate cancellation—not full regression coverage.
- **Billing matrix/prices:** defaults from design §3, checked against local domain defaults
  and price seed. Deployed administrator-edited values may differ.
- **AI allowance:** the design's “future AI service” wording is historical; the service is
  now implemented. Current quota unit is credit/task, not a measured provider-token quota.
- **Publishing:** `published_notes` exists in the catalog and the merged UI displays its allowance,
  but publishing is not implemented. Exclude it from the feature matrix and crop or explicitly
  qualify that row if a captured comparison screen shows it.
- **Verification:** historical sandbox results are selected manual API tests, not a fresh
  run or proof of production readiness. New UI recordings supplement, not replace, that history.
- **Demo:** rehearse assistant generation, Accept/Discard, Commit, and eventual search
  indexing on non-sensitive sample data.

### Capture checklist

1. Existing workspace, note tree, collaborative editor.
2. Plans & Billing still extracted from ShowManageSubscription; billing management and CancelSubscription excerpts.
3. FindNote and AttachNote excerpts with visible tool activity and note references.
4. AIEditFile excerpt showing the proposal and recorded review action.
5. InlineEdit excerpt with a prompt and generated content; initial five seconds of recording setup removed.
6. Development environment at the supplied URL.
7. Service Health: a useful time window with observed traffic.
8. Logs & Traces: sanitized example with a trace ID if available.

See [media placement and recording checklist](media-capture-plan.md) for the current 30-slide mapping.
The concise [screenshot checklist](screenshot-checklist.md) lists final filenames and insertion examples.

### Sources

- [User review](review-content.md) and [teacher email thread](email.md)
- [SE121 entry](se121-slide/slides.md) and [technology recap](se121-slide/pages/technology.md)
- [Existing technology gallery](components/TechstackGallery.vue)
- [Billing design — plans, features, limits](notopia/docs/superpowers/specs/2026-10-11-billing-03-billing-service-design.md#3-plans-features-limits)
- [Implemented plan defaults](notopia/internal/billing/domain/plan.go)
- [Default sandbox prices](notopia/internal/billing/seed/seed.go)
- [Billing overview](notopia/docs/src/services/billing/index.md)
- [Subscription UI merge #443](https://github.com/notopia-uit/notopia/pull/443)
- [Plans & Billing implementation](notopia/packages/ui/src/components/billing/billing-settings.tsx)
- [Plan comparison](notopia/packages/ui/src/components/billing/plan-comparison.tsx)
- [Backend-confirmed checkout return](notopia/packages/ui/src/components/billing/checkout-return.tsx)
- [Immediate cancellation and refund preview](notopia/packages/ui/src/components/billing/cancel-subscription-dialog.tsx)
- [Billing queries and owner actions](notopia/packages/ui/src/hooks/use-workspace-billing.ts)
- [Plan restriction notices](notopia/packages/ui/src/components/billing/plan-access-notice.tsx)
- [AI overview](notopia/docs/src/services/ai/index.md)
- [AI service / model integration](notopia/apps/ai/src/ai/ai.service.ts)
- [Permission-checked note tools](notopia/apps/ai/src/ai/tools/custom-tools.ts)
- [Assistant attachments and UI](notopia/packages/ui/src/components/assistant-view.tsx)
- [AI SDK v6 overview](https://ai-sdk.dev/v6/docs/getting-started/navigating-the-library)
- [AI SDK v6 tool calling](https://ai-sdk.dev/v6/docs/ai-sdk-core/tools-and-tool-calling)
- [Stripe Customer Portal](https://docs.stripe.com/customer-management)
- [Flux reconciliation concepts](https://fluxcd.io/flux/concepts/)
- [Document overview](notopia/docs/src/services/document/index.md)
- [November 24 report](notopia/docs/src/reports/2026-11-24.md)
- [November 24 detailed report](notopia/docs/src/reports/2026-11-24-detail.md)
- [Document replica limitation](notopia/docs/src/developer/limitations/document-replica-events.md)
- [Service Health dashboard source](notopia/deploy/k8s/clusters/homelab/grafana/dashboard/service-health.yaml)
- [Logs & Traces dashboard source](notopia/deploy/k8s/clusters/homelab/grafana/dashboard/logs-and-traces.yaml)
- [Development application](https://notopia.kevinnitro.id.vn/)
- [Notopia Grafana folder](https://grafana.kevinnitro.id.vn/dashboards/f/notopia/?orgId=1)
- [Earlier research brief](presentation-content.md) — historical evidence; use the review's updated deployment status.
