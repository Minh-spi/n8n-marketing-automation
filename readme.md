# Hệ thống Marketing Automation dựa trên Hành vi Khách hàng (`n8n`)

Dự án xây dựng hệ thống tự động hóa chăm sóc khách hàng qua email cá nhân hóa dựa trên hành vi truy cập website (đọc tin tức công nghệ, xem sản phẩm, thêm vào giỏ hàng, mua hàng), sử dụng **n8n**, **Google Sheets**, **JavaScript** và **Gmail API**.

- **Bối cảnh:** Đồ án cá nhân trong học phần Quản trị quan hệ khách hàng (`02/2026`) — Đại học Kinh tế – Đại học Đà Nẵng.
- **Tài nguyên:** [Workflow JSON (WF\_final\_sanitized.json)](https://www.google.com/search?q=.%2FWF_final_sanitized.json) · [Dữ liệu mẫu (Google Sheets)](https://docs.google.com/spreadsheets/d/1Lge3TKxEGNESpq1roY3q5vlTLnzKpRkRyvjRWLUUu_o/edit)

## 1. Bối cảnh & Vấn đề Doanh nghiệp

Dự án mô phỏng một doanh nghiệp bán lẻ thiết bị công nghệ đa kênh (đặc điểm tương tự **FPT Shop**), tập trung vào 2 ngành hàng giá trị cao là **Phone** và **Laptop**. Website không chỉ bán hàng mà còn là kênh cung cấp bài đánh giá, so sánh cấu hình và tư vấn chọn thiết bị.

Tuy nhiên, hệ thống dữ liệu hiện hữu gặp 3 hạn chế lớn:
1. **Khó nhận diện nhu cầu sớm:** Chỉ ghi nhận khách hàng khi đã hoàn tất giao dịch hoặc để lại thông tin liên hệ, bỏ qua giai đoạn tìm hiểu thông tin trước mua.
2. **Chưa thể cá nhân hóa tương tác:** Hoạt động chăm sóc còn đại trà, chưa phản ánh mối quan tâm thực tế của từng người dùng tại thời điểm cân nhắc.
3. **Dữ liệu website chưa được khai thác:** Lượt xem bài viết/sản phẩm chỉ dừng ở mức hiển thị, chưa được chuyển hóa thành tín hiệu phục vụ giữ chân và chuyển đổi.

## 2. Mục tiêu Chiến dịch & Khách hàng Mục tiêu

- **Mục tiêu:**
  - Tăng tỷ lệ chuyển đổi từ người truy cập thành khách hàng tiềm năng thông qua tiếp cận đúng nội dung đang quan tâm.
  - Cá nhân hóa thông điệp theo hành vi hiện tại thay vì chỉ dựa vào lịch sử giao dịch cũ.
  - Tối ưu chi phí marketing nhờ tận dụng dữ liệu nội dung sẵn có, giảm phụ thuộc quảng cáo bám đuổi.
  - Cải thiện trải nghiệm khách hàng bằng tương tác đúng ngữ cảnh, đúng tần suất.
- **Chân dung khách hàng mục tiêu:** Người dùng đang ở giai đoạn tìm hiểu hoặc cân nhắc (đọc bài đánh giá/so sánh/tư vấn, xem trang chi tiết sản phẩm hoặc đã thêm giỏ hàng nhưng chưa thanh toán) đối với các dòng sản phẩm Điện thoại và Laptop.

## 3. Kiến trúc Hệ thống & Lựa chọn Công nghệ

Hệ thống được thiết kế theo mô hình **3 lớp**:
- **Lớp Thu thập (Data Layer):** Ghi nhận hành vi người dùng từ website và lưu trữ tập trung trên 4 bảng Google Sheets.
- **Lớp Xử lý (Logic Layer – `n8n`):** Điều phối luồng dữ liệu, lọc nhiễu, so khớp sản phẩm theo `Tags`, kiểm soát quy tắc chống spam và phân nhánh kịch bản bằng node JavaScript.
- **Lớp Tương tác (Interaction Layer):** Gửi email HTML cá nhân hóa qua Gmail API, nhúng **Tracking Pixel** (webhook) để theo dõi lượt mở thư và đồng bộ ngược trạng thái về Google Sheets.

### Vì sao chọn `n8n`?
- **Linh hoạt Low-code:** Cho phép viết mã **JavaScript** trực tiếp trong node `Code` để xử lý thuật toán đặc thù (chấm điểm tương đồng `Tags`, `Purchase Reset`, `Cooldown 24h`).
- **Trực quan & dễ debug:** Hiển thị rõ dữ liệu đầu ra tại từng node, hỗ trợ xử lý theo lô (batch processing) tốt.
- **Tối ưu chi phí:** Hỗ trợ self-host mã nguồn mở (fair-code), dễ dàng thử nghiệm và mở rộng.

## 4. Thiết kế Cơ sở Dữ liệu (4 bảng Google Sheets)

Dữ liệu mẫu tái tạo chuẩn theo cấu trúc workflow: [Du_Lieu_Mau_n8n_Marketing_Automation](https://docs.google.com/spreadsheets/d/1Lge3TKxEGNESpq1roY3q5vlTLnzKpRkRyvjRWLUUu_o/edit).

| Bảng | Các cột dữ liệu | Khóa & Vai trò nghiệp vụ |
|---|---|---|
| **`USER`** | `UserID`, `User_email`, `Name`, `Gender`, `Last_Sent` | Khóa chính `UserID`. Cá nhân hóa tên/xưng hô (Anh/Chị); `Last_Sent` là chốt chặn kiểm soát **Cooldown 24h**. |
| **`PRODUCT`** | `Name`, `Product_URL`, `Category`, `Tags`, `Price_Original`, `Price_Sale`, `Discount_Text`, `Link ảnh` | Kho sản phẩm (`Phone` / `Laptop`). `Tags` phục vụ tính điểm tương đồng; giá gốc/giảm và ảnh dựng thẳng vào email HTML. |
| **`CONTENT`** | `ContentID`, `Content_URL`, `Title`, `Content_Type`, `Category`, `Tags`, `Link ảnh` | Bài viết (`Review`, `Comparison`, `Tips`, `News`). Dùng `Category` và `Tags` để chuyển đổi người đọc tin tức sang sản phẩm tương ứng. |
| **`TRACKING`** | `LogID`, `Timestamp`, `UserID`, `Action`, `Object_Type`, `Object_URL`, `Time (s)`, `Scroll (%)`, `Status` | Khóa chính `LogID`, khóa phụ `UserID`. Ghi nhận `View`, `Add_cart`, `Purchase`, độ sâu tương tác và cờ `Status` (`Done`) chống xử lý lặp. |

## 5. Quy trình Vận hành Kỹ thuật (7 bước)

![Giao diện và kết quả chạy thử Workflow n8n](./screenshot.png)
```mermaid
flowchart LR
    A["1. Schedule Trigger"] --> B["2. Đọc 4 bảng<br/>Google Sheets"]
    B --> C["3. Filter1<br/>Status rỗng · Time > 60s<br/>Scroll > 30%"]
    C --> D["4. JavaScript Node<br/>Gom UserID · Purchase Reset<br/>Cooldown 24h · Tag Matching"]
    D --> E["5. Filter2<br/>skip_mail = false"]
    E --> F["6. Gmail API<br/>Email HTML + Tracking pixel"]
    E --> G["7. Split Out & Update<br/>Last_Sent & Status = Done"]
```

1. **Schedule Trigger:** Khởi chạy workflow tự động theo chu kỳ (24 giờ) để xử lý hành vi mới theo lô (batch processing).
2. **Thu thập dữ liệu:** Đọc song song 4 bảng `User`, `Product`, `Content`, `Tracking` từ Google Sheets.
3. **Lọc hành vi hợp lệ (`Filter1`):** Chỉ giữ dòng chưa xử lý (`Status` rỗng) có thời gian xem **`> 60 giây`** và độ cuộn trang **`> 30%`** để loại bỏ lượt thoát sớm.
4. **Phân tích hành vi & xử lý logic (`Code in JavaScript`):**
   - Gom nhóm hành vi theo `UserID` và sắp xếp theo thời gian `Timestamp`.
   - **Purchase Reset:** Nếu có hành vi `Purchase`, chỉ giữ lại các hành động phát sinh *sau* lần mua cuối để tránh gửi email nhắc sai ngữ cảnh.
   - **Cooldown 24h:** Đối chiếu `Last_Sent` với thời điểm hiện tại để chặn spam (tối đa 1 email / 24 giờ / khách hàng).
   - **Ưu tiên kịch bản:** `Purchase` → dừng nhắc; `Add_cart` → phục hồi giỏ hàng; `View` → gợi ý sản phẩm.
   - **Thuật toán Tag Matching:** So khớp `Tags` giữa bài viết/sản phẩm đã xem với kho hàng cùng danh mục (`Phone`/`Laptop`), chọn **Top 3 sản phẩm** có điểm tương đồng cao nhất.
5. **Lọc lần cuối (`Filter2`):** Loại bỏ bản ghi thiếu email hoặc đang trong thời gian chờ (`skip_mail = false`).
6. **Gửi email tự động (Gmail API):** Render email HTML động gồm lời chào cá nhân hóa, sản phẩm chính, giá gốc/giá giảm, hình ảnh, mã giảm giá, **3 sản phẩm gợi ý** và **Tracking Pixel** qua webhook n8n.
7. **Cập nhật ngược trạng thái (`Split Out`):** Ghi thời điểm `Last_Sent` vào bảng `USER` và đánh dấu `Status = Done` ở bảng `TRACKING` để khép kín vòng lặp dữ liệu.

### Kết quả chạy thử thực tế trên `n8n`



*Kết quả thực thi trên dữ liệu giả lập (4 bảng Google Sheets):*
- **Đầu vào:** `Get_Users` (**6** khách hàng) · `Get_Products` (**9** sản phẩm) · `Get_Content` (**4** bài viết) · `Get_Tracking` (**8** dòng log hành vi).
- **Lọc nhiễu (`Filter1`):** Giữ **7/8** dòng hợp lệ (`Time > 60s`, `Scroll > 30%`, `Status` rỗng) — loại 1 lượt thoát sớm.
- **Xử lý logic (`Code in JavaScript1` → `Filter`):** Gom thành **5** khách hàng duy nhất, loại 2 trường hợp không gửi (*Purchase Reset* & *Cooldown 24h*), giữ lại **3** khách hàng đủ điều kiện.
- **Đầu ra:** Gửi thành công **3 email HTML cá nhân hóa** qua Gmail API (`Send a message`), đồng thời qua `Split Out` cập nhật `Last_Sent` và đánh dấu `Status = Done` cho **4 dòng log** liên quan trên Google Sheets.

## 6. Kịch bản Tự động hóa Triển khai

- **Kịch bản 1 — Gợi ý sản phẩm từ hành vi đọc nội dung (`RECOMMENDATION`):** Khi khách hàng đọc bài viết hoặc xem sản phẩm (chưa mua), hệ thống phân tích `Tags` và gửi email giới thiệu đúng sản phẩm mục tiêu kèm Top 3 sản phẩm liên quan cùng ngành hàng.
- **Kịch bản 2 — Phục hồi giỏ hàng bỏ quên (`ABANDONED_CART`):** Khi khách hàng thêm sản phẩm vào giỏ (`Add_cart`) nhưng chưa thanh toán, hệ thống gửi email nhắc nhở kèm hình ảnh sản phẩm và **voucher giảm thêm 5%** (`FPTSAVE5`). Nếu phát hiện đã mua hàng (`Purchase`), kịch bản tự động dừng.

## 7. Kết quả, Giá trị Thực tiễn & Hướng Phát triển

### Kết quả đạt được & Giá trị
- **Tự động hóa cá nhân hóa hoàn toàn:** Chuyển từ tiếp thị "gửi đồng loạt" sang phản hồi đúng nhu cầu và ngữ cảnh của từng cá nhân.
- **Kiểm soát trải nghiệm khách hàng chặt chẽ:** Hệ thống biết "im lặng đúng lúc" nhờ cơ chế **Purchase Reset** và **Cooldown 24h**.
- **Tiết kiệm nguồn lực & dễ mở rộng:** Giảm thao tác lọc/gửi email thủ công; kiến trúc dạng mô-đun thuận tiện tích hợp thêm các kênh như Zalo ZNS, Telegram hoặc SMS.

### Hạn chế & Hướng phát triển
- **Hạn chế hiện tại:** Dữ liệu kiểm thử mang tính giả lập (chưa đo trực tiếp tỷ lệ click/chuyển đổi thực tế); chưa kết nối Email Service Provider (ESP) chuyên dụng; `Schedule Trigger` ở bản dùng thử có giới hạn chạy real-time.
- **Bài học kinh nghiệm:** Độ sạch và tính nhất quán của dữ liệu (`Product_URL`, `Content_URL`, `Category`, `Tags`) quyết định trực tiếp độ chính xác của thuật toán gợi ý.
- **Hướng phát triển:** Tích hợp **Machine Learning** dự đoán thời điểm khách hàng dễ chốt đơn nhất và triển khai **A/B Testing** tự động cho các mẫu email HTML.

**Công nghệ:** `n8n` · `Google Sheets` · `JavaScript` · `Gmail API` · `Webhook` · `HTML Email`
