# Hướng Dẫn Sử Dụng CYBR_VOCAB

**CYBR_VOCAB** là ứng dụng web học và ôn tập từ vựng tiếng Anh theo phương pháp lặp lại ngắt quãng (SRS). Mỗi người mở link web sẽ có **một không gian học riêng biệt** ngay trên trình duyệt của mình — không ảnh hưởng tới dữ liệu của người khác.

## 1. Bắt đầu nhanh

* Mở đường link trang web được chia sẻ.

* Dữ liệu được lưu riêng trên trình duyệt (`localStorage`) của máy bạn. Ngay lần đầu mở, web có sẵn **1 bộ từ mẫu (10 từ)** để bạn dùng thử.

* Không cần tạo tài khoản hay cài đặt gì nếu bạn chỉ học trên **1 máy / 1 trình duyệt**.

## 2. Các khu vực chính trên thanh điều hướng

| Mục | Chức năng | 
| ----- | ----- | 
| **Trang chủ** | Kệ bộ từ lướt ngang, ô **STREAK NGÀY HỌC**, biểu đồ **Dự báo cần ôn 7 ngày tới** và **Biểu đồ hoạt động**. | 
| **Bộ từ** | Tạo/sửa/xóa bộ từ, thêm từ thủ công hoặc nhập hàng loạt từ Excel/Google Sheets. | 
| **Ôn tập** | Ôn các từ đã học xong và đến hạn SRS (có huy hiệu đỏ báo số từ đến hạn). | 
| **Luyện theo nhóm** | Lọc các từ đã học theo đánh giá gần nhất (`Quên / Khó / Tốt / Dễ`) để luyện riêng. | 
| **Thống kê** | Theo dõi số từ đến hạn, đã thuần thục, tỉ lệ nhớ (Tốt + Dễ), biểu đồ trạng thái và lịch sử hoạt động. | 
| **Cài đặt** | Đổi giao diện Sáng/Tối, cấu hình cách học, kết nối AI Gemini, đồng bộ GitHub Gist và sao lưu JSON. | 

> Thanh HUD góc phải hiển thị cấp độ (**LV** tăng 1 cấp mỗi 5 từ học xong), thanh tiến độ XP và chuỗi ngày học (**streak**).

## 3. Tạo bộ từ & thêm từ vựng

1. Vào mục **Bộ từ → + Tạo bộ từ**, đặt tên và mô tả ngắn rồi bấm **Lưu**.

2. Mở bộ từ vừa tạo để chọn 1 trong 2 cách thêm từ:

   * **+ Thêm từ**: nhập lẻ từng từ (từ tiếng Anh, nghĩa tiếng Việt, từ loại, phiên âm IPA, đồng nghĩa, trái nghĩa, câu ví dụ EN/VI).

   * **📋 Thêm nhanh Excel**: copy trực tiếp các dòng từ Excel/Google Sheets → dán vào ô → bấm **🔍 Xem trước & Kiểm tra** → bấm **⬇ Nạp vào bộ từ**.

### Thứ tự cột khi nhập nhanh từ Excel

| Cột | Nội dung | Bắt buộc | 
| ----- | ----- | ----- | 
| Cột 1 | Từ tiếng Anh | Có | 
| Cột 2 | Nghĩa tiếng Việt | Có | 
| Cột 3 | Từ loại (`noun`, `verb`, `adj`, `adv`, `phrase`, `prep`, `conj` — hoặc `n`, `v`, `a`, `danh từ`, `động từ`, `tính từ`, `trạng từ`, `cụm từ`, `idiom`) | Không | 
| Cột 4 | Phiên âm IPA | Không | 
| Cột 5 | Từ đồng nghĩa (cách nhau bằng dấu phẩy) | Không | 
| Cột 6 | Từ trái nghĩa (cách nhau bằng dấu phẩy) | Không | 
| Cột 7 | Câu ví dụ tiếng Anh | Không | 
| Cột 8 | Dịch nghĩa câu ví dụ tiếng Việt | Không | 

*(Web tự bỏ qua dòng tiêu đề nếu có.)*

## 4. Ba chế độ học trong mỗi bộ từ

* **🗂️ Flashcard**: xem nhanh từ vựng (không tính đánh giá Quên/Nhớ). Có nút **Tự nói: BẬT/TẮT**, **Xáo trộn: BẬT/TẮT**, nút nghe câu ví dụ (🔊) và dịch câu (🌐).

* **⌨️ Học (gõ chữ)**: xem nghĩa tiếng Việt rồi gõ từ tiếng Anh. Khi gõ đúng liên tiếp đủ **TARGET_STREAK** lần (mặc định 3 lần, chỉnh được trong Cài đặt), từ sẽ hoàn tất và được đưa vào lịch **Ôn tập** SRS. Có nút **💡 Gợi ý** và **🏳️ Không biết**.

* **✍️ Viết câu**: luyện gõ cả câu theo từng ô từ. Khi nhấn Enter, từ đúng hiện màu xanh và ô sai giữ màu đỏ để bạn sửa lại tại chỗ. Chọn được chiều **VI → EN**, **EN → VI**, hoặc **Trộn**.

## 5. Ôn tập SRS & phím tắt

Khi vào mục **Ôn tập**, các từ đã học xong và đến hạn sẽ hiện dưới dạng Flashcard. Sau khi lật thẻ, chọn mức độ nhớ:

* **`[1] QUÊN`**: lặp lại ngay trong phiên (`< 10 phút`).

* **`[2] KHÓ`**: ôn lại sớm hơn.

* **`[3] TỐT`**: giãn ngày bình thường theo lịch lặp lại.

* **`[4] DỄ`**: giãn ngày xa hơn.

### Bảng phím tắt nhanh

| Chế độ | Phím tắt | Tác dụng | 
| ----- | ----- | ----- | 
| Flashcard bộ từ | `Space` | Lật thẻ | 
| Flashcard bộ từ | `←` / `→` | Chuyển từ trước / sau | 
| Flashcard / Ôn tập | `P` | Nghe phát âm tiếng Anh | 
| Ôn tập SRS | `Space` | Lật thẻ | 
| Ôn tập SRS | `1` / `2` / `3` / `4` | Đánh giá Quên / Khó / Tốt / Dễ | 
| Học (gõ chữ) | `Enter` | Kiểm tra đáp án / sang từ kế | 
| Viết câu | `Space` | Nhảy sang ô từ tiếp theo (hoặc kiểm tra khi đang sửa) | 
| Viết câu | `Backspace` | Quay lại ô trước (khi ô hiện tại đang trống) | 
| Viết câu | `Enter` | Kiểm tra câu / sang câu kế | 

## 6. Bật AI (Gemini) tạo câu mới trong chế độ Viết câu

*(Tùy chọn — không bắt buộc nếu bạn đã có sẵn câu ví dụ.)*

1. Truy cập [aistudio.google.com/apikey](https://www.google.com/search?q=https%3A%2F%2Faistudio.google.com%2Fapikey) để lấy **Gemini API key** miễn phí.

2. Vào **Cài đặt → 🤖 Gemini — AI tạo câu cho chế độ Viết câu**.

3. Dán API key vào ô **Gemini API key**, chọn **Trình độ câu (CEFR)** (`A2 / B1 / B2 / C1`) và **Chủ đề ưu tiên** nếu muốn.

4. Bấm **🔌 Test kết nối Gemini** để kiểm tra.

5. Khi học chế độ **Viết câu**, chuyển nguồn câu sang **🤖 AI** (có thể bấm **🎲 Câu khác** để đổi câu hoặc **💾 Lưu câu này vào từ**).

> API key chỉ lưu trong trình duyệt của bạn và không bao giờ được đưa vào file sao lưu JSON hay GitHub Gist.

## 7. Đồng bộ dữ liệu giữa máy tính & điện thoại (GitHub Gist)

*(Tùy chọn — dùng khi bạn muốn học trên nhiều thiết bị hoặc phòng mất dữ liệu trình duyệt.)*

> **Quan trọng:** Mỗi người dùng **phải tự tạo GitHub Token riêng** trên tài khoản GitHub của chính mình. Không dùng chung Token hoặc Gist ID với người khác để tránh lộ quyền truy cập và ghi đè tiến độ học của nhau.

### Thiết lập lần đầu (trên máy đầu tiên)

1. Đăng nhập GitHub → **Settings** (tài khoản) → **Developer settings** → **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.

2. Đặt tên gợi nhớ (ví dụ `cybr-vocab-sync`), chọn thời hạn phù hợp.

3. **Chỉ tick đúng 1 quyền `gist`**, sau đó bấm **Generate token** và copy chuỗi `ghp_...` lưu lại ở nơi an toàn.

4. Mở web **CYBR_VOCAB** → **Cài đặt → ☁️ Đồng bộ đa thiết bị (GitHub Gist)**.

5. Dán Token `ghp_...` vào ô **GitHub Personal Access Token**.

6. Bấm **✨ Tạo Gist mới** → web tự tạo 1 **Secret Gist** riêng tư, đẩy dữ liệu hiện có lên và tự điền **Gist ID** cho bạn.

7. Lưu lại **Gist ID + Token** vào ghi chú riêng hoặc trình quản lý mật khẩu.

### Mở trên điện thoại hoặc máy khác

1. Mở cùng đường link web → vào **Cài đặt → ☁️ Đồng bộ đa thiết bị (GitHub Gist)**.

2. Dán **Token** và **Gist ID** của bạn.

3. Bấm **⬇ Tải từ Gist** trước để lấy dữ liệu mới nhất về máy (tránh ghi đè dữ liệu trống lên Gist).

## 8. Sao lưu & chia sẻ bộ từ bằng file JSON

* Vào **Cài đặt → Sao lưu & Khôi phục JSON**:

  * **⬇ Xuất JSON**: tải toàn bộ bộ từ, tiến độ và thống kê thành file `.json` (web đã tự xóa sạch `geminiKey` và `githubToken` trước khi xuất).

  * **⬆ Nhập JSON**: chọn file `.json` để khôi phục dữ liệu hoặc nhập bộ từ do bạn bè gửi.

## 9. Lưu ý để không bị mất dữ liệu

* **Không học ở chế độ ẩn danh (Incognito/Private)** vì trình duyệt sẽ xóa toàn bộ `localStorage` khi đóng cửa sổ.

* Kiểm tra trình duyệt không bật tùy chọn tự xóa dữ liệu trang khi đóng tất cả cửa sổ (trên Chrome: `Settings → Privacy and Security → Site Settings → Additional Content Settings → On-device Site Data`).

* Trên **Safari / iPhone**, trình duyệt có thể tự xóa `localStorage` nếu bạn không mở web quá 7 ngày — hãy bật đồng bộ **GitHub Gist** hoặc thỉnh thoảng bấm **Xuất JSON** để sao lưu.

* Không mở cùng lúc nhiều tab web để chỉnh sửa khác nhau tránh ghi đè dữ liệu cũ lên dữ liệu mới.

## 10. Giải thích nhanh một số thuật ngữ

| Thuật ngữ | Hiểu đơn giản là gì? |
| --- | --- |
| **SRS (Lặp lại ngắt quãng)** | Cách ôn tập tự động nhắc lại từ khó sớm hơn và giãn ngày xa dần cho từ đã nhớ. Vì vậy sau khi học xong 1 từ, nó sẽ tạm ẩn khỏi danh sách cần học và hẹn vài ngày sau quay lại mục **Ôn tập**. |
| **`TARGET_STREAK` vs `STREAK NGÀY HỌC`** | `TARGET_STREAK` là số lần bạn phải gõ đúng liên tiếp để **hoàn thành 1 từ** (2 hoặc 3 lần). Còn **STREAK NGÀY HỌC** là số ngày liên tiếp bạn có vào học hoặc ôn tập. |
| **Mới / Đang học / Thuần thục** | **Mới** = chưa học gõ chữ xong. **Đang học** = đã học xong nhưng lịch hẹn ôn còn ngắn. **Thuần thục** = lịch hẹn ôn tiếp theo cách từ **21 ngày trở lên**. |
| **`localStorage`** | Bộ nhớ riêng của trình duyệt trên máy bạn — nơi web tự lưu toàn bộ bộ từ và tiến độ học. |
| **`GitHub Token` / `Gist ID`** | `GitHub Token` giống **chìa khóa riêng** cho phép web truy cập tài khoản Gist của bạn; `Gist ID` là **mã ngăn tủ cố định** chứa file dữ liệu từ vựng trên GitHub. |
