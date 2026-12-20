# 📘 Hướng dẫn Matt Pocock Skills: cài đặt và sử dụng cho MyDubb

> 👤 **Viết cho:** owner MyDubb, dùng `Claude Code` trong `VS Code` hoặc `Claude desktop app` trên `Windows 11`.
>
> 🔎 **Đã đối chiếu ngày 2026-12-16** với repo gốc `mattpocock/skills` (commit `0cf239c`, plugin version `1.3.2`) và tài liệu chính thức của `Claude Code`.
>
> ⚠️ Bộ skill này **cập nhật gần như mỗi ngày**. Trước khi cài, hãy xem lại `README` của repo.

---

## ⚡ 0. Nhớ nhanh trong 30 giây

Năm việc phía input của MyDubb ứng với **năm lệnh**. Câu để nhớ:

> 🧠 **Hỏi cho kỹ, Viết cho rõ, Chia cho nhỏ, Lọc cho gọn, Chẩn cho đúng.**

| | Chữ | Việc | Lệnh | Khi nào dùng |
|---|---|---|---|---|
| ❓ | `HỎI` | Làm rõ yêu cầu | `/grill-with-docs` | **Mỗi khi** có ý tưởng hay yêu cầu mới, trước mọi thứ khác |
| 📝 | `VIẾT` | Viết spec | `/to-spec` | **Ngay sau** khi hỏi xong, trong **cùng session** |
| ✂️ | `CHIA` | Chia ticket | `/to-tickets` | Khi **đã có spec** |
| 🗂️ | `LỌC` | Triage | `/triage` | Khi có nhiều issue cần **phân loại** hoặc xem lại |
| 🩺 | `CHẨN` | Chẩn đoán bug | `/diagnosing-bugs` | Khi có **bug**, lỗi, test fail hoặc chậm bất thường |

**Hai điều cần nhớ thêm:**

- 🧭 **Quên nên dùng lệnh nào?** Gõ `/ask-matt` và mô tả tình huống. Skill này chỉ cho bạn nên dùng skill nào.
- 🔧 **Bước đầu tiên, chỉ làm một lần cho mỗi repo:** `/setup-matt-pocock-skills`. Chưa chạy bước này thì các skill khác sẽ báo bạn quay lại chạy nó.

**Luồng chuẩn mà tác giả khuyên dùng:**

```text
/grill-with-docs  ->  /to-spec  ->  /to-tickets  ->  /implement  ->  /code-review  ->  /retro
   HỎI                 VIẾT          CHIA            (làm)           (soát)           (rút kinh nghiệm)
```

> 📌 Với MyDubb, phần `/implement` và `/code-review` được **thay bằng `pstack`** (xem `docs/mydubb-handover.md`, mục 4). Guide này chỉ dạy kỹ **phía input**.

---

## 🧩 1. Matt Pocock Skills là gì

- Là một bộ **skill**, tức là các file hướng dẫn `SKILL.md` dạy coding agent làm việc theo quy trình.
- Nó **không phải agent** và **không có model riêng**.
- **Tác giả:** Matt Pocock. **Giấy phép:** `MIT`. **Repo:** <https://github.com/mattpocock/skills>.
- Bộ có **27 skill**, chia làm **hai loại**. Hiểu điểm này sẽ đỡ bối rối khi dùng:

| Loại | Ai gọi | Ví dụ |
|---|---|---|
| 🙋 `user-invoked` | **Chỉ bạn** gọi, bằng cách gõ lệnh `/...`. Agent không tự gọi được | `grill-with-docs`, `to-spec`, `to-tickets`, `triage`, `implement`, `setup-matt-pocock-skills` |
| 🤖 `model-invoked` | Bạn gọi được, và **agent cũng tự dùng** khi thấy hợp | `diagnosing-bugs`, `tdd`, `grilling`, `domain-modeling`, `code-review` |

- 🔗 **Các skill gọi lẫn nhau.** Ví dụ `grill-with-docs` thực ra chỉ gọi hai skill `grilling` và `domain-modeling`.
  - Vì vậy **không cài lẻ từng skill**: cài lẻ `grill-with-docs` thì nó **sẽ không chạy**.
- ✏️ Tác giả viết rõ trong `README` rằng bạn **nên sửa các skill cho hợp với mình** ("Hack around with them. Make them your own").

---

## 🧰 2. Trước khi cài

### 💻 2.1. Máy cần có gì

| Thứ cần có | Trạng thái trên máy owner (kiểm tra 2026-12-16) |
|---|---|
| `Claude Code` (`VS Code` extension hoặc `desktop app`) | ✅ Đang dùng |
| GitHub CLI `gh`, đã đăng nhập | ✅ Bản `2.97.0`. Từ bản `2.94` trở lên, `gh` hỗ trợ quan hệ `blocked by` giữa các issue, nên `/to-tickets` dùng được tính năng này |
| `Node.js` `22.20` trở lên và `npx` (chỉ cần cho **cách B**, mục 3) | ✅ `Node` `22.23.5` |
| Lệnh `claude` trong terminal (**không bắt buộc**) | ⚠️ Không tìm thấy trong `Git Bash`. Có thể làm mọi việc trong giao diện `VS Code` hoặc `desktop app` thay cho lệnh này |

### ⚖️ 2.2. Quyết định phải có trước

- `docs/mydubb-handover.md`, **mục 10, quyết định số 1:** chọn cách đưa bộ skill vào project.
- Mục 3 dưới đây so sánh **ba cách**.
- **Việc cài đặt là quyết định của owner.** Agent không tự cài.

---

## 📦 3. Ba cách cài: chọn một

> ⚠️ Tác giả dặn: **mỗi agent chỉ chọn một cách.** Cài cả plugin lẫn bản copy thì mọi skill sẽ **xuất hiện hai lần**.

| | 🔌 A. Plugin | 📂 B. Copy vào repo, ghim commit | ✍️ C. Tự viết custom skill |
|---|---|---|---|
| **Tự cập nhật** | ⚠️ **Có**, mặc định bật | ✅ Không, chỉ khi bạn chạy lệnh | ✅ Không |
| **File nằm ở đâu** | Thư mục plugin của `Claude Code`, ngoài repo | Trong repo: `.claude/skills/` | Trong repo: `.claude/skills/` |
| **Sửa được không** | Không nên sửa | ✅ Sửa thoải mái | ✅ Bạn tự viết toàn bộ |
| **Công sức** | Ít nhất | Ít | Nhiều nhất: khoảng **29 file nguồn** phải viết lại và đối chiếu |
| **Đúng ý "đóng băng"** | Chỉ khi **tắt auto-update** | ✅ **Đúng** | ✅ **Đúng** |
| **Đúng ý "viết bằng lời của owner"** | ❌ Không | ⚠️ Không, nhưng **sửa dần được** | ✅ **Đúng** |

> 💡 **Gợi ý cho MyDubb:** **cách B** là điểm khởi đầu an toàn nhất.
> - File **đúng y bản gốc**, nên không sót hành vi.
> - **Đóng băng bằng git.**
> - Bạn **sửa dần** bằng lời của mình qua từng PR. Nếu sau này muốn viết lại hoàn toàn thì chuyển sang **cách C**.

### 🔌 3.1. Cách A: cài plugin

**1️⃣ Cài:**

- **Trong `VS Code`:** gõ `/plugins` trong khung chat `Claude Code`, tìm `mattpocock-skills` trong marketplace `claude-plugins-official`, rồi cài.
- **Trong `Claude desktop app`:** bấm nút **+** cạnh ô nhập, chọn **Plugins** hoặc **Add plugins**.
- **Nếu có lệnh `claude` trong terminal:**

  ```powershell
  claude plugin install mattpocock-skills@claude-plugins-official --scope project
  ```

  - `--scope project` ghi plugin vào `.claude/settings.json` của repo.
  - Không có cờ này thì mặc định là `user`: plugin bật cho **mọi project** của bạn, ghi trong `~/.claude/settings.json`.

**2️⃣ Tắt auto-update** (nếu muốn đóng băng):

- Gõ `/plugin` → mở tab **Marketplaces** → chọn `claude-plugins-official` → **tắt auto-update**.
- ⚠️ Công tắc này áp dụng cho **cả marketplace**, tức **mọi plugin** cài từ đó, không riêng plugin này.

**3️⃣ Gọi lệnh:**

- Skill của plugin **có tiền tố tên plugin**, ví dụ `/mattpocock-skills:grill-with-docs`.
- Cách chắc chắn nhất: gõ `/` rồi **chọn trong danh sách** hiện ra.

**4️⃣ Gỡ:**

- Gõ `/plugin` → tab **Installed** → chọn plugin → **uninstall**.
- Hoặc trong terminal:

  ```powershell
  claude plugin uninstall mattpocock-skills@claude-plugins-official --scope project
  ```

### 📂 3.2. Cách B: copy file vào repo bằng `npx skills`, ghim commit

- Công cụ `skills` (trang `skills.sh`, mã nguồn `vercel-labs/skills`) **chép file skill thẳng vào project**.
- Sau đó file **thuộc về repo của bạn**: không tự cập nhật, sửa được, commit được.
- Công cụ cần `Node` `22.20` trở lên; máy owner có `22.23.5` ✅.

> 📌 `README` của Matt Pocock hướng người dùng `Claude Code` sang **cách A**, và để `npx skills` cho các agent khác. Công cụ vẫn hỗ trợ `Claude Code` với mã agent `claude-code`, nên cách này **dùng được**, chỉ là không phải đường tác giả nêu đầu tiên.

**🧠 Ba điều nên biết trước:**

| Điều | Chi tiết |
|---|---|
| 🔗 **Mặc định là link, không phải copy** | Không có cờ `--copy` thì bản thật nằm ở `.agents/skills/<tên>`, còn `.claude/skills/<tên>` chỉ là một `junction` trỏ tới đó. Thêm `--copy` thì file được chép thẳng vào `.claude/skills/`, độc lập hoàn toàn. Để đóng băng, **luôn dùng `--copy`** |
| 📡 **Có telemetry** | Công cụ gửi telemetry ẩn danh theo mặc định. Tắt bằng `DISABLE_TELEMETRY` ở bước 2 |
| 🔒 **`skills-lock.json`** | Ghi ở gốc repo. Với mỗi skill, lưu: repo nguồn, **SHA của commit gốc**, đường dẫn skill, mã hash các file, chế độ cài. Tài liệu của công cụ dặn **commit file này** |

**🪜 Các bước:**

**1️⃣ Tạo branch mới trước**, vì lệnh này ghi file vào repo:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git switch -c docs/mattpocock-skills
```

**2️⃣ Tắt telemetry** cho cửa sổ `PowerShell` này (không bắt buộc):

```powershell
$env:DISABLE_TELEMETRY="1"
```

**3️⃣ Xem trước danh sách skill**, chưa cài gì:

```powershell
npx skills@1.11.0 add mattpocock/skills -a claude-code --list
```

**4️⃣ Chép toàn bộ skill** vào repo, dạng copy, không hỏi lại:

```powershell
npx skills@1.11.0 add mattpocock/skills -a claude-code -s '*' --copy -y
```

| Phần của lệnh | Ý nghĩa |
|---|---|
| `@1.11.0` | Ghim phiên bản công cụ `skills` (bản mới nhất ngày 2026-12-14), để chạy lại cho ra cùng kết quả |
| `-a claude-code` | Cài cho `Claude Code` |
| `-s '*'` | Lấy **mọi skill**. Nên lấy toàn bộ vì các skill gọi lẫn nhau, và phải có `setup-matt-pocock-skills` |
| `--copy` | **Chép thật**, không tạo link |
| `-y` | Bỏ qua các câu hỏi xác nhận. Bỏ cờ này nếu muốn tự chọn từng bước |

**5️⃣ Kiểm tra kết quả:**

```powershell
git status
```

- ✅ Phải thấy thư mục `.claude/skills/` với các skill mới và file `skills-lock.json`.
- ❌ Nếu thấy thêm `.agents/skills/` thì lệnh đã chạy **thiếu `--copy`**.

**6️⃣ Commit** cả `.claude/skills/` và `skills-lock.json`, rồi mở PR theo `docs/WORKFLOW.md`.

**📌 Ghim một commit cụ thể của repo nguồn** (tùy chọn):

- **Không cần làm gì thêm cũng đã đóng băng:** `skills-lock.json` ghi SHA gốc, và file nằm trong git nên không tự đổi.
- Nếu muốn lấy **đúng một commit cũ**, `README` của Matt Pocock hướng dẫn cho **từng skill**, bằng đường dẫn chứa SHA đầy đủ 40 ký tự:

  ```powershell
  npx skills@1.10.1 add https://github.com/mattpocock/skills/tree/<full-sha>/skills/engineering/domain-modeling --copy
  ```

- ⚠️ Tài liệu của công cụ có nhắc cú pháp `owner/repo@<sha>` để ghim cả repo, nhưng chưa giải thích rõ cách nó phân biệt với cú pháp chọn skill. **Chưa kiểm chứng được**, nên chưa khuyên dùng.

**🔄 Cập nhật về sau** (chỉ khi bạn muốn):

1. **Commit hết thay đổi trước**, để có điểm quay lại.
2. Xem có bản mới không. Lệnh này **không ghi gì xuống đĩa**:

   ```powershell
   npx skills@1.11.0 check
   ```

3. Cập nhật:

   ```powershell
   npx skills@1.11.0 update
   ```

4. **Xem kỹ thay đổi** trước khi commit:

   ```powershell
   git diff
   ```

> ⚠️ Tài liệu của công cụ nói skill bạn đã sửa sẽ được giữ nguyên. Nhưng với chế độ `--copy`, việc phát hiện chỗ đã sửa **chưa được kiểm chứng**, nên **luôn xem `git diff`**.

### ✍️ 3.3. Cách C: tự viết custom skill

- Bạn **viết lại toàn bộ** bằng lời của mình, đặt trong `.claude/skills/<tên-skill>/SKILL.md` và commit vào repo.
- `Claude Code` **tự nhận skill mới** trong thư mục này, không cần khởi động lại. Nếu không thấy thì gõ `/reload-skills`.
- Muốn **đủ hành vi như bản gốc** thì phải viết cả các skill phụ mà bản gốc gọi tới, và **lập bảng đối chiếu** từng quy tắc.
- Kế hoạch chi tiết đã được trình bày ngày 2026-12-16; nó **chưa được duyệt**.

---

## ⚙️ 4. Bước bắt buộc sau khi cài: `/setup-matt-pocock-skills`

> 🔁 Chạy **một lần cho mỗi repo**, trên **một branch riêng**, vì nó **ghi file vào repo**.

### 🔍 4.1. Nó làm gì

**1️⃣ Khám phá repo:** đọc `git remote`, xem có `CLAUDE.md` hay `AGENTS.md` chưa, có glossary và `docs/adr/` chưa.

**2️⃣ Hỏi bạn ba phần, mỗi lần một phần.** Nó luôn đưa sẵn **đáp án khuyên dùng**, bạn chỉ cần trả lời `yes`:

| Phần | Hỏi gì | ✅ Trả lời cho MyDubb | File được ghi |
|---|---|---|---|
| 🗃️ A. Issue tracker | Ticket lưu ở đâu: GitHub, GitLab, file local hay loại khác | **GitHub** (`chutieu312/mydubb`) | `docs/agents/issue-tracker.md` |
| 🏷️ B. Triage labels | Giữ 5 label mặc định không | **Yes**: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix` | `docs/agents/triage-labels.md` |
| 📚 C. Domain docs | Glossary và ADR để đâu | Mặc định: `GLOSSARY.md` ở **gốc repo** và `docs/adr/`. Phần này **không hỏi** nếu repo chỉ có một miền nghiệp vụ | `docs/agents/domain.md` |

**3️⃣ Cho bạn xem bản nháp** trước khi ghi, và cho sửa.

**4️⃣ Ghi file:**

- Thêm khối `## Agent skills` vào `CLAUDE.md` hoặc `AGENTS.md`.
  - MyDubb **chưa có cả hai**, nên nó sẽ hỏi bạn tạo file nào. Chọn **`CLAUDE.md`**, khớp với Stage 0 trong handover.
- Ghi ba file trong `docs/agents/`.
- ⚠️ **Tạo label trên GitHub** bằng `gh label create` cho những label repo chưa có. Đây là **thay đổi thật trên GitHub**, không chỉ là file trong máy.

### ⚠️ 4.2. Ba điểm phải để ý với MyDubb

| # | Điểm | Chi tiết |
|---|---|---|
| 1 | 📚 **Hai file glossary khác nhau** | `docs/GLOSSARY.md` của MyDubb là glossary **thuật ngữ dịch**, dữ liệu của sản phẩm. Skill này lại tạo một `GLOSSARY.md` ở **gốc repo** để ghi **thuật ngữ nghiệp vụ** dùng khi trao đổi với agent. Khi setup, hãy nói rõ cho agent biết, và bảo nó ghi điểm này vào `docs/agents/domain.md` để agent sau **không nhầm hai file** |
| 2 | 🚦 **`ready-for-agent` không phải gate** | `/to-spec` và `/to-tickets` **tự gắn** label này. **Gate thật là `po-approved`**, do bạn tạo và **chỉ bạn gắn** (handover, mục 8). Setup **không tạo** `po-approved` |
| 3 | 🎯 **Kiểm tra repo đích** | Skill chỉ được tạo issue trong repo của bạn. Kiểm tra bằng lệnh dưới đây; kết quả phải là `chutieu312/mydubb` |

```powershell
gh repo view --json nameWithOwner
```

> 💡 Sau này muốn đổi gì thì **sửa thẳng** các file `docs/agents/*.md`. Chỉ chạy lại setup khi muốn **đổi issue tracker** hoặc **làm lại từ đầu**.

---

## 🛠️ 5. Dùng từng skill

Mỗi skill dưới đây trả lời bốn câu: ⏰ **khi nào dùng**, ⌨️ **gọi thế nào**, ⚙️ **nó làm gì**, 📍 **kết quả nằm ở đâu**.

### ❓ 5.1. `HỎI`: `/grill-with-docs`

**⏰ Khi nào dùng:** **mỗi lần** bắt đầu một thay đổi, kể cả thay đổi nhỏ. Đây là skill **nổi tiếng nhất** của bộ, và tác giả khuyên dùng mọi lúc.

**⌨️ Gọi thế nào:** gõ lệnh, kèm mô tả ý tưởng bằng lời của bạn, **tiếng Việt cũng được**. Ví dụ minh họa, không phải story có thật:

```text
/grill-with-docs Tôi muốn thêm nút tải bản dịch dạng .txt bên cạnh nút tải MP3 trong Studio.
```

**⚙️ Nó làm gì:**

1. 🌳 Vẽ một **cây quyết định**: mỗi quyết định kéo theo các quyết định con.
2. 🔁 Hỏi theo **vòng**. Mỗi vòng hỏi **tất cả** câu hỏi đã có thể trả lời ngay. Mỗi câu được **đánh số** và kèm sẵn **đáp án nó khuyên**:

   ```text
   ❓ Q1 - Định dạng file: chỉ bản dịch, hay cả bản gốc tiếng Anh?
   ➡️ Chỉ bản dịch.
   ```

3. 👍 Câu hỏi được viết để bạn chỉ cần trả lời `yes` là **đồng ý với đáp án khuyên dùng**.
4. 🔎 **Sự thật thì agent tự tra**, ví dụ code đang làm gì hay file nào tồn tại. **Quyết định thì để bạn chọn.**
5. ⚔️ Trong lúc hỏi, nó **đối chiếu từ ngữ** của bạn với glossary và với code, chỉ ra chỗ mâu thuẫn, và đưa ra **ví dụ cụ thể** để thử ranh giới giữa các khái niệm.
6. 🏁 Xong khi **không còn nhánh nào bỏ ngỏ**. Nó **không làm gì tiếp** cho tới khi bạn xác nhận hai bên đã hiểu giống nhau.

**📍 Kết quả nằm ở đâu:**

- 📚 Thuật ngữ đã chốt được ghi **ngay** vào `GLOSSARY.md` ở gốc repo. File này **chỉ chứa định nghĩa**, không chứa chi tiết code.
- 🏛️ Một ADR (`docs/adr/0001-....md`) **chỉ** được đề nghị khi quyết định có **đủ cả ba điều**:
  - **khó đảo ngược**,
  - người đọc sau **sẽ ngạc nhiên** nếu thiếu bối cảnh,
  - là một **đánh đổi thật** giữa nhiều phương án.

  Vì vậy **phần lớn session không tạo ADR nào**.
- 📄 File **chỉ được tạo khi có nội dung** để ghi.

> 💡 **Mẹo:**
> - Trả lời gọn theo số câu: `Q1 yes. Q2: không, chỉ cho tài khoản đã đăng nhập. Q3 yes.`
> - Muốn agent hỏi bằng tiếng Việt thì nói thẳng: "Hãy hỏi tôi bằng tiếng Việt."
> - `/grill-me` **giống hệt** nhưng **không ghi file nào**. Dùng nó cho việc không liên quan code.

### 📝 5.2. `VIẾT`: `/to-spec`

**⏰ Khi nào dùng:** **ngay sau** khi hỏi xong, **trong cùng session**, vì nó dùng chính cuộc trò chuyện vừa rồi.

**⌨️ Gọi thế nào:**

```text
/to-spec
```

**⚙️ Nó làm gì:**

1. 🤐 **Không hỏi thêm.** Nó chỉ **tổng hợp** những gì đã bàn.
2. 📖 Đọc repo để hiểu hiện trạng, dùng **đúng từ trong glossary**, và tôn trọng các ADR liên quan.
3. 🧪 Đề xuất các `seam` để test, tức là các **ranh giới công khai** nơi test quan sát hành vi. Ưu tiên `seam` có sẵn, **càng ít càng tốt**. **Nó hỏi bạn xác nhận phần này.**
4. 📋 Viết spec theo mẫu **bảy phần**:

| Phần | Nội dung |
|---|---|
| `Problem Statement` | Vấn đề, nhìn từ phía người dùng |
| `Solution` | Giải pháp, nhìn từ phía người dùng |
| `User Stories` | Danh sách **rất dài**, dạng "As an ..., I want ..., so that ..." |
| `Implementation Decisions` | Module nào đổi, interface, API contract, schema. **Không** ghi đường dẫn file hay đoạn code, vì chúng lỗi thời nhanh |
| `Testing Decisions` | Thế nào là test tốt, module nào được test, test tương tự đã có |
| `Out of Scope` | Những gì **không làm** |
| `Further Notes` | Ghi chú thêm |

5. 🚀 Đăng spec thành **một GitHub issue** và gắn label `ready-for-agent`.

**📍 Kết quả nằm ở đâu:** một issue mới trên GitHub. **Ghi lại số issue**, ví dụ `#123`, để dùng ở bước sau.

### ✂️ 5.3. `CHIA`: `/to-tickets`

**⏰ Khi nào dùng:** khi **đã có spec** hoặc một kế hoạch đủ rõ.

**⌨️ Gọi thế nào:** truyền **số issue của spec**:

```text
/to-tickets #123
```

**⚙️ Nó làm gì:**

1. 📖 Đọc spec, gồm cả phần thân và comment.
2. 🧹 Tìm chỗ nên **dọn code trước** để việc chính dễ hơn ("make the change easy, then make the easy change").
3. 🔪 Chia thành các **ticket lát dọc** (`tracer bullet`). Quy tắc:

| Quy tắc | Ý nghĩa |
|---|---|
| ↕️ **Đi xuyên mọi tầng** | Mỗi ticket chạm database, API, UI và test. **Không** chia theo tầng kiểu "ticket 1 làm hết backend" |
| ✅ **Kiểm tra được ngay** | Mỗi ticket xong là chạy thử hoặc kiểm tra được |
| 🧠 **Vừa một session** | Mỗi ticket vừa sức **một session mới** của agent |
| ⛓️ **Ghi rõ `blocked by`** | Mỗi ticket ghi nó bị chặn bởi ticket nào |
| 🔁 **Ngoại lệ: thay đổi lan rộng** | Ví dụ đổi tên một cột: làm theo kiểu `expand` → `migrate` → `contract`. Thêm dạng mới cạnh dạng cũ, chuyển dần nơi gọi theo từng đợt, cuối cùng xóa dạng cũ |

4. 🙋 **Hỏi bạn duyệt** danh sách:
   - Độ to nhỏ đã hợp chưa?
   - Quan hệ `blocked by` có đúng không?
   - Có nên gộp hay tách ticket nào không?

   Nó sửa **tới khi bạn đồng ý**.
5. 🚀 Đăng mỗi ticket thành một issue, theo thứ tự **ticket chặn đứng trước**:
   - dùng quan hệ `blocked by` có sẵn của GitHub,
   - gắn ticket làm `sub-issue` của spec,
   - gắn label `ready-for-agent`.
6. 🔒 **Không đóng và không sửa** issue spec gốc.

**📍 Kết quả nằm ở đâu:** các issue mới trên GitHub. Mỗi issue có ba phần: `What to build`, `Acceptance criteria` và `Blocked by`.

> 👉 **Bước của bạn sau đó:** đọc từng ticket, rồi **tự gắn `po-approved`** cho ticket được phép làm.

### 🗂️ 5.4. `LỌC`: `/triage`

**⏰ Khi nào dùng:** khi có issue mới chưa phân loại, issue đang chờ thêm thông tin, hoặc bạn muốn biết **agent có thể nhận việc gì**.

**⌨️ Gọi thế nào:** gõ lệnh rồi **nói bằng lời thường**. Ví dụ:

```text
/triage Cho tôi xem những gì cần tôi chú ý
/triage Xem issue #42
/triage Chuyển #42 sang ready-for-agent
/triage Ticket nào sẵn sàng cho agent?
```

**🏷️ Hai nhóm label nó dùng:**

- **Loại**, mỗi issue **một cái**: `bug` hoặc `enhancement`.
- **Trạng thái**, mỗi issue **một cái**:

```text
(chưa có label) -> needs-triage -> needs-info      (chờ người báo bổ sung; có trả lời thì quay về needs-triage)
                                -> ready-for-agent (đủ rõ, agent làm được)
                                -> ready-for-human (cần người làm)
                                -> wontfix         (không làm)
```

**⚙️ Nó làm gì khi xem một issue:**

1. 📖 **Đọc toàn bộ** issue và comment. Kiểm tra tính năng **đã có sẵn** trong code chưa, và yêu cầu này **đã từng bị từ chối** chưa (thư mục `.out-of-scope/`).
2. 💬 **Đề xuất** loại và trạng thái kèm lý do, rồi **chờ bạn quyết**.
3. 🔬 **Kiểm chứng:** với bug thì **tự tái hiện** theo các bước người báo đưa ra.
4. ❓ Nếu yêu cầu còn mơ hồ thì **hỏi bạn theo vòng**, giống `/grill-with-docs`.
5. ✅ Áp kết quả:

| Kết quả | Việc nó làm |
|---|---|
| `ready-for-agent` | Viết một **agent brief** vào comment |
| `needs-info` | Viết `Triage Notes`: phần đã rõ và **câu hỏi cụ thể** cho người báo |
| `wontfix` | Đóng issue. Nếu là đề xuất tính năng bị từ chối thì ghi thêm vào `.out-of-scope/` |

6. 🤖 Mọi comment nó viết đều **mở đầu bằng dòng ghi chú** rằng nội dung do AI tạo ra trong lúc triage.

> ⚡ **Đổi trạng thái nhanh:** nói "Chuyển #42 sang `ready-for-agent`". Nó **tin lời bạn**, nói rõ sẽ làm gì, rồi làm, không hỏi thêm.

### 🩺 5.5. `CHẨN`: `/diagnosing-bugs`

**⏰ Khi nào dùng:** bug khó, lỗi bất thường, test fail, hoặc chậm bất thường.

**⌨️ Gọi thế nào:** đây là skill `model-invoked`, nên chỉ cần nói **"diagnose this"** hoặc **"debug this"** là agent tự dùng. Gõ `/diagnosing-bugs` cũng được.

**🧠 Sáu phase, nhớ bằng câu: "Lặp, Thu, Đoán, Đo, Sửa, Dọn"**

| Phase | Tên | Việc chính | Chỉ được đi tiếp khi |
|---|---|---|---|
| 1 | 🔁 `Lặp`: dựng vòng phản hồi | Tạo **một lệnh** chạy được, **đỏ đúng với bug này**: một test fail, một lệnh `curl`, một script `Playwright`... | Lệnh **đã chạy thật** ít nhất một lần, kết quả **ổn định**, chạy trong **vài giây**, và agent **tự chạy được** |
| 2 | 🎯 `Thu`: tái hiện và thu nhỏ | Chạy lệnh, xác nhận lỗi **đúng như người dùng mô tả**, rồi bỏ dần từng thứ không cần thiết | Bỏ thêm bất kỳ thứ gì thì lỗi biến mất |
| 3 | 💭 `Đoán`: giả thuyết | Đưa ra **3 tới 5 giả thuyết** có xếp hạng, mỗi cái kèm dự đoán kiểm chứng được. **Cho bạn xem trước khi thử** | Có danh sách xếp hạng |
| 4 | 📏 `Đo`: gắn đo đạc | Mỗi lần chỉ đổi **một biến**. Log debug gắn nhãn riêng, ví dụ `[DEBUG-a4f2]`, để dọn bằng một lệnh `grep` | Tìm ra giả thuyết đúng |
| 5 | 🔧 `Sửa`: sửa kèm test | Viết **test hồi quy trước khi sửa**, nếu có `seam` phù hợp. Xem test fail → sửa → xem test pass | Test pass và lệnh ở phase 1 **hết đỏ** |
| 6 | 🧹 `Dọn`: dọn dẹp | Xóa log debug và code thử. Ghi **giả thuyết đúng** vào commit hoặc PR | Đủ checklist |

> ❗ **Điểm quan trọng nhất:** **không có lệnh tái hiện thì không đoán.** Không dựng được vòng phản hồi thì agent phải **dừng**, nói rõ đã thử những gì, và hỏi bạn môi trường tái hiện hoặc log.

> 🔐 Skill này cũng bắt agent **che mọi secret** thành `<REDACTED>` khi hiển thị lệnh và kết quả.

### 🚫 5.6. Phía output của bộ (MyDubb không dùng trong luồng chính)

Biết để **không gọi nhầm**:

| Lệnh | Việc |
|---|---|
| `/implement` | Build theo spec hoặc ticket, dùng `/tdd` ở các `seam` đã thống nhất, commit, rồi tự gọi `/code-review` |
| `/tdd` | Vòng **đỏ rồi xanh**: viết test fail trước, rồi viết vừa đủ code để pass. Mỗi vòng **một `seam`, một test**. Chỉ test ở `seam` **đã được bạn xác nhận** |
| `/code-review` | Review theo **hai trục chạy song song**: code có đúng chuẩn của repo không, và có làm đúng spec không |
| `/implement-spec` | Làm cả spec trên một `integration branch`, chạy nhiều subagent song song |

> 📌 Handover MyDubb dùng **`pstack`** cho phần này.
>
> ⚠️ `Claude Code` của bạn **đã có sẵn một lệnh `/code-review` riêng**. Nếu cài plugin thì lệnh của Matt Pocock mang tiền tố `/mattpocock-skills:code-review`, nên hãy **chọn đúng** trong danh sách.

### 🧭 5.7. Các skill khác nên biết

| Lệnh | Dùng khi |
|---|---|
| `/ask-matt` | 🧭 **Không nhớ nên dùng skill nào**: mô tả tình huống, nó chỉ đường |
| `/grill-me` | ❓ Muốn được hỏi kỹ về một kế hoạch **không liên quan code** |
| `/wayfinder` | 🗺️ Việc **quá lớn** so với một session: lập một "bản đồ" các ticket quyết định trên GitHub rồi giải từng cái |
| `/improve-codebase-architecture` | 🏗️ Tìm chỗ nên cải thiện thiết kế code. Tác giả khuyên chạy **vài ngày một lần**. Nó chỉ khảo sát, **không tự sửa** |
| `/handoff` | 📦 Nén cuộc trò chuyện thành tài liệu bàn giao cho session sau |
| `/retro` | 🔍 Cuối session: đề xuất cải thiện môi trường làm việc của agent, việc nghiêm trọng nhất xếp đầu |
| `/wait-what` | 🤔 Không hiểu một câu trả lời: agent giải thích lại bằng lời dễ hiểu hơn |
| `/to-questionnaire` | 📮 Cần hỏi một người khác: tạo bảng câu hỏi để họ điền |
| `/teach` | 🎓 Muốn học một chủ đề mới qua nhiều buổi |

---

## 🗺️ 6. Quy trình mẫu cho một story nhỏ của MyDubb

> ☀️ Làm **ban ngày**, bạn **ngồi theo dõi**.

| Bước | Bạn gõ hoặc làm | Bạn nhận được | 👤 Ai quyết |
|---|---|---|---|
| 1️⃣ | Mở một session `Claude Code` **mới** trong thư mục `mydubb` | Session sạch | |
| 2️⃣ | `/grill-with-docs` kèm mô tả story bằng tiếng Việt | Các vòng câu hỏi. Có thể thêm `GLOSSARY.md` và ADR | **Bạn** trả lời từng câu |
| 3️⃣ | `/to-spec` | Một issue spec trên GitHub, ví dụ `#123`, có label `ready-for-agent` | **Bạn** xác nhận các `seam` test |
| 4️⃣ | `/to-tickets #123` | Danh sách ticket để duyệt, rồi các issue ticket | **Bạn** duyệt cách chia |
| 5️⃣ | Đọc ticket trên GitHub, gắn `po-approved` cho ticket được làm | Ticket đủ điều kiện cho agent | 🔒 **Chỉ bạn** |
| 6️⃣ | Phía output theo `pstack` (ngoài phạm vi guide này) | PR | Bạn review và merge |
| 7️⃣ | Nếu `GLOSSARY.md` hoặc `docs/adr/` có thay đổi: commit trên branch và mở PR | PR tài liệu | Bạn merge |

> 🩺 Có bug giữa chừng thì nói **"diagnose this"** để agent chạy sáu phase ở mục 5.5.

---

## 🆘 7. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | ✅ Cách xử lý |
|---|---|---|
| Skill báo phải chạy `/setup-matt-pocock-skills` | Repo chưa được setup | Chạy setup như mục 4 |
| Gõ `/grill-with-docs` không thấy lệnh | Plugin đặt **tiền tố tên plugin** trước tên skill, hoặc chưa nạp skill | Gõ `/` rồi tìm trong danh sách. Với skill trong repo, gõ `/reload-skills` |
| Mỗi skill **hiện hai lần** | Cài **cả plugin lẫn bản copy** | Gỡ một trong hai |
| `/grill-with-docs` không chạy | Chỉ cài lẻ skill này, **thiếu** `grilling` và `domain-modeling` | Cài **cả bộ** |
| Agent tự gắn `ready-for-agent` | Đây là **hành vi đúng** của `/to-spec` và `/to-tickets` | Không cần làm gì. **Gate thật là `po-approved`** |
| Issue được tạo **nhầm repo** | `gh` trỏ sang repo khác, thường gặp khi làm trong fork | Kiểm tra bằng `gh repo view --json nameWithOwner` trước khi chạy |
| Agent sửa nhầm `docs/GLOSSARY.md` | Nhầm glossary thuật ngữ dịch với glossary nghiệp vụ | Ghi rõ sự khác nhau trong `docs/agents/domain.md` (mục 4.2) |
| Skill **thay đổi so với hôm qua** | Plugin **tự cập nhật** | Tắt auto-update (mục 3.1) hoặc dùng **cách B** |
| Repo có thêm thư mục `.agents/skills/` | Chạy `npx skills add` **thiếu cờ `--copy`**, nên `.claude/skills/` chỉ là link | Xóa cả hai thư mục vừa tạo, chạy lại lệnh **có `--copy`** (mục 3.2) |
| Agent **đoán nguyên nhân bug ngay** mà không có lệnh tái hiện | Đi sai quy trình của skill | Nhắc: "Theo `diagnosing-bugs`, dựng feedback loop trước" |

---

## 🃏 8. Thẻ nhớ cuối

```text
CÀI MỘT LẦN    chọn A (plugin) hoặc B (copy, ghim commit) hoặc C (tự viết). Chỉ chọn một.
               B: npx skills@1.11.0 add mattpocock/skills -a claude-code -s '*' --copy -y
SETUP MỘT LẦN  /setup-matt-pocock-skills   GitHub, 5 label mặc định, CLAUDE.md

HỎI   /grill-with-docs   hỏi theo vòng, "yes" để nhận đáp án khuyên dùng
VIẾT  /to-spec           không hỏi thêm, ra 1 issue spec
CHIA  /to-tickets #N     lát dọc, có "blocked by", bạn duyệt rồi mới đăng
LỌC   /triage            nói bằng lời thường: "cho tôi xem việc cần chú ý"
CHẨN  "diagnose this"    Lặp, Thu, Đoán, Đo, Sửa, Dọn

QUÊN?  /ask-matt
GATE   po-approved: chỉ owner gắn. ready-for-agent KHÔNG phải gate.
```

---

## 🔗 Nguồn

| Nguồn | Link |
|---|---|
| 📦 `README` và mã nguồn (commit `0cf239c`, 2026-12-16) | <https://github.com/mattpocock/skills> |
| 🔌 Trang plugin | <https://claude.com/plugins/mattpocock-skills> |
| ✍️ Bài của tác giả về `grill-with-docs` | <https://aihero.dev/skills-grill-with-docs> |
| 📖 `Claude Code`: cài và quản lý plugin | <https://code.claude.com/docs/en/plugins/install.md> |
| 📖 `Claude Code`: skills | <https://code.claude.com/docs/en/skills.md> |
| 🧰 Công cụ `skills`: các lệnh | <https://github.com/vercel-labs/skills/blob/main/docs/commands.md> |
| 🧰 Công cụ `skills`: danh sách agent | <https://github.com/vercel-labs/skills/blob/main/docs/agents.md> |
| 📡 Công cụ `skills`: telemetry | <https://skills.sh/docs/cli> |
