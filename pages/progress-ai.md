<div class="eyebrow">03 / DOCUMENT LIFECYCLE</div>

# Live editing is not the same as Commit

<div class="flow-lane"><span>LIVE COLLABORATION</span><div>Edits <b>→</b> Yjs / Hocuspocus sync <b>→</b> Stored document state</div></div>
<div class="flow-lane accent-lane"><span>COMMITTED KNOWLEDGE</span><div>Commit <b>→</b> Revision <b>→</b> Event <b>→</b> Metadata / graph / search</div></div>

<div class="takeaway">Content can be visible in the editor but absent from search until committed.</div>
<div class="source-note">Downstream updates are asynchronous. Indexing is not instantaneous.</div>

<!--
Đồng bộ và lưu tài liệu phục vụ cộng tác chưa nhất thiết tạo revision.
Commit tạo revision và event; Note cập nhật metadata, tag và link;
Search Worker cập nhật Meilisearch. Các bước sau bất đồng bộ nên không hứa
tìm kiếm thay đổi tức thì. Đây là hai khái niệm cần phân biệt trước phần AI.
-->

---

<div class="eyebrow">03 / DOCUMENT LIFECYCLE</div>

# Make committed knowledge more consistent

<div class="card-grid">
<div class="content-card"><h3>Automatic commits</h3><p>Plan-aware availability and intervals after stored changes.</p></div>
<div class="content-card"><h3>Idle-document sweeper</h3><p>Handle modified documents outside active editing sessions.</p></div>
<div class="content-card"><h3>Revision policy</h3><p>Avoid duplicate revisions; apply retention while keeping the latest.</p></div>
<div class="content-card"><h3>Persistence fixes</h3><p>Wait for queued stores and preserve peer modification state.</p></div>
</div>

<div class="takeaway">Manual Commit remains a separate action. Automatic Commit depends on the plan.</div>

<!--
Auto commit giảm việc người dùng quên commit nhưng phụ thuộc gói và khoảng thời gian.
Sweeper xử lý tài liệu đã chỉnh sửa nhưng nhàn rỗi. Các sửa lỗi về hàng đợi lưu
và modified flag cải thiện độ tin cậy chứ không thay thế thuật toán CRDT.
Nếu billing không sẵn sàng, auto commit/cleanup có thể bỏ qua; editing vẫn có thể tiếp tục.
-->

---

<div class="eyebrow">03 / AI ASSISTANCE</div>

# Two entry points. One workspace context.

<div class="split">
<div>

### Workspace assistant

- Find and summarize committed notes.
- Attach note references.
- Open one existing note for reviewed editing.

### Inside the editor

- Generate or revise the current note.
- Inspect suggestions before accepting.

</div>
<CaptureFrame label="Assistant & inline editor AI" hint="Capture a useful note query or a small editing request." />
</div>

<div class="source-note">Backend and UI implemented · fresh real-provider end-to-end rehearsal still required</div>

<!--
AI không còn chỉ là định hướng. Có assistant theo workspace và AI ngay trong editor.
Một task chỉnh sửa một ghi chú mục tiêu; ghi chú khác có thể làm tham chiếu.
Không mô tả như agent tự tạo, chỉnh sửa nhiều note hay publish workspace.
Có implementation không có nghĩa demo real-provider đã được kiểm chứng mới.
-->

---
class: architecture-slide
---

<div class="eyebrow">03 / AI ARCHITECTURE</div>

# Connect the model to authorized knowledge

<div class="system-entry">Browser → authenticated gateway → AI service → model provider</div>

| Dependency | AI service uses it for |
| --- | --- |
| Authorization | Current workspace access |
| Note | Authorized metadata and target resolution |
| Meilisearch | Retrieval of committed content |
| Billing | Workspace generation allowance |
| Redis | Usage, request limits, and continuation state |

<div class="takeaway">Search reads committed content. Editing reads the synchronized live target.</div>

<!--
Model sinh nội dung nhưng Notopia chịu trách nhiệm quyền, ngữ cảnh và quota.
Meilisearch đọc nội dung đã commit/index; editor đọc trạng thái live của ghi chú
mục tiêu sau đồng bộ. Không gọi chung là AI luôn đọc nội dung mới nhất.
Redis của AI cần persistent/noeviction vì lưu accounting chứ không chỉ là cache.
-->

---

<div class="eyebrow">03 / HUMAN REVIEW</div>

# Suggestions, not silent overwrites

<div class="split">
<div>
<div class="mini-flow">Authorize → synchronize → suggest</div>

- Work on one authorized target note.
- Generate a fork-based suggestion.
- **Accept:** apply suggested changes.
- **Discard:** drop suggestions without snapshot rollback.
- **Commit:** create a revision for downstream updates.

<div class="equation">Accept <span>≠</span> Commit</div>
</div>
<CaptureFrame label="Pending AI review" hint="Show Accept / Discard beside the target editor and separate Commit control." />
</div>

<!--
Trong tài liệu cộng tác, lưu snapshot rồi rollback có thể làm mất chỉnh sửa người khác.
Fork-based review giữ gợi ý tách biệt trước khi chấp nhận. Trình duyệt chờ editor
được xác thực và đồng bộ. Accept không tự đồng nghĩa Commit; auto commit phụ thuộc gói.
Cần rehearsal với collaborator trước khi demo và không khẳng định mọi race đã được giải quyết.
-->

---

<div class="eyebrow">03 / AI GUARDRAILS</div>

# Keep access and usage under control

<div class="split">
<div class="content-card">

### Access boundaries

- Validate workspace context.
- Recheck permissions in server tools.
- Require write access for editing.
- Bind continuation to its owner and task.

</div>
<div class="content-card">

### Usage boundaries

- One credit per started generation/task.
- Continuations stay within that task.
- Rate, concurrency, time, and step limits.
- One-shot tokens and duplicate checks.

</div>
</div>

<div class="takeaway">Monthly UTC allowance ≠ Stripe billing cycle ≠ model-provider charges.</div>

<!--
Không tin workspace hoặc quyền do model tự đưa vào. Context được kiểm tra trước,
quyền kiểm tra lại khi gọi tool; edit cần write access.
Quota tính theo generation/task bắt đầu, không theo token hay từng tool call.
Continuation cùng task không trừ thêm monthly credit. Reset tháng UTC khác kỳ Stripe.
Giới hạn không bảo đảm model luôn đúng hay giải quyết toàn bộ bảo mật AI.
-->

---

<div class="eyebrow">03 / WORKFLOW WALKTHROUGH</div>

# Find → understand → edit → review → commit

<div class="demo-strip">
<CaptureFrame label="1 · Retrieve & summarize" hint="Use an existing committed note." />
<CaptureFrame label="2 · Review a small edit" hint="Show pending Accept / Discard." />
<CaptureFrame label="3 · Accept & Commit" hint="Then check search after indexing." />
</div>

<div class="takeaway">Rehearse the complete flow first. Otherwise present it as a screenshot walkthrough.</div>

<!--
Dùng một note nhỏ và yêu cầu dễ kiểm chứng. Tìm ghi chú đã commit, tóm tắt,
yêu cầu một thay đổi nhỏ, review rồi commit. Chờ indexing trước khi kiểm tra search.
Trước buổi trình bày kiểm tra provider, quyền, quota, WebSocket và Search Worker.
Nếu chưa rehearsal thành công thì dùng ảnh đã kiểm tra và gọi walkthrough,
không khẳng định demo end-to-end mới chạy thành công.
-->
