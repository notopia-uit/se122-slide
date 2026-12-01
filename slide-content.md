# Notopia — Product presentation content

**Audience:** a teacher reviewing the product from a user/client perspective.
This presentation explains what Notopia does, what changed, and how the new
features help users—not how the services are implemented.

- **Scope:** development from October 2 to November 30, 2026.
- **Format:** English on-screen text; natural Vietnamese speaker notes.
- **Suggested delivery:** approximately 15–20 minutes, plus questions.
- **Structure:** 20 main slides, including a feature walkthrough.
- **Technical evidence:** retained separately in [presentation-content.md](presentation-content.md).
- **Current state:** this revised draft is not yet reflected in `slides.md` or
  `pages/progress-*.md`. The previously built presentation is unchanged.

## Presentation approach

- Lead with a user's need, then show the feature that addresses it.
- Prefer product screenshots and short examples to architecture diagrams.
- Keep existing features as a brief recap; spend most time on new capabilities.
- Describe plans through user benefits, not backend enforcement.
- Explain Commit only as a user action needed to make updated content searchable.
- Keep payment testing and unfinished work honest, but put detailed test evidence
  and implementation caveats in preparation notes rather than on every slide.

“Visual / capture later” is a placeholder instruction, not an existing image or
proof that a demonstration has been verified. Example prompts below are suggested
demo inputs; rehearse them before presenting.

## Slide 01 — Notopia

### On-screen content

**Collaborative Notes, Now with AI Assistance**

Organize ideas. Work together. Get help with your notes.

Development progress · October 2–November 30, 2026

[Course] · [Team / presenters]

### Speaker notes — Vietnamese

Giới thiệu ngắn về nhóm và Notopia. Kỳ trước, nhóm đã trình bày chức năng ghi chú
và cộng tác. Lần này nhóm muốn giới thiệu những điểm mới từ góc nhìn người dùng:
AI hỗ trợ làm việc với ghi chú, các gói sử dụng và một số cải thiện khi dùng ứng dụng.

## Slide 02 — What We Will Show

### On-screen content

1. A quick look at Notopia
2. New AI-assisted workflows
3. Plans and workspace management
4. Current progress and next steps

### Speaker notes — Vietnamese

Đầu tiên nhóm nhắc lại Notopia giải quyết nhu cầu gì. Sau đó nhóm giới thiệu
các tình huống sử dụng AI, cách chọn gói cho workspace, và những phần nhóm
muốn hoàn thiện tiếp. Bài này tập trung vào trải nghiệm sản phẩm, không đi sâu
vào kiến trúc bên trong.

## Slide 03 — When Notes Become Hard to Use

### On-screen content

**Collecting information is only the beginning.**

- Which note contains the information I need?
- How do I catch up on a long document?
- Can I improve a draft without rewriting everything?
- How can our team keep working in one shared space?

### Visual / capture later

A workspace with several clearly named sample notes. Use fictional, non-sensitive content.

### Speaker notes — Vietnamese

Ví dụ một nhóm làm đồ án có ghi chú họp, yêu cầu và tài liệu nghiên cứu.
Khi số lượng ghi chú tăng lên, người dùng không chỉ cần chỗ để lưu mà còn cần
tìm lại, hiểu và tiếp tục sử dụng nội dung đó.

Đây là tình huống minh họa cho nhu cầu sản phẩm, không phải kết quả khảo sát
người dùng hay số liệu chứng minh hiệu quả.

## Slide 04 — A Quick Look at Notopia

### On-screen content

**A shared workspace for your team's knowledge**

- Organize notes in workspaces and folders.
- Write and edit together.
- Connect related ideas through links and graphs.
- Find information across your notes.
- Choose who can view or edit.

### Visual / capture later

One workspace screenshot showing the note tree and editor.
If useful, add a small graph screenshot rather than another full slide.

### Speaker notes — Vietnamese

Đây là phần nền tảng đã có từ kỳ trước. Người dùng có thể tổ chức tài liệu,
cùng chỉnh sửa và xem mối liên hệ giữa các ghi chú.

Nhóm chỉ nhắc lại nhanh để thầy/cô có hình dung chung trước khi xem những phần mới.
Chi tiết cập nhật nội dung cho tìm kiếm sẽ được giải thích ở phần sử dụng sau.

## Slide 05 — What Is New?

### On-screen content

| Previously | New in this development period |
| --- | --- |
| Find and read notes manually | Ask an AI assistant to find and summarize notes |
| Edit notes yourself or with teammates | Request AI suggestions and review them |
| Subscription plans were a future direction | Free, Plus, and Pro plan support |
| Manually confirm updated note versions | Automatic version creation on supported plans |

**The same workspace, with more help getting things done.**

### Speaker notes — Vietnamese

Không phải mọi chức năng đều mới. Phần mới chủ yếu mở rộng cách người dùng
làm việc trên workspace đã có: tìm và hiểu nội dung với AI, nhận gợi ý chỉnh sửa,
và sử dụng các khả năng khác nhau theo gói.

Phần quản lý gói đã có xử lý phía hệ thống và thanh toán thử nghiệm; giao diện
quản lý gói trong ứng dụng vẫn cần hoàn thiện. Nhóm sẽ nói rõ ở cuối.

## Slide 06 — Ask the Assistant to Find a Note

### On-screen content

**Start with a question instead of opening every document.**

- Ask for information from your workspace notes.
- Find relevant notes to read further.
- Add specific notes as references for your request.

**Example request**

“Find the notes about our project requirements.”

### Visual / capture later

Assistant conversation showing a search request and relevant note references.

### Speaker notes — Vietnamese

Người dùng có thể bắt đầu bằng một câu hỏi thay vì mở từng ghi chú.
Assistant hỗ trợ tìm nội dung trong workspace và đưa ra các ghi chú để đọc tiếp.
Người dùng cũng có thể đính kèm ghi chú cụ thể để làm rõ yêu cầu.

Assistant tìm trên nội dung đã được xác nhận bằng Commit và cập nhật cho tìm kiếm.
Không nên nói rằng nó luôn nhìn thấy mọi ký tự vừa được gõ trong tất cả ghi chú.

## Slide 07 — Understand a Long Note Faster

### On-screen content

**Get an overview before reading the details.**

- Request a summary of a note.
- Ask for its main points.
- Ask follow-up questions about the content.
- Check the original note when details matter.

**Example request**

“Summarize this meeting note and list its main decisions.”

### Visual / capture later

A short assistant summary beside the original sample meeting note.

### Speaker notes — Vietnamese

Ví dụ khi một thành viên chưa đọc ghi chú cuộc họp, họ có thể nhờ AI tóm tắt
để nắm nội dung trước rồi quay lại tài liệu gốc khi cần.

AI là công cụ hỗ trợ đọc hiểu, không phải nguồn thông tin luôn chính xác.
Người dùng vẫn cần đối chiếu những nội dung quan trọng. Nhóm không đưa con số
tiết kiệm thời gian khi chưa có đo lường.

## Slide 08 — Improve a Note with AI

### On-screen content

**Ask for help. Review the result. Keep the final decision.**

1. Select an existing note.
2. Describe the change you want.
3. Inspect the suggested changes.
4. Choose **Accept** or **Discard**.

**Example request**

“Make this introduction clearer and more concise.”

### Visual / capture later

The assistant beside its target note, with a pending suggestion and visible
Accept / Discard controls.

### Speaker notes — Vietnamese

AI có thể hỗ trợ chỉnh sửa một ghi chú đang có. Người dùng nêu yêu cầu,
xem gợi ý và quyết định có áp dụng hay không.

Điểm chính cần nhấn mạnh là quyền quyết định vẫn ở người dùng. Đây không phải
chế độ tự ý sửa hàng loạt tài liệu: mỗi tác vụ chỉnh sửa có một ghi chú mục tiêu.
Sau khi Accept, việc xác nhận phiên bản bằng Commit vẫn là bước riêng.

## Slide 09 — Get Help Inside the Editor

### On-screen content

**Stay with the note you are working on.**

- Use AI assistance directly in the editor.
- Request generated or revised content.
- Review the suggestion before accepting it.

**Two ways to work**

Workspace assistant for questions and note tasks.  
Editor assistance while writing.

### Visual / capture later

One inline AI interaction in the editor. Prefer a small, readable change.

### Speaker notes — Vietnamese

Ngoài trang assistant, người dùng còn có thể sử dụng AI ngay trong editor.
Như vậy có hai cách làm việc: hỏi và thao tác từ assistant, hoặc nhận hỗ trợ
ngay khi đang viết ghi chú.

Chỉ cần minh họa một thao tác rõ ràng, không cần giải thích thư viện editor
hay cách model được gọi ở phía sau.

## Slide 10 — Walkthrough: From Meeting Notes to a Clearer Draft

### On-screen content

**One simple team scenario**

1. Find the meeting note.
2. Ask for a summary.
3. Request a clearer introduction.
4. Review and accept the suggestion.
5. Confirm the updated version with **Commit**.

**Find → Understand → Improve → Review**

### Visual / capture later

Three screenshots: assistant retrieval, pending edit review, and accepted result
with the Commit control.

### Speaker notes — Vietnamese

Dùng xuyên suốt một ghi chú cuộc họp ngắn để câu chuyện dễ theo dõi.
Nhóm tìm ghi chú, xem tóm tắt, yêu cầu viết lại phần mở đầu rồi kiểm tra kết quả.
Cuối cùng dùng Commit để xác nhận phiên bản mới.

Sau khi tìm kiếm được cập nhật, nội dung phiên bản đó có thể được tìm lại.
Không cần trình bày quá trình xử lý bên trong; chỉ giải thích đây không phải
thay đổi xuất hiện tức thì trong kết quả tìm kiếm.

### Preparation only — not on screen

Rehearse with an accessible, already committed note and sufficient AI allowance.
Check the model connection and the full review flow. If it has not been rehearsed
successfully, use verified screenshots and call this a walkthrough, not a live demo.

## Slide 11 — Keep Collaboration at the Center

### On-screen content

**AI assistance builds on shared editing.**

- Keep working with teammates in the same note.
- Review AI suggestions before applying them.
- Use **Commit** to confirm an updated version for search and AI retrieval.
- Supported plans can create versions automatically.

### Visual / capture later

The note editor with collaborator indicators and the Commit control.

### Speaker notes — Vietnamese

Cộng tác là chức năng đã có; AI bổ sung một cách hỗ trợ chứ không thay thế
người cùng làm việc.

Giải thích Commit bằng ngôn ngữ sử dụng: nội dung đang chỉnh sửa được lưu và đồng bộ,
nhưng cần xác nhận một phiên bản để phần tìm kiếm và assistant tra cứu nội dung đó.
Accept gợi ý AI chưa đồng nghĩa với Commit.

Automatic commit có thể giảm thao tác này tùy gói, nhưng không nên hứa tìm kiếm
luôn cập nhật ngay sau mỗi thay đổi. Demo có nhiều người cộng tác cần được thử trước.

## Slide 12 — Plans for Different Workspace Needs

### On-screen content

**Free · Plus · Pro**

- Different workspaces can have different usage needs.
- Plans offer different features and usage limits.
- A workspace can move to another plan as its needs change.

**Subscription support is currently in payment testing.**

### Visual / capture later

A simple text comparison of the three plan names.
Do not use a mock pricing screen as if it were an implemented interface.

### Speaker notes — Vietnamese

Gói sử dụng là phần mới so với kỳ trước. Người dùng có nhu cầu khác nhau về
thành viên, AI hoặc lịch sử ghi chú, nên hệ thống hỗ trợ Free, Plus và Pro.

Ở đây nhóm trình bày ý nghĩa của các gói, không đi vào cách các service kiểm tra
quyền lợi. Thanh toán đang dùng môi trường thử nghiệm, chưa phải mở bán thật.
Không đưa giá hoặc số lượng cụ thể khi chưa kiểm tra cấu hình hiện tại.

## Slide 13 — What Can Differ Between Plans?

### On-screen content

| Workspace need | Plan-dependent capability |
| --- | --- |
| Working with a team | Member allowance |
| Using AI regularly | Monthly AI allowance |
| Exploring connected ideas | Graph availability and exploration depth |
| Keeping previous work | Note-version and trash retention |
| Reducing manual steps | Automatic version creation |

**Choose based on how the workspace will be used.**

### Speaker notes — Vietnamese

Bảng này chuyển các giới hạn thành nhu cầu dễ hiểu: nhóm cần bao nhiêu thành viên,
dùng AI thường xuyên không, muốn giữ lịch sử trong bao lâu.

Đây là các khả năng thay đổi theo gói, không phải khẳng định gói nào có số lượng
cụ thể. Nếu thầy/cô hỏi, nhóm có thể mở cấu hình đã kiểm tra để giải thích thêm.
Quyền lợi gói cũng không thay thế quyền xem hoặc chỉnh sửa của từng thành viên.

## Slide 14 — Choosing and Managing a Subscription

### On-screen content

**A simple subscription journey**

Choose a plan → Complete checkout → Use the plan's features

- Stripe-hosted checkout in test mode.
- Support for plan changes and cancellation.
- Refund support for eligible cases.

**Selected payment scenarios have been tested; in-app plan management is still being completed.**

### Visual / capture later

A Stripe sandbox Checkout screenshot. Redact personal and payment identifiers.
Do not show an unfinished in-app billing flow as a complete experience.

### Speaker notes — Vietnamese

Từ góc nhìn người dùng, quy trình là chọn gói, thanh toán và sử dụng quyền lợi.
Phần xử lý đã có và một số luồng được ghi nhận kiểm thử trong Stripe sandbox:
mua Plus tháng, hủy và hoàn tiền ngay, chuyển Plus tháng sang Pro lifetime.

Các lượt kiểm thử này chủ yếu qua công cụ API, không phải bằng chứng giao diện
quản lý gói trong Notopia đã hoàn chỉnh. Một số trường hợp đổi gói hoặc sự cố
vẫn cần kiểm tra thêm. Hoàn tiền phụ thuộc điều kiện, không phải mọi lần hủy đều hoàn tiền.

## Slide 15 — Keep Control of Workspace Access

### On-screen content

**A shared workspace still needs clear boundaries.**

- Choose who can view or edit notes.
- AI assistance follows the user's workspace access.
- Editing with AI requires permission to edit.
- A paid plan does not grant access to someone else's notes.

### Visual / capture later

A workspace member/role view, or a clear permission message.

### Speaker notes — Vietnamese

Phân quyền đã có từ trước. Khi thêm AI và gói trả phí, nhóm giữ nguyên nguyên tắc:
chỉ làm việc với nội dung mà người dùng được phép truy cập.

Có gói cao hơn không có nghĩa xem được ghi chú của người khác. AI cũng không phải
đường đi vòng để sửa tài liệu không có quyền. Chỉ cần nói nguyên tắc này,
không cần trình bày token, middleware hay cơ chế kiểm tra từng bước.

## Slide 16 — A Clearer Everyday Experience

### On-screen content

- Clearer messages when something goes wrong.
- Retry options when loading fails.
- More useful feedback for unavailable content or AI errors.
- Automatic version creation on supported plans.

**Help users understand what happened and what to do next.**

### Visual / capture later

One actual error/retry state with a clear next action. Avoid technical logs.

### Speaker notes — Vietnamese

Ngoài tính năng lớn, nhóm cải thiện các tình huống dùng hằng ngày. Khi không tải
được dữ liệu hoặc AI gặp lỗi, ứng dụng có thông báo và hướng thử lại rõ hơn.

Mục tiêu là người dùng biết chuyện gì xảy ra và có thể làm gì tiếp theo.
Đây là các cải thiện đã triển khai, chưa có khảo sát để khẳng định mức độ hài lòng
hay một tỷ lệ giảm lỗi cụ thể.

## Slide 17 — Current Progress

### On-screen content

| Area | Progress |
| --- | --- |
| Collaborative notes | Existing foundation |
| AI assistant and editing | Implemented; full user-flow validation still needed |
| Subscription support | Selected test payments completed; in-app management unfinished |
| Everyday usability | Error handling and version-management improvements implemented |
| Online deployment | Preparation in progress; not yet verified live |

### Speaker notes — Vietnamese

Bảng này giúp thầy/cô thấy sản phẩm đang ở đâu mà không phải đọc danh sách lỗi kỹ thuật.
AI đã có giao diện và xử lý, nhưng cần kiểm tra đầy đủ với model thật và cộng tác.
Payment có các kết quả thử nghiệm được ghi nhận, chưa phải mọi kịch bản.

Nhóm cũng đang chuẩn bị đưa hệ thống lên môi trường triển khai, nhưng chưa xác minh
live nên không nói ứng dụng đã sẵn sàng phục vụ người dùng thực tế ở quy mô lớn.

## Slide 18 — What We Will Improve Next

### On-screen content

1. Complete in-app plan and subscription management.
2. Test complete AI and payment journeys.
3. Refine editing and version-history experiences.
4. Prepare and validate online deployment.
5. Develop note and workspace publishing.

**Priority: finish the core experience before adding more features.**

### Speaker notes — Vietnamese

Ưu tiên trước mắt là người dùng đi hết một luồng thuận tiện và đáng tin cậy:
dùng AI, review nội dung, quản lý gói và thanh toán. Song song là kiểm tra an toàn
và chuẩn bị triển khai.

Publish ghi chú hoặc workspace hiện vẫn là hướng phát triển, không phải tính năng
đã hoàn chỉnh. Những giới hạn vận hành chi tiết giữ trong tài liệu kỹ thuật để
trả lời khi cần, không đưa thành phần chính của bài giới thiệu.

## Slide 19 — What This Means for Users

### On-screen content

**One workspace. More ways to work with your knowledge.**

- **Find:** locate useful notes with assistant support.
- **Understand:** get summaries and ask follow-up questions.
- **Improve:** review AI suggestions while staying in control.
- **Collaborate:** keep working with your team.
- **Choose:** match workspace capabilities to usage needs.

### Speaker notes — Vietnamese

Tóm lại, Notopia không chỉ thêm một chatbot hay một mục thanh toán.
Nhóm đang mở rộng hành trình sử dụng: từ lưu và cộng tác trên ghi chú đến
tìm lại, hiểu và cải thiện nội dung với AI.

Người dùng vẫn kiểm soát thay đổi, còn workspace có thể chọn gói phù hợp nhu cầu.
Đây là giá trị sản phẩm hướng tới; nhóm sẽ tiếp tục hoàn thiện và kiểm chứng
trải nghiệm trước khi xem là một sản phẩm sẵn sàng triển khai thực tế.

## Slide 20 — Questions & Discussion

### On-screen content

**Thank you**

Questions & Discussion

**Notopia**  
Organize ideas. Work together. Get help with your notes.

### Speaker notes — Vietnamese

Nhóm xin cảm ơn thầy/cô và các bạn đã theo dõi. Nhóm sẵn sàng trao đổi thêm
về các tính năng, tình huống sử dụng hoặc hướng phát triển tiếp theo.

## Presenter preparation — not additional slides

### What was removed from the main story?

The previous draft spent too much time on implementation. These topics remain in
the evidence brief for questions, but do not need their own product-presentation slides:

- Service architecture, gRPC, and individual databases.
- Outbox, idempotency, webhooks, and payment reconciliation internals.
- CRDT synchronization, document sweepers, and revision-cleanup internals.
- AI continuation tokens, tool execution, and request budgets.
- OpenAPI, code generation, linting, and dependency/tooling updates.
- Helm, Flux, secret formats, replica counts, and cross-pod event delivery.
- Commit hashes and the detailed testing-evidence methodology.

Translate technical work into its user-facing effect where useful:

| Instead of saying… | Say… |
| --- | --- |
| Entitlement enforcement across services | Workspace features depend on the selected plan |
| Committed-content retrieval | AI searches confirmed note versions |
| Fork-based suggestion merging | Review changes before accepting or discarding |
| Typed API errors and error boundaries | Clearer error messages and retry options |
| Kubernetes/GitOps artifacts prepared | Preparing the application for online deployment |

### Keep these boundaries accurate

- October 2 is a development reporting cutoff, not a verified term-start date.
- AI output needs review; do not claim guaranteed correctness or measured time savings.
- Each assistant editing task targets one existing note; do not claim autonomous
  multi-note creation/editing or completed publishing.
- Accepting a suggestion and committing a note version are different actions.
  Search/assistant retrieval can lag the live editor.
- Payments are sandbox tests, not commercial payments. Recorded API checks do not
  prove a complete in-app billing experience or every subscription scenario.
- No exact price, allowance, retention duration, or plan-feature assignment should
  be added without checking the current configuration.
- Deployment is unverified and homelab releases are suspended. Secret drafts and
  other operational/security prerequisites still need work.
- Sensitive logging and affected session/token remediation need verification.
  Do not display logs, credentials, or private data.

### Short answers for likely questions

**“Can AI change notes without my approval?”**  
The presented editing flow asks the user to review suggestions and choose Accept
or Discard. It does not present AI as an autonomous workspace-wide editor.

**“Why does the assistant not see the sentence I just typed?”**  
Assistant search uses confirmed note versions. Commit the updated note and allow
time for search to update. Editing an opened target uses its synchronized editor state.

**“Can we pay for a plan now?”**  
The payment integration is in test mode. Selected scenarios have recorded test
results; the full in-app subscription experience is still being completed.

**“Is it deployed and ready for our team to use online?”**  
Deployment preparation exists, but live operation has not yet been verified.
Do not offer a public deployment as available unless that status changes.

### Capture checklist

1. Workspace overview with a small set of sample project notes.
2. Assistant finding a relevant note.
3. A summary beside its source note.
4. A pending editing suggestion with Accept / Discard.
5. An inline editor AI interaction.
6. The accepted result and separate Commit control.
7. Stripe sandbox Checkout, with identifiers redacted.
8. Workspace member permissions or a permission message.
9. A helpful error/retry screen.

Reuse screenshots across related slides if that makes the story clearer.
Do not fabricate completed product screens. No infrastructure dashboards or raw
API responses are necessary for this audience.

### References for preparation

- [Detailed evidence and claim checks](presentation-content.md)
- [Previous presentation](se121-slide/slides.md)
- [Recorded November report](notopia/docs/src/reports/2026-11-24.md)
- [Detailed validation scope](notopia/docs/src/reports/2026-11-24-detail.md)
- [Billing overview](notopia/docs/src/services/billing/index.md)
- [AI overview](notopia/docs/src/services/ai/index.md)
