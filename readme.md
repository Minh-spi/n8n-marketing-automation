# Hệ thống Marketing Automation theo Hành vi Khách hàng (`n8n`)

Workflow tự động hóa chăm sóc khách hàng qua email cá nhân hóa dựa trên hành vi truy cập website (xem bài viết, xem sản phẩm, thêm vào giỏ hàng, mua hàng), xây dựng trên **n8n**, **Google Sheets**, **JavaScript** và **Gmail API**.

> Đồ án học phần Quản trị quan hệ khách hàng (`COM3003_49K29.1`, **02/2026**) — Nhóm 1.1, **Đại học Kinh tế – Đại học Đà Nẵng**. Mô phỏng bối cảnh bán lẻ công nghệ (Phone & Laptop).

## 1. Vấn đề & Giải pháp

- **Vấn đề:** Doanh nghiệp chỉ ghi nhận dữ liệu giao dịch đã hoàn tất, bỏ lỡ hành vi tìm hiểu trước khi mua (đọc bài đánh giá, xem sản phẩm, bỏ giỏ hàng), dẫn đến tương tác đại trà và kém hiệu quả.
- **Giải pháp:** Kết nối nhật ký hành vi từ website (giả lập trên Google Sheets) vào **n8n** để lọc phiên truy cập chất lượng, so khớp sản phẩm tương tự theo `Tags`, áp dụng quy tắc chống gửi trùng/spam và gửi email HTML cá nhân hóa kèm mã giảm giá và tracking pixel mở thư.

## 2. Kiến trúc & Luồng xử lý

```mermaid
flowchart LR
    A["Schedule Trigger"] --> B["Google Sheets (4 tab)<br/>User · Product · Content · Tracking"]
    B --> C["Filter1<br/>Time > 60s · Scroll > 30% · Status rỗng"]
    C --> D["Code (JavaScript)<br/>Gom UserID · Purchase Reset<br/>Cooldown 24h · Tag Matching Top 3"]
    D --> E["Filter<br/>skip_mail = false"]
    E --> F["Gmail API<br/>Gửi email HTML + Webhook pixel"]
    E --> G["Split Out<br/>Cập nhật Last_Sent (User)<br/>& Status = Done (Tracking)"]
```

### Quy tắc nghiệp vụ chính trong node JavaScript
- **Lọc hành vi chất lượng (`Filter1`):** Chỉ xử lý dòng chưa quét (`Status` rỗng) có thời gian xem **`> 60s`** và cuộn trang **`> 30%`**.
- **Purchase Reset:** Nếu khách hàng đã `Purchase` trong đợt dữ liệu, bỏ qua các hành vi trước thời điểm mua để tránh gửi nhắc nhở sai ngữ cảnh.
- **Cooldown 24h:** Kiểm tra cột `Last_Sent` ở bảng `User` để đảm bảo mỗi khách hàng không nhận quá 1 email trong 24 giờ.
- **Phân nhánh kịch bản & gợi ý:**
  - `ABANDONED_CART` (ưu tiên khi có `Add_cart`): nhắc quay lại giỏ hàng kèm voucher.
  - `RECOMMENDATION` (khi xem `Product`/`Content` thuộc nhóm `Phone` hoặc `Laptop`): gợi ý **Top 3 sản phẩm cùng danh mục** có số lượng `Tags` trùng khớp cao nhất.
- **Theo dõi mở thư:** Nhúng pixel `<img src="https://YOUR_N8N_DOMAIN/webhook/track-email-open?..." />` trong template email HTML.

## 3. Cấu trúc cơ sở dữ liệu (Google Sheets)

| Tab | Các cột chính | Vai trò |
|---|---|---|
| `User` | `UserID`, `User_email`, `Name`, `Gender`, `Last_Sent` | Định danh khách hàng & kiểm soát Cooldown 24h |
| `Product` | `Name`, `Product_URL`, `Category`, `Tags`, `Price_Original`, `Price_Sale`, `Discount_Text`, `Link ảnh` | Kho sản phẩm (`Phone`/`Laptop`) để so khớp gợi ý |
| `Content` | `ContentID`, `Content_URL`, `Title`, `Content_Type`, `Category`, `Tags`, `Link ảnh` | Bài viết công nghệ dùng chuyển đổi người đọc sang sản phẩm |
| `Tracking` | `LogID`, `Timestamp`, `UserID`, `Action`, `Object_Type`, `Object_URL`, `Time (s)`, `Scroll (%)`, `Status` | Nhật ký hành vi (`View`, `Add_cart`, `Purchase`) & trạng thái quét (`Done`) |

- **Dữ liệu mẫu (Google Sheets):** [Du_Lieu_Mau_n8n_Marketing_Automation](https://docs.google.com/spreadsheets/d/1Lge3TKxEGNESpq1roY3q5vlTLnzKpRkRyvjRWLUUu_o/edit) *(gồm sẵn 6 khách hàng, 9 sản phẩm, 4 bài viết và 8 dòng log kiểm thử đủ mọi nhánh).*

## 4. Cấu trúc repository đề xuất

```text
n8n-marketing-automation/
├── WF_final_sanitized.json     # Workflow n8n đã loại bỏ thông tin nhạy cảm
├── screenshot.png              # Ảnh chụp canvas workflow trên n8n (tự thêm sau khi import)
├── report/                     # Báo cáo toàn văn PDF (tùy chọn)
└── README.md
```

## 5. Cách import & chạy thử

1. Tạo bản sao Google Sheet mẫu ở trên và đổi `User_email` ở tab `User` sang email test của bạn.
2. Mở n8n (Cloud hoặc self-hosted `npx n8n`), chọn **Workflows → Import from File → `WF_final_sanitized.json`**.
3. Kết nối tài khoản OAuth2 cho các node **Google Sheets** (`YOUR_GOOGLE_SHEETS_CREDENTIAL_ID`) và **Gmail** (`YOUR_GMAIL_CREDENTIAL_ID`), chọn lại Spreadsheet của bạn (`YOUR_GOOGLE_SHEET_ID`).
4. Nếu dùng tính năng tracking mở email, thay `YOUR_N8N_DOMAIN` trong HTML của node **Send a message** bằng URL n8n của bạn (hoặc bỏ thẻ `<img>` pixel nếu chỉ test cục bộ).
5. Chạy thử **Execute Workflow** và kiểm tra kết quả gửi email, cột `Last_Sent` (tab `User`) và `Status = Done` (tab `Tracking`).

## 6. Vai trò của tôi (Nguyễn Văn Minh)

- Lên kế hoạch và theo dõi tiến độ thực hiện của nhóm (5 thành viên).
- Thiết kế và chuẩn hóa cơ sở dữ liệu 4 bảng trên Google Sheets (`User`, `Product`, `Content`, `Tracking`).
- Phụ trách thiết kế **Kiến trúc hệ thống** (Data Layer → Logic Layer → Interaction Layer), viết báo cáo mục Cơ sở dữ liệu & Kiến trúc hệ thống và tổng hợp định dạng báo cáo cuối cùng.

## 7. Lưu ý bảo mật & giới hạn

- File `WF_final_sanitized.json` đã được xóa bỏ Google Sheet ID thật, Credential ID, Webhook ID và domain n8n cá nhân.
- Toàn bộ dữ liệu hành vi, khách hàng và sản phẩm trong file mẫu là **dữ liệu giả lập** phục vụ mục đích học tập và kiểm thử.
