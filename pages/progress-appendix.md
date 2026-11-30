<div class="eyebrow">APPENDIX A / DOCUMENT LIFECYCLE</div>

# Why keep Commit separate?

| Operation | Purpose |
| --- | --- |
| Synchronize | Share live edits with collaborators |
| Store document | Persist collaborative state |
| Accept AI changes | Apply reviewed suggestions |
| Commit | Create a revision and emit downstream updates |
| Index | Make committed content available to search |

<div class="takeaway">Explicit revision boundaries control downstream work—but indexing can lag the editor.</div>

<!--
Tách bước tránh biến mọi phím gõ thành revision phải lập chỉ mục.
Đổi lại người dùng phải hiểu stored state không đồng nghĩa commit.
Auto commit/sweeper giảm khoảng cách nhưng không xóa tính bất đồng bộ.
-->

---

<div class="eyebrow">APPENDIX B / PAYMENT RELIABILITY</div>

# Different failures need different mechanisms

| Failure or retry | Implemented mechanism |
| --- | --- |
| State committed; event publish interrupted | Transactional outbox and forwarding |
| Repeated provider mutation | Idempotency keys |
| Repeated webhook | Transactional processing record |
| Pending cancellation / refund | Reconciliation |

<div class="warning-bar">Still needs full UAT: duplicate checkout, permissions, and interruption recovery.</div>

<!--
Outbox không thay idempotency. Có test unit không thay được kiểm thử khi provider
hoặc webhook bị gián đoạn thực tế. Không dùng bảng để nói mọi lỗi đã bị loại bỏ.
-->

---

<div class="eyebrow">APPENDIX C / SCALING LIMIT</div>

# Shared consumer group ≠ broadcast

<div class="split">
<div>

- Each pod owns local WebSocket sessions.
- Revocation may reach the wrong pod.
- Missed deletion can allow stale state to be stored.
- Redis sync does not broadcast business handlers.

</div>
<div class="contrast-card"><span>CURRENT RESTRICTION</span><h3>One replica</h3><hr><span>REQUIRED NEXT</span><p>Coordinated event delivery and multi-replica integration tests.</p></div>
</div>

<div class="takeaway">A scalable library does not automatically make the application safe to scale.</div>

<!--
Phải kiểm tra event nghiệp vụ, thu hồi quyền, xóa dữ liệu và store đang chạy.
Tăng replica hoặc thêm Redis không đủ. Hiện dùng một replica; Recreate tránh
overlap trong normal upgrade nhưng không giải quyết bài toán nhiều replica.
-->

---

<div class="eyebrow">APPENDIX D / EVIDENCE BOUNDARIES</div>

# What this report is based on

<div class="split">
<div>

### Reporting window

- Previous presentation: June 9, 2026.
- Reviewed: October 2–November 30, 2026.
- First commit: `9f7a0bbc`.
- Reviewed endpoint: `aaf1d819`.

</div>
<div>

### Evidence and limits

- Current source and service documentation.
- November 24 manual billing report.
- Homelab guidance: releases suspended.
- No fresh runtime tests or deployment.

</div>
</div>

<div class="takeaway">October 2 is a Git reporting cutoff—not a verified academic-term start date.</div>

<!--
Chi tiết nguồn trong presentation-content.md và slide-content.md tại repo này.
Báo cáo tháng 11 chỉ bao phủ một phần khoảng thời gian và bỏ AI do đã báo trước;
lần này đối chiếu thêm source. Quá trình chuẩn bị không xử lý payment,
chạy lại test hay deploy. Nếu có validation mới trước buổi trình bày, cập nhật
status và bằng chứng tương ứng.
-->
