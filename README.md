# Novel Studio 1.1.0

**[Tiếng Việt](#tiếng-việt) · [English](#english)** | Windows 10 / 11

Viết tiểu thuyết, xây dựng thế giới truyện và biên tập bản thảo.

Write your novel, build your story world, and revise your manuscript.

**Tải về / Download** · Releases → v1.1.0 → Assets → `NovelStudioSetup.exe`

![Novel Studio — Giao diện soạn thảo với danh sách chương và thanh công cụ / Writing workspace with chapter list and formatting toolbar](icons-preview.png)

## Tiếng Việt

**Mới trong 1.1.0** · Bấm vào lề trái khi mũi tên hướng sang phải để chọn một dòng văn bản hoặc một hàng bảng. Chọn ảnh, Shape, Icon, SmartArt hay biểu đồ rồi nhấn **Delete** hoặc **Backspace** để xóa. **Ctrl+Z** hoàn tác thao tác vừa thực hiện.

[English ↓](#english) · [Nhật ký phát hành](CHANGELOG.md#tiếng-việt)

### Bàn phím điện thoại

1. Giữ máy tính thức và mở Novel Studio. Nếu dùng **Wi-Fi / LAN**, chọn mạng tin cậy vì HTTP nội bộ không mã hóa. Nếu dùng **Khác mạng / 4G / 5G**, [cài Tailscale](https://tailscale.com/docs/how-to/quickstart) trên cả hai thiết bị và kết nối chúng vào cùng mạng Tailscale trước khi ghép nối. Không chuyển tiếp cổng từ Internet.
2. Mở cảnh muốn viết, chọn biểu tượng điện thoại cạnh **Dịch**, chọn mạng, đặt tùy chọn ngắt sau 30 phút không nhập rồi bấm **Bật kết nối**. Muốn rời Wi-Fi giữa phiên, chọn Tailscale ngay từ đầu.
3. Dùng camera điện thoại quét mã QR rồi mở liên kết. Nếu không quét được, nhập địa chỉ dưới mã QR vào trình duyệt. Nhập mã 8 số trong 5 phút. Chọn **Ẩn** trên máy tính để xem bản thảo.
4. Viết trên điện thoại. Khi bạn ngừng gõ, đoạn mới được đồng bộ vào cuối cảnh. Sửa hoặc xóa chữ trên điện thoại cũng sửa hoặc xóa phần vừa gửi. Mỗi phiên tối đa 32.000 ký tự và 2.000 dòng.
5. Trên điện thoại cá nhân, chọn **Nhớ trình duyệt này trong phiên hiện tại** rồi lưu dấu trang. Nếu đóng nhầm, mở lại từ lịch sử hoặc dấu trang bằng đúng trình duyệt để khôi phục đoạn đã gửi trong phiên. Trình duyệt lưu khóa phiên. Tắt tùy chọn này trên thiết bị dùng chung. Chữ chưa gửi có thể mất khi đóng trang.
6. Đồng hồ đếm ngược được đặt lại khi nhận thay đổi. Khi tắt giới hạn, phiên vẫn kết thúc nếu bạn ngắt kết nối, đổi cảnh, gõ vào bản thảo trên máy tính hoặc thoát phần mềm. Phiên mới cần ghép nối lại. Chờ **Đã tới máy tính** rồi lưu bản thảo trên máy tính như thường lệ.

### Cài đặt theo tệp

Vào **Tệp → Tùy chọn**. Giao diện, ngôn ngữ, phím tắt, công cụ, thu phóng và tùy chọn điện thoại tự lưu trên máy theo đường dẫn tệp hoặc mã dự án. Chọn **Đặt làm mặc định ứng dụng** để dùng cấu hình hiện tại cho tệp chưa có thiết lập riêng. **Dùng mặc định** gỡ thiết lập riêng của tệp đang mở. **Đặt lại tất cả cài đặt** yêu cầu xác nhận và xóa các cấu hình tùy chọn trên máy này. Chế độ lưu truyện, tài khoản, dữ liệu sao lưu và định dạng tài liệu được quản lý riêng.

Bạn có thể viết từng cảnh, chuyển sang sơ đồ quan hệ để kiểm tra cách hai nhân vật xưng hô, rồi quay lại bản thảo và xuất một bản đọc thử. Các công cụ viết và lưu trên máy hoạt động khi không có Internet.

### Tải và cài đặt

1. Trên trang GitHub của dự án, mở **Releases** và chọn bản **v1.1.0**.
2. Trong **Assets**, tải **NovelStudioSetup.exe**. Các gói **Source code** do GitHub tạo chỉ chứa tệp trong kho.
3. Chạy bộ cài, đọc điều khoản và chọn thư mục cài đặt. Ứng dụng dùng Microsoft Edge WebView2 Runtime. Nếu máy chưa có thành phần này, hãy kết nối Internet khi cài đặt.
4. Mở Novel Studio. Vào **Trợ giúp → Phiên bản** để kiểm tra số phiên bản.

### Tạo bản thảo đầu tiên

- Vào **Tệp → Mới**. Chọn tài liệu trống hoặc mẫu có sẵn.
- Thêm chương ở thanh bên trái. Bấm dấu **+** bên cạnh tên chương để tạo cảnh.
- Nhấn **Ctrl+S** và chọn nơi lưu tệp `.nsdoc`. Nếu dùng chế độ thủ công, hãy lưu lại sau mỗi lần chỉnh sửa.
- Nhấn **Alt+Q** để tìm lệnh hoặc **F1** để mở hướng dẫn. Dùng **Tệp → Xuất** để tạo bản gửi độc giả.

### Công cụ chính

| Công việc | Công cụ |
| --- | --- |
| Lập kế hoạch | Chương, cảnh, tuyến truyện, thẻ, bảng thẻ, dòng thời gian, mục tiêu viết |
| Xây dựng thế giới | Hồ sơ nhân vật, địa danh, thuật ngữ, quan hệ và ma trận xưng hô |
| Soạn thảo | Kiểu chữ, đoạn văn, bảng, hình ảnh, mục lục, chú thích, trích dẫn và bố cục trang |
| Biên tập | Tìm và thay thế, bình luận, theo dõi thay đổi, so sánh phiên bản và thống kê |
| Chia sẻ | DOCX, EPUB, PDF qua hộp thoại in, TXT, Markdown, HTML và bản đọc thử cá nhân hóa |
| Tùy chỉnh | Tiếng Việt, English, 日本語, Español, giao diện sáng, xám, tối và kho tiện ích |

Xem [danh sách tính năng và các thay đổi của bản 1.1.0](CHANGELOG.md#tiếng-việt).

### Dữ liệu và kết nối

- Có thể lưu thủ công, tự động lưu trên máy hoặc dùng thư mục đồng bộ OneDrive và Google Drive. Hãy sao lưu riêng trước khi cập nhật hoặc chuyển máy.
- Dịch trực tuyến, AI, nội dung mạng và một số chức năng giọng nói cần kết nối hoặc tài khoản riêng. Tùy công cụ bạn chọn, văn bản và ngữ cảnh dự án có thể được gửi đến nhà cung cấp. Kiểm tra nội dung trước khi gửi.
- Nếu bật mật khẩu, giữ thông tin khôi phục ở nơi an toàn. Không gửi bản thảo riêng tư, khóa API hoặc mật khẩu trong báo lỗi.

### Phản hồi và điều khoản

Khi báo lỗi, ghi phiên bản Windows, phiên bản Novel Studio, ngôn ngữ giao diện, các bước tái hiện và kết quả bạn mong đợi. Có thể dùng mục **Issues** nếu kho đã bật tính năng này hoặc gửi email đến [YoruSuka235](mailto:yorusuka235@gmail.com).

© 2026 YoruSuka235. Ứng dụng được cung cấp miễn phí cho mục đích cá nhân, học tập và sáng tác phi thương mại theo [điều khoản sử dụng](LICENSE). Biểu tượng [Lucide](https://lucide.dev/license) có thông báo giấy phép riêng đi kèm ứng dụng.

---

## English

**New in 1.1.0** · Click in the left margin when the arrow points right to select a line or table row. Select a picture, shape, icon, SmartArt graphic or chart and press **Delete** or **Backspace** to remove it. Press **Ctrl+Z** to undo.

[Tiếng Việt ↑](#tiếng-việt) · [Changelog](CHANGELOG.md#english)

### Phone keyboard

1. Keep the computer awake with Novel Studio open. Use **Wi-Fi / LAN** on a trusted network only, as local HTTP is unencrypted. For **Remote / 4G / 5G**, [install Tailscale](https://tailscale.com/docs/how-to/quickstart) on both devices and connect them to the same tailnet. Do not forward the port to the internet.
2. Open a scene, select the phone icon beside **Translate**, choose the network and 30-minute idle limit, then select **Enable**. Choose Tailscale from the start if you plan to leave Wi-Fi during the session.
3. Scan the QR code with your phone camera and open the link. If scanning fails, enter the address below the QR code in your browser. Enter the eight-digit code within five minutes. Choose **Hide** on the computer to see the manuscript.
4. Write on your phone. Pausing sends the text to the end of the scene. Editing or deleting text on the phone changes the text sent during this session. Each session supports up to 32,000 characters and 2,000 lines.
5. On a personal phone, check **Remember this browser for this session** and bookmark the page. Reopen it from bookmarks or history in the same browser to restore the last synced text while the session is active. The browser stores a session key. Disable this on shared devices. Closing the page may lose unsent edits.
6. Each received change restarts the optional countdown. Disconnecting, changing scenes, editing on the computer or quitting ends the session even with the timer off. Pair again for a new session. Wait for **Received** and save on the computer as usual.

### File preferences

Open **File → Options**. Appearance, language, shortcuts, tools, zoom and phone options are saved locally by file path or project ID. **Set as app default** applies the current profile to files without overrides. **Use defaults** removes the current override. **Reset all settings** asks for confirmation and clears local preference profiles. Manuscript save mode, accounts, backups and document formatting are managed separately.

Draft a scene, open the relationship map to check how two characters address each other, then return to your manuscript and export a copy for beta readers. You can write and save files on your computer while offline.

### Download and install

1. On the project’s GitHub page, open **Releases** and select **v1.1.0**.
2. Under **Assets**, download **NovelStudioSetup.exe**. The **Source code** archives contain the repository files.
3. Run the installer, review the terms, and choose an installation folder. If Microsoft Edge WebView2 Runtime is missing, connect to the internet during installation.
4. Open Novel Studio and check the version under **Help → App Info**.

### Start your first manuscript

- Choose **File → New** and start with a blank document or a template.
- Add a chapter in the left sidebar. Click **+** next to the chapter name to add a scene.
- Press **Ctrl+S** and choose where to save your `.nsdoc` file. In manual mode, save again after editing.
- Press **Alt+Q** to find a command or **F1** to open the guide. Use **File → Export** to share a copy with readers.

### Main tools

| Task | Tools |
| --- | --- |
| Planning | Chapters, scenes, subplots, tags, corkboard, timeline, and writing goals |
| Worldbuilding | Character profiles, locations, terminology, relationships, and forms of address |
| Writing | Styles, paragraphs, tables, images, contents, notes, citations, and page layout |
| Editing | Find and replace, comments, tracked changes, version comparison, and statistics |
| Sharing | DOCX, EPUB, PDF through the print dialog, TXT, Markdown, HTML, and personalized review copies |
| Customization | Vietnamese, English, Japanese, and Spanish interfaces, light, gray, and dark modes, and an add-on store |

See the [full feature list and fixes in 1.1.0](CHANGELOG.md#english).

### Data and connectivity

- Save manually, enable local autosave, or use OneDrive or Google Drive sync folders. Keep a separate backup before updating or moving to another computer.
- Online translation, AI, web content, and some voice features may require an internet connection or a separate account. Depending on the tool, your text and project context may be sent to the provider. Review what you share.
- If you enable password protection, keep your recovery information safe. Leave private manuscripts, API keys, and passwords out of bug reports.

### Feedback and terms

When reporting a bug, include your Windows and Novel Studio versions, interface language, steps to reproduce the issue, and the result you expected. Use **Issues** if enabled, or email [YoruSuka235](mailto:yorusuka235@gmail.com).

© 2026 YoruSuka235. Novel Studio is free for personal use, study, and noncommercial writing under the [terms of use in Vietnamese](LICENSE). The app includes a separate license notice for [Lucide icons](https://lucide.dev/license).
