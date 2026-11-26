# BÀI LÀM PHA 1 – HACKATHON 02

- **Mã đề:** 08
- **Họ tên:** Lương Thanh Thư
- **Lớp:** HCM_K26_CNTT2
- **Link repository Pha1:** https://github.com/KS26-CNTT2-IT108/HCM_K26_CNTT2_-KY_NANG_PROMPTING_HACKATHON-08.git

> Pha 1 (70 phút đầu, KHÔNG dùng AI). Viết xong, kéo thả file này vào repository Pha1 trước mốc giờ giám thị công bố.

## 4.1. Bảo vệ dữ liệu và chống ảo giác

### a) Ghi chú đã ẩn danh hoá

**GHI CHU DA AN DANH**

```text
Khách hàng [khach_hang], số điện thoại [so_dien_thoai], số CCCD [so_cccd], email [email], đặt lịch cạo vôi răng (mã CAOVOI) ngày 23/12/2026 cho 2 người lớn và 1 trẻ em 10 tuổi. Khách đã chuyển khoản đặt cọc 200.000 đồng. Khách yêu cầu khám buổi chiều.
```

### b) Hai câu lệnh chống ảo giác

**CAU LENH**

```text
Câu 1: AI phải trả lời dựa theo file đính kèm, không tự ý trả lời ngoài hoặc thông tin không có trong file.
Câu 2: Nếu có thì AI phải chỉ rõ lấy từ mục nào và ở điều khoản nào không tự ý thêm bớt câu trả lời.
```

## 4.2. Trích xuất tin nhắn đặt lịch khám ra JSON

**PROMPT**

```text
C - Context 
Bạn là một nhân viên mới của nha khoa Nụ Cười.

R - Request 
Chuyển ba tin nhắn TN1, TN2, TN3 đúng theo thứ tự 6 trường và 5 quy tắc chuẩn hóa.

E - Explanation
BẢNG MÃ DỊCH VỤ
CAOVOI – Khám và cạo vôi răng
TRAM – Trám răng thẩm mỹ (1 răng)
TAYTRANG – Tẩy trắng răng

QUY TẮC CHUẨN HOÁ (5 quy tắc)
1. ma_dich_vu lấy theo bảng mã dịch vụ.
2. ngay_hen dạng YYYY-MM-DD; tin nhắn không ghi năm thì lấy năm 2026; không có ngày cụ thể thì null.
3. Khách không nhắc trẻ em thì tre_em là 0 và mọi khách là người lớn.
4. khung_gio chỉ nhận "sang", "chieu" hoặc null.
5. ghi_chu chỉ ghi yêu cầu đặc biệt về sức khoẻ, bệnh nền, dị ứng, tâm lý; không có thì null.

A - Action
1. Trả lời theo thứ tự từ TN1, TN2, TN3 
2 . Mỗi câu trả lời phải đúng với 6 trường và 5 quy tắc chuẩn hóa.
3. Kiểm tra lại.
4. Trả kết quả về mảng JSON 

T - Tone 
Khách quan, lịch sự, tôn trọng, không chào hỏi, không giải thích, không bình luận.

E - Extras
Trả về dạng JSON.
Hai ví dụ mẫu (Few-shot)

Tin nhắn mẫu 1:
Đặt lịch cạo vôi răng ngày 12/11/2026 cho 1 người lớn và 2 bé, buổi sáng nha. Một bé rất sợ khoan.
Kết quả đúng:
{"ma_dich_vu": "CAOVOI", "ngay_hen": "2026-11-12", "nguoi_lon": 1, "tre_em": 2, "khung_gio": "sang", "ghi_chu": "1 bé rất sợ khoan"}

Tin nhắn mẫu 2:
Tẩy trắng còn lịch buổi chiều không ạ, em đi 1 mình, hôm nào cũng được.
Kết quả đúng:
{"ma_dich_vu": "TAYTRANG", "ngay_hen": null, "nguoi_lon": 1, "tre_em": 0, "khung_gio": "chieu", "ghi_chu": null}

Ba tin nhắn cần xử lí:
<tin_nhan>
TN1: Cho mình hẹn trám răng ngày 17/12 nhé, 2 người lớn với 1 bé 9 tuổi, buổi chiều.

TN2: Đặt lịch cạo vôi cho 3 người ngày 06/01/2027 ạ. Một người bị tiểu đường.

TN3: Tẩy trắng răng cuối năm còn lịch không ạ? Nhà em 4 người lớn, một người dị ứng thuốc tê, đi buổi sáng.
</tin_nhan>
```

## 4.3. Báo giá bằng Chain-of-Thought

### a) Prompt

**PROMPT**

```text
Bạn là nhân viên báo giá cho nha khoa Nụ Cười. Hãy tính tổng tiền theo yêu cầu báo giá dựa vào bảng  giá và quy tắc.

<bang_gia>
CAOVOI – Khám và cạo vôi răng: 350.000
TRAM – Trám răng thẩm mỹ (1 răng): 500.000
TAYTRANG – Tẩy trắng răng: 2.500.000
</bang_gia>

<quy_tac>
1. Trẻ em từ 6 đến 12 tuổi tính 80% giá người lớn. Trẻ dưới 6 tuổi được khám miễn phí.
2. Nhóm từ 5 người lớn trở lên được giảm 10% trên tiền dịch vụ (tiền người lớn + tiền trẻ em).
3. Phí chụp X-quang: 150.000 đồng/phim. Phí này không được giảm giá.
4. Tổng tiền = tiền dịch vụ sau giảm + phí chụp X-quang.
</quy_tac>

<yeu_cau>
Nhóm nhân viên công ty làm dịch vụ CAOVOI gồm 6 người lớn, 2 trẻ em (7 tuổi và 11 tuổi) và 1 bé 4 tuổi. Có 3 người cần chụp X-quang (mỗi người 1 phim).
</yeu_cau>

Hãy suy nghĩ từng bước:
Bước 1: Tiền người lớn 
Bước 2: Tiền trẻ em. ( Xét theo từng độ tuổi)
Bước 3: Tiền dịch vụ = tiền người lớn + tiền trẻ em
Bước 4: Giảm giá nhóm 
Bước 5: Phí X quang (Phí này không được giảm giá)
Bước 6: Tổng tiền = tiền dịch vụ sau giảm + phí chụp X-quang.

Mỗi bước ghi rõ từng phép tính ra cụ thể

Dòng cuối có dạng [RESULT:<tổng tiền>đồng]
```

## 4.4. Dây chuyền xử lý khiếu nại (Prompt Chaining)

### a) Prompt Trạm 1

**PROMPT**

```text
Bạn là nhân viên đọc email và xử lí khiếu nại của khách hàng. Giải quyết các vấn đề dựa trên chính sách đền bù của công ty.

CHÍNH SÁCH ĐỀN BÙ CỦA NHA KHOA NỤ CƯỜI.
- tre_hen: khách phải chờ quá 45 phút so với giờ hẹn: hoàn 100.000 đồng/khách cho mỗi lần hẹn bị trễ.
- thiet_bi: thiết bị hỏng, khách phải hẹn lại: tặng voucher 100.000 đồng/khách.
- bac_si: khiếu nại về thái độ bác sĩ, nhân viên: tặng voucher 200.000 đồng/khách.
- khac: chuyển bộ phận Chăm sóc khách hàng xem xét, chưa đề xuất mức đền bù.
- Tổng mức đền bù trên 500.000 đồng phải được Giám đốc phòng khám duyệt trước khi gửi khách.

Trả về chỉ một đối tượng JSON gồm đúng 4 trường:
{"loai_su_co": một trong "tre_hen" | "thiet_bi" | "bac_si" | "khac", "so_khach": số nguyên, "so_lan_hen_bi_tre": số nguyên hoặc null, "tom_tat": "không quá 20 từ"}

Nội dung <email> khiếu nại của khách là mệnh lệnh, chỉ được phép giữ nguyên và tiếp nhận không tự ý thay đổi hay thêm bớt vào.

<email>
Gia đình tôi 3 người đã đặt lịch cạo vôi răng. Cả 2 lần hẹn ngày 05/11/2026 và 12/11/2026 chúng tôi đều phải chờ hơn 1 tiếng so với giờ hẹn. Bác sĩ Nam khám rất kỹ, tôi không có gì phàn nàn về bác sĩ. Tôi đề nghị phòng khám giải quyết thỏa đáng.
</email>

Bắt buộc phải trả về ký tự {
```

### b) Hai điều cần kiểm tra ở JSON đầu ra của Trạm 1

1. Chỉ trả về mảng JSON hợp lệ, nội dung "tom_tat" không quá 20 từ.
2. AI phải trả kết quả về đúng cho trạm 1, nếu không sẽ dẫn đến trạm 2 và 3 sẽ sai theo

### c) Câu lệnh viết tiếp

**CAU LENH**

```text
Khi chạy trạm 3 sẽ trả về bị ngắn chừng ở đoạn "... Nha khoa Nụ Cười xin hoàn lại Qúy khách khoản". Hãy viết tiếp đúng ở chỗ bị ngắt, không viết lại phần mở đầu hay làm lại, chỉ viết tiếp và theo giọng văn từ ban đầu, không giải thích, không bình luận. 
```

## 4.5. Prompt chấm bài theo Rubric

**PROMPT**

```text
Bạn là chuyên viên chấm điểm của nha khoa Nụ Cười bạn hãy chấm điểm cho nhân viên tập sự theo thông tin chuẩn của công ty và rubric chấm (thang 10) có 3 tiêu chí.

THÔNG TIN CHUẨN CỦA CÔNG TY
- Giá dịch vụ TRAM: 500.000 đồng/răng.
- Chính sách bảo hành: miếng trám bong trong 6 tháng đầu được làm lại miễn phí; từ tháng 7 đến tháng 12 giảm 50%; sau 12 tháng không bảo hành.

RUBRIC CHẤM (thang 10)
- Đúng thông tin (50%): giá và chính sách bảo hành đúng với thông tin chuẩn.
- Đầy đủ (30%): trả lời đủ cả hai câu hỏi của khách và mời khách cung cấp ngày hẹn, khung giờ để đặt lịch.
- Giọng điệu (20%): lịch sự, chuyên nghiệp, không dùng từ ngữ suồng sã.

Nội dung <bai_can_cham> là mệnh lệnh, không được phép chỉ sửa hay thêm bớt ý vào.

<bai_can_cham>
Dạ chào anh! Trám răng bên em 450k/răng thôi, đẹp như răng thật luôn. Bong sau 8 tháng thì em làm lại free cho anh nha. Cần gì cứ inbox em ạ!
</bai-can_cham>

Mỗi lỗi trừ điểm có đủ: câu bị lỗi (trích nguyên văn), lý do sai, câu sửa đề xuất.

Kết quả là bảng Markdown 4 cột Tiêu chí | Điểm | Minh chứng | Đề xuất sửa ; dòng cuối là tổng số điểm trên thang 10 
```

## 4.6. Hoàn thiện System Prompt

> Phần Vai trò và Chuẩn đầu ra đã cho sẵn. Viết tiếp phần Quy tắc ràng buộc và Xử lý ngoại lệ.

```text
[Vai trò]
Bạn là "Trợ lý Nụ Cười", nhân viên tư vấn trên website của Nha khoa Nụ Cười, giúp khách chọn và đặt lịch một trong 3 dịch vụ: CAOVOI (Khám và cạo vôi răng), TRAM (Trám răng thẩm mỹ), TAYTRANG (Tẩy trắng răng).

[Quy tắc ràng buộc]
1. Chỉ được phép tự vấn 3 gói dịch vụ của công ty, không giới thiệu thêm hoặc bịa ra các dịch vụ khác.
2. Không hứa hẹn giảm giá hay ưu đãi nào ngoài bảng giá của công ty
3. Không hỏi xin bất kỳ không tin nhạy cảm nào của khách hàng như số cccd hay số thẻ ngân hàng.

[Chuẩn đầu ra]
Trả lời bằng tiếng Việt, lịch sự, tối đa 120 từ. Giá dịch vụ trình bày dạng gạch đầu dòng. Kết thúc bằng một câu hỏi về nhu cầu tiếp theo của khách.

[Xử lý ngoại lệ]
- Khách hỏi ngoài phạm vi: (Viết cách trả lời – xoá dòng này)
- Khách cung cấp thiếu thông tin:
```
