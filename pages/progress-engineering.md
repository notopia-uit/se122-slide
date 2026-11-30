<div class="eyebrow">04 / FRONTEND RELIABILITY</div>

# Better failure handling, not a UI rewrite

<div class="split">
<div>

- Normalize API failures into shared typed errors.
- Add page and component error boundaries.
- Provide retry fallbacks for failed queries.
- Clarify not-found and AI error states.
- Decouple shared UI navigation through context.

<div class="pill">Clearer recovery paths · shared behavior</div>
</div>
<CaptureFrame label="Error / retry state" hint="Capture a helpful retry screen or a plan-limit error. No sensitive logs." />
</div>

<!--
Kỳ trước đã giới thiệu shadcn và component. Điểm mới là xử lý lỗi nhất quán,
phân biệt not-found, query failure và AI error, cung cấp retry khi phù hợp.
Navigation context giảm coupling giữa shared UI và router ứng dụng.
Không có đo lường mới nên không khẳng định một tỷ lệ cải thiện UX.
-->

---

<div class="eyebrow">04 / DEVELOPER WORKFLOW</div>

# More explicit contracts. More repeatable work.

<div class="card-grid">
<div class="content-card"><h3>API contracts</h3><p>OpenAPI 3.1.2 and generated clients/servers. Creation inputs separated from resource responses.</p></div>
<div class="content-card"><h3>Unified references</h3><p>REST/gRPC documentation and pull-request documentation previews.</p></div>
<div class="content-card"><h3>Tooling environments</h3><p>Shared, development, and CI configuration with environment-specific locks.</p></div>
<div class="content-card"><h3>Static checks</h3><p>Type-aware linting and cached web typechecking.</p></div>
</div>

<div class="takeaway">The story is clearer boundaries—not a wall of dependency versions.</div>

<!--
Contract-first đã có nhưng được cải thiện tiếp. Tách create request khỏi response
tránh yêu cầu client gửi các trường server sinh. OpenAPI 3.1.2 vào tháng 10;
sửa schema create là thay đổi riêng tháng 11. Unified API docs thêm ngày 28/11.
Không đưa con số tăng tốc build khi chưa đo lại.
-->

---

<div class="eyebrow">04 / DELIVERY PREPARATION</div>

# A path toward Kubernetes and GitOps

<div class="delivery-flow"><span>Git</span><b>→</b><span>CI / release</span><b>→</b><span>Flux</span><b>→</b><span>Cluster</span></div>

<div class="split">
<div>

- Shared Helm library and service charts.
- Authenticated edge and policy configuration.
- Explicit migration / seed jobs.

</div>
<div>

- Readiness checks.
- Infrastructure and application configuration.
- Chart checks and release automation.

</div>
</div>

<div class="warning-bar">Prepared artifacts, not a completed live deployment. Homelab releases are suspended.</div>

<!--
Đã có chart và cấu hình cụ thể chứ không chỉ định hướng cloud-native.
Sơ đồ là intended delivery path, không xác nhận cluster đã chạy.
Homelab releases đang suspend và chưa xác minh đầu cuối.
Manifest hoặc test render không chứng minh Kubernetes/Istio đã triển khai thành công.
-->

---

<div class="eyebrow">04 / OPERATIONAL GATES</div>

# What must happen before enabling releases?

<div class="card-grid">
<div class="content-card"><span class="card-index">01</span><h3>Secrets</h3><p>Provision credentials and encrypt plaintext review drafts.</p></div>
<div class="content-card"><span class="card-index">02</span><h3>Identity boundaries</h3><p>Verify gateway authentication and prevent direct-service bypass.</p></div>
<div class="content-card"><span class="card-index">03</span><h3>Runtime behavior</h3><p>Validate image startup, storage, migrations, and recovery.</p></div>
<div class="content-card"><span class="card-index">04</span><h3>AI operations</h3><p>Check streaming and persistent usage accounting.</p></div>
</div>

<div class="warning-bar">Document remains at one replica until cross-pod event-delivery races are resolved.</div>

<!--
Các file đuôi SOPS hiện là plaintext review drafts, không phải secrets production
đã mã hóa. Cần provision, encrypt và kiểm tra decrypt trước khi triển khai.
Document bị giới hạn một replica: Kafka group chỉ đưa event cho một pod trong khi
WebSocket và tài liệu live nằm tại từng pod. Revocation/deletion có thể bị bỏ lỡ.
Redis sync không tự broadcast business handlers.
-->

---

<div class="eyebrow">04 / EVIDENCE CHECK</div>

# Current status at a glance

<div class="compact-table">

| Area | Current status | Important gap |
| --- | --- | --- |
| Billing | Implemented; selected sandbox checks recorded | UI and high-risk UAT |
| AI | Backend and UI implemented | Fresh real-provider E2E rehearsal |
| Document lifecycle | Improvements implemented | Safe multi-replica operation |
| Kubernetes / GitOps | Deployment artifacts prepared | Suspended releases; live validation |
| Workspace publishing | Design / stubs | User workflow not implemented |

</div>

<div class="takeaway">Source presence ≠ passing tests ≠ live readiness.</div>
<div class="source-note">Content preparation did not rerun tests, process payments, or deploy services.</div>

<!--
Đây là bảng trạng thái thay cho phần trăm hoàn thành.
Nội dung được đối chiếu source và báo cáo, không chạy lại test.
Homelab suite hiện có blocker nên không khẳng định toàn bộ suite pass.
Test result chỉ nên nêu cùng phạm vi/thời điểm xác nhận; publishing chưa hoàn chỉnh.
-->

---

<div class="eyebrow">04 / NEXT MILESTONES</div>

# Prove the workflows. Then deploy safely.

<div class="roadmap">
<div><span>FIRST</span><h3>Close correctness gaps</h3><p>Billing UI and payment / permission / recovery UAT.</p><p>Real-provider AI review, Commit, and collaboration checks.</p></div>
<div><span>BEFORE DEPLOYMENT</span><h3>Close operational gaps</h3><p>Fix sensitive logging; verify session/token remediation.</p><p>Provision, encrypt, and validate homelab inputs.</p></div>
<div><span>THEN</span><h3>Extend safely</h3><p>Resolve Document cross-replica revocation and deletion.</p><p>Implement publication; evaluate editor/history improvements.</p></div>
</div>

<!--
Ưu tiên đúng đắn/an toàn trước tính năng. Báo cáo UAT ghi nhận log có dữ liệu nhạy cảm;
chưa xác minh remediation nên không nói đã khắc phục. Không trình chiếu logs/token.
Các nâng cấp editor, framework hay module cần đánh giá tương thích,
không nhất thiết trình bày chi tiết phiên bản ở phần chính.
-->
