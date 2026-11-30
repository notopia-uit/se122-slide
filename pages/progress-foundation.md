<div class="eyebrow">01 / THE FOUNDATION</div>

# A shared space for connected knowledge

<div class="split">
<div>

- Organize notes in workspaces and folders.
- Edit together in real time.
- Explore links and knowledge graphs.
- Search committed note content.
- Manage access through roles and permissions.

<div class="pill">Existing foundation · not a new achievement</div>
</div>
<CaptureFrame label="Workspace & collaborative editor" hint="Capture a current workspace with the note tree and editor." />
</div>

<!--
Các chức năng này đã được trình bày kỳ trước. Workspace tổ chức ghi chú và thành viên;
editor hỗ trợ nhiều người cùng chỉnh sửa; graph thể hiện quan hệ giữa ghi chú.
Tìm kiếm sử dụng nội dung đã commit, điểm quan trọng để hiểu phần AI phía sau.
Đây là nền tảng được mở rộng trong kỳ này, không phải toàn bộ đều là thành quả mới.
-->

---

<div class="eyebrow">01 / BEFORE → NOW</div>

# From future directions to implementation

| Area | Previous term | This development period |
| --- | --- | --- |
| Collaboration | Live editing and revisions | Automatic commits and retention |
| Workspace | Notes, search, members, graphs | Plan-aware features and limits |
| AI | Future direction | Assistant and reviewed editing |
| Subscriptions | Future direction | Billing backend and entitlements |
| Deployment | Cloud-native direction | Helm, GitOps, release preparation |

<div class="takeaway">Implementation is progress. Production readiness needs separate evidence.</div>

<!--
Nhóm không lặp lại toàn bộ phần giải thích thư viện editor của kỳ trước.
Subscription và AI trước đây là định hướng, nay có phần triển khai và tích hợp.
Tuy nhiên triển khai mã nguồn không có nghĩa mọi luồng đã được kiểm thử đầy đủ
hay hệ thống đã chạy production.
-->

---

<div class="eyebrow">01 / OBJECTIVES</div>

# Extend capabilities. Keep the boundaries.

<div class="card-grid">
<div class="content-card"><span class="card-index">01</span><h3>Real plan enforcement</h3><p>Connect subscriptions to application behavior, not just a pricing page.</p></div>
<div class="content-card"><span class="card-index">02</span><h3>Authorized assistance</h3><p>Let AI work inside workspace permissions and human review.</p></div>
<div class="content-card"><span class="card-index">03</span><h3>Consistent knowledge</h3><p>Improve commits, revisions, and downstream content availability.</p></div>
<div class="content-card"><span class="card-index">04</span><h3>Repeatable delivery</h3><p>Prepare deployment, API contracts, and release workflows.</p></div>
</div>

<div class="status-legend"><span>Implemented</span><span>Recorded validation</span><span>Prepared</span><span>Planned</span></div>

<!--
Không chỉ thêm màn hình thanh toán hay chatbot. Billing phải ảnh hưởng tới các
dịch vụ; AI phải tuân theo quyền; nội dung cần commit để search và graph sử dụng.
Nhóm dùng bốn trạng thái: đã triển khai, có kết quả kiểm thử ghi nhận, đã chuẩn bị,
và kế hoạch. Không dùng một tỷ lệ hoàn thành chung nhưng không rõ đang đo gì.
-->

---

<div class="eyebrow">01 / SYSTEM MAP</div>

# Where the new services fit

<div class="system-entry">Web · workspace / editor / assistant</div>
<div class="system-connector">Authenticated gateway · internal gRPC & integration events</div>
<div class="service-grid">
<div><h3>Note + Authorization</h3><p>Metadata and workspace access</p></div>
<div><h3>Document</h3><p>Live collaboration and revisions</p></div>
<div><h3>Search</h3><p>Index committed content</p></div>
<div class="new-service"><span>NEW</span><h3>Billing</h3><p>Plans and entitlements</p></div>
<div class="new-service"><span>NEW</span><h3>AI</h3><p>Tools, generation, and usage</p></div>
</div>

<div class="takeaway">Billing and AI extend existing services rather than bypassing them.</div>

<!--
Đây là sơ đồ trách nhiệm đơn giản, không thể hiện toàn bộ topology hay mọi kết nối.
Billing sở hữu thông tin gói; các dịch vụ hỏi billing qua gRPC.
AI phối hợp với quyền, metadata và dữ liệu đã lập chỉ mục.
Local dùng Traefik. Sơ đồ không phải bằng chứng Kubernetes đã triển khai thành công.
-->
