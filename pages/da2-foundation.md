<div class="eyebrow">FOUNDATION · SE121</div>

# Continuing from SE121

<div class="split">
<div>

**A collaborative note-taking project**

- Workspaces, folders, and rich-text notes
- Real-time collaborative editing
- Links, tags, search, and note graphs
- Workspace roles and permissions

<div class="source-note">Example: course notes and shared project documentation.</div>
</div>
<CaptureFrame label="Workspace & collaborative editor · SE121" src="/ui-note-page.png" />
</div>

<!--
- SE121: ghi chú, tổ chức nội dung, cộng tác.
- Ví dụ: tài liệu môn học, ghi chú họp nhóm, tài liệu đồ án.
- Không khẳng định đã có nhiều người dùng hoặc đo hiệu quả.
-->

---

<div class="eyebrow">OBJECTIVES · ĐỒ ÁN 2</div>

# Extend the Existing Project

<div class="card-grid">
  <div class="content-card"><span class="card-index">01 · SUBSCRIPTIONS</span><h3>Workspace plans</h3><p>Subscriptions, plan-based limits, and an in-app billing flow.</p></div>
  <div class="content-card"><span class="card-index">02 · AI INTEGRATION</span><h3>AI with application context</h3><p>Notes, permissions, usage control, and reviewed changes.</p></div>
  <div class="content-card"><span class="card-index">03 · DOCUMENT LIFECYCLE</span><h3>Persistence & revisions</h3><p>Collaboration fixes, revision commits, and history retention.</p></div>
  <div class="content-card"><span class="card-index">04 · OPERATIONS</span><h3>Development deployment</h3><p>A Kubernetes environment with operational visibility.</p></div>
</div>

<div class="takeaway">Learning focus: cross-service rules, external integrations, and deployment.</div>

<!--
- Mục tiêu học tập và hoàn thiện đồ án.
- Billing không chỉ là màn hình giá; cần enforce ở các service.
- AI cần quyền truy cập, quota và xác nhận thay đổi.
- Triển khai development khác sẵn sàng production.
-->

---

<div class="eyebrow">TECHNOLOGIES · RECAP</div>

# The Existing Foundation

<TechnologyOverview />

<div class="technology-new"><span>NEW THIS TERM</span><TechLogo file="ai-sdk-logo.svg" name="AI SDK" /><TechLogo file="stripe-logo.svg" name="Stripe" /><TechLogo file="helm-logo.svg" name="Helm" /><TechLogo file="flux-logo.svg" name="Flux" /><TechLogo file="grafana-logo.svg" name="Grafana" /></div>

<div class="source-note">Contracts: REST / OpenAPI + gRPC · UI: shadcn/ui · AI state and quota: Redis / Valkey</div>

<!--
- Nhắc ngắn vai trò từng nhóm công nghệ.
- Giữ nền tảng SE121; bổ sung Billing, AI và vận hành.
- Không đi lại toàn bộ nội dung thư viện kỳ trước.
-->

---
class: compact-slide
---

<div class="eyebrow">NEW TECHNOLOGY · AI</div>

# Vercel AI SDK

<div class="heading-logo"><TechLogo file="ai-sdk-logo.svg" name="AI SDK · by Vercel" /></div>

<div class="lead">A TypeScript toolkit for building AI-powered applications.</div>

| Concept | What it provides | Use in Notopia |
| --- | --- | --- |
| Provider interface | A common model-provider API | OpenAI-compatible endpoint |
| Streaming | Incremental response delivery | Show output as it is generated |
| Tool calling | Application-defined actions | Search, read indexed notes, request edits |
| Core + UI | Server APIs and client chat integration | NestJS service + React assistant |

<div class="ai-ui-stack"><TechLogo file="shadcnui-logo.svg" name="AI Elements · built on shadcn/ui" /><span>Conversation · Message · Prompt input</span></div>

<div class="takeaway">The SDK is not the model. Notopia implements permissions, quotas, and review.</div>

<!--
- Vercel AI SDK v6 là bộ công cụ tích hợp, không phải model nhóm tự huấn luyện.
- Streaming: nhận kết quả dần; tool calling: model đề nghị gọi chức năng đã định nghĩa.
- Backend dùng streamText và provider OpenAI-compatible.
- Dùng SDK của Vercel không có nghĩa ứng dụng host trên Vercel.
- BlockNote AI hỗ trợ editor; quyền, quota và review vẫn do ứng dụng kiểm soát.
- AI Elements dựng giao diện chat từ component trên shadcn/ui; khác SDK chạy model.
-->

---

<div class="eyebrow">NEW TECHNOLOGY · PAYMENTS</div>

# Stripe Billing

<div class="heading-logo"><TechLogo file="stripe-logo.svg" name="Stripe" /></div>

<div class="lead">Payment infrastructure integrated with workspace subscriptions.</div>

<div class="card-grid">
  <div class="content-card"><span class="card-index">PURCHASE</span><h3>Checkout</h3><p>Stripe-hosted payment page for a new purchase.</p></div>
  <div class="content-card"><span class="card-index">MANAGEMENT</span><h3>Customer Portal</h3><p>Recurring subscriptions and payment details.</p></div>
  <div class="content-card"><span class="card-index">NOTIFICATION</span><h3>Webhooks</h3><p>Notify the backend about provider-side changes.</p></div>
  <div class="content-card"><span class="card-index">APPLICATION RULES</span><h3>Notopia Billing</h3><p>Workspace subscription state and plan entitlements.</p></div>
</div>

<div class="takeaway">Notopia UI → Stripe sandbox → Backend confirmation → Updated access</div>

<!--
- Phân biệt UI trong Notopia với Checkout/Portal do Stripe host.
- Webhook là thông báo server-to-server; redirect thành công chưa đủ xác nhận thanh toán.
- Entitlement là quyền lợi theo gói, không thay thế role.
- Tích hợp học tập trong sandbox, không thu tiền thật.
-->

---
class: compact-slide
---

<div class="eyebrow">NEW TECHNOLOGIES · OPERATIONS</div>

# Delivery & Observability

| Technology | Basic role | Use in this project |
| --- | --- | --- |
| Kubernetes | Manage container workloads | Homelab development environment |
| Helm | Package parameterized resources | Shared library + service charts |
| Flux / GitOps | Reconcile declared configuration | Version-controlled deployment |
| OpenTelemetry | Instrument and export signals | Go and Node service telemetry |
| Grafana stack | Query and visualize signals | Prometheus metrics · Loki logs · Tempo traces |

<div class="operations-logos"><TechLogo file="kubernetes-logo.svg" name="Kubernetes" /><TechLogo file="helm-logo.svg" name="Helm" /><TechLogo file="flux-logo.svg" name="Flux" /><TechLogo file="opentelemetry-logo.svg" name="OpenTelemetry" /><TechLogo file="grafana-logo.svg" name="Grafana" /></div>

<!--
- Giới thiệu vai trò, chưa đi vào YAML hoặc danh sách dependency.
- GitOps: Git lưu trạng thái mong muốn; controller đối chiếu và áp dụng cấu hình.
- Grafana hiển thị; Prometheus/Loki/Tempo đảm nhận metrics/logs/traces.
- Phần sau có development và hai dashboard.
-->

---
class: compact-slide
---

<div class="eyebrow">PROGRESS · REPORTING TIMELINE</div>

# From Reports to the Current Update

| Report | Main progress |
| --- | --- |
| October 4 | Frontend refactor, inline AI and chat UI preparation |
| October 25 | Billing, entitlement enforcement, revision sweeper |
| November 3 | AI integration, streaming, tools, and usage control |
| November 24 | Billing reliability, selected sandbox UAT, Helm / homelab preparation |
| Current update | Development deployed, dashboards available, subscription UI merged and demos recorded |

<div class="source-note">Reporting milestones, not exact merge dates · Subscription UI: merge #443.</div>

<!--
- Mốc theo email báo cáo, không phải ngày merge từng commit.
- Góp ý cô: streaming, quota, API key server, rate limit, container/Helm.
- Báo cáo 24/11 chưa triển khai; hiện đã có development theo cập nhật.
- AI đã báo cáo trước, không kể như mới hoàn thành sau 24/11.
- Merge #443 bổ sung UI subscription và các video minh họa mới.
-->
