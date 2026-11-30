<div class="eyebrow">02 / BILLING</div>

# From pricing to product behavior

<div class="split">
<div>

<div class="tier-row"><span>Free</span><span>Plus</span><span>Pro</span></div>

- Configurable features, quotas, and prices.
- Stripe-hosted Checkout and Customer Portal.
- Subscription, cancellation, and refund workflows.
- Workspace payer and administrative APIs.

<div class="pill">Implemented backend · Stripe sandbox</div>
</div>
<div class="contrast-card"><span>AUTHORITY</span><h3>What may I do?</h3><p>Roles and permissions</p><hr><span>CAPABILITY</span><h3>What does the plan allow?</h3><p>Billing entitlements</p></div>
</div>

<!--
Billing không chỉ lưu tên gói mà cung cấp quyền lợi để Note, Document và AI áp dụng.
Có gói trả phí vẫn phải có quyền phù hợp để thay đổi workspace hay chỉnh sửa.
Thanh toán hiện dùng Stripe sandbox. Có trang hosted của Stripe nhưng chưa có
bằng chứng một luồng billing hoàn chỉnh trên giao diện ứng dụng.
-->

---

<div class="eyebrow">02 / ENTITLEMENTS</div>

# One source of truth. Multiple enforcement points.

| Service | Plan-aware behavior |
| --- | --- |
| Note | Member limit, workspace graph access, note-graph depth |
| Document | Automatic commit availability and interval |
| Document | Revision-history retention |
| Note cleanup | Trash retention |
| AI | Monthly workspace generation allowance |

<div class="takeaway">Backend checks enforce the plan—not just hidden frontend buttons.</div>

<!--
Một số giới hạn từ chối thao tác, ví dụ workspace graph. Một số điều chỉnh kết quả,
ví dụ độ sâu note graph. Sau hạ gói, workspace vượt số thành viên vẫn được phép
giảm số lượng, tránh khóa khả năng trở về giới hạn.
Published-notes có trong catalog nhưng chức năng publish chưa hoàn chỉnh.
-->

---

<div class="eyebrow">02 / CHECKOUT FLOW</div>

# Payment confirmation comes from the provider

<div class="split">
<div class="step-list">
<div><b>1</b><p>Authorized user requests checkout.</p></div>
<div><b>2</b><p>Billing creates a Stripe-hosted session.</p></div>
<div><b>3</b><p>Stripe processes the sandbox payment.</p></div>
<div><b>4</b><p>Webhook triggers provider-state sync.</p></div>
<div><b>5</b><p>Billing exposes updated entitlements.</p></div>
</div>
<CaptureFrame label="Stripe sandbox Checkout" hint="Use test mode. Redact customer and payment identifiers." />
</div>

<div class="takeaway">A successful browser redirect is not proof of an active subscription.</div>

<!--
Checkout bắt đầu từ workspace được kiểm tra quyền. Sau thanh toán, webhook giúp
billing lấy trạng thái từ Stripe và đồng bộ. Không cấp quyền lợi chỉ vì trình
duyệt quay lại trang thành công. Khi chụp ảnh cần che định danh thanh toán,
khách hàng và các thông tin nhạy cảm.
-->

---

<div class="eyebrow">02 / RELIABILITY</div>

# Design for partial failure

<div class="lead">Database changes, events, and provider calls can fail independently.</div>

<div class="card-grid">
<div class="content-card"><h3>Transactional outbox</h3><p>Persist state and outgoing events in the same transaction.</p></div>
<div class="content-card"><h3>Idempotent writes</h3><p>Reduce duplicate mutations at the payment provider.</p></div>
<div class="content-card"><h3>Webhook deduplication</h3><p>Record processing together with its state change.</p></div>
<div class="content-card"><h3>Reconciliation</h3><p>Retry pending cancellation and refund operations.</p></div>
</div>

<div class="takeaway">Reliable retries—not global atomicity or exactly-once processing.</div>

<!--
Nếu database thành công nhưng publish event thất bại, dịch vụ khác có thể không biết.
Outbox lưu state và event cùng transaction rồi chuyển tiếp bất đồng bộ.
Stripe, database và Kafka không chung transaction, nên vẫn cần idempotency,
deduplication và reconciliation. Không bảo đảm mọi thao tác xảy ra đúng một lần.
-->

---

<div class="eyebrow">02 / VALIDATION</div>

# Billing: what has actually been checked?

<div class="split">
<div class="validation-panel">
<span class="pill">Recorded manual checks</span>

### Scalar + Stripe sandbox

- Catalog and free entitlements.
- Plus monthly purchase.
- Immediate cancellation and refund.
- Plus monthly → Pro lifetime.

</div>
<div class="validation-panel pending">
<span class="pill">Incomplete evidence</span>

### High-risk workflows remain

- Duplicate checkout and permissions.
- Interrupted webhook recovery.
- Broader plan/lifecycle combinations.
- Complete in-app billing UI.

</div>
</div>

<div class="source-note">Source: November 24 report · recorded results, not a fresh UAT run</div>

<!--
Kết quả dựa trên báo cáo 24/11, không phải lượt kiểm thử mới để chuẩn bị slide.
Không suy rộng sang mọi loại gói, mọi lỗi hay thanh toán production.
Một số kịch bản khác mới kiểm tra một phần hoặc bị hoãn. Test có trong source
không đồng nghĩa mọi kiểm thử rủi ro cao đã hoàn tất.
-->
