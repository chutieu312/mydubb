# 📗 Hướng dẫn pstack: cài đặt và sử dụng cho MyDubb

> 👤 **Viết cho:** owner MyDubb, dùng `Claude Code` trong `VS Code` hoặc `Claude desktop app` trên `Windows 11`.
>
> 🔎 **Đã đối chiếu ngày 2026-12-16** với repo gốc `cursor/plugins` (commit `52d0bb0`, `pstack` version `0.15.51`; thư mục `pstack` đổi lần cuối ngày 2026-12-04) và tài liệu chính thức của `Claude Code`.
>
> 📌 Guide này là cặp với `docs/mattpocock-skill-guide.md`. **Matt Pocock Skills lo phía input** (hỏi, viết spec, chia ticket). **`pstack` lo phía output**: viết code, kiểm tra và chứng minh code chạy đúng.

---

## ⚡ 0. Nhớ nhanh trong 30 giây

Năm việc phía output của MyDubb ứng với **năm chữ**. Câu để nhớ:

> 🧠 **Vẽ cho chuẩn, Dò cho rộng, Thử cho đỏ, Vặn cho gắt, Chứng cho thật.**

| | Chữ | Việc | Lệnh | Ai gọi |
|---|---|---|---|---|
| 🏛️ | `VẼ` | Vẽ hình dạng code (type, hàm, module) **trước khi viết** | `/pstack:architect` | `poteto-mode` **tự gọi** khi thay đổi đi qua ranh giới hàm. Bạn gọi được |
| 💥 | `DÒ` | Dò xem thay đổi **có thể làm hỏng chỗ nào khác** | `/pstack:blast-radius` | **Bạn gọi**, trước khi mở PR |
| 🔴 | `THỬ` | Viết test **đỏ trước**, rồi mới sửa cho xanh | `/pstack:tdd` | `poteto-mode` tự gọi khi sửa bug có **đường test rẻ** |
| ⚔️ | `VẶN` | Cho **nhiều model** tìm cách phá thay đổi | `/pstack:interrogate` | `poteto-mode` tự gọi khi thiết kế **gây tranh cãi**. Muốn chắc thì **bạn gọi** |
| ✅ | `CHỨNG` | **Chứng minh** bằng chạy thật, không tin "build xanh" | nhóm principle `verification`, chính là `prove-it-works` | **Luôn áp dụng** trước khi báo xong |

**Ba lệnh cần nhớ thêm:**

- 🚪 **Cửa chính:** `/pstack:poteto-mode`. Gần như **mọi việc** đều bắt đầu từ đây. Nó tự chọn quy trình và tự gọi các skill khác.
- 🧭 **Quên nên dùng lệnh nào?** Gõ `/pstack:poteto-help` kèm câu hỏi. Nó trả lời và đưa sẵn câu lệnh để bạn gửi, nhưng **không tự bắt đầu làm**.
- 🔧 **Bước đầu tiên, làm một lần cho mỗi máy:** `/pstack:setup-pstack`, để chọn model cho từng vai trò.

**Hai bộ ghép lại thành một luồng:**

```text
MATT POCOCK (input):  HỎI -> VIẾT -> CHIA -> (owner gắn po-approved)
PSTACK (output):      /pstack:poteto-mode -> VẼ -> code -> THỬ -> CHỨNG -> DÒ -> VẶN -> PR -> (owner merge)
```

---

## 🧩 1. pstack là gì

- Là một bộ **skill và playbook** dạy coding agent làm việc **kỹ, ít code, có bằng chứng**.
- Nó **không phải agent** và **không có model riêng**.
- **Tác giả:** Lauren Tan (`poteto`), thành viên React core team, đang làm ở Cursor. **Giấy phép:** `MIT`.
- **Nguồn:** thư mục `pstack` trong repo `cursor/plugins`: <https://github.com/cursor/plugins/tree/main/pstack>.
- Viết cho **Cursor**, nhưng có **bản dành riêng cho `Claude Code`** do chính repo đó tạo ra, nằm ở `harness/pstack/claude-code`.
- Triết lý: **"if you want to go fast, go deep first"**: muốn nhanh thì phải làm kỹ trước. Viết **ít code hơn nhưng chất lượng cao hơn**.

**🗂️ Bộ có những gì** (bản `0.15.51` cho `Claude Code`):

| Phần | Số lượng | Ví dụ |
|---|---|---|
| 🚪 Skill cửa chính | 1 | `poteto-mode` |
| 📒 Playbook, tức quy trình theo loại việc | 22 | `Bug fix`, `Feature`, `Opening a PR` |
| 🛠️ Skill làm việc cụ thể | 35 | `architect`, `blast-radius`, `tdd`, `interrogate`, `arena` |
| 📏 Principle, mỗi cái một nguyên tắc | 24 | `prove-it-works`, `laziness-protocol` |
| 🤖 Subagent | 2 | `poteto-agent`, `comment-sicko` |
| 🔌 File adapter cho `Claude Code` | 1 | `docs/harness/claude-code.md` |

**🔑 Ba điều cần hiểu để đỡ bối rối:**

| Điều | Chi tiết |
|---|---|
| 🙋 **Mọi skill đều do bạn gọi** | Tất cả skill `pstack` có `disable-model-invocation: true`: agent **không tự gọi** bằng lệnh. Khi `poteto-mode` cần skill khác, agent **tự mở file `SKILL.md`** của skill đó ra đọc và làm theo |
| 🏷️ **Lệnh có tiền tố `pstack:`** | `Claude Code` đặt tên plugin trước tên skill: `/poteto-mode` thành `/pstack:poteto-mode` |
| 🔌 **Có file adapter** | Skill viết bằng tên của Cursor. File `docs/harness/claude-code.md` dạy agent đổi sang tên của `Claude Code`, ví dụ `Task` thành `Agent`. `poteto-mode` bắt agent **đọc file này một lần mỗi session** |

**🚫 Những gì pstack cố ý không có:**

- **Không có skill lập kế hoạch.** Tác giả viết: "the best spec is code". Với MyDubb, phần này đã có **Matt Pocock Skills** lo.
- **Một số tính năng chỉ có ở Cursor**: Custom Mode (`Alt+Enter`), Bugbot, Cursor Automations, cloud agents. Trên `Claude Code`, bước nào cần chúng thì agent ghi một dòng `Skipped in Claude Code: ...` rồi đi tiếp. **Đây là hành vi đúng.**
- **`/deslop`, `control-ui` và `control-cli`** nằm trong plugin `cursor-team-kit`. Plugin này **không có** trong marketplace dành cho `Claude Code` (kiểm tra 2026-12-16), nên các bước gọi chúng cũng bị bỏ qua.

---

## 🧰 2. Trước khi cài

### 💻 2.1. Máy cần có gì

| Thứ cần có | Trạng thái trên máy owner (kiểm tra 2026-12-16) |
|---|---|
| `Claude Code` (`VS Code` extension hoặc `desktop app`) | ✅ Đang dùng |
| GitHub CLI `gh`, đã đăng nhập. Cần để mở PR và đọc lịch sử PR | ✅ Bản `2.97.0` |
| `git`. Cần cho `worktree`, và cho **cách B** (mục 3) | ✅ Bản `2.51.0` |
| Lệnh `claude` trong terminal (**không bắt buộc**) | ⚠️ Không tìm thấy trong `Git Bash`. Có thể làm mọi việc trong giao diện `VS Code` hoặc `desktop app` |
| `Node.js` | Không cần |

### ⚖️ 2.2. Quyết định phải có trước

- `docs/mydubb-handover.md`, **mục 10, quyết định số 1:** chọn cách đưa bộ skill vào project.
- Mục 3 dưới đây so sánh **ba cách**.
- **Việc cài đặt là quyết định của owner.** Agent không tự cài.

---

## 📦 3. Ba cách cài: chọn một

> ⚠️ **Mỗi máy chỉ chọn một cách.** Cài cả A lẫn B thì có **hai plugin cùng tên `pstack`**, và mọi lệnh `/pstack:...` sẽ bị trùng.

| | 🔌 A. Plugin từ `cursor/plugins` | 📂 B. Chép vào repo, cài từ marketplace local | ✍️ C. Tự viết custom skill |
|---|---|---|---|
| **Tự cập nhật** | ✅ **Không**. Marketplace bên thứ ba **tắt auto-update mặc định** | ✅ Không | ✅ Không |
| **Ra bản nào** | Bản **mới nhất lúc cài**. Máy khác cài sau có thể ra **bản khác** | **Đúng commit đã chép**, mọi máy như nhau | Bạn tự quản |
| **File nằm ở đâu** | Thư mục plugin của `Claude Code`, ngoài repo | Trong repo, ví dụ `vendor/pstack-marketplace/` (**629 file, khoảng 6 MB**) | Trong repo: `.claude/skills/` |
| **Sửa được không** | Không nên sửa | Không nên sửa trực tiếp, xem ghi chú bên dưới | ✅ Bạn tự viết toàn bộ |
| **Công sức** | Ít nhất: **hai lệnh** | Vừa: khoảng **tám bước**, làm một lần | Nhiều nhất: 60 skill, 22 playbook, 2 subagent và adapter |
| **Đúng ý "đóng băng"** | ⚠️ Gần đúng: không tự đổi, nhưng **không ghim được commit** | ✅ **Đúng**, đóng băng bằng git | ✅ **Đúng** |
| **Đúng ý "không cài plugin của họ"** | ❌ Không | ⚠️ Vẫn là plugin, nhưng là **bản chép của bạn**, nằm trong repo | ✅ **Đúng** |

> 💡 **Gợi ý cho MyDubb:** **cách B**, cùng tinh thần với cách B của Matt Pocock Skills.
> - File **đúng y bản gốc**, nên không sót hành vi.
> - **Đóng băng bằng git**, máy nào cũng cùng một bản, và mọi thay đổi đều qua PR.
> - Cần **nhanh nhất** cho story đầu tiên thì **cách A** cũng chấp nhận được, vì nó vốn đã không tự cập nhật.

> 🚫 **Vì sao không dùng `npx skills` như với Matt Pocock?**
> - Công cụ đó **chỉ chép thư mục skill**. `pstack` còn cần **thư mục `agents/`** (cho `poteto-agent`) và **file adapter** trong `docs/`. Thiếu chúng thì `poteto-mode` **chạy sai**.
> - Skill chép vào `.claude/skills/` **không có tiền tố**. `pstack` và Matt Pocock **cùng có skill tên `tdd` và `teach`**, nên hai bộ sẽ **đè tên nhau**.

> ✏️ **Muốn phong cách của riêng bạn?** Tác giả khuyên **không sửa `poteto-mode`**, mà gõ `/pstack:automate-me`. Nó đọc lịch sử làm việc của bạn và viết một skill `<tên-bạn>-mode` **chạy song song** với `poteto-mode`. Skill mới đó sẽ ghi file vào repo, nên làm trên **branch riêng**.

### 🔌 3.1. Cách A: cài plugin từ `cursor/plugins`

**1️⃣ Thêm marketplace và cài:**

- **Trong khung chat `Claude Code`**, gõ lần lượt:

  ```text
  /plugin marketplace add cursor/plugins
  ```

  ```text
  /plugin install pstack@cursor-plugins
  ```

- **Trong `VS Code`**, nếu lệnh trên không chạy: gõ `/plugins` để mở trình quản lý plugin, thêm marketplace `cursor/plugins`, rồi cài `pstack`.
- **Nếu có lệnh `claude` trong terminal:**

  ```powershell
  claude plugin marketplace add cursor/plugins
  ```

  ```powershell
  claude plugin install pstack@cursor-plugins --scope local
  ```

**🎯 Chọn phạm vi (`scope`):**

| Scope | Bật cho | Ghi vào file |
|---|---|---|
| `user` (mặc định) | **Mọi project** trên máy này | `~/.claude/settings.json` |
| `project` | Repo này, **cho mọi người** | `.claude/settings.json`, **phải commit** qua PR |
| `local` | Repo này, **chỉ máy này** | `.claude/settings.local.json` |

**2️⃣ Ghi lại version** đã cài: gõ `/plugin` → tab **Installed** → `pstack`. Ngày 2026-12-16 là `0.15.51`.

**3️⃣ Kiểm tra auto-update đang tắt:** `/plugin` → tab **Marketplaces** → `cursor-plugins` → auto-update phải đang **off**. Mặc định đã off; đừng bật.

**4️⃣ Cập nhật bằng tay**, chỉ khi bạn muốn:

```powershell
claude plugin update pstack@cursor-plugins
```

> ⚠️ **Không ghim được commit.** `Claude Code` cho ghim marketplace theo **branch hoặc tag** bằng cú pháp `cursor/plugins#<tên>`. Nhưng `cursor/plugins` **không có tag nào** (kiểm tra 2026-12-16), và tài liệu **không nói** có ghim được theo commit SHA hay không. Cần ghim chắc chắn thì dùng **cách B**.

**5️⃣ Gỡ:** `/plugin` → tab **Installed** → `pstack` → **uninstall**.

### 📂 3.2. Cách B: chép bản `Claude Code` vào repo, cài từ marketplace local

- Bạn chép **đúng thư mục `harness/pstack/claude-code`** ở **một commit cố định** vào repo MyDubb.
- Rồi tạo một **marketplace local** trỏ tới bản chép đó. `Claude Code` cho phép marketplace là **một thư mục trên máy**.
- Kết quả: plugin vẫn tên `pstack`, lệnh vẫn là `/pstack:...`, nhưng **nguồn nằm trong git của bạn**.

> 🧪 **Các bước dưới đây chưa được chạy thử trên máy owner.** Mỗi bước đều dựa trên tài liệu chính thức. Nếu bước 5 báo lỗi định dạng `marketplace.json`, hãy so với file `.claude-plugin/marketplace.json` ở gốc repo `cursor/plugins`.

**1️⃣ Tạo branch mới trước**, vì các bước sau ghi file vào repo:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git switch -c chore/vendor-pstack
```

**2️⃣ Tải đúng thư mục cần, ở đúng commit**, vào thư mục tạm. Lệnh này **không tải cả repo** `cursor/plugins`:

```powershell
git clone --filter=blob:none --no-checkout https://github.com/cursor/plugins.git "$env:TEMP\cursor-plugins"
```

```powershell
git -C "$env:TEMP\cursor-plugins" sparse-checkout set harness/pstack/claude-code
```

```powershell
git -C "$env:TEMP\cursor-plugins" checkout 52d0bb07a1618e8b5e097efa206f5f5352ae5898
```

| Phần của lệnh | Ý nghĩa |
|---|---|
| `--filter=blob:none --no-checkout` | Chưa tải nội dung file nào |
| `sparse-checkout set ...` | Chỉ lấy thư mục bản `Claude Code` |
| `checkout 52d0bb0...` | **Ghim đúng commit** đã đối chiếu trong guide này |

**3️⃣ Chép vào repo MyDubb:**

```powershell
New-Item -ItemType Directory -Force vendor\pstack-marketplace\.claude-plugin
```

```powershell
Copy-Item -Recurse -Force "$env:TEMP\cursor-plugins\harness\pstack\claude-code" vendor\pstack-marketplace\pstack
```

**4️⃣ Tạo file marketplace** `vendor/pstack-marketplace/.claude-plugin/marketplace.json` bằng `VS Code`, nội dung:

```json
{
  "name": "mydubb-vendor",
  "owner": { "name": "MyDubb" },
  "plugins": [
    {
      "name": "pstack",
      "source": "./pstack",
      "description": "pstack 0.15.51 (Lauren Tan, MIT), chép từ cursor/plugins commit 52d0bb07a1618e8b5e097efa206f5f5352ae5898"
    }
  ]
}
```

> 📜 Bản chép **đã có sẵn file `LICENSE`** của tác giả. **Giữ nguyên file này**, vì giấy phép `MIT` yêu cầu như vậy.

**5️⃣ Thêm marketplace và cài**, trong khung chat `Claude Code` mở ở thư mục `mydubb`:

```text
/plugin marketplace add ./vendor/pstack-marketplace
```

```text
/plugin install pstack@mydubb-vendor
```

Chọn scope theo bảng ở mục 3.1.

**6️⃣ Kiểm tra:**

- `/plugin` → tab **Installed** → thấy `pstack` bản `0.15.51`.
- Gõ `/pstack:` → thấy danh sách lệnh.
- Chạy `git status` → chỉ thấy thư mục mới `vendor/pstack-marketplace/`, cộng `.claude/settings.json` nếu bạn chọn scope `project`.

**7️⃣ Xóa thư mục tạm:**

```powershell
Remove-Item -Recurse -Force "$env:TEMP\cursor-plugins"
```

**8️⃣ Commit** thư mục `vendor/pstack-marketplace/`, rồi mở PR theo `docs/WORKFLOW.md`.

**💻 Trên máy thứ hai:** sau khi PR được merge, `git pull`, rồi chạy lại **bước 5**.

**🔄 Cập nhật về sau** (chỉ khi bạn muốn):

1. Tạo branch mới.
2. Làm lại **bước 2 và 3** với **commit mới**. Xóa thư mục `vendor/pstack-marketplace/pstack` cũ trước khi chép.
3. Sửa dòng `description` trong `marketplace.json` cho đúng version và commit mới.
4. **Xem kỹ thay đổi:**

   ```powershell
   git diff --stat
   ```

5. Commit, mở PR. Sau khi merge, cập nhật plugin trên mỗi máy. Nếu `claude plugin update pstack@mydubb-vendor` không thấy đổi, **gỡ rồi cài lại**.

### ✍️ 3.3. Cách C: tự viết custom skill

- Bạn **viết lại toàn bộ** bằng lời của mình, đặt trong `.claude/skills/` và commit vào repo.
- Muốn **đủ hành vi như bản gốc** thì phải viết lại cả `poteto-mode`, **22 playbook**, các skill nó gọi (`arena` cho `interrogate`, `in-your-own-words`...), **24 principle**, subagent `poteto-agent` và phần cấu hình model của `setup-pstack`.
- Phải **đổi tên** `tdd` và `teach` để không trùng với Matt Pocock Skills.
- Kế hoạch chi tiết đã được trình bày ngày 2026-12-16; nó **chưa được duyệt**.

---

## ⚙️ 4. Bước bắt buộc sau khi cài: `/pstack:setup-pstack`

> 🔁 Chạy **một lần cho mỗi máy**. Bước này **không ghi gì vào repo**, trừ khi bạn nhận lời đề nghị ở cuối (mục 4.3).

### 🔍 4.1. Nó làm gì

**1️⃣ Dò model bạn có:** đọc danh sách model mà công cụ `Agent` cho phép (`opus`, `sonnet`, `haiku`, `fable`) và các mức suy nghĩ (`effort`) đi kèm.

**2️⃣ Hỏi ngân sách suy nghĩ (`budget`):**

| Lựa chọn | Mức suy nghĩ | Khi nào chọn |
|---|---|---|
| `large` | `xhigh` | **Mặc định**, giống cấu hình gốc của tác giả. Handover ghi quota không phải vấn đề, nên **chọn cái này** |
| `medium` | `high` | Muốn tiết kiệm quota |
| `small` | `medium` | Tiết kiệm nhất |

**3️⃣ Cho xem từng vai trò và model**, rồi hỏi bạn giữ nguyên hay đổi. Với `budget` `large`, trên `Claude Code`:

| Vai trò | Model | Ghi chú |
|---|---|---|
| `feature, refactoring` | `opus xhigh` | Viết code tính năng |
| `bug-fix` | `opus xhigh` | Sửa bug |
| `perf-issue`, `hillclimb` | `opus xhigh` | Tối ưu tốc độ, cải thiện một con số |
| `judgment and prose` | `opus xhigh` | Phán đoán, viết chữ |
| `swarm workers` | `opus high` | Việc lặt vặt, và **mọi bước verify** |
| `arena runners` | `fable high`, `opus high`, `inherit-parent` | Ba ứng viên làm cùng một việc |
| `interrogate reviewers` | `fable high`, `opus high`, `inherit-parent` | Ba "kẻ phá" cho `interrogate` |
| `arena cross-judge pool` | `opus high`, `inherit-parent` | Giám khảo phải **khác hãng**, xem lưu ý bên dưới |

- `inherit-parent` nghĩa là **dùng model của chính session** bạn đang chat. Cấu hình gốc đặt **Gemini** ở ghế này; `Claude Code` không có Gemini nên đổi thành `inherit-parent`.
- **Fable** chỉ chạy **trong panel**, hoặc khi **bạn gọi tên nó**, hoặc khi **hai lần chạy Opus** cùng việc đều thất bại.

**4️⃣ Ghi file** `~/.claude/rules/pstack-models.md` (trên Windows: `C:\Users\<bạn>\.claude\rules\pstack-models.md`).

- `Claude Code` **tự nạp mọi file `.md`** trong `~/.claude/rules/` vào **mỗi session mới**.
- ⚠️ File này ở **cấp người dùng**, nên áp dụng cho **mọi project** trên máy, không riêng MyDubb.
- Adapter dặn **không bao giờ** ghi các dòng này vào `CLAUDE.md` hay `AGENTS.md`.

**5️⃣ Mở session mới.** Cấu hình **chỉ áp dụng cho session mới**.

### ⚠️ 4.2. Hai điều phải biết về model trên `Claude Code`

| # | Điều | Chi tiết |
|---|---|---|
| 1 | ⚔️ **Không có model khác hãng** | `pstack` gốc dựa vào việc **nhiều hãng** soi cùng một thay đổi. Trên `Claude Code`, cả ba ghế đều là model của Claude. Muốn có một reviewer khác hãng như Codex thì phải làm **ngoài `pstack`**: handover, mục 10, **quyết định số 6** |
| 2 | 👨‍⚖️ **`arena` thường bỏ bước giám khảo** | Giám khảo của `arena` phải **khác hãng** với session. Trên `Claude Code` không có ứng viên nào như vậy, nên `arena` **bỏ bước cross-judge và nói rõ** trong báo cáo. Đây là **hành vi đúng**. `interrogate` vốn không dùng bước này nên không bị ảnh hưởng |

### 🧪 4.3. Hai lời đề nghị ở cuối setup

| Đề nghị | Nó làm gì | ✅ Trả lời cho MyDubb |
|---|---|---|
| `/pstack:create-verification-skill` | Viết một skill `verify-<app>` dạy agent **chạy app như người dùng thật** và chụp bằng chứng. Ghi vào `.claude/skills/verify-<app>/` **trong repo** | MyDubb đã có bộ test `Playwright` trong `e2e/`, nên setup **có thể không hỏi**. Nếu hỏi: tác giả nói đây là skill **đáng giá nhất**. Nhận lời thì làm trên **branch riêng** và mở PR |
| `/pstack:create-formal-verification-skill` | Chứng minh **một tính chất** của code đúng trong **mọi trường hợp** trong phạm vi, ví dụ "một job không bao giờ chạy hai lần cùng lúc" | **Chưa cần**: trả lời "no". Chạy sau khi có code nhiều retry, state machine hoặc chạy song song |

---

## 🛠️ 5. Dùng từng skill

Mỗi skill dưới đây trả lời bốn câu: ⏰ **khi nào dùng**, ⌨️ **gọi thế nào**, ⚙️ **nó làm gì**, 📍 **kết quả là gì**.

### 🚪 5.1. Cửa chính: `/pstack:poteto-mode`

**⏰ Khi nào dùng:** **đầu mỗi việc cần làm kỹ**: sửa bug, thêm tính năng, refactor, điều tra. Việc sửa nhỏ, hiển nhiên thì **không cần**, cho đỡ tốn quota.

**⌨️ Gọi thế nào:** gõ lệnh, kèm mục tiêu **bằng lời của bạn**, tiếng Việt được. **Không cần** kể tên playbook hay skill.

**🧠 Một câu lệnh tốt có tối đa năm phần. Nhớ bằng câu: "Muốn gì, Đo sao, Xem gì, Biết gì, Cấm gì"**

| Phần | Nghĩa | Ví dụ |
|---|---|---|
| 🎯 `Muốn gì` | Mục tiêu: cái gì sai, hoặc bạn muốn gì | "Nút tải MP3 trong Studio tải hai lần" |
| 📏 `Đo sao` | Điều kiện xong, phải **đạt hoặc trượt** được. "Làm cho tốt hơn" **không phải** điều kiện | "Xong khi bấm một lần chỉ có một request" |
| 👀 `Xem gì` | Bằng chứng bạn muốn thấy | "Cho tôi xem output test và log network" |
| 💡 `Biết gì` | Điều bạn đã biết: triệu chứng, log, link | "Bắt đầu từ bản deploy hôm qua" |
| 🚧 `Cấm gì` | Ràng buộc thật | "Tái hiện trước", "chưa sửa code", "không merge" |

> 🙊 **Hai thứ nên để ngoài câu lệnh:** **cách làm** (để agent tìm đường tốt hơn) và **giả thuyết của bạn về nguyên nhân**, ít nhất là lúc đầu. Nói giả thuyết sớm thì agent chỉ tìm ở chỗ bạn chỉ.

**⚙️ Nó làm gì:**

1. 🔁 **Nhắc lại mục tiêu** và **thay đổi nhỏ nhất** đạt được mục tiêu đó. Hiểu sai thì **sửa ngay ở đây**, rẻ hơn sửa code sai.
2. 📒 **Chọn một playbook** hợp với việc, rồi **chép các bước của nó vào to-do list**.
3. 🛠️ **Gọi các skill khác** khi bước cần: `architect`, `tdd`, `interrogate`, `arena`, `why`...
4. 🤖 Giao việc viết code cho **subagent `poteto-agent`**, mỗi vai trò một model như mục 4. Nó **tự review** diff của subagent.
5. ✅ **Chứng minh** kết quả trên đúng bề mặt: chạy thật, đọc giá trị thật.
6. 🚀 Cuối cùng chạy playbook **Opening a PR**: chia commit nhỏ, mở PR.

**📒 Playbook nào dùng cho MyDubb:**

| Nhóm | Playbook |
|---|---|
| ✅ **Dùng ngay** | `Investigation` (chỉ đọc, trả lời câu hỏi), `Bug fix`, `Feature`, `Refactoring`, `Prototype`, `Opening a PR`, `Session pickup` (làm tiếp việc dở), `Pause safely` (dừng an toàn) |
| ⚠️ **Dùng khi bạn ngồi xem** | `Babysit`: đưa PR tới trạng thái **sẵn sàng merge**: sửa lỗi CI, trả lời comment review. Nó **push code lên PR** nhưng **không merge**, không rebase, không force-push. Gặp conflict thì **báo và dừng** |
| ⏸️ **Chưa dùng lúc đầu** | `Autonomous run`, `Autopilot-stack`, `Multi-phase plan`, `Perf issue`, `Hillclimb`, `Runtime forensics`, `Trace forensics`, `Visual parity`, `Eval`, `Authoring a skill`, `Worktree cleanup` (khi ổ đĩa đầy) |
| ⛔ **Không dùng** | `Shipping` và `Autopilot-full`: hai playbook này **tự merge**. Ở MyDubb, merge vào `main` là **deploy production** (mục 6) |

**💬 Những câu ngắn có tác dụng thật:**

| Câu | Tác dụng |
|---|---|
| "**Tái hiện trước**, rồi sửa và chứng minh" | Ép playbook `Bug fix` tái hiện lỗi trước khi sửa |
| "**Chưa sửa code**" | Ghim vào `Investigation`, chỉ đọc |
| "**Task mới.** ..." | Bắt nó **chọn lại playbook**, không làm tiếp việc cũ |
| "**Dừng cho tôi duyệt** trước khi ..." | Tạo điểm dừng. Nếu không nói, nó **cứ làm tiếp** (mục 6) |
| "**Nhắc lại vấn đề bằng lời của bạn**, chưa sửa gì" | Kiểm tra agent hiểu đúng chưa |
| "**Làm đi**" hoặc "**tiếp tục**" | Đủ, khi cuộc trò chuyện đã có ngữ cảnh |

**📍 Kết quả là gì:** code trên branch, bằng chứng thật trong câu trả lời, và một PR. Câu trả lời của nó **nêu tên principle** đã ảnh hưởng tới quyết định, và mỗi khẳng định đều kèm **bằng chứng** hoặc nhãn `measured`, `inferred`, `guess`.

> ⚠️ **Mỗi task mới, gọi lại `/pstack:poteto-mode`.** Cách giữ mode suốt cuộc trò chuyện bằng `Alt+Enter` **chỉ có trên Cursor**.

### 🏛️ 5.2. `VẼ`: `/pstack:architect`

**⏰ Khi nào dùng:** sắp viết code **đi qua ranh giới hàm hoặc module**, và nhảy vào code ngay thì dễ **chốt sai hình dạng**. `poteto-mode` tự gọi trong playbook `Feature` và `Bug fix`.

**⌨️ Gọi thế nào:**

```text
/pstack:architect Thiết kế phần lưu lịch sử bản dịch trước khi viết code.
```

**⚙️ Nó làm gì:**

1. 🔎 **Lần theo mọi hệ thống** mà thay đổi chạm tới.
2. ✏️ Phác **hai hình dạng khác nhau**: type, chữ ký hàm, ranh giới module.
3. ⚖️ Chọn hình dạng thỏa **ba tiêu chí**, nhớ bằng câu **"Một chủ, Một cách, Biết ít"**:
   - mỗi phần dữ liệu có **một chủ** quản lý,
   - mỗi việc có **một cách** làm,
   - nơi gọi cần **biết ít** nhất.
4. 🔁 Nếu thấy phải **chắp vá lặp lại**, nó **thiết kế lại** thay vì vá tiếp.
5. ⚔️ Thiết kế lớn hoặc gây tranh cãi thì nó chuyển sang **`arena`** (mục 5.6).

**📍 Kết quả là gì:** bản phác type và hàm, kèm lý do chọn. Sau đó nó **theo sát** phần code được viết.

### 💥 5.3. `DÒ`: `/pstack:blast-radius`

**⏰ Khi nào dùng:** có một thay đổi **trông nhỏ** nhưng bạn **chưa tin**, và muốn biết nó **làm hỏng gì ở chỗ khác**. `poteto-mode` **không tự gọi** skill này, nên **bạn gọi trước khi mở PR**.

**⌨️ Gọi thế nào:**

```text
/pstack:blast-radius thay đổi trên branch này
```

**⚙️ Nó làm gì:**

- 🎯 **Không liệt kê nơi gọi** cho có. Việc đó `grep` làm trong một giây. Nó tìm **chỗ hỏng mà `grep` không thấy**: thư viện bên ngoài, thứ tự chạy, JSON trả về, cột database, feature flag, code cách ba bước.
- 🔑 Tìm **một sự thật** mà thay đổi **an toàn nhờ nó**, ví dụ: "lệnh này chỉ xóa cache đã hết hạn, không làm gì khác". Sự thật đó đúng thì **phần lớn rủi ro được xóa**.
- 🧪 **Chứng minh sự thật đó bằng cách chạy code thật**, không chỉ viết lý lẽ.

**🧠 Năm mức chắc chắn, nhớ bằng câu: "Nói, Chỉ, Suy, Chạy, Xem"**

| Mức | Tên | Nghĩa |
|---|---|---|
| 1 | 🗣️ `Nói` | Chỉ nói vậy. **Không có giá trị** |
| 2 | 👉 `Chỉ` | Chỉ ra đúng dòng code, dạng `file:line` |
| 3 | 🧠 `Suy` | Đi từng bước trường hợp xấu và cho thấy nó **không xảy ra được** |
| 4 | ▶️ `Chạy` | Viết script hoặc test **gọi code thật**, sai thì **báo lỗi to** |
| 5 | 🖥️ `Xem` | Tái hiện được trong **app đang chạy** |

**📍 Kết quả là gì:** báo cáo năm phần:

| Phần | Nội dung |
|---|---|
| `What it does` | Thay đổi làm gì, kể cả phần không hiển nhiên |
| `The one fact it's safe because of` | Sự thật then chốt, **đạt mức mấy**, kèm bằng chứng. Không chứng minh được thì ghi **`unproven`** |
| `Risks` | Mỗi rủi ro: hỏng thế nào, `file:line`, khả năng, mức thiệt hại, cách kiểm tra |
| `Cleared` | Những gì đã kiểm và vì sao ổn |
| `Before you merge` | Test hoặc lệnh **rẻ nhất** bắt được bug thật |

### 🔴 5.4. `THỬ`: `/pstack:tdd`

**⏰ Khi nào dùng:** sửa bug mà có **đường test rẻ, ở máy local**. Hoặc khi **bạn yêu cầu** TDD hay test hồi quy. `poteto-mode` tự dùng trong playbook `Bug fix`.

**⌨️ Gọi thế nào:**

```text
/pstack:tdd sửa bug này
```

> ⚠️ **Gõ đúng `/pstack:tdd`.** Matt Pocock Skills cũng có `/tdd`, cách làm khác.

**⚙️ Sáu bước:**

1. 🔍 **Hiểu bug:** hành vi đúng, hành vi hiện tại, đường code bị ảnh hưởng, cách tái hiện nhỏ nhất.
2. 🎯 **Chọn chỗ kiểm tra hẹp nhất** đã có cho đường code đó. Với MyDubb: `backend/tests/` (`pytest`) hoặc `e2e/` (`Playwright`).
3. ✍️ **Viết test fail trước**, test nhỏ nhất mà lẽ ra đã bắt được bug.
4. 🔴 **Chạy test trước khi sửa** và xác nhận nó **fail đúng lý do**.
5. 🔧 **Sửa nhỏ nhất** có thể.
6. 🟢 **Chạy lại**, xác nhận test pass.

> 🧠 **Câu quan trọng nhất:** "**Prefer no new test over a bad test**": **thà không viết test mới còn hơn viết test tồi**. Test tồi là test chủ yếu kiểm tra `mock`, bám vào chi tiết code hiện tại, phụ thuộc thời gian, hoặc cần hạ tầng đắt cho một sửa nhỏ. Khi đó nó dùng **cách kiểm tra gần nhất** thay thế: script, lệnh tái hiện, browser automation...

**📍 Kết quả là gì:** tên test **fail trước** và lỗi nó in ra, tên test **pass sau**. Nếu không có bằng chứng "fail trước" thì nó phải **nói rõ vì sao**.

### ⚔️ 5.5. `VẶN`: `/pstack:interrogate`

**⏰ Khi nào dùng:** có một diff hoặc một thiết kế, và muốn **nhiều model cùng tìm cách phá** nó. `poteto-mode` chỉ tự gọi khi thiết kế **gây tranh cãi**. Với MyDubb, **bạn nên gọi trước mỗi PR quan trọng**.

**⌨️ Gọi thế nào:**

```text
/pstack:interrogate review branch này. Chưa sửa gì. Bỏ qua lỗi vặt, chỉ báo bug hoặc hồi quy hành vi thật.
```

Không nói phạm vi thì nó lấy **toàn bộ thay đổi của branch** so với `main`, kể cả phần chưa commit.

**⚙️ Nó làm gì:**

1. 🗣️ **Nhắc lại ý định** của thay đổi bằng lời của nó, từ tin nhắn của bạn, commit và mô tả PR. Không rõ thì **hỏi bạn**.
2. ⚔️ Tạo **ba "kẻ phá"**, mỗi kẻ một model theo dòng `interrogate reviewers` (mục 4), mỗi kẻ làm trong **`worktree` riêng**.
3. 🧪 Mỗi kẻ phải **chứng minh lỗi bằng một lần chạy thật**: test fail, script tái hiện, output sai. **Cái gì không chạy thì không được báo**, kể cả góp ý về style, đặt tên hay cấu trúc.
4. 🔁 Agent chính **chạy lại từng lệnh** để kiểm. Giữ finding nếu output cho thấy lỗi **và lỗi đó đi ngược ý định**. Gộp các finding **cùng nguyên nhân**.
5. ✋ **Chỉ báo cáo, không tự sửa.**

**📍 Kết quả là gì:**

| Phần | Nội dung |
|---|---|
| `Intent` | Ý định của thay đổi, theo lời nó |
| `Findings` | Mỗi lỗi đã kiểm: lệnh, output, vì sao đi ngược ý định, kẻ nào tìm ra. Không có thì ghi "no verified findings" |
| `Dropped` | Mỗi kẻ bị loại bao nhiêu finding, và vì sao |

> 👉 **Bước của bạn sau đó:** đọc `Findings`, rồi nói rõ **sửa cái nào**, ví dụ: "Sửa finding 1 và 3. Bỏ finding 2."

### ✅ 5.6. `CHỨNG`: nhóm principle `verification`

`pstack` **không có skill nào tên `verification`**. Đó là **một nhóm năm principle**, `poteto-mode` tự áp dụng:

| Principle | Quy tắc |
|---|---|
| ✅ `prove-it-works` | Trước khi báo xong, kiểm **thứ thật**: chạy tính năng, đọc giá trị thật, xem diff. **Không tính** "build xanh", "compile được", hay lời agent tự nhận. Kiểm hỏng thì **nghi cách kiểm trước**, rồi mới nghi hệ thống |
| 🌱 `fix-root-causes` | Lần từ triệu chứng về **chỗ đầu tiên hệ thống sai** và sửa ở đó |
| 🧱 `sequence-verifiable-units` | Chia việc thành **đơn vị nhỏ, kiểm được**. Kiểm xong đơn vị này mới làm đơn vị sau |
| 🎭 `test-behavior-not-implementation` | Test **hành vi người dùng thấy được**, không test chi tiết bên trong |
| 🔢 `explain-the-number` | Trước khi tin một con số đo được, tìm **cái gì giới hạn nó** và chắc nó đo **đúng thứ cần đo** |

**🛠️ Các skill đi kèm nhóm này:**

| Lệnh | Dùng khi |
|---|---|
| `/pstack:create-verification-skill` | Project **chưa có cách chạy app như người dùng** để lấy bằng chứng (mục 4.3) |
| `/pstack:maintain-verification-skill` | Skill verify đã **lệch so với app** |
| `/pstack:benchmark-checklist` | Vừa đo một con số tốc độ, muốn **kiểm con số** trước khi báo cáo |

> 💬 **Câu nhắc khi agent báo xong mà thiếu bằng chứng:** "apply prove it works. show me the real output, not the build log." (Áp dụng `prove-it-works`. Cho tôi xem output thật, không phải log build.)

### 🧭 5.7. Các skill khác nên biết

| Lệnh | Dùng khi |
|---|---|
| `/pstack:poteto-help` | 🧭 **Không biết dùng skill nào.** Nó trả lời, đưa câu lệnh để gửi, và **không tự làm** |
| `/pstack:in-your-own-words` | 🗣️ Muốn agent **nhắc lại mục tiêu và vấn đề** của bạn, không chạy playbook |
| `/pstack:how` | 🔧 Muốn hiểu **một phần code chạy thế nào** |
| `/pstack:why` | 📜 Muốn biết **vì sao code được làm như vậy**: nó đọc commit và PR cũ, không đoán từ code |
| `/pstack:arena` | 🏟️ Muốn **nhiều ứng viên** làm **cùng một việc**, chọn bản tốt nhất rồi ghép điểm mạnh của các bản khác vào |
| `/pstack:swarm` | 🐝 Muốn **chia việc thành nhiều phần độc lập**, mỗi worker một phần, gộp **một báo cáo** |
| `/pstack:sharpen` | 🔪 Muốn **làm câu lệnh sâu hơn** trước khi gửi. Nó viết lại câu lệnh, **không làm việc** |
| `/pstack:no-comments` | 🧹 Xóa comment thừa trước khi review |
| `/pstack:unslop` | ✂️ Bỏ "giọng AI" khỏi chữ viết |
| `/pstack:bro` | 🙂 Câu trả lời vừa rồi khó hiểu: nói lại bằng lời thường |
| `/pstack:ketchup` | 📰 Quay lại sau một lúc: tóm tắt **cái gì đã đổi** và **việc nào đang chờ bạn quyết**. Nó **chỉ đọc** |
| `/pstack:show-me-your-work` | 📒 Muốn agent **ghi nhật ký quyết định** vào file để xem lại |
| `/pstack:correct` | 🛠️ Cứ phải **sửa agent cùng một lỗi**: nó biến bài học thành lint, type hoặc test trong repo |
| `/pstack:teach` | 🎓 Muốn **hiểu thật** một thay đổi. Matt Pocock cũng có `/teach`, nên gõ đúng tiền tố |

> 🚫 **Đừng kể tên skill trong câu lệnh** kiểu "dùng architect rồi arena rồi interrogate". Playbook đã sắp thứ tự sẵn, tự kể thường **làm sai thứ tự hoặc bỏ sót bước**. Chỉ nêu tên skill khi muốn **đổi một lựa chọn cụ thể**.

---

## ⛔ 6. An toàn: những gì phải canh với MyDubb

> 🧠 `pstack` được viết để agent **tự chạy, ít hỏi**. MyDubb lại cần **owner duyệt** ở các bước quan trọng. Bảng dưới là các chỗ hai bên **va nhau**.

| # | Điểm | Vì sao nguy hiểm | ✅ Cách làm |
|---|---|---|---|
| 1 | 🚀 **Playbook `Shipping` và `Autopilot-full` tự merge** | Ở MyDubb, merge vào `main` **chạy deploy production** (`CD_ENABLED=true`). Repo **chưa có branch protection** trên `main` (handover, mục 8), nên **không gì chặn** agent merge | **Không bao giờ** dùng hai playbook này. **Không nói** "land", "ship it", "merge giùm", "merge trước sáng mai". Luôn ghi **"không merge"** trong câu lệnh |
| 2 | 🏃 **"Just do it"** | Phần `Autonomy` cho agent **tự làm mọi việc đảo ngược được** và **hành động bên ngoài**, ví dụ cập nhật ticket, mà **không hỏi**. Nó chỉ dừng trước việc **không đảo ngược được**: force-push, deploy, xóa dữ liệu, nhắn khách hàng | Muốn duyệt ở đâu thì **nói rõ**: "Dừng cho tôi duyệt trước khi ..." |
| 3 | 🛌 **Câu "đi ngủ"** | "going to bed", "don't stop", "run until done" làm agent **chạy tiếp, không hỏi gì nữa** | Giai đoạn đầu làm **ban ngày, có bạn ngồi xem**: **không dùng** các câu này |
| 4 | 🏷️ **`pstack` không biết `po-approved`** | Gate của MyDubb là label `po-approved`, **chỉ owner gắn** | Ghi trong câu lệnh: "Không gắn hay gỡ label `po-approved`". Sau này đưa quy tắc vào `CLAUDE.md` (Stage 0) |
| 5 | 📬 **Tự mở PR ở cuối** | Playbook `Opening a PR` chạy **cuối mọi playbook** và mở PR **ready**, không phải draft | Muốn chạy `DÒ` và `VẶN` trước: nói "**Dừng trước khi mở PR.**" |
| 6 | 🌳 **`worktree` không phải sandbox** | Agent làm trong `worktree` nhưng vẫn chạy lệnh bằng **quyền của bạn** và `gh` của bạn | Theo dõi khi agent chạy lệnh. `worktree` cũ tích tụ thì dùng playbook `Worktree cleanup` |
| 7 | 💸 **Tốn quota** | Mặc định `xhigh`, và mỗi panel chạy **ba subagent** | Chỉ dùng `poteto-mode` cho việc cần kỹ. Tốn quá thì chạy lại `/pstack:setup-pstack` và chọn `medium` |
| 8 | 🌍 **File model ở cấp người dùng** | `~/.claude/rules/pstack-models.md` áp dụng cho **mọi project** trên máy | Biết vậy để không ngạc nhiên ở project khác |

> 🔀 **Về commit:** `pstack` chia **nhiều commit nhỏ** và đặt tiêu đề PR dạng `type(scope): subject`. MyDubb dùng **Squash and merge**, nên commit nhỏ chỉ để dễ review trong PR. Muốn PR theo đúng `docs/WORKFLOW.md` thì nói thẳng trong câu lệnh.

---

## 🗺️ 7. Quy trình mẫu cho một story nhỏ của MyDubb

> ☀️ Làm **ban ngày**, bạn **ngồi theo dõi**. Ticket đã qua phía input của Matt Pocock Skills (`docs/mattpocock-skill-guide.md`, mục 6).

| Bước | Bạn gõ hoặc làm | Bạn nhận được | 👤 Ai quyết |
|---|---|---|---|
| 1️⃣ | Ticket đã có label `po-approved` | Ticket được phép làm | 🔒 **Chỉ bạn** |
| 2️⃣ | Mở một session `Claude Code` **mới** trong thư mục `mydubb` | Session sạch | |
| 3️⃣ | `/pstack:poteto-mode` kèm câu lệnh mẫu bên dưới | Agent **nhắc lại mục tiêu**, chọn playbook, mở to-do list | **Bạn** sửa nếu nó hiểu sai |
| 4️⃣ | Theo dõi | Bản phác `architect`, code của subagent, **bằng chứng chạy thật** | |
| 5️⃣ | `/pstack:blast-radius thay đổi trên branch này` | Sự thật an toàn: đã chứng minh hay `unproven`, và các rủi ro | **Bạn** đọc |
| 6️⃣ | `/pstack:interrogate review branch này. Chưa sửa gì.` | Các lỗi **đã chạy ra được** | **Bạn** chọn sửa cái nào |
| 7️⃣ | "Sửa finding ... Rồi mở PR theo `docs/WORKFLOW.md`. Không merge." | Một PR | |
| 8️⃣ | Review PR, chờ check `CI success` xanh, **Squash and merge** | Deploy production | 🔒 **Chỉ bạn** |

**📝 Câu lệnh mẫu cho bước 3** (thay số issue và điều kiện xong):

```text
/pstack:poteto-mode Làm issue #124 của repo này.
Xong khi: <điều kiện đạt hoặc trượt được>.
Cho tôi xem bằng chứng thật: output của test và ảnh chụp màn hình.
Ràng buộc: làm trên branch mới từ main. Không merge, không deploy.
Không gắn hay gỡ label po-approved. Dừng trước khi mở PR.
```

**🐞 Với bug:**

```text
/pstack:poteto-mode Bug ở issue #130. Tái hiện trước, rồi sửa và chứng minh.
Xong khi: lệnh tái hiện hết lỗi và test hồi quy pass.
Không merge. Dừng trước khi mở PR.
```

> 🩺 Chẩn đoán **ban đầu** cho một bug mới vẫn dùng `/diagnosing-bugs` của Matt Pocock, ở phía input. Khi ticket đã được duyệt, playbook `Bug fix` của `pstack` **tự tái hiện lại** trước khi sửa.

---

## 🆘 8. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | ✅ Cách xử lý |
|---|---|---|
| Gõ `/poteto-mode` không thấy lệnh | Plugin đặt **tiền tố** trước tên skill | Gõ `/pstack:poteto-mode`, hoặc gõ `/pstack:` rồi chọn trong danh sách |
| Mỗi lệnh `/pstack:...` **hiện hai lần** | Cài **cả cách A lẫn cách B** | Gỡ một trong hai |
| `/tdd` hoặc `/teach` chạy **bản của Matt Pocock** | Hai bộ **trùng tên** | Gõ đủ `/pstack:tdd`, `/pstack:teach` |
| Agent ghi `Skipped in Claude Code: ...` | Bước đó cần tính năng **chỉ Cursor có** | Bình thường, không cần làm gì |
| `arena` báo bỏ bước cross-judge | `Claude Code` không có model khác hãng để làm giám khảo | Bình thường (mục 4.2) |
| Agent nhắc chạy lại `/pstack:setup-pstack` | File model do **bản setup cũ** ghi, thiếu dòng `# defaults: 3` | Chạy lại setup |
| Đổi model mà không thấy tác dụng | File model **chỉ áp dụng cho session mới** | Mở session mới |
| Agent **cứ làm tiếp**, không hỏi | Principle `never-block-on-the-human` | Nói rõ: "Dừng cho tôi duyệt trước khi ..." |
| PR được mở **trước khi** bạn kịp chạy `interrogate` | `Opening a PR` chạy **cuối mọi playbook** | Thêm "Dừng trước khi mở PR" vào câu lệnh |
| Hỏi chuyện khác mà agent **vẫn làm tiếp việc cũ** | Mode đang ở giữa một playbook | Bắt đầu bằng "**Task mới.**" |
| Agent báo xong chỉ vì **build xanh** | Đi sai `prove-it-works` | "apply prove it works. show me the real output, not the build log." |
| Hết quota nhanh | Mặc định `xhigh`, panel ba subagent | Chạy lại setup, chọn `medium`, hoặc **rút ngắn danh sách panel** |
| Ổ đĩa đầy vì `worktree` | `worktree` tích tụ sau nhiều lần chạy | `/pstack:poteto-mode what's eating my disk? prune the worktrees that are safe to prune.` |

---

## 🃏 9. Thẻ nhớ cuối

```text
CÀI MỘT LẦN    A: /plugin marketplace add cursor/plugins   rồi   /plugin install pstack@cursor-plugins
               B: chép harness/pstack/claude-code (commit 52d0bb0) vào vendor/, cài từ marketplace local
               Chỉ chọn một.
SETUP MỖI MÁY  /pstack:setup-pstack   budget large, ghi ~/.claude/rules/pstack-models.md, mở session mới

CỬA    /pstack:poteto-mode   Muốn gì, Đo sao, Xem gì, Biết gì, Cấm gì
VẼ     /pstack:architect     2 hình dạng, chọn: Một chủ, Một cách, Biết ít
DÒ     /pstack:blast-radius  1 sự thật an toàn, chứng minh: Nói, Chỉ, Suy, Chạy, Xem
THỬ    /pstack:tdd           đỏ trước, xanh sau. Thà không có test còn hơn test tồi
VẶN    /pstack:interrogate   chỉ giữ lỗi đã chạy ra được. Không tự sửa
CHỨNG  prove-it-works        bằng chứng thật, không tin "build xanh"

QUÊN?  /pstack:poteto-help
CẤM    Shipping, Autopilot-full, "đi ngủ", "merge giùm". Merge = deploy production.
LUÔN   "Không merge. Dừng trước khi mở PR."
GATE   po-approved: chỉ owner gắn. Agent không merge.
```

---

## 🔗 Nguồn

| Nguồn | Link |
|---|---|
| 📦 `README` và mã nguồn `pstack` (repo HEAD `52d0bb0`, 2026-12-16) | <https://github.com/cursor/plugins/tree/main/pstack> |
| 🔌 Adapter cho `Claude Code` | <https://github.com/cursor/plugins/blob/main/pstack/docs/harness/claude-code.md> |
| 🧱 Bản dựng sẵn cho `Claude Code` | <https://github.com/cursor/plugins/tree/main/harness/pstack/claude-code> |
| 📚 Guide của tác giả, 10 trang | <https://github.com/cursor/plugins/tree/main/pstack/docs/guide> |
| 🚪 `poteto-mode` và 22 playbook | <https://github.com/cursor/plugins/tree/main/pstack/skills/poteto-mode> |
| 📖 `Claude Code`: cài và quản lý plugin | <https://code.claude.com/docs/en/plugins/install.md> |
| 📖 `Claude Code`: marketplace | <https://code.claude.com/docs/en/plugin-marketplaces.md> |
| 📖 `Claude Code`: skills | <https://code.claude.com/docs/en/skills.md> |
| 🔁 Bản port không chính thức `pstack-claude` (guide này **không dùng**) | <https://github.com/michael-denyer/pstack-claude> |
