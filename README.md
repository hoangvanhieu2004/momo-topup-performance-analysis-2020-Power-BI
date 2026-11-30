![MoMo Topup 2020 Dashboard](images/Page_1.png)

# 📊 MoMo Topup Profitability Analysis | Power BI

_Phân tích hiệu suất dịch vụ nạp tiền điện thoại (Topup) trên ví điện tử MoMo năm 2020 và đánh giá đề xuất tăng cashback._

- **Business question:** Làm sao tăng trưởng Topup mà vẫn có lãi khi đối thủ đang cashback sâu? Có nên tăng cashback lên 2–3% cho mọi nhà mạng không?
- **Domain:** Ví điện tử / Fintech – dịch vụ nạp tiền điện thoại
- **Tools:** Excel · Power Query · Power BI (mô hình hình sao, DAX)

> Đây là dự án cá nhân dựa trên bài take-home test, không phải sản phẩm chính thức của MoMo. Dữ liệu là mẫu nhỏ, không phản ánh quy mô thực tế của công ty.

---

## 📑 Table of Contents

1. [📌 Background & Overview](#-background--overview)
2. [📂 Dataset Description & Data Structure](#-dataset-description--data-structure)
3. [🧠 Design Thinking Process](#-design-thinking-process)
4. [📊 Key Insights & Visualizations](#-key-insights--visualizations)
5. [🔎 Final Conclusion & Recommendations](#-final-conclusion--recommendations)

---

## 📌 Background & Overview

### 📖 What is this project about?

Khi khách nạp tiền điện thoại qua MoMo, nhà mạng trả hoa hồng cho MoMo. MoMo hoàn lại 1% cashback cho khách và giữ phần còn lại. Đối thủ đang cashback sâu, nên MoMo cân nhắc tăng cashback lên 2–3% tùy nhà mạng. Dự án dựng dashboard Power BI 4 trang nhằm:

✔️ Theo dõi lợi nhuận và doanh thu Topup hàng tháng (2 North Star Metric).
✔️ Tìm ra lợi nhuận thật sự đến từ nhà mạng nào và nhóm người dùng nào.
✔️ Mô phỏng tác động của mức cashback đề xuất lên lợi nhuận, và giao dịch phải tăng bao nhiêu để hoà vốn.
✔️ Đưa ra hành động cụ thể kèm chỉ số theo dõi.

### 👤 Who is this project for?

✔️ Trưởng sản phẩm Topup (người dùng chính của dashboard)
✔️ Bộ phận Tài chính và Marketing khi quyết định ngân sách cashback, khuyến mãi
✔️ Bộ phận làm việc với nhà mạng khi đàm phán hoa hồng

---

## 📂 Dataset Description & Data Structure

### 📌 Data Source

- **Source:** Bài take-home test, file [`raws/3) Take-home Test_Questions.xlsx`](raws/3%29%20Take-home%20Test_Questions.xlsx)
- **Size:** 3 bảng: 13.495 giao dịch, 13.428 dòng thông tin người dùng (13.390 người sau khi bỏ trùng), 5 nhà mạng
- **Period:** 01/01/2020 – 31/12/2020
- **Format:** .xlsx

### 📊 Data Structure & Relationships

#### 1️⃣ Table Schema & Data Snapshot

Dự án dùng cả 3 bảng trong file gốc:

| Bảng | Quy mô | Nội dung |
|---|---|---|
| `Transactions` | 13.495 giao dịch | Người dùng, mã đơn, ngày, số tiền, nhà mạng, trạng thái mua hộ |
| `User_Info` | 13.428 dòng | Ngày dùng đầu tiên, địa điểm, tuổi, giới tính |
| `Commission` | 5 nhà mạng | Tỷ lệ hoa hồng trả cho MoMo |

<details>
<summary>Bảng <code>Commission</code> và mức cashback đề xuất (bấm để mở)</summary>

| Nhà mạng | Hoa hồng | Cashback hiện tại | Cashback đề xuất |
|---|---:|---:|---:|
| Viettel | 2% | 1% | 2% |
| Mobifone | 3% | 1% | 2,5% |
| Vinaphone | 4% | 1% | 3% |
| Vietnamobile | 4% | 1% | 3% |
| Gmobile | 4% | 1% | 3% |

</details>

#### 2️⃣ Data Relationships

Mô hình hình sao gồm 1 bảng sự kiện `Transactions` và 3 bảng chiều `Users`, `Commission`, `Date`.

![Mô hình dữ liệu](images/Modeling.png)

| Quan hệ | Khóa | Loại | Trạng thái |
|---|---|---|---|
| `Users` → `Transactions` | `User_ID` | 1:N | Kích hoạt |
| `Commission` → `Transactions` | `Merchant_ID` | 1:N | Kích hoạt |
| `Date` → `Transactions` | `Date` = `Transaction_Date` | 1:N | Kích hoạt |
| `Date` → `Users` | `Date` = `First_Tran_Date` | 1:N | Không kích hoạt (dùng cho chỉ số người dùng mới) |

---

## 🧠 Design Thinking Process

| Bước | Nội dung |
|---|---|
| 1️⃣ **Empathize** | Dùng 5W1H và Empathy Map cho Trưởng sản phẩm Topup: đang chịu sức ép cashback từ đối thủ, cần tăng trưởng nhưng không được "đốt" hết lợi nhuận. |
| 2️⃣ **Define point of view** | North Star 1: **Lợi nhuận Topup hàng tháng**; North Star 2: **Doanh thu Topup hàng tháng**. Growth Formula: Lợi nhuận = GMV × (Hoa hồng % − Cashback %). Ba góc nhìn: Tổng quan, Nhà mạng, Nhóm người dùng. |
| 3️⃣ **Ideate** | Mỗi góc nhìn thành một trang trả lời một câu hỏi; thêm bảng kịch bản cashback để tính số lần giao dịch phải tăng để giữ lợi nhuận; trang cuối gom kết luận và hành động. |
| 4️⃣ **Prototype and review** | Dựng dashboard khung 1920 × 1080 (màu `#A50064`, `#FFFFFF`, `#000000`), đối chiếu tổng số với dữ liệu gốc: GMV 694.604.234đ, doanh thu 18.712.727đ, lợi nhuận 11.766.685đ. |

## ⚒️ Main Process

1️⃣ **Data Cleaning & Preprocessing (Power Query)**

| Vấn đề | Số dòng | Cách xử lý |
|---|---:|---|
| Ngày giao dịch dạng `27/9/2020` | 226 | Đổi về một định dạng ngày |
| `Amount` lưu dạng chữ, có dấu phẩy | Toàn bộ | Bỏ dấu phẩy, đổi sang số |
| `Purchase_status` để trống | 11.260 | Gán nhãn "Tự mua" (suy luận từ đề bài) |
| Năm sai trong ngày đầu tiên (`99xx`, `3020`) | 74 | Sửa thành `20xx` và `2020` |
| Giới tính có 8 cách ghi | Toàn bảng | Gộp về Nam và Nữ |
| "Ho Chi Minh City" và "HCMC" | 63 | Gộp làm HCMC |
| `User_id` trùng | 38 | Giữ dòng đủ thông tin nhất, nếu bằng nhau giữ dòng đầu |
| Số tiền bất thường | 9 | Giữ lại và gắn cờ (`Amount_Flag`), chiếm khoảng 1,8% GMV |

Tuổi và địa điểm `Unknown` được giữ thành nhóm riêng; "Other" và "Other Cities" giữ riêng vì dữ liệu không giải thích khác biệt.

2️⃣ **Modeling & DAX Measures**

| Chỉ số | Công thức |
|---|---|
| GMV | Tổng `Amount_VND` |
| Doanh thu | Tổng (`Amount_VND` × Hoa hồng %) |
| Chi phí cashback | Tổng (`Amount_VND` × `Cashback_Current_Pct`) |
| Lợi nhuận | Doanh thu − Chi phí cashback |
| Biên lợi nhuận | Lợi nhuận ÷ Doanh thu |
| Giá trị trung bình mỗi giao dịch | GMV ÷ Số giao dịch |
| Người dùng mới | Số người có `First_Tran_Date` trong kỳ |

Lợi nhuận ở đây chỉ trừ cashback, chưa gồm chi phí vận hành và marketing.

3️⃣ **Power BI Visualization:** 4 trang, chuyển trang bằng nút ở góc trên bên phải.

| Trang | Câu hỏi trả lời | Bộ lọc |
|---|---|---|
| 1. Tổng quan | Dịch vụ đang tốt hay xấu, thay đổi do đâu, diễn ra khi nào? | Tháng, Nhà mạng, Loại mua |
| 2. Nhà mạng | Tiền lãi đến từ đâu, cashback mới ảnh hưởng ra sao? | Tháng, Nhà mạng, Loại mua |
| 3. Nhóm người dùng | Ai mang lại giá trị cao nhất, nên nhắm vào nhóm nào? | Tháng, Nhà mạng, Giới tính, Địa điểm |
| 4. Recommendation + Insight | Kết luận và nên làm gì tiếp theo? | Không |

- File Power BI: [`power_bi/Momo_finance_dashboard.pbix`](power_bi/Momo_finance_dashboard.pbix)
- Bản PDF xem nhanh: [`power_bi/Momo_finance_dashboard.pdf`](power_bi/Momo_finance_dashboard.pdf)

---

## 📊 Key Insights & Visualizations

### 🔍 Dashboard Preview

#### 1️⃣ Tổng quan

![Trang Tổng quan](images/Page_1.png)

📌 Analysis 1:
- **Observation:** Cả năm đạt GMV 694,6 triệu, doanh thu 18,7 triệu, lợi nhuận 11,8 triệu, biên lợi nhuận 62,9%. Tháng 12 so với tháng 1, số giao dịch tăng 25,5% và lợi nhuận tăng 17,6%, nhưng giá trị trung bình mỗi giao dịch giảm 9,2%. Các ngày 10, 20 và 28–31 có trung bình 51,2 giao dịch/ngày so với 33,7 của các ngày còn lại; Chủ nhật thấp nhất (34,0).
- **Recommendation:** Chạy nhắc nạp trước các ngày 10, 20 và cuối tháng, thử kích cầu vào Chủ nhật; đối chiếu với lịch khuyến mãi để biết cao điểm đến từ đâu.

#### 2️⃣ Nhà mạng

![Trang Nhà mạng](images/Page_2.png)

📌 Analysis 2:
- **Observation:** Viettel chiếm 51,5% GMV nhưng chỉ 30,4% lợi nhuận (hoa hồng thấp nhất, 2%); Mobifone lãi nhiều nhất (32,6% lợi nhuận); Vinaphone chỉ 17,8% GMV nhưng tạo 31,4% lợi nhuận. Nếu áp cashback đề xuất cho mọi nhà mạng mà giao dịch không đổi, **lợi nhuận giảm 79,5%**; giao dịch phải tăng **×4,9** để hoà vốn, và Viettel không còn lãi (biên 0%).
- **Recommendation:** Không áp cashback đề xuất đồng loạt. Nếu cần tăng, dùng mức thấp hơn (Viettel 1%, Mobifone 1,5%, còn lại 2%): lợi nhuận chỉ giảm 20,5% và cần ×1,3 giao dịch để hoà vốn. Đàm phán tăng hoa hồng Viettel thêm 0,5 điểm % (+15,2% lợi nhuận).

#### 3️⃣ Nhóm người dùng

![Trang Nhóm người dùng](images/Page_3.png)

📌 Analysis 3:
- **Observation:** Mua hộ chỉ chiếm 16,6% số giao dịch nhưng tạo 36,5% GMV và 39,2% lợi nhuận (2.066 đồng lợi nhuận mỗi giao dịch so với 635 đồng của Tự mua). Tuổi càng cao, giá trị càng lớn: trên 37 tuổi đạt 1.141 đồng mỗi giao dịch, 18–22 tuổi chỉ 590 đồng; 25,4% giao dịch của nhóm trên 37 tuổi là Mua hộ. Người dùng cũ tạo 70,6% lợi nhuận.
- **Recommendation:** Ưu đãi có chọn lọc cho Mua hộ từ 100.000đ, ưu tiên khách từ 33 tuổi, thay vì tăng cashback cho tất cả.

#### 4️⃣ Recommendation + Insight

![Trang Recommendation + Insight](images/Page_4.png)

📌 Analysis 4:
- **Observation:** Trang tổng hợp kết luận chính, 6 hành động đề xuất (A1–A6) kèm insight làm căn cứ và chỉ số theo dõi, cùng tác động lên 4 bên: người dùng, tài chính MoMo (chi phí cashback tăng từ 37,1% lên 87,1% doanh thu nếu giao dịch không đổi), nhà mạng và cạnh tranh.
- **Recommendation:** Thử A/B cashback trên một nhóm nhỏ trước khi áp dụng rộng, vì dữ liệu chưa đo được khách phản ứng với cashback ra sao.

---

## 🔎 Final Conclusion & Recommendations

👉🏻 Dựa trên các phân tích trên, đề xuất **Trưởng sản phẩm Topup** cân nhắc:

| # | Key Insight | Recommendation | Bộ phận |
|---|---|---|---|
| 1 | **Cashback đề xuất làm mất 79,5% lợi nhuận** nếu giao dịch không đổi; cần ×4,9 giao dịch để hoà vốn | Không áp đồng loạt. Nếu buộc phải tăng, dùng mức thấp hơn (lợi nhuận −20,5%, cần ×1,3 giao dịch) và thử A/B trước | Sản phẩm Topup, Tài chính |
| 2 | **Nhiều GMV chưa chắc nhiều lãi**: Viettel chiếm 51,5% GMV nhưng chỉ 30,4% lợi nhuận | Đàm phán tăng hoa hồng Viettel thêm 0,5 điểm % (+15,2% lợi nhuận) trước khi tăng cashback | Đối tác nhà mạng |
| 3 | **Mua hộ và khách lớn tuổi có giá trị cao**: Mua hộ lãi ~3,3 lần mỗi giao dịch so với Tự mua; khách trên 37 tuổi gấp ~1,9 lần nhóm 18–22 | Dồn ưu đãi cho Mua hộ từ 100.000đ, ưu tiên khách từ 33 tuổi | Marketing |
| 4 | **Cao điểm ngày 10, 20 và cuối tháng**: 51,2 giao dịch/ngày so với 33,7 ngày thường | Chạy nhắc nạp trước các ngày cao điểm, thử kích cầu Chủ nhật | Marketing |

**Hạn chế:** dữ liệu là mẫu nhỏ nên đọc theo tỷ trọng và xu hướng; gần như mỗi người chỉ có một giao dịch nên chưa đo được retention; số người dùng mới giảm từ 603 (tháng 1) xuống 76 (tháng 12) có thể do cách lấy mẫu; không có dữ liệu đối thủ, lịch khuyến mãi hay mục tiêu tháng; kịch bản cashback giả định số giao dịch và cơ cấu nhà mạng không đổi.

<details>
<summary>Cách mở dashboard (bấm để mở)</summary>

1. Tải hoặc clone repository này.
2. Chỉ cần xem kết quả: mở [`power_bi/Momo_finance_dashboard.pdf`](power_bi/Momo_finance_dashboard.pdf).
3. Muốn tương tác: mở `power_bi/Momo_finance_dashboard.pbix` bằng Power BI Desktop.
4. Nếu Power BI báo không tìm thấy dữ liệu, vào **Transform data → Data source settings**, đổi đường dẫn tới file `raws/3) Take-home Test_Questions.xlsx` trên máy của bạn, rồi bấm **Refresh**.

```text
.
├── raws/3) Take-home Test_Questions.xlsx   # Dữ liệu gốc
├── power_bi/Momo_finance_dashboard.pbix    # File Power BI
├── power_bi/Momo_finance_dashboard.pdf     # Bản PDF
└── images/                                 # Ảnh mô hình và 4 trang dashboard
```

</details>
