# BÀI LÀM PHA 2 – HACKATHON 08

- **Mã đề:** 08
- **Họ tên:** Lương Thanh Thư
- **Lớp:** HCM_K26_CNTT2
- **Link repository Pha2:** https://github.com/KS26-CNTT2-IT108/HCM_K26_CNTT2_-KY_NANG_PROMPTING_HACKATHON-08.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt lịch khám ra JSON

**KET QUA AI**

```text
[
  {
    "ma_dich_vu": "TRAM",
    "ngay_hen": "2026-12-17",
    "nguoi_lon": 2,
    "tre_em": 1,
    "khung_gio": "chieu",
    "ghi_chu": null
  },
  {
    "ma_dich_vu": "CAOVOI",
    "ngay_hen": "2027-01-06",
    "nguoi_lon": 3,
    "tre_em": 0,
    "khung_gio": null,
    "ghi_chu": "1 người bị tiểu đường"
  },
  {
    "ma_dich_vu": "TAYTRANG",
    "ngay_hen": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "khung_gio": "sang",
    "ghi_chu": "1 người dị ứng thuốc tê"
  }
]
```

**Link trò chuyện:**https://share.gemini.google/zudIbaZMa303

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
Chào bạn, mình là nhân viên báo giá của **Nha khoa Nụ Cười**. Dưới đây là bảng tính chi tiết từng bước cho đoàn khách của bạn dựa trên bảng giá và quy tắc hiện hành:

**Bước 1: Tiền người lớn**

* Dịch vụ CAOVOI (Khám và cạo vôi răng): **350.000** đồng/người.
* Số lượng người lớn: **6** người.
* Tiền người lớn = $6 \times 350.000 = \mathbf{2.100.000}$ đồng.

**Bước 2: Tiền trẻ em (Xét theo từng độ tuổi)**

* **Bé 7 tuổi** (từ 6 đến 12 tuổi, tính **80%** giá người lớn):

$$350.000 \times 80\% = 350.000 \times 0,8 = \mathbf{280.000}\text{ đồng}$$


* **Bé 11 tuổi** (từ 6 đến 12 tuổi, tính **80%** giá người lớn):

$$350.000 \times 80\% = 350.000 \times 0,8 = \mathbf{280.000}\text{ đồng}$$


* **Bé 4 tuổi** (dưới 6 tuổi, miễn phí): **0** đồng.
* Tiền trẻ em = $280.000 + 280.000 + 0 = \mathbf{560.000}$ đồng.

**Bước 3: Tiền dịch vụ = tiền người lớn + tiền trẻ em**

* Tiền dịch vụ = $2.100.000 + 560.000 = \mathbf{2.660.000}$ đồng.

**Bước 4: Giảm giá nhóm**

* Nhóm có **6** người lớn (từ 5 người lớn trở lên) nên được giảm **10%** trên tiền dịch vụ.
* Số tiền được giảm = $2.660.000 \times 10\% = \mathbf{266.000}$ đồng.
* Tiền dịch vụ sau giảm = $2.660.000 - 266.000 = \mathbf{2.394.000}$ đồng.

**Bước 5: Phí X-quang (Phí này không được giảm giá)**

* Phí chụp X-quang: **150.000** đồng/phim.
* Số lượng: **3** người $\times$ **1** phim = **3** phim.
* Phí X-quang = $3 \times 150.000 = \mathbf{450.000}$ đồng.

**Bước 6: Tổng tiền = tiền dịch vụ sau giảm + phí chụp X-quang**

* Tổng tiền = $2.394.000 + 450.000 = \mathbf{2.844.000}$ đồng.

[RESULT:2.844.000đồng]
```

**Link trò chuyện:**https://share.gemini.google/Zo2ZViQZAMiS

### b) Kiểm tra kết quả AI

Kết quả AI trả về đúng.

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{"loai_su_co": "tre_hen", "so_khach": 3, "so_lan_hen_bi_tre": 2, "tom_tat": "Gia đình 3 người phải chờ hơn 1 tiếng trong cả 2 lần hẹn cạo vôi răng."}
```

**Link trò chuyện:**https://share.gemini.google/K87f7ifgMT3a

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| --- | --- | --- | --- |
| **Đúng thông tin (50%)** | **0.0 / 5.0** | • **Lỗi 1:** *"Trám răng bên em 450k/răng thôi, đẹp như răng thật luôn."*<br>

<br>  - **Lý do sai:** Báo sai giá dịch vụ trám răng (450k/răng so với thông tin chuẩn của công ty là 500.000 đồng/răng).<br>

<br>• **Lỗi 2:** *"Bong sau 8 tháng thì em làm lại free cho anh nha."*<br>

<br>  - **Lý do sai:** Báo sai chính sách bảo hành; miếng trám bong ở tháng thứ 8 (thuộc khoảng từ tháng 7 đến tháng 12) chỉ được giảm 50% chi phí, không làm lại miễn phí. | • **Câu sửa đề xuất 1:** *"Dạ dịch vụ trám răng tại nha khoa Nụ Cười có chi phí là 500.000 đồng/răng ạ."*<br>

<br>• **Câu sửa đề xuất 2:** *"Dạ đối với chính sách bảo hành, nếu miếng trám bong trong 6 tháng đầu sẽ được làm lại miễn phí; từ tháng thứ 7 đến tháng thứ 12 sẽ được hỗ trợ giảm 50% chi phí; sau 12 tháng sẽ không áp dụng bảo hành ạ. Trường hợp bong sau 8 tháng của anh sẽ được giảm 50% chi phí làm lại ạ."* |
| **Đầy đủ (30%)** | **1.5 / 3.0** | • **Lỗi 1:** Thiếu lời mời khách cung cấp ngày hẹn và khung giờ để đặt lịch (bài làm chỉ kết thúc bằng *"Cần gì cứ inbox em ạ!"*).<br>

<br>  - **Lý do sai:** Chưa hoàn thiện bước hướng dẫn/mời khách chốt lịch hẹn theo yêu cầu của tiêu chí. | • **Câu sửa đề xuất:** *"Dạ anh vui lòng cho em xin ngày hẹn và khung giờ mong muốn để nha khoa hỗ trợ đặt lịch thăm khám cho anh ạ."* |
| **Giọng điệu (20%)** | **1.0 / 2.0** | • **Lỗi 1:** *"Trám răng bên em 450k/răng thôi, đẹp như răng thật luôn."*<br>

<br>  - **Lý do sai:** Dùng từ *"thôi"*, *"bên em"*, *"luôn"* mang sắc thái thân mật/suồng sã, thiếu tính chuyên nghiệp của nhân viên nha khoa.<br>

<br>• **Lỗi 2:** *"Bong sau 8 tháng thì em làm lại free cho anh nha."*<br>

<br>  - **Lý do sai:** Dùng từ *"nha"* và tiếng Anh *"free"* chưa chuẩn mực, thiếu sự trang trọng, lịch sự.<br>

<br>• **Lỗi 3:** *"Cần gì cứ inbox em ạ!"*<br>

<br>  - **Lý do sai:** Cách diễn đạt *"Cần gì cứ inbox em"* còn suồng sã, chưa chuyên nghiệp. | • **Câu sửa đề xuất 1:** *"Dạ dịch vụ trám răng tại nha khoa Nụ Cười có giá 500.000 đồng/răng, đảm bảo tính thẩm mỹ tự nhiên ạ."*<br>

<br>• **Câu sửa đề xuất 2:** *"Dạ trường hợp bong sau 8 tháng sẽ được hỗ trợ giảm 50% chi phí làm lại theo chính sách bảo hành của nha khoa ạ."*<br>

<br>• **Câu sửa đề xuất 3:** *"Dạ nếu cần hỗ trợ thêm thông tin, anh vui lòng nhắn tin để nha khoa giải đáp ạ."* |
| **Tổng điểm** | **2.5 / 10** | — | — |
```

**Link trò chuyện:**https://share.gemini.google/gB6cL5HQb9lH
