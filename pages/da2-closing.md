---
class: compact-slide
---

<div class="eyebrow">SUMMARY · CURRENT STATUS</div>

# Implemented, Demonstrated, Remaining

| Area | Current status |
| --- | --- |
| Core collaboration | SE121 foundation + persistence and retention improvements |
| Billing | Service, enforcement, and subscription UI; Upgrade / Cancel recordings reported |
| AI | Assistant, inline edits, tools, review, and usage control; four feature recordings reported |
| Deployment | Development environment deployed; not production |
| Monitoring | Service Health and Logs & Traces definitions available |
| Remaining | Broader UI / API UAT, more AI tools, runtime verification, production hardening |

<div class="source-note">Implementation, selected test evidence, and deployment status are separate claims.</div>

<!--
- Phân biệt hiện thực, kiểm thử một phần và triển khai.
- Development deployed theo cập nhật; phiên soạn không test live.
- UI billing merge #443, không có nghĩa mọi nhánh đều đúng.
- Video theo thông tin người dùng; chưa có file để kiểm tra trực tiếp.
- Publish workspace vẫn là thiết kế, không coi là tính năng đã làm.
-->

---

<div class="eyebrow">NEXT STEPS · IMPLEMENTATION & VALIDATION</div>

# What We Will Work on Next

<div class="split">
<div class="content-card next-card">
<span class="card-index">FEATURES</span>

### Extend the editor & AI

- Word counter in the note editor
- More AI tools, including workspace management
- Explicit approval before AI applies workspace changes

</div>
<div class="content-card next-card">
<span class="card-index">VALIDATION</span>

### Complete the evidence

- Billing UI: roles, pending states, Portal, cancellation
- Sandbox UAT: duplicates, recurring/yearly, webhook recovery
- Deployment upgrades, recovery, logging, and security

</div>
</div>

<div class="takeaway">Preview → User approval → Permission check → Execute</div>

<!--
- Word counter và mở rộng AI tools theo review.
- Workspace tool cần preview, đồng ý và kiểm tra quyền trước thực thi.
- Đây là kế hoạch, chưa có autonomous workspace management.
- UAT ưu tiên checkout trùng, phân quyền và webhook gián đoạn.
- Nâng dependency/ESM/history demo đánh giá riêng.
-->

---
class: closing-slide
---

<div class="eyebrow">NOTOPIA · ĐỒ ÁN 2 · SE122.R11</div>

# Thank You<span class="title-dot">.</span>

<div class="closing-subtitle">Trần Nguyễn Thái Bình · Nguyễn Thái Gia Nguyễn</div>

<div class="source-note">Supervisor: Trần Thị Hồng Yến<br><br><a href="https://notopia.kevinnitro.id.vn/" target="_blank" rel="noopener">notopia.kevinnitro.id.vn ↗</a><br>Development environment</div>

<!--
- Cảm ơn cô đã theo dõi và góp ý.
- Dừng ở lời cảm ơn, không thêm slide Questions.
-->
