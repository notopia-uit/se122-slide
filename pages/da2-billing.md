<div class="eyebrow">BILLING · WORKSPACE SCOPE</div>

# Workspace Plans & Billing

<div class="split">
<div>
<div class="tier-row"><span>Free</span><span>Plus</span><span>Pro</span></div>

- One subscription per workspace
- Owners manage billing; the payer must be an owner
- In-app comparison, status, and payment responsibility
- Stripe-hosted Checkout and Customer Portal

<div class="pill">SANDBOX ONLY · NO LIVE CHARGES</div>
</div>
<CaptureFrame label="Plans & Billing · frame from the recorded demo" src="/screenshots/plans-and-billing.png" />
</div>

<!--
- Một workspace có một payer; owner quản lý billing.
- Stripe test mode, không thanh toán thương mại thật.
- Merge #443 đã có UI trong app, không còn chỉ API và trang Stripe.
- Member xem/so sánh plan; owner mới đổi plan và xem billing riêng.
- Become payer cho owner cần nhận trách nhiệm thanh toán.
-->

---
class: demo-slide
---

<div class="eyebrow">DEMONSTRATION · SUBSCRIPTIONS</div>

# Manage a Workspace Subscription

<div class="split demo-split">
<div>
<div class="step-list">
   <div><b>1</b><p>View the active workspace plan</p></div>
   <div><b>2</b><p>Open Manage billing</p></div>
   <div><b>3</b><p>Inspect the Stripe Customer Portal</p></div>
   <div><b>4</b><p>Return to Notopia</p></div>
</div>
<div class="source-note">New purchase → Checkout<br>Existing recurring change → billing portal</div>
</div>
<DemoFrame label="Manage subscription · Stripe sandbox · 37s" src="/demos/manage-subscription.mp4" poster="/screenshots/manage-subscription.png" />
</div>

<div class="takeaway">Workspace billing in Notopia, payment management in Stripe.</div>

<!--
- Bắt đầu từ Plans & billing hoặc Explore workspace plans.
- Free → paid dùng Checkout; đổi recurring đang có thường qua Portal.
- UI có chờ xác nhận và Refresh billing; không mua lại khi đang chờ webhook.
- Upgrade từ assistant không tự chạy lại prompt.
- Dùng đúng nhánh có trong video; ghi rõ nếu cắt thời gian chờ.
- Video thực tế minh họa quản lý Pro đang active và mở Portal, không phải mua/upgrade thành công.
-->

---
class: demo-slide
---

<div class="eyebrow">DEMONSTRATION · SUBSCRIPTIONS</div>

# Cancel a Subscription

<div class="split demo-split">
<div>

- **Cancel now:** paid access ends immediately
- Preview the estimated refund
- Recalculate the amount on confirmation
- Process an eligible refund asynchronously

<div class="source-note">Cancel at period end → Stripe Portal.</div>
</div>
<DemoFrame label="Cancel now · refund estimate → Free plan · 22s" src="/demos/cancel-subscription.mp4" poster="/screenshots/cancel-subscription.png" />
</div>

<div class="warning-bar">Cancellation confirmed ≠ refund already settled.</div>

<!--
- Phân biệt Cancel now trong app và hủy cuối kỳ qua Portal.
- Hủy ngay tác động paid access mọi người, không xóa workspace/note.
- Refund trước xác nhận chỉ là ước tính; hoàn tiền bất đồng bộ.
- Đặt caption theo đúng kiểu hủy trong video.
-->

---
class: compact-slide
---

<div class="eyebrow">BILLING · DEFAULT CATALOG</div>

# Plan Features & Limits

| Capability / limit | Free | Plus | Pro |
| --- | --- | --- | --- |
| Workspace members | 3 | 10 | Unlimited |
| Workspace graph | No | Yes | Yes |
| Note graph depth | 5 | Unlimited | Unlimited |
| Automatic revision commits | No | ≥ 5 min interval | ≥ 1 min interval |
| Revision retention | 7 days | 30 days | Unlimited |
| Trash retention | 7 days | 30 days | 90 days |
| AI credits / calendar month | 0 | 200 | 2,000 |

<div class="source-note">Administrator-configurable defaults · Latest revision is retained when older history expires.</div>

<!--
- Theo billing design §3 và DefaultPlans.
- Đây là mặc định; frontend đọc catalog, không hardcode số.
- Auto-commit là khoảng cách tối thiểu, không đảm bảo đúng mỗi 5/1 phút.
- Published notes có trong catalog/UI nhưng publish chưa triển khai; không đưa vào bảng.
-->

---

<div class="eyebrow">BILLING · SANDBOX PRICING</div>

# Subscription Options

<div class="lead">Default sandbox prices · VND · per workspace</div>

| Plan | Monthly | Yearly | Lifetime |
| --- | --- | --- | --- |
| Free | 0 | — | — |
| Plus | 49,000 | 470,400 | — |
| Pro | 99,000 | 950,400 | 2,490,000* |

<div class="pricing-notes">

- Yearly defaults: approximately **20% below** twelve monthly payments
- Administrator-configurable catalog
- Existing recurring subscriptions retain their catalog price

</div>
<div class="source-note">*Lifetime amount is a design placeholder, not a commercial offer.</div>

<!--
- Giá theo spec và seed, không coi là giá đang bán.
- Tháng/năm là recurring; lifetime thanh toán một lần.
- Đối chiếu catalog development trước demo vì admin có thể đổi.
-->

---
class: compact-slide
---

<div class="eyebrow">BILLING · CROSS-SERVICE RULES</div>

# Entitlement Enforcement

<div class="lead">Authorization and subscription capabilities are separate checks.</div>

<div class="entitlement-hub"><b>Billing</b><span>Plan features + limits · queried through gRPC</span></div>
<div class="three-cards">
  <div class="content-card"><h3>Note</h3><p>Member growth<br>Workspace graph / depth<br>Trash retention</p></div>
  <div class="content-card"><h3>Document</h3><p>Automatic commit interval<br>Revision retention</p></div>
  <div class="content-card"><h3>AI</h3><p>Workspace AI allowance<br>Monthly credits</p></div>
</div>

<div class="takeaway">The UI explains plan restrictions. Backend services enforce them.</div>

<!--
- Có quyền sửa note không có nghĩa được dùng mọi tính năng trả phí.
- Entitlement qua gRPC, không cache tại service.
- Downgrade vượt member limit: chặn tăng thêm, vẫn cho giảm/quản lý.
- Graph, members, revisions, trash và AI có thông tin/notice theo plan.
- Billing lỗi không đồng nghĩa toàn bộ ứng dụng dừng.
-->

---

<div class="eyebrow">BILLING · RELIABILITY</div>

# Beyond a Single Request

<div class="compact-flow"><span>Business state + outbox</span><b>→</b><span>Internal events</span><b>→</b><span>Stripe actions</span></div>

<div class="card-grid">
  <div class="content-card"><h3>Transactional outbox</h3><p>Persist business changes and events in one database transaction.</p></div>
  <div class="content-card"><h3>Asynchronous work</h3><p>Provider cancellation and refunds follow internal events.</p></div>
  <div class="content-card"><h3>Idempotency</h3><p>Guard repeated provider requests and webhook processing.</p></div>
  <div class="content-card"><h3>Reconciliation</h3><p>Retry pending operations and resynchronize provider state.</p></div>
</div>

<div class="source-note">Explicit money, payment, subscription, and refund rules · Not a global / exactly-once transaction.</div>

<!--
- Cập nhật kỳ 24/11: outbox, value objects, typed feature/limit.
- DB và outbox cùng transaction; Stripe vẫn là hệ thống bên ngoài.
- Không gọi là exactly-once hoặc transaction xuyên toàn hệ thống.
- Guard checkout trùng có code/test, UAT vẫn chưa hoàn tất.
-->

---
class: compact-slide
---

<div class="eyebrow">BILLING · VALIDATION</div>

# Evidence & Remaining Gaps

<div class="lead">Recorded manual API tests · Scalar + Stripe sandbox</div>

| Recorded expected outcomes | Still incomplete |
| --- | --- |
| Catalog and Free entitlements | Duplicate checkout |
| Plus monthly purchase | Authorization scenarios |
| Immediate cancellation and refund | Interrupted webhook recovery |
| Plus monthly → Pro lifetime | Full recurring / yearly and plan-change coverage |

<div class="takeaway">Recorded UI paths: billing management + immediate cancellation.<br>Selected API tests and UI demonstrations are different evidence.</div>

<div class="source-note">Neither establishes complete billing coverage or production readiness.</div>

<!--
- Dựa báo cáo 24/11 và UAT ghi nhận, không phải vừa chạy lại.
- Không nói thanh toán đã test đầy đủ.
- Đã xem các frame video: Plans & billing → Portal và Cancel now → Free.
- Kiểm tra thêm pending, checkout bị hủy, member, Portal và payment failure.
- Log nhạy cảm cần xử lý và thu hồi session/token; chưa xác nhận đã xong.
-->
