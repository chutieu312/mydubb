# MyDubb Handover: Bộ 4 thành phần và Context Engineering bằng ICM

> Cách dùng: copy toàn bộ file này, từ dòng tiêu đề ở trên tới hết mục 11, rồi dán một lần vào agent. Agent đọc xong là phải hiểu toàn bộ mục tiêu, bộ 4 thành phần, workflow, các gate an toàn và những quyết định còn mở, mà không cần hỏi lại từ đầu.

---

## 1. Bối cảnh và mục tiêu tổng thể

- Project là **MyDubb**, repo GitHub `chutieu312/mydubb`, public, giấy phép MIT.
- Owner là Can Nguyen. Owner là người duy nhất review và merge Pull Request (PR).
- Mục tiêu: xây một workflow nhiều agent làm việc qua đêm trong lúc owner ngủ, mỗi agent tự làm một phần việc và tạo PR. Buổi sáng owner chỉ làm một việc là review và merge các PR đó.
- Trạng thái hiện tại: **design phase only**. Chưa cài đặt thêm công cụ nào, chưa sửa code MyDubb theo workflow này. Mọi bước cài đặt hay thay đổi code đều phải chờ owner duyệt riêng.
- Toàn bộ workflow dùng đúng **4 thành phần** ở mục 2. Không tự thêm thành phần thứ 5.
- **Quyết định ngày 2026-12-16**: owner chốt bộ còn 4 thành phần: Matt Pocock Skills, pstack, Context Engineering bằng icm-architect (ICM) và Orca. Ba thành phần trước đây là agent-browser, MCP và Agentic Memory (claude-mem) đã bỏ khỏi bộ, xem mục 9.
- **Đã đối chiếu ngày 2026-12-15**: mô tả các tool trong file này đã được so với repo và tài liệu chính thức của từng tool, và trạng thái repo MyDubb đã được đọc trực tiếp từ GitHub. Các tool này release hằng ngày, nên phải kiểm tra lại trước khi cài. Chỗ nào chưa xác minh được thì file ghi rõ là chưa xác minh.

## 2. Bảng tổng hợp 4 thành phần

| Số | Thành phần | Vai trò trong workflow |
|---|---|---|
| 1 | Matt Pocock Skills | Input: biến ý tưởng thành spec và ticket rõ ràng |
| 2 | pstack | Output: cách agent triển khai, kiểm tra và hoàn thiện code |
| 3 | Orca (Stably AI) | Orchestration và observability: chia việc, theo dõi toàn bộ agent |
| 4 | Context Engineering, làm bằng icm-architect (ICM) | Mỗi agent chỉ nhận đúng context của story và stage của mình |

Phần gắn kèm, không tính là thành phần riêng:

- **Ponytail**: gắn vào Developer như một principle khi viết code. Đây là skill của bên thứ ba (`DietrichGebert/ponytail`, giấy phép MIT), một bộ quy tắc "viết ít code hơn" kiểu YAGNI. Số liệu hiệu quả của nó là do tác giả tự công bố. Việc giữ hay bỏ Ponytail sau khi bộ còn 4 thành phần nằm trong các quyết định còn mở ở mục 10.

> Điểm quan trọng nhất của bản handover này: **icm-architect không phải thành phần thứ 5, và không thay thế bất kỳ thành phần nào.** Nó là phương pháp làm cụ thể cho thành phần số 4, Context Engineering.

## 3. Thành phần 1: Matt Pocock Skills, phía input

- Đây là skills và playbook, không phải agent. Agent làm việc bằng cách đi theo các playbook này.
- Nguồn: repo `mattpocock/skills`, giấy phép MIT. Bộ này chạy được trên Claude Code, Codex, GitHub Copilot và Gemini CLI.
- Các skill được dùng trong luồng chính:
  - `grill-with-docs`: hỏi và làm rõ yêu cầu trước khi viết spec.
  - `to-spec`: biến yêu cầu đã rõ thành spec.
  - `to-tickets`: chia spec thành ticket. Ticket được lưu trong **GitHub Issues**.
  - `triage`: phân loại và sắp thứ tự ticket.
  - `diagnosing-bugs`: chẩn đoán bug ban đầu khi có bug cần xử lý.
- Không dùng `implement`, `tdd` và `code-review` của Matt Pocock trong luồng chính, vì các phần đó trùng với pstack ở phía output. Bộ này còn có `implement-spec`, chạy subagent song song trên một integration branch. Theo cùng lý do, nó cũng không nằm trong luồng chính, trừ khi owner nói khác.
- Trước khi dùng phải chạy `/setup-matt-pocock-skills` một lần cho repo. Bước này chọn nơi lưu ticket (GitHub Issues, GitLab, file markdown local hoặc loại khác), ghi lựa chọn vào `docs/agents/issue-tracker.md` và cho phép đổi tên các label. Với MyDubb, lựa chọn là GitHub Issues. Đây là bước cài đặt, phải chờ owner duyệt.
- Lưu ý về label: `to-spec` và `to-tickets` tự gắn label `ready-for-agent`. Vì vậy label đó không được dùng làm approval gate. Gate riêng nằm ở mục 8. Các label trạng thái của `triage` là `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human` và `wontfix`.
- Lưu ý về update: khi cài trên Claude Code từ marketplace chính thức (`mattpocock-skills@claude-plugins-official`), auto-update bật mặc định. Cách đưa bộ này vào project, và việc pin version, nằm trong các quyết định còn mở ở mục 10.

## 4. Thành phần 2: pstack, phía output

- pstack là bộ skills và playbook của Lauren Tan (poteto), không phải agent.
- Nguồn: thư mục `pstack` trong repo `cursor/plugins`, giấy phép MIT. pstack viết cho Cursor, và repo đó kèm sẵn một adapter cho Claude Code: `/plugin marketplace add cursor/plugins`, rồi `/plugin install pstack@cursor-plugins`. Các lệnh có tiền tố `/pstack:`. Trên Claude Code, auto-update của marketplace bên thứ ba tắt mặc định.
- Các phần được dùng:
  - `poteto-mode`: điểm vào, chọn một trong 22 playbook cho task.
  - `architect`: chốt cách gọi, type và hình dạng module trước khi sửa qua nhiều ranh giới.
  - `blast-radius`: tìm những chỗ khác mà một thay đổi nhỏ có thể làm hỏng.
  - `tdd`: viết test fail trước khi sửa.
  - `interrogate`: cho các model khác nhau tìm cách phá một diff.
  - Nhóm principle verification, ví dụ `prove-it-works`. pstack không có skill nào tên `verification`; chỉ có nhóm principle này và hai skill `create-verification-skill`, `maintain-verification-skill`.
- Vai trò: quyết định cách agent triển khai code, đánh giá phạm vi ảnh hưởng, viết test và verify kết quả trước khi tạo PR.
- Quyết định còn mở về pstack nằm ở mục 10, agent không tự chọn thay owner.

## 5. Thành phần 3: Orca, orchestration và observability

- Orca của Stably AI là open source ADE, giấy phép MIT, không có model riêng. Orca có bản cài native cho Windows x64.
- Orca chạy các CLI agent mà owner đã có sẵn, ví dụ Claude Code, Codex và Copilot, bằng chính subscription của owner. Owner đã có các gói trả phí của Claude Code, Codex, Copilot và Muse, nên việc nhiều agent chạy song song và dùng quota nhanh hơn không phải vấn đề.
- Cách Orca làm việc, theo tài liệu chính thức:
  - Cách làm chuẩn để chạy song song là thủ công: người dùng tự tạo từng worktree và dán prompt cho từng agent.
  - Việc giao một task lớn rồi tự chia cho worker là tính năng **Orchestration** (CLI `orca orchestration`). Tính năng này còn **experimental**, phải bật trong Settings, mục Experimental.
  - Trong Orchestration, chính agent coordinator chia việc và khởi động worker. Mỗi worker có workspace và git worktree riêng. Orca giám sát và đánh thức coordinator khi một worker báo cáo, hỏi hoặc dừng.
  - Tài liệu Orca không mô tả việc worker tự mở PR hay Orca tự gom PR. PR được tạo bằng thao tác của người dùng trong Source Control panel, qua GitHub CLI (`gh`) với đăng nhập `gh` của chính owner. Hệ quả về an toàn nằm ở mục 8.
- Orca lo cả hai việc cùng lúc:
  - **Orchestration**: chia việc và điều phối các agent.
  - **Observability**: mọi việc agent làm đều được theo dõi trong một app duy nhất, có cả desktop app và mobile app (iOS và Android, đang beta), để owner xem và review. Điện thoại đã ghép nối có quyền rộng trên máy, không giới hạn theo từng repo.
- Chạy không người trông:
  - Orca có Automations chạy theo lịch. Máy phải thức và online; Orca có setting "Keep computer awake".
  - Cờ khởi động agent mặc định của Orca bỏ qua các câu hỏi xác nhận. Câu hỏi xin quyền của worker thì cần người trả lời, trừ khi bật "Let coordinators approve worker permission prompts".
  - Orca hiển thị mức dùng và giờ reset quota. Chưa thấy tài liệu nào nói Orca tự chạy tiếp sau khi quota reset, nên workflow phải tự định nghĩa việc cần làm khi một worker hết quota giữa đêm.
- Độ chín: repo tạo ngày 2026-03-17, release một đến hai bản mỗi ngày.
- Vì Orca đã thay vai trò của cả hai, nên **Agent Mission Control** và **Cross-Session Messaging** không nằm trong bộ, không cần setup hay cài đặt riêng.
- Ghi chú trung thực cần giữ nguyên: Orca thay hai thành phần trên theo vai trò. Cơ chế bên trong của Orca không phải là protocol Cross-Session Messaging gốc của Claude Code (SendMessage). Owner đã quyết định cứ tiến hành với Orca trước, ghi chú này để lại để điều chỉnh sau nếu cần.

## 6. Thành phần 4: Context Engineering, làm bằng icm-architect

### 6.1. Ý tưởng gốc, trước khi có icm-architect

- Nguyên tắc của Context Engineering: mỗi agent qua đêm chỉ nhận đúng context của story của mình, gồm spec, ticket, các file liên quan và CLAUDE.md. Không hơn, không kém.
- Trước đây phần này **chỉ mới là ý tưởng**. Chưa có phương pháp cụ thể nào để làm, ngoài việc tự viết hướng dẫn bằng tay cho từng bước.

### 6.2. Cách làm cụ thể bây giờ, bằng icm-architect

- Nay icm-architect là phương pháp làm cụ thể cho Context Engineering. Nó không phải thành phần mới và không thay thế thành phần nào trong bộ 4.
- Nguồn: ICM là Interpretable Context Methodology của Jake Van Clief và David McDermott (repo `RinDig/Interpretable-Context-Methodology`). icm-architect là một Agent Skill (repo `RinDig/icm-architect`, giấy phép MIT), dùng để dựng một workspace ICM mới hoặc sắp xếp lại một folder có sẵn.
- Cách tổ chức:
  - Mỗi story có một bộ folder riêng, đánh số theo stage.
  - Mỗi stage có một file `CONTEXT.md` ghi rõ ba việc: phải đọc input gì (`## Inputs`), phải làm gì (`## Process`), và ghi output ra đâu (`## Outputs`). Template của icm-architect thêm mục `## Check`.
  - Output của mỗi stage nằm trong thư mục `output/` của stage đó. Tài liệu tham khảo nằm trong `references/`.
  - Agent chỉ load context của stage hiện tại, làm xong stage đó mới đi tiếp stage sau.
  - Output của mỗi stage phải mở ra kiểm tra được.
  - Việc mechanical thì làm bằng script, việc cần reasoning thì agent làm.
- Hai điểm ICM gốc khác với workflow này:
  - ICM thiết kế cho chạy tuần tự, có người xem output ở ranh giới mỗi stage. icm-architect cho phép bước kiểm tra là một người, một script hoặc một model nhỏ. Ban đêm không có owner giữa các stage, nên mục `## Check` của từng stage phải ghi rõ ai hoặc cái gì kiểm tra.
  - ICM không mô tả việc chạy nhiều workspace song song. Chạy nhiều story cùng lúc là phần workflow MyDubb tự thêm.
- Kết quả mong muốn: agent không bị ngập context, không đọc thừa file của story khác, và owner kiểm tra được từng stage thay vì chỉ xem kết quả cuối cùng.

### 6.3. Ví dụ cấu trúc folder cho một story

```text
story-<ten-story>/
  CONTEXT.md
  01-spec/
    CONTEXT.md
    output/
  02-tickets/
    CONTEXT.md
    output/
  03-implement/
    CONTEXT.md
    output/
  04-verify/
    CONTEXT.md
    output/
```

File `CONTEXT.md` ở gốc là file điều hướng giữa các stage. Mỗi file `CONTEXT.md` trong stage phải ghi rõ input cần đọc, việc cần làm và nơi ghi output của stage đó. Đây là ví dụ minh họa: cấu trúc thật do icm-architect dựng, nếu khác ví dụ này thì theo icm-architect.

## 7. Workflow qua đêm, từ đầu tới cuối

1. **Input**: dùng Matt Pocock Skills để làm rõ yêu cầu, viết spec bằng `to-spec`, chia ticket bằng `to-tickets`. Ticket lưu trong GitHub Issues. Tài liệu workflow cũ chuyển vào `docs/history/`.
2. **Approval gate**: owner tự gắn label `po-approved` vào ticket nào được phép làm. Ticket chưa có label này thì agent không được đụng vào.
3. **Context**: mỗi story được dựng bộ folder icm-architect như mục 6. Agent nhận đúng context của stage hiện tại.
4. **Orchestration**: Orca nhận task, chia việc cho các worker agent, mỗi agent làm trong git worktree riêng. Phần tự chia việc là tính năng Orchestration còn experimental, xem mục 5.
5. **Output**: agent triển khai theo pstack, gồm architect, blast-radius, tdd, interrogate và nhóm principle verification. Ponytail là principle đi kèm Developer.
6. **PR**: mỗi phần việc kết thúc bằng một PR. Agent không tự merge. Tài liệu Orca chưa mô tả việc worker tự mở PR, nên cách mở PR phải được thử ban ngày trước, xem mục 5.
7. **Review buổi sáng**: owner review và merge PR. Đây là phần việc duy nhất owner phải làm trong luồng này.
8. **Sau merge**: GitHub Actions deploy lên Render và chạy job `Production smoke check` có sẵn trong `.github/workflows/ci.yml`. Job này chỉ gửi request GET, không đăng nhập và không tạo job (`docs/WORKFLOW.md`). Workflow này không còn bước production test bằng agent, vì agent-browser đã bỏ khỏi bộ.

### Vấn đề đã biết của luồng này, chưa có cách xử lý được duyệt

- `docs/WORKFLOW.md` yêu cầu mọi PR của story cập nhật `docs/context.md` trong chính PR đó. Nhiều PR chạy song song sẽ cùng sửa file này và conflict khi merge lần lượt.
- Ticket đã được chia và duyệt từng cái bằng `po-approved`. Nếu coordinator của Orca lại tự chia một task lớn, đơn vị được duyệt sẽ khác đơn vị được làm.
- Mỗi lần merge vào `main` là một lần deploy production, vì `CD_ENABLED=true`.
- Workflow hiện tại (`docs/context.md`, mục 2) có Codex hỗ trợ review. Luồng mới chưa ghi bước review độc lập nào là bắt buộc trước khi mở PR. `interrogate` của pstack làm được việc này.
- Chưa có điều kiện dừng cho worker chạy đêm: hết quota, CI fail nhiều lần, chạy quá giờ.
- Bộ không còn thành phần memory riêng. Chưa chốt nơi ghi các quyết định phát sinh giữa các đêm, xem mục 10.

### Lộ trình rollout đã được đề xuất, chưa được duyệt

- Stage 0 làm trước, tập trung vào an toàn, xem mục 8.
- Sau đó chạy thử ban ngày với 1 Developer.
- Tiếp theo chạy ban ngày với 3 Developer.
- Cuối cùng mới chạy đêm đầu tiên với 3 Developer.

### Lộ trình điều chỉnh, đề xuất từ lần review 2026-12-15, cũng chưa được duyệt

1. Stage 0 mở rộng, gồm cả phần xử lý lỗ hổng ở mục 8.
2. Ban ngày, 1 Developer, 1 story nhỏ: dùng Matt Pocock Skills, pstack và folder ICM. Chưa bật Orchestration của Orca.
3. Ban ngày, 2 đến 3 ticket với Orca, worktree tạo bằng tay. Một ticket đã duyệt là một worker, một worktree và một PR.
4. Chạy đêm chỉ sau khi Orchestration chạy ổn ban ngày và đã có điều kiện dừng.

## 8. An toàn và các gate bắt buộc

- Một git worktree của Orca chỉ cô lập code theo branch. Nó **không phải** một OS sandbox đầy đủ, nên không được dựa vào worktree để nói là an toàn. Tài liệu Orca cũng ghi đúng như vậy.
- An toàn qua đêm dựa vào bốn lớp sau:
  - GitHub ruleset và branch protection cho branch `main`.
  - Agent chỉ làm việc qua PR, owner review và merge.
  - Label `po-approved` chỉ do owner gắn.
  - Secret, ví dụ `RENDER_API_KEY`, phải giữ trong production environment có approval, không để lộ trong repo hay trong context của agent.
- Stage 0, làm trước mọi thứ khác, gồm: tạo GitHub ruleset cho `main`, tạo production environment cho `RENDER_API_KEY`, và chuẩn bị CLAUDE.md cùng các tài liệu workflow.
- Agent không tự merge PR, không tự gắn `po-approved`, không tự thay đổi ruleset hay secret.

### Trạng thái thật của repo, kiểm tra ngày 2026-12-15

Chưa lớp nào trong bốn lớp trên được GitHub thực thi:

- Branch `main` không có ruleset và không có branch protection.
- `RENDER_API_KEY` là repository secret, chưa nằm trong environment nào. Environment duy nhất hiện có là `main - mydubb`, không có protection rule.
- `CD_ENABLED=true`, nên mỗi lần merge vào `main` là một lần deploy production.
- Label `po-approved` chưa tồn tại.
- Repo chưa có CLAUDE.md.
- Token `gh` trên máy owner có scope `repo` và `workflow`.

### Lỗ hổng phải xử lý trong Stage 0

- Repository secret đọc được từ workflow chạy trên bất kỳ branch nào trong repo, không chỉ `main`. Ai đẩy được một branch có sửa workflow thì đọc được `RENDER_API_KEY`. Khi chuyển secret vào production environment, environment đó phải giới hạn deployment branch là `main`. Nếu chỉ có approval thì workflow trên branch khác vẫn xin được quyền dùng secret và chỉ chờ owner bấm duyệt.
- Cả bốn lớp chỉ có tác dụng khi agent không mang danh tính của owner. Agent dùng token `gh` của owner thì gắn được `po-approved`, merge được PR, sửa được ruleset và đẩy được workflow mới.
- Trên repo thuộc tài khoản cá nhân, collaborator vẫn gắn được label. Một machine account là collaborator thì vẫn tự gắn được `po-approved`.
- Bốn lớp trên đều nằm ở phía GitHub. Trên máy Windows của owner, agent chạy bằng quyền của chính owner, và cờ khởi động mặc định của Orca bỏ qua các câu hỏi xác nhận.
- Đề xuất xử lý, chờ owner duyệt ở mục 10: tạo machine account ngay trong Stage 0; cho machine account làm việc từ một fork, hoặc để bước kiểm tra gate xác nhận người gắn `po-approved` là owner.

## 9. Những thứ không nằm trong bộ 4

- **agent-browser**, **MCP** và **Agentic Memory (claude-mem)**: từng là thành phần 4, 6 và 7 của bộ 7 cũ. Owner quyết định ngày 2026-12-16 bỏ cả ba khỏi bộ. **Evaluation**, phần checklist pass hoặc fail gắn vào bước production test bằng agent-browser, cũng bỏ theo. Ghi chú đã kiểm tra ngày 2026-12-15, giữ lại nếu sau này cân nhắc thêm lại:
  - agent-browser (Vercel Labs, Apache-2.0): không xử lý CAPTCHA, trong khi màn Create account của MyDubb dùng reCAPTCHA v2. Mỗi lần Generate trên production trừ vào Azure F0 và credit Supadata dùng chung với guest thật. Các cờ an toàn tắt mặc định.
  - MCP: Render MCP server cần Render API key, sửa được env vars và trigger được deploy. GitHub MCP server chạy được ở chế độ chỉ đọc.
  - claude-mem (Apache-2.0): chỉ ghi session của Claude Code và Codex, Copilot chỉ tìm đọc được. Mỗi session chỉ tự nạp 50 observation mới nhất. Telemetry bật mặc định. Chỉ dùng bản từ 12.3.3 trở lên vì lỗ hổng AIKIDO-2026-10620.
- **Agent Mission Control** và **Cross-Session Messaging**: đã bỏ, vì Orca thay vai trò của cả hai.
- **Microsoft FreeHand**: đã đánh giá và **không thêm** vào MyDubb, chỉ để trong watchlist. Lý do: nó là single-session agent harness, không phải multi-agent orchestration nên không thay được Orca; nó để model tự quản lý context nên xung đột với Context Engineering; nó chuộng model tự quyết hơn preset workflow nên xung đột với Matt Pocock Skills và pstack; nó không có sandbox nên lệnh chạy bằng quyền của chính owner; và nó chỉ hỗ trợ macOS, Linux, còn Windows phải qua WSL2.
- **OpenWorker** của Andrew Ng: đã bàn, chưa thêm vào bộ, để so sánh với Orca và FreeHand sau.
- **ARTEX**: đã bàn ngày 2026-12-12 và **không thêm** vào bộ. Lý do: ARTEX là kiểm thử xâm nhập và kiểm tra bảo mật theo đợt, không phải việc làm cho từng story mỗi đêm, và nó không trùng với Matt Pocock Skills hay pstack, vì hai bộ đó không làm kiểm tra bảo mật kiểu tấn công. Cách dùng đã chốt: để ARTEX ở ngoài bộ, khi cần thì owner tự bật lên chạy kiểm tra một lần, không để nó chạy tự động qua đêm.
- **Hindsight**: đã so sánh với claude-mem ngày 2026-12-12 và không được chọn, chỉ để ở watchlist. Nó là memory server riêng phải tự tích hợp. Từ ngày 2026-12-16 bộ không còn thành phần memory nào.

## 10. Những quyết định còn mở, chờ owner duyệt

Agent không tự quyết các việc sau, phải chờ owner.

1. Cách đưa Matt Pocock Skills và pstack vào project:
   - Cài plugin gốc. Với pstack thì chọn pstack gốc qua adapter Claude Code chính thức (`pstack@cursor-plugins`) hay bản port `pstack-claude` của michael-denyer. Adapter chính thức chỉ cho Claude Code; bản port hỗ trợ thêm Codex và Copilot, chủ yếu do một người duy trì, release nhiều lần mỗi ngày, và README không ghi cách pin. Nếu cài plugin thì phải pin version và tắt auto-update, gồm cả Matt Pocock Skills.
   - Hoặc tự viết một custom skill trong repo, viết lại bằng lời của owner, đóng băng bằng git, không auto-update, và phải đủ hành vi như bản gốc. Phương án này được đề xuất ngày 2026-12-16, owner chưa chốt.
2. Số lượng Developer chạy song song ở từng giai đoạn rollout.
3. Có tạo một machine account riêng cho các agent hay không. Lần review 2026-12-15 đề xuất là có, và làm ngay trong Stage 0, xem mục 8.
4. Có duyệt design này để bắt đầu Stage 0 hay không.
5. Gate `po-approved` được thực thi bằng cách nào: machine account làm việc từ fork, hay bước kiểm tra gate xác nhận người gắn label là owner.
6. Có bắt buộc chạy `interrogate` bằng một model khác model viết code trước khi mở PR hay không.
7. Cách cập nhật `docs/context.md` khi nhiều PR chạy song song.
8. Đơn vị công việc và điều kiện dừng qua đêm: một ticket đã duyệt có phải là một worker và một PR không; worker dừng khi nào.
9. Chọn lộ trình rollout nào trong hai lộ trình ở mục 7.
10. Không còn Agentic Memory: quyết định phát sinh giữa các đêm được ghi ở đâu. Repo hiện đã có `docs/context.md`, được cập nhật trong mỗi PR theo `docs/WORKFLOW.md`.
11. Giữ hay bỏ Ponytail, phần principle gắn vào Developer.

## 11. Lệnh bắt đầu cho agent nhận bản handover này

Trước khi làm bất cứ việc gì, agent phải:

1. Xác nhận lại bằng lời của mình: bộ 4 gồm những gì, thành phần nào dùng icm-architect, và icm-architect không phải thành phần thứ 5.
2. Xác nhận gate `po-approved` chỉ do owner gắn, agent chỉ tạo PR và không tự merge.
3. Liệt kê lại các quyết định còn mở ở mục 10 và chờ owner chọn, không tự cài đặt, không tự sửa code, không tự tạo label hay thay đổi ruleset.
4. Nếu được owner giao một story cụ thể, agent phải dựng bộ folder icm-architect cho story đó trước, rồi mới làm từng stage theo đúng file `CONTEXT.md` của stage hiện tại.
