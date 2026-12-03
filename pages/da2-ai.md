<div class="eyebrow">DEMONSTRATION · WORKSPACE ASSISTANT</div>

# Find & Attach Notes

<div class="paired-demos">
<div>
<DemoFrame label="Find a note by topic · 45s" src="/demos/find-note.mp4" poster="/screenshots/find-note.png" />
<p><b>Ask by topic</b> → Search accessible workspace notes.</p>
</div>
<div>
<DemoFrame label="Attach a reference & summarize · 58s" src="/demos/attach-note.mp4" poster="/screenshots/attach-note.png" />
<p><b>Select a reference</b> → Ask a contextual question or summary.</p>
</div>
</div>

<div class="takeaway">Read indexed, committed content; show tool activity and a streamed response.</div>

<!--
- UI báo cáo tháng 10, backend tích hợp báo cáo đầu tháng 11.
- API key ở server, không đưa vào browser.
- FindNote: model gọi search; AttachNote: người dùng chỉ định tham chiếu.
- Search đọc bản đã Commit/indexed, không phải mọi nội dung live.
- Chỉ attach chưa chứng minh đã đọc toàn bộ note; tool có thể đọc bản indexed.
- Dùng hai excerpt ngắn, không lặp cả cuộc hội thoại.
- Attachments là tham chiếu note, không phải upload file; dùng fullscreen để xem chi tiết.
-->

---
class: demo-slide
---

<div class="eyebrow">DEMONSTRATION · REVIEWED EDITING</div>

# Review an AI Note Edit

<div class="split demo-split">
<div>
<div class="mini-flow">Request → Tool activity → Proposal</div>

- **Accept:** merge the proposed change
- **Discard:** reject the proposed changes
- **Commit:** a separate revision action

</div>
<DemoFrame label="AI note edit · proposal & review · 66s" src="/demos/ai-edit-file.mp4" poster="/screenshots/ai-edit-file.png" />
</div>

<div class="takeaway">Current scope: one existing target note per task, not autonomous workspace management.</div>

<!--
- Demo note mẫu, kiểm tra đề xuất rồi Accept/Discard.
- Không nói Discard hoàn tác sửa đổi của cộng tác viên.
- Accept khác Commit; auto-commit phụ thuộc plan.
- AIEditFile là tên video, không phải quyền sửa file tùy ý trên server.
- Nếu video chỉ có Accept thì không nói đã demo Discard.
-->

---
class: demo-slide
---

<div class="eyebrow">DEMONSTRATION · EDITOR INTEGRATION</div>

# Inline AI in the Editor

<div class="split demo-split">
<div>
<div class="step-list">
   <div><b>1</b><p>Open an AI prompt in BlockNote</p></div>
   <div><b>2</b><p>Ask for text about Obsidian plugins</p></div>
   <div><b>3</b><p>Watch the text appear in the note</p></div>
   <div><b>4</b><p>Review before committing</p></div>
</div>
<div class="source-note">Same workspace access and AI usage controls.</div>
</div>
<DemoFrame label="Inline generation in BlockNote · 30s" src="/demos/inline-edit.mp4" poster="/screenshots/inline-edit.png" />
</div>

<div class="takeaway">Work inside the editor's context, with the user in control of the change.</div>

<!--
- Khác assistant: thao tác ngay trong editor.
- BlockNote AI tích hợp editor; backend dùng SDK và kiểm tra quota/quyền.
- Dùng đúng tên action trong video, không tự thêm lệnh chưa xác nhận.
- Apply vẫn khác Commit và cập nhật search.
-->

---

<div class="eyebrow">AI · USAGE CONTROL</div>

# Quota & Guardrails

<div class="card-grid">
  <div class="content-card"><span class="card-index">ACCESS</span><h3>Permission checks</h3><p>Verify workspace access and recheck note permissions in tools.</p></div>
  <div class="content-card"><span class="card-index">ALLOWANCE</span><h3>Monthly credits</h3><p>Plan allowance with a UTC calendar-month usage window.</p></div>
  <div class="content-card"><span class="card-index">ACCOUNTING</span><h3>One started task</h3><p>One credit includes the generation's tool steps and continuations.</p></div>
  <div class="content-card"><span class="card-index">EXECUTION</span><h3>Bounded work</h3><p>Budgets, deadlines, throttling, and concurrency controls.</p></div>
</div>

<div class="takeaway">Credits are task-level units, not provider tokens or Stripe billing cycles.</div>

<!--
- Liên hệ góp ý cô: chi phí và spam.
- Credit/task và budget, không phải quota token chính xác.
- Tool không tin workspace ID do model đưa.
- Free 0, Plus 200, Pro 2.000 credit mặc định.
- Continuation không tính credit mới; lỗi trước khi bắt đầu có thể hoàn credit.
-->

---
class: lifecycle-slide
---

<div class="eyebrow">DOCUMENTS · LIFECYCLE</div>

# Collaboration, Commit & Retention

<div class="flow-lane"><span>LIVE DOCUMENT</span><div>Real-time editing <b>↔</b> Collaborative persistence</div></div>
<div class="flow-lane accent-lane"><span>COMMITTED KNOWLEDGE</span><div>Commit revision <b>→</b> Event <b>→</b> Search / graph metadata</div></div>

<div class="three-cards small-cards">
  <div class="content-card"><h3>Automatic commits</h3><p>Paid plans; minimum intervals apply.</p></div>
  <div class="content-card"><h3>Retention sweeper</h3><p>Expire old history; retain the latest revision.</p></div>
  <div class="content-card"><h3>Persistence fixes</h3><p>Wait for queued saves; preserve peer modification state.</p></div>
</div>

<div class="source-note">Uncommitted edits are not yet in search; indexing after Commit is asynchronous.</div>

<!--
- Commit liên quan search và AI, không chỉ thuật ngữ kỹ thuật.
- Chưa Commit không có nghĩa nội dung live chưa lưu.
- Sweeper tránh lịch sử tăng mãi khi auto-commit.
- Document hiện một replica do business event delivery, không phải giới hạn Yjs.
-->
