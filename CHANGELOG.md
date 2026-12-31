# Novel Studio · Nhật ký phát hành / Changelog

**[Tiếng Việt](#tiếng-việt) · [English](#english)**

## Tiếng Việt

### 1.1.0 · 01/01/2027

#### Soạn thảo và chọn nội dung

- Bấm vào ảnh, Shape, Icon, SmartArt, biểu đồ hoặc ảnh chụp màn hình đã chèn. Khi khung chọn hiện ra, nhấn **Delete** hoặc **Backspace** để xóa riêng đối tượng. Dùng **Ctrl+Z** để hoàn tác.
- Giữ phím sau khi xóa đối tượng sẽ không tiếp tục xóa chữ bên cạnh. Phím xóa trong ô tìm kiếm hoặc hộp nhập vẫn tác động đến ô đó. Chế độ chỉ đọc và đoạn bị khóa được bảo vệ.
- Di chuột vào khoảng trống bên trái dòng văn bản trên trang. Khi mũi tên hướng sang phải, bấm một lần để chọn dòng đang hiển thị, kể cả khi đoạn văn tự xuống dòng.
- Bấm ở lề trái ngang một hàng bảng để chọn các ô của hàng. Ô trải qua nhiều hàng được đánh dấu khi giao với hàng bạn chọn. Bấm trong nội dung ô vẫn cho phép đặt con trỏ.

#### Phone Link trên Windows

- Dùng trình duyệt điện thoại để viết tiếp ở cuối cảnh đang mở. Quét mã QR hoặc nhập địa chỉ, sau đó nhập mã 8 chữ số trong 5 phút. Mỗi phiên nhận một điện thoại.
- Khi bạn ngừng gõ hoặc chọn **Đồng bộ ngay**, ứng dụng gửi nội dung của phiên. Chờ bộ gõ hoàn thành trước khi gửi. Sửa hoặc xóa chữ trên điện thoại sẽ cập nhật phần vừa gửi. Gửi lại cùng một thay đổi không chèn thêm bản trùng.
- Dùng Wi-Fi / LAN trên mạng tin cậy. Kết nối HTTP nội bộ không mã hóa. Để dùng mạng khác hoặc 4G/5G, kết nối cả hai thiết bị vào cùng mạng Tailscale trước khi ghép nối.
- Cửa sổ kết nối có hướng dẫn, kiểm tra Tailscale trên Windows, nút tải cho máy tính và mã QR tải cho điện thoại. Mã tải và mã ghép nối hiển thị riêng.
- Bật hoặc tắt tự ngắt sau 30 phút không nhập. Đồng hồ trên hai thiết bị bắt đầu lại khi nhận thay đổi. Đánh dấu trang và ghi nhớ trình duyệt cá nhân để mở lại phần đã đồng bộ nếu vô tình đóng trang trong phiên.
- Phiên kết thúc khi ngắt kết nối, đổi cảnh, chỉnh sửa trên máy tính hoặc đóng ứng dụng. Mỗi phiên hỗ trợ tối đa 32.000 ký tự và 2.000 dòng. Chữ chưa gửi có thể mất khi đóng trang. Trạng thái đã nhận trên máy tính vẫn yêu cầu lưu bản thảo nếu đang dùng chế độ thủ công.

#### Cài đặt và giao diện

- Trong **Tệp → Tùy chọn**, lưu riêng cho tệp, dùng thiết lập hiện tại làm mặc định ứng dụng hoặc bỏ thiết lập riêng để theo mặc định. Cấu hình lưu trên máy theo đường dẫn tệp hoặc mã dự án. Đổi tên hay chuyển tệp có thể cần chọn lại cấu hình.
- Ghi nhớ ngôn ngữ, màu, chế độ sáng/xám/tối, phông chữ soạn thảo, phím tắt, thanh công cụ, mức thu phóng và tùy chọn điện thoại. Đặt lại có bước xác nhận và giữ nguyên nội dung truyện. Chế độ lưu, tài khoản và bản sao lưu được quản lý riêng.
- Colorful 1 dùng bốn màu để phân nhóm công cụ. Colorful 2 gán màu riêng cho các khu vực viết, nhân vật, thế giới, dòng thời gian, quan hệ, ghi chú, ý tưởng, bảng thẻ và mục tiêu.
- Hộp thoại lưu khi thoát theo màu của ứng dụng và phân biệt lưu chưa hoàn tất với tự động lưu đang tắt. Trang điện thoại cập nhật bảng màu theo máy tính. Hướng dẫn kết nối và lời nhắc đánh dấu trang có tiếng Việt, Anh, Nhật và Tây Ban Nha.
- Khung media tự điều chỉnh theo mép phải của thước dọc khi thanh bên hoặc thước thay đổi.

#### Cập nhật từ 1.0.0

Lưu các tệp đang mở và sao lưu bản thảo quan trọng trước khi chạy bộ cài. Tiếp tục dùng định dạng `.nsdoc`. Sau khi cài, kiểm tra phiên bản **1.1.0** trong Trợ giúp. Tailscale chỉ cần thiết khi chọn chế độ khác mạng.

**1.0.0 — Bản phát hành đầu tiên cho Windows**

Phiên bản 1.0.0 tập hợp các tính năng đã phát triển trước khi công bố. Các số phiên bản dùng trong giai đoạn thử nghiệm nội bộ không được tính là các bản phát hành GitHub riêng.

### 01 · Dự án và bản thảo

- Quản lý nhiều dự án, chuyển dự án, đổi tên, mở tệp gần đây, ghim mục yêu thích và xem thông tin tác phẩm.
- Tạo tài liệu trống hoặc dùng mẫu tiểu thuyết ba hồi, hành trình anh hùng, light novel, trinh thám, kinh dị, truyện tương tác, kịch bản, truyện ngắn và bản thảo gửi nhà xuất bản.
- Tổ chức chương và cảnh, thay đổi thứ tự, tách, gộp, nhân bản và đánh dấu cảnh quan trọng. Theo dõi tóm tắt, trạng thái, nhân vật, góc nhìn, địa điểm và số từ.
- Lọc theo tuyến truyện hoặc thẻ. Xem bố cục bằng bảng thẻ, lưu ghi chú theo thư mục, gom ý tưởng và phục hồi mục đã xóa từ thùng rác.

### 02 · Nhân vật và thế giới truyện

- Lập hồ sơ nhân vật với tên khác, nhóm, tuổi, ngoại hình, tính cách, mục tiêu, xung đột và diễn tiến.
- Tổ chức bối cảnh, địa danh, tổ chức, thuật ngữ và quy tắc thế giới. Liên kết tư liệu với cảnh và tra cứu các mục xuất hiện trong văn bản.
- Hiển thị sơ đồ quan hệ, thiết lập cách xưng hô cho từng cặp nhân vật và sắp xếp sự kiện trên dòng thời gian theo thời điểm trong truyện hoặc thứ tự đọc.

### 03 · Không gian viết và điều hướng

- Thanh Ribbon gồm Tệp, Trang đầu, Chèn, Thiết kế, Bố cục, Tham chiếu, Thư tín, Xem lại, Hiển thị và Trợ giúp.
- Thanh truy cập nhanh tùy chỉnh, tìm lệnh bằng Alt+Q, bảng lệnh Ctrl+K, menu chuột phải, thanh định dạng nhanh và phím tắt có thể thay đổi.
- Chế độ tập trung, máy đánh chữ, đọc, bản nháp, dàn ý, bố cục web và in. Có thước đọc dòng, tô sáng đoạn hiện tại và tùy chọn trình đọc tập trung.
- Chia đôi khung viết, đặt hai cảnh cạnh nhau, cuộn đồng bộ, mở cửa sổ nổi và ghim tài liệu, thư mục hoặc trang web để tham khảo.
- Thu phóng theo chiều rộng, một trang hoặc nhiều trang. Điều hướng theo tiêu đề, số trang, kết quả tìm kiếm và dấu trang.
- Mục tiêu ngày và dự án, số từ viết mới, thay đổi ròng, chuỗi ngày viết và thời gian đọc ước tính.

### 04 · Định dạng và thiết kế

- Hoàn tác, làm lại, lịch sử bảng tạm, dán theo định dạng nguồn hoặc đích, dán văn bản thuần, sao chép và xóa định dạng.
- Phông và cỡ chữ, kiểu chữ, chỉ số trên và dưới, gạch chân, gạch ngang, tô sáng, màu chữ, hiệu ứng và chuyển chữ hoa/thường. Nhập phông từ máy, chọn phông để nhúng khi định dạng xuất hỗ trợ.
- Kiểu đoạn và ký tự, tạo kiểu riêng, cập nhật kiểu theo vùng chọn, bộ kiểu tài liệu, cặp phông, màu chủ đề và thiết kế mặc định.
- Căn lề, thụt dòng đầu hoặc thụt treo, khoảng cách dòng và đoạn, danh sách nhiều cấp, sắp xếp, đường viền, nền đoạn và ký hiệu định dạng.
- Thước ngang và dọc, điểm dừng tab, dấu dẫn, lề, hướng giấy, khổ giấy, chia cột, ngắt trang, ngắt phần, số dòng và tùy chọn giữ đoạn khi phân trang.
- Trang bìa, đầu trang, chân trang, số trang, hình mờ, nền, hiệu ứng tô và viền trang.

### 05 · Chèn nội dung

- Tạo bảng bằng lưới hoặc vẽ, dùng mẫu, chuyển văn bản thành bảng, nhập bảng tính Excel/CSV, gộp hoặc tách ô, chỉnh màu và viền.
- Chèn ảnh trên máy, ảnh mẫu, ảnh trực tuyến, ảnh chụp màn hình, hình khối, biểu tượng, sơ đồ SmartArt và biểu đồ.
- Chọn vị trí, kiểu ngắt dòng quanh đối tượng, căn chỉnh, thứ tự lớp, nhóm ảnh với chú thích, xoay, lật và quản lý qua ngăn lựa chọn.
- Chèn liên kết, video trực tuyến, dấu trang, tham chiếu chéo, hộp văn bản, chữ nghệ thuật, chữ cái lớn đầu đoạn, ngày giờ, ký hiệu, công thức và dòng chữ ký.
- Dùng trường thông tin tài liệu, đoạn văn mẫu AutoText và khối nội dung để tái sử dụng văn bản.

### 06 · Tài liệu dài và học thuật

- Tạo và cập nhật mục lục, cước chú, chú thích cuối tài liệu, số thứ tự hình và bảng, danh mục hình, chỉ mục A–Z và bảng nguồn viện dẫn.
- Quản lý nguồn, nhập và xuất BibTeX, chọn kiểu trình bày APA, MLA, Chicago, IEEE, Harvard hoặc ISO 690.
- Công cụ học thuật gồm máy tính, bảng tuần hoàn, đổi đơn vị và công cụ vật lý.

### 07 · Biên tập và cộng tác

- Tìm và thay thế theo vùng, xem trước kết quả, dùng biểu thức chính quy, tìm nội dung cùng định dạng và chạy macro thay thế hàng loạt.
- Soát chính tả, dấu câu, định dạng, tính nhất quán, cách diễn đạt và thuật ngữ. Tra từ đồng nghĩa, xem gợi ý miêu tả và phân tích nhịp văn, tỉ lệ hội thoại.
- Kiểm tra đoạn dài trên thiết bị di động, mô tả ảnh, cấp tiêu đề, độ tương phản và khả năng tương thích khi xuất.
- Gắn nhận xét vào đoạn chọn, trả lời theo luồng, lọc và đánh dấu đã giải quyết. Ghi nhận thay đổi, chấp nhận hoặc từ chối chỉnh sửa, so sánh hai cảnh và đánh dấu bằng bút đỏ.
- Khóa đoạn văn hoặc hạn chế chỉnh sửa. Xem lịch sử, ghim mốc, so sánh khác biệt và khôi phục phiên bản trước.
- Kiểm tra nội dung ẩn, nhận xét và thông tin cá nhân trước khi chia sẻ tài liệu.

### 08 · Thư tín và bản đọc thử

- Mẫu thư gửi nhà xuất bản, người đọc thử và độc giả. Quản lý người nhận, nhập danh sách, chèn lời chào, trường trộn và điều kiện.
- Xem trước theo người nhận, kiểm tra dữ liệu thiếu, tạo thư cá nhân hóa, in hoặc mở ứng dụng email để gửi từng thư.
- Tạo phiếu góp ý và gói ZIP gồm bản HTML riêng cho từng người đọc thử, có dấu nhận diện để phân biệt các bản.

### 09 · Lưu trữ, bảo vệ và khôi phục

- Định dạng dự án `.nsdoc`, liên kết tệp trên Windows, lưu nhanh bằng Ctrl+S và lưu thành tệp khác.
- Ba chế độ gồm lưu thủ công, tự động lưu cục bộ và lưu vào thư mục đồng bộ OneDrive hoặc Google Drive. Có cấu hình Google Drive API bằng OAuth riêng.
- Lựa chọn mở lại dữ liệu đã tự lưu khi khởi động hoặc bắt đầu từ màn hình Tệp. Có bản sao theo ngày, bản lưu tạm, khôi phục bản thảo và dọn bản cũ.
- Cảnh báo khi nhiều cửa sổ cùng mở một dự án, chế độ chỉ đọc và thông báo khi ghi dữ liệu thất bại.
- Bảo vệ tệp bằng mật khẩu với AES-256-GCM, gợi ý và câu hỏi khôi phục tùy chọn. Có công cụ kiểm tra tính toàn vẹn của tài liệu.
- **Lưu ý:** Tệp JSON xuất riêng không có lớp mã hóa mật khẩu của `.nsdoc`. Giữ các bản sao ở nơi phù hợp với mức độ riêng tư của bản thảo.

### 10 · Nhập, xuất và in

| Định dạng | Mục đích |
| --- | --- |
| NSDOC | Lưu và mở dự án Novel Studio |
| DOCX | Nhập văn bản Word, tách chương hoặc cảnh và xuất bản thảo có định dạng |
| EPUB 3 | Xuất sách điện tử có điều hướng chương |
| PDF và bản in | Xem trước, chọn phạm vi và dùng máy in hoặc tùy chọn lưu PDF của hệ thống |
| HTML | Tạo trang đọc thử độc lập có mục lục và chế độ sáng, tối |
| TXT và Markdown | Chia sẻ nội dung văn bản, sao chép cảnh hoặc xuất để biên tập tiếp |
| JSON | Sao lưu, nhập, gộp hoặc tạo bản sao dự án |
| CSV và bảng tính | Trao đổi dữ liệu bảng, danh sách người nhận và thống kê tùy công cụ |

### 11 · AI, dịch thuật, giọng nói và đa phương tiện

- Trò chuyện với AI qua Gemini, OpenAI, Claude, DeepSeek hoặc dịch vụ tùy chỉnh. Chọn mô hình, xem ngữ cảnh trước khi gửi, dùng phiên riêng và chèn kết quả vào bản thảo.
- Dịch vùng chọn hoặc cảnh bằng dịch vụ được hỗ trợ, sao chép hoặc chèn bản dịch. Đọc to, đọc chính tả và chép lời có mốc thời gian.
- Phát tệp âm thanh hoặc video cục bộ, quản lý danh sách phát, mở liên kết dịch vụ nội dung và điều khiển các phiên phát tương thích trên Windows.
- Những chức năng phụ thuộc dịch vụ bên ngoài có thể cần Internet, quyền truy cập, tài khoản hoặc khóa API. Khả năng hỗ trợ ngôn ngữ khác nhau theo dịch vụ.

### 12 · Tiện ích mở rộng

Kho tiện ích đi kèm có sáu gói để chọn cài và bật khi cần.

| Tiện ích | Chức năng |
| --- | --- |
| 3D Models | Xem, xoay mô hình mẫu, nhập OBJ/STL và chèn hình kết xuất |
| Chuẩn hóa hội thoại và dấu câu | Thống kê hội thoại, hỗ trợ chuẩn hóa lời thoại và dấu câu |
| Envelopes & Labels | Tạo phong bì, nhãn và mẫu in |
| Bộ sinh tên | Gợi ý tên nhân vật và địa danh theo phong cách |
| Scene Beats | Chèn khung mục tiêu, xung đột, bước ngoặt và dư âm của cảnh |
| Word Sprint Timer | Hẹn giờ viết, đếm từ và đo tốc độ trong phiên |

Có trình quản lý để bật, tắt, cập nhật, gỡ và cài tiện ích từ gói cục bộ. Chỉ cài gói từ nguồn bạn tin cậy.

### 13 · Giao diện và bộ cài Windows

- Bốn ngôn ngữ giao diện gồm tiếng Việt, tiếng Anh, tiếng Nhật và tiếng Tây Ban Nha. Có chế độ sáng, xám, tối và các bảng màu.
- Bộ biểu tượng SVG Lucide dùng ngoại tuyến trên Ribbon, thanh bên, thanh truy cập nhanh, menu Tệp và các nút lệnh. Biểu tượng phản ánh trạng thái phát, tạm dừng, khóa và mở khóa.
- Hướng dẫn F1, danh sách phím tắt, màn hình làm quen, chẩn đoán và gửi phản hồi.
- Trình cài đặt Windows kèm trình gỡ cài đặt, tùy chọn lối tắt và hỗ trợ WebView2.

### Các lỗi đã sửa trước khi phát hành

- Sửa lỗi trình dịch bỏ qua cả trang, khiến thanh Ribbon và các hộp thoại vẫn hiển thị ngôn ngữ cũ. Cập nhật lại nhãn, chú giải, ô tìm kiếm và bộ lọc sau khi đổi ngôn ngữ.
- Tên mặc định của tài liệu, chương và cảnh tạo mới theo ngôn ngữ đang dùng. Tên đã đặt và nội dung bản thảo được giữ nguyên.
- Hộp thoại xác nhận đóng hiện phía trên tab Tệp. Khi có thay đổi chưa lưu ở chế độ thủ công, người dùng có thể chọn **Lưu**, **Không lưu** hoặc **Hủy**. Phím Esc hủy thao tác và tài liệu vẫn mở nếu lưu thất bại.
- Điều chỉnh khoảng cách biểu tượng và chiều rộng thư viện kiểu chữ để dành chỗ cho các lệnh trên thanh công cụ.
- Đồng bộ phiên bản 1.0.0 giữa ứng dụng, trợ giúp, trình cài đặt và thông tin phiên bản Windows.

---

## English

### 1.1.0 · January 1, 2027

#### Editing and selection

- Click an inserted picture, shape, icon, SmartArt graphic, chart or screenshot. When the selection frame appears, press **Delete** or **Backspace** to remove just that object. Use **Ctrl+Z** to undo.
- Holding the key after removing a graphic will not erase adjacent text. Editing a search field or another input leaves the graphic intact. Read-only documents and locked paragraphs remain protected.
- Move into the left page margin until the arrow points right. Click once to select the visible line, including a single wrapped line within a paragraph.
- Click beside a table row to select its cells. Cells spanning multiple rows are highlighted where they intersect the selected row. Clicking inside the cell text still places the caret.

#### Phone Link for Windows

- Continue writing at the end of the active scene from a phone browser. Scan the pairing QR code or enter the address, then enter the eight-digit code within five minutes. Each session accepts one phone.
- Pause typing or choose **Sync now**. The phone waits for input composition to finish. Editing or deleting text updates the block written during the session. Retrying an acknowledged edit does not duplicate text.
- Use Wi-Fi / LAN on a trusted network. Local HTTP is unencrypted. For different networks or mobile data, connect both devices to the same Tailscale network before pairing.
- The connection panel includes a guide, Windows Tailscale detection, a PC download link and a separate mobile installation QR code.
- Toggle the 30-minute idle timeout. Both countdowns restart upon receiving a change. Bookmark the page and remember your personal browser to restore synced text if you close the tab during the session.
- Disconnecting, changing scenes, editing on the PC or closing the app ends the session. Each session supports up to 32,000 characters and 2,000 lines. Unsent changes may be lost when closing the page. In manual mode, save the manuscript on the PC after delivery.

#### Preferences and appearance

- In **File → Options**, save a file profile, set application defaults or remove a file override. Profiles are local to the computer and use the file path or project ID. Renamed or moved files may need their preferences reapplied.
- Remember language, colors, light/gray/dark display, editor font, shortcuts, toolbar, zoom and phone options. Resetting profiles requires confirmation and preserves manuscript content. Save mode, accounts and backups are managed separately.
- Colorful 1 groups tools into four colors. Colorful 2 assigns distinct colors to writing, characters, worldbuilding, timeline, relationships, notes, ideas, corkboard and goals.
- The save prompt follows the application palette and distinguishes pending writes from disabled autosave. The phone page follows the desktop theme. Connection instructions and bookmark reminders are available in Vietnamese, English, Japanese and Spanish.
- The media player adjusts to the vertical ruler when the sidebar or ruler changes.

#### Upgrading from 1.0.0

Save open documents and back up important work before running the installer. Keep using your `.nsdoc` files. Check for **1.1.0** under Help after installation. Tailscale is optional for local Wi-Fi.

**1.0.0 — First Windows release**

Version 1.0.0 brings together the features developed before the public launch. Earlier internal build numbers are not separate GitHub releases.

### 01 · Projects and manuscripts

- Manage multiple projects, switch between them, rename them, open recent files, pin favorites, and view document details.
- Start with a blank file or a template for a three-act novel, the hero’s journey, a light novel, mystery, horror, interactive fiction, screenplay, short story, or submission manuscript.
- Organize chapters and scenes. Reorder, split, merge, duplicate, and flag scenes. Track summaries, status, characters, point of view, location, and word count.
- Filter by subplot or tag, plan on the corkboard, organize notes in folders, collect ideas, and recover deleted items from the trash.

### 02 · Characters and worldbuilding

- Create character profiles with aliases, groups, age, appearance, personality, goals, conflicts, and character arcs.
- Organize settings, locations, organizations, terminology, and world rules. Link research to scenes and look up entries mentioned in the text.
- Map relationships, define how each pair of characters addresses one another, and arrange events in chronological or reading order.

### 03 · Writing workspace and navigation

- The ribbon includes File, Home, Insert, Design, Layout, References, Mailings, Review, View, and Help.
- Customize the Quick Access Toolbar, keyboard shortcuts, and context menu. Find commands with Alt+Q, open the command palette with Ctrl+K, or use the mini formatting toolbar.
- Choose focus, typewriter, reading, draft, outline, web, or print views. Use a reading ruler, active paragraph highlighting, and Immersive Reader options.
- Split the editor, compare scenes side by side, synchronize scrolling, open floating windows, and pin documents, folders, or websites for reference.
- Fit the page width, view one or several pages, and navigate by heading, page number, search result, or bookmark.
- Track daily and project goals, new words, net progress, writing streaks, and estimated reading time.

### 04 · Formatting and design

- Undo and redo edits, browse clipboard history, keep source formatting, match destination formatting, paste plain text, and copy or clear formatting.
- Adjust fonts, sizes, emphasis, subscripts, superscripts, underlining, strikethrough, highlights, text colors, effects, and letter case. Import local fonts and select fonts to embed in supported output formats.
- Create paragraph and character styles, update styles from a selection, and customize style sets, font pairs, theme colors, and default designs.
- Set alignment, first-line and hanging indents, line and paragraph spacing, multilevel lists, sorting, borders, shading, and formatting marks.
- Use horizontal and vertical rulers, tab stops, leaders, margins, orientation, paper sizes, columns, page and section breaks, line numbers, and paragraph pagination controls.
- Add covers, headers, footers, page numbers, watermarks, backgrounds, fill effects, and page borders.

### 05 · Inserting content

- Draw a table or use a grid or template. Convert text to tables, import Excel or CSV data, merge or split cells, and edit colors and borders.
- Insert local, stock, and online images, screenshots, shapes, icons, SmartArt diagrams, and charts.
- Position objects, wrap text, align and reorder layers, group images with captions, rotate or flip objects, and manage items in the Selection Pane.
- Insert links, online videos, bookmarks, cross-references, text boxes, WordArt, drop caps, dates, symbols, equations, and signature lines.
- Reuse text with document fields, AutoText, and building blocks.

### 06 · Long documents and academic tools

- Generate and update a table of contents, footnotes, endnotes, numbered captions, lists of figures and tables, an A–Z index, and a table of authorities.
- Manage sources, import and export BibTeX, and choose APA, MLA, Chicago, IEEE, Harvard, or ISO 690 formatting.
- Open the calculator, periodic table, unit converter, and physics tools.

### 07 · Editing and collaboration

- Find and replace within a chosen scope, preview matches, use regular expressions, find similarly formatted text, and run bulk replacement macros.
- Review spelling, punctuation, formatting, consistency, wording, and terminology. Look up synonyms, explore descriptive language, and analyze pacing and dialogue ratio.
- Check for long paragraphs on mobile screens, missing image descriptions, heading levels, contrast, and export compatibility.
- Comment on selections, reply in threads, filter comments, and mark them resolved. Track changes, accept or reject edits, compare two scenes, and mark passages in red.
- Lock paragraphs or restrict editing. Browse history, pin milestones, compare versions, and restore earlier drafts.
- Inspect hidden content, comments, and personal information before sharing.

### 08 · Mailings and review copies

- Use letters for publishers, beta readers, and other readers. Manage recipients, import lists, and insert greetings, merge fields, and conditional rules.
- Preview each recipient’s copy, check for missing data, personalize letters, print them, or open your email app to send individual messages.
- Create feedback forms and a ZIP archive of personalized HTML copies with identifying watermarks.

### 09 · Saving, protection, and recovery

- Save projects as `.nsdoc`, associate files with Novel Studio on Windows, press Ctrl+S to save, or save a separate copy.
- Choose manual saving, local autosave, or a OneDrive or Google Drive sync folder. Optional Google Drive API access uses your own OAuth configuration.
- Reopen the last autosaved project at startup or start on the File screen. Manage daily backups and temporary saves, recover drafts, and remove old copies.
- Receive warnings when multiple windows open the same project or a write fails. Use read-only mode when needed.
- Protect files with a password using AES-256-GCM, with optional hints and recovery questions. Check document integrity.
- **Important:** Separate JSON exports do not inherit the password encryption of `.nsdoc` files. Store copies according to the sensitivity of your manuscript.

### 10 · Import, export, and printing

| Format | Use |
| --- | --- |
| NSDOC | Save and open Novel Studio projects |
| DOCX | Import Word documents, split chapters or scenes, and export formatted manuscripts |
| EPUB 3 | Export ebooks with chapter navigation |
| PDF and print | Preview pages, choose a range, and print or save as PDF through the system dialog |
| HTML | Create a standalone reading page with navigation and light or dark mode |
| TXT and Markdown | Share text, copy scenes, or continue editing elsewhere |
| JSON | Back up, import, merge, or duplicate projects |
| CSV and spreadsheets | Exchange tables, recipient lists, or statistics, depending on the tool |

### 11 · AI, translation, speech, and media

- Chat using Gemini, OpenAI, Claude, DeepSeek, or a custom service. Select a model, review the context before sending, use private sessions, and insert results into a draft.
- Translate a selection or scene with a supported provider, then copy or insert the result. Read aloud, dictate, or transcribe recordings with timestamps.
- Play local audio or video, manage playlists, open media links, and control compatible Windows playback sessions.
- External services may require internet access, permissions, accounts, or API keys. Language support varies by service.

### 12 · Add-ons

The bundled store includes six optional add-ons.

| Add-on | Features |
| --- | --- |
| 3D Models | Explore sample models, rotate objects, import OBJ/STL, and insert rendered images |
| Dialogue and punctuation formatter | Review dialogue statistics and standardize dialogue and punctuation |
| Envelopes & Labels | Create envelopes, labels, and print layouts |
| Name generator | Generate character and place names in different styles |
| Scene Beats | Outline goals, conflict, turning points, and aftermath |
| Word Sprint Timer | Run timed sessions and track word count and writing speed |

Use the manager to enable, disable, update, remove, or install add-ons from local packages. Only install packages from sources you trust.

### 13 · Interface and Windows installer

- Choose Vietnamese, English, Japanese, or Spanish. Switch between light, gray, and dark modes and customize the color palette.
- Offline Lucide SVG icons appear on the ribbon, sidebar, Quick Access Toolbar, File menu, and command buttons. Stateful icons reflect playback and locking.
- Access the F1 guide, keyboard shortcut list, onboarding, diagnostics, and feedback tools.
- The Windows installer includes an uninstaller, shortcut options, and WebView2 support.

### Fixes before release

- Fixed a translation issue that left the ribbon and dialogs in the previous language. Labels, tooltips, search fields, and filters now refresh after switching languages.
- New documents, chapters, and scenes get default names in the selected language. Existing names and manuscript text are preserved.
- The close confirmation now appears above the File screen. With unsaved edits in manual mode, choose **Save**, **Don’t save**, or **Cancel**. Esc cancels the action, and the document stays open if saving fails.
- Adjusted icon spacing and the style gallery width to make room for ribbon commands.
- Aligned version 1.0.0 across the app, help pages, installer, and Windows product information.
