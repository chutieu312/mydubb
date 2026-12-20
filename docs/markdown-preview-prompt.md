Nhiệm vụ: chỉnh màu cho extension Markdown Preview Enhanced (MPE) trong VS Code trên máy này, cho giống hệt máy gốc của tôi. Chỉ sửa đúng file CSS tùy chỉnh của MPE. Không cài, không gỡ, không sửa gì khác nếu tôi chưa đồng ý.

Kết quả mong muốn khi mở preview MPE (Ctrl+Shift+V, trên macOS là Cmd+Shift+V):
- Nền trang và nền khối trích dẫn (>): đen #000000. Khối trích dẫn giữ vạch xám #515151 bên trái.
- Mọi chữ thường, chữ in đậm, tiêu đề, chữ trong khối trích dẫn: một màu trắng dịu #E0E0E0.
- Chữ trong backtick (inline code): vàng dịu #E8C547, font-weight 600, nền xám tối #262626.
- Link: xanh #66D9EF.
- Khối code nhiều dòng (```) giữ nguyên màu của theme.

Các bước:

1. Kiểm tra MPE đã được cài chưa: chạy `code --list-extensions --show-versions` và tìm `shd101wyy.markdown-preview-enhanced`. Nếu chưa cài thì dừng lại và hỏi tôi, không tự cài. Ghi lại version.

2. Tìm file CSS tùy chỉnh toàn cục của MPE:
   - Nếu VS Code user settings có `markdown-preview-enhanced.configPath` thì file là `style.less` trong thư mục đó.
   - Nếu không, với MPE từ 0.8 trở lên: `~/.crossnote/style.less` (Windows: `%USERPROFILE%\.crossnote\style.less`). Bản cũ hơn dùng `~/.mume/style.less`.
   - Vị trí file settings của VS Code: Windows `%APPDATA%\Code\User\settings.json`, macOS `~/Library/Application Support/Code/User/settings.json`, Linux `~/.config/Code/User/settings.json`.
   - Nếu file `style.less` chưa tồn tại thì tạo mới, gồm khối `.markdown-preview.markdown-preview { }` ở bước 4.

3. Sao lưu file `style.less` hiện tại (nếu có) thành một bản copy cạnh nó, tên có thêm `.bak` và ngày hôm nay.

4. Thêm các quy tắc dưới đây vào BÊN TRONG khối `.markdown-preview.markdown-preview { ... }` có sẵn. Giữ nguyên mọi quy tắc tôi đã có. Nếu đã có quy tắc cho cùng phần tử (blockquote, a, code, strong, tiêu đề...) mà màu khác, đừng tự xóa: báo cho tôi và hỏi.

```less
  // Nền đen, mọi chữ thường chỉ một màu trắng
  background-color: #000000;
  color: #E0E0E0;

  strong, h1, h2, h3, h4, h5, h6, table th {
    color: #E0E0E0;
  }

  // Khối trích dẫn (dòng bắt đầu bằng >): nền đen, chữ trắng, giữ vạch xám bên trái
  blockquote {
    background-color: #000000;
    color: #E0E0E0;
    border-left-color: #515151;
  }

  // Link: xanh, khác hẳn màu vàng
  a {
    color: #66D9EF;
  }

  // Chữ trong backtick: vàng dịu, hơi đậm, nền xám tối.
  // Khối code nhiều dòng (pre > code) không bị ảnh hưởng.
  :not(pre) > code {
    color: #E8C547;
    font-weight: 600;
    background-color: #262626;
  }
```

5. Kiểm tra theme của MPE trong VS Code user settings. Máy gốc dùng:
   - `"markdown-preview-enhanced.previewTheme": "monokai.css"`
   - `"markdown-preview-enhanced.codeBlockTheme": "github-dark.css"`
   Nếu máy này đang dùng giá trị khác (đặc biệt là theme sáng, khi đó khối code nhiều dòng sẽ có nền sáng trên trang đen), hãy cho tôi biết giá trị hiện tại và hỏi tôi có muốn đổi cho giống máy gốc không. Chỉ đổi khi tôi đồng ý.

6. Báo cáo lại cho tôi:
   - Version MPE.
   - Đường dẫn file `style.less` đã sửa, và đường dẫn bản sao lưu.
   - Nội dung khối `.markdown-preview.markdown-preview { ... }` sau khi sửa.
   - Theme hiện tại, và đã đổi hay chưa.
   - Việc tôi cần làm để xem kết quả: đóng tab preview, mở lại bằng Ctrl+Shift+V. Nếu chưa thấy đổi màu thì chạy `Developer: Reload Window` rồi mở lại.
   - Cách quay lại như cũ: chép bản sao lưu đè lên `style.less`.