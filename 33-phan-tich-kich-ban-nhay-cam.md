# Phân tích kịch bản và độ nhạy trong quyết định tài chính

## Mục đích và giới hạn

Phân tích độ nhạy cho biết đầu ra của một mô hình thay đổi thế nào khi một đầu vào thay đổi, trong khi các giả định khác được giữ cố định. Kịch bản kết hợp nhiều thay đổi có liên hệ để xem dòng tiền, hòa vốn hoặc runway có thể biến động ra sao. Hai công cụ giúp tìm biến số quan trọng và chuẩn bị câu hỏi hành động; chúng không dự đoán tương lai, không gán xác suất chắc chắn và không bảo đảm kết quả. Giá trị của mô hình phụ thuộc dữ liệu, cấu trúc và giả định.

Chương này là nội dung giáo dục, không phải tư vấn đầu tư, tín dụng, thuế hoặc pháp lý cá nhân hóa. Các tình huống và số liệu đều là **giả định minh họa** bằng đồng Việt Nam. Không khẳng định một mức giảm giá, thay đổi lãi, tỷ lệ thất thoát hoặc quy định là dữ liệu hiện hành. Khi biến số phụ thuộc hợp đồng/luật/chính sách, xác minh với nguồn phù hợp và người có chuyên môn.

## Phân biệt ba công cụ

- **Độ nhạy một biến:** thay một đầu vào, giữ phần còn lại không đổi để thấy hướng và mức ảnh hưởng. Ví dụ: số ngày khách trả chậm tăng 15 ngày, trong khi các khoản khác giữ nguyên. Hữu ích để nhận diện tác nhân, nhưng điều kiện “mọi thứ khác không đổi” thường không xảy ra ngoài đời.
- **Kịch bản nhiều biến:** tạo một tập hợp giả định nhất quán, ví dụ thu giảm đồng thời thời gian thu kéo dài và chi nguyên liệu tăng. Không nhất thiết là xác suất dự báo; nó mô tả một đường đi có thể cần chuẩn bị.
- **Ngưỡng hòa vốn/điểm kích hoạt:** xác định mức đầu vào mà tại đó một kết quả đổi trạng thái, chẳng hạn tiền dự báo xuống dưới ngưỡng nội bộ. Đây là mốc để rà soát hành động chứ không phải ranh giới rủi ro tuyệt đối.

Luôn phân biệt **dữ kiện**, **giả định** và **quyết định**. Dữ kiện cần nguồn và ngày; giả định cần lý do và dải bất định; quyết định cần chủ sở hữu và điều kiện xem lại. Không sửa giả định sau khi thấy kết quả mà không lưu lịch sử, vì dễ làm mô hình phù hợp với câu trả lời mong muốn.

## Thiết kế mô hình có thể kiểm tra

**Bước 1 — Viết câu hỏi quyết định.** Ví dụ: “Trong 13 tuần tới, tuần nào tiền xuống thấp nhất nếu khách X chậm?” rõ hơn “tình hình có ổn không?”. Đầu ra phải dùng được cho một việc cụ thể như xác minh, giảm bất định, điều chỉnh kế hoạch hoặc trình duyệt.

**Bước 2 — Chọn đầu ra.** Có thể là số dư tiền thấp nhất, số tuần trước khi chạm ngưỡng, lợi nhuận giản lược, số lượng hòa vốn, nhu cầu vốn lưu động hoặc khoản phải thu quá hạn. Định nghĩa công thức và kỳ đo; không trộn đầu ra kế toán với tiền mặt.

**Bước 3 — Lập sơ đồ tác động.** Ghi đầu vào ảnh hưởng đầu ra: sản lượng, giá thuần, tỷ lệ hủy, chi phí biến đổi, chi cố định, ngày thu, ngày trả, lãi/phí theo hồ sơ, tồn kho, đầu tư. Vẽ quan hệ: bán nhiều hơn có thể tăng biên, nhưng cũng làm tăng vốn hàng, nhân lực hoặc công nợ. Đánh dấu mối tương quan và ngưỡng công suất.

**Bước 4 — Xếp hạng bất định và tác động.** Không cần giả xác suất chính xác nếu không có dữ liệu. Có thể dùng dải thấp/cơ sở/cao do nhóm chọn và ghi nguồn: lịch sử nội bộ, điều khoản, báo giá, xác nhận khách hoặc ước lượng. Chọn vài biến trọng yếu thay vì thay tất cả cùng lúc. Ưu tiên biến vừa bất định vừa có tác động lớn và có thể theo dõi.

**Bước 5 — Xây kịch bản nhất quán.** Kịch bản cơ sở phản ánh tình trạng hiện tại; bất lợi mô tả sự kết hợp có lý do; tích cực mô tả điều kiện thuận lợi nhưng không coi đó là cam kết. Không tạo kịch bản cực đoan vô nghĩa hoặc chỉ có một mức. Ghi sự kiện kích hoạt: khách chưa xác nhận, báo giá nguyên liệu đổi, lịch giao hàng trễ.

**Bước 6 — Tính và kiểm tra.** Dùng bảng tính có công thức hiển thị, không nhập kết quả tay lặp đi lặp lại. Kiểm tra một trường hợp bằng tính tay, xác nhận đơn vị, dấu cộng/trừ, ngày và không đếm trùng. Thử đầu vào bất khả thi để xem cảnh báo; kiểm tra công thức khi ô trống hoặc khoản thu không có ngày.

**Bước 7 — Chuyển kết quả thành hành động.** Mỗi kịch bản có câu hỏi: điều gì cần xác nhận, ai làm, hạn nào, và hành động nào chỉ được thực hiện sau phê duyệt? Không nên chuyển từ “mô hình xấu” thành quyết định lớn tự động. Nêu tác động bên ngoài, chi phí chuyển đổi và rủi ro phụ.

**Bước 8 — So lại với thực tế.** Khi kỳ kết thúc, so biến nào lệch nhiều nhất, vì sao, mô hình nào bỏ sót mối quan hệ, và liệu hành động có giảm bất định không. Giữ giá trị dự báo tại thời điểm chốt để tránh đánh giá lại như thể đã biết trước.

## Ví dụ giả định: cửa hàng mùa vụ

Một cửa hàng giả định có 180 triệu đồng tiền đầu kỳ. Dự báo 8 tuần: thu 250 triệu, chi 300 triệu, tiền cuối kỳ 130 triệu nếu không có khoản nào khác. Chủ cửa hàng muốn xem ảnh hưởng của (A) khách lớn trả chậm 40 triệu ba tuần, (B) giá mua hàng tăng 8% trên phần mua 120 triệu, (C) doanh số thấp hơn 15% và chi biến đổi giảm cùng tỷ lệ. Mọi số liệu và tỷ lệ là giả định để minh họa.

| Kịch bản | Thay đổi so với cơ sở | Tác động tiền giản lược | Tiền cuối kỳ ước tính | Câu hỏi hành động |
|---|---|---:|---:|---|
| Cơ sở | Không đổi | 0 | 130 triệu | Xác minh lịch thu và mua |
| A: thu chậm | 40 triệu chuyển sang sau kỳ | −40 triệu trong kỳ | 90 triệu | Khách xác nhận ngày nào? |
| B: giá mua tăng | 8% × 120 triệu | −9,6 triệu | 120,4 triệu | Báo giá/đơn hàng nào bị ảnh hưởng? |
| C: doanh số thấp | Thu giảm giả định 15% trên 250; chi biến đổi giảm 15% trên 180 | −37,5 + 27 = −10,5 triệu | 119,5 triệu | Phần chi nào thực sự biến đổi? |

Đây là phép tính một kỳ, bỏ qua thu/chi khác. Kịch bản A thay đổi thời điểm chứ không nhất thiết làm mất khoản thu vĩnh viễn; số dư giữa kỳ có thể xuống thấp hơn 90 triệu. Kịch bản C chỉ hợp lý nếu 180 triệu đúng là chi biến đổi liên quan; nếu tiền mua hàng đã cam kết hoặc tồn kho không bán được, chi không giảm tương ứng. Không cộng tùy tiện A, B và C nếu các giả định tương tác. Có thể tạo một kịch bản kết hợp khi có lý do và nêu rõ các biến cùng xảy ra.

## Mẫu bảng độ nhạy

```text
Câu hỏi|Đầu ra|Đầu vào|Cơ sở|Thấp/bất lợi|Cao/thuận lợi|Nguồn/giả định|Kết quả|Ngưỡng nội bộ|Chỉ báo cập nhật|Hành động
Khách trả chậm|Tiền thấp nhất 8 tuần|Ngày thu AR-01|Tuần 3|Tuần 6|Tuần 2|Khách xác nhận 01/06|Tính theo lịch tiền|150.000.000|Xác nhận trước 15/06|Gọi xác nhận, cập nhật dự báo
```

Có thể dùng bảng ma trận một hoặc hai biến, chẳng hạn sản lượng theo hàng và giá đầu vào theo cột, nhưng ghi rõ công thức. Nếu có quá nhiều biến, tránh ma trận dày không thể giải thích; tập trung vào vài đòn bẩy chính. Thêm phiên bản, thời điểm chạy, người lập và người rà soát.

## Bài tập và lời giải

**Bài tập.** Một SME giả định có tiền cuối tháng cơ sở 75 triệu. Hai biến: khách trả chậm 20 triệu (tác động tiền tháng này −20 triệu); giá đầu vào tăng làm chi thêm 9 triệu. Tính kịch bản kết hợp nếu hai biến độc lập về mặt số học và cùng xảy ra. Nếu một phần 5 triệu của mức tăng giá chỉ áp dụng đơn hàng tháng sau, hãy tính lại tác động tháng này và nêu dữ liệu cần kiểm chứng.

**Lời giải.** Kịch bản kết hợp ban đầu: 75 − 20 − 9 = 46 triệu. Nếu chỉ 4 triệu trong khoản tăng đầu vào ảnh hưởng kỳ này và 5 triệu áp dụng tháng sau, tiền cuối kỳ tháng này là 75 − 20 − 4 = 51 triệu. Cần kiểm tra báo giá/đơn mua, ngày đặt hàng và ngày thanh toán, khoản 5 triệu có thực sự chuyển sang kỳ sau hay đã cam kết, lịch thu khách và ảnh hưởng tới tồn kho/giá vốn. Nếu 20 triệu chỉ bị chậm chứ không mất, tách hiệu ứng thời điểm khỏi tổn thất. Mô hình cần tính số dư lũy kế theo ngày, không chỉ cuối tháng.

## Lỗi thường gặp và cách khắc phục

- **Gọi kịch bản là dự báo:** dán nhãn rõ; mô tả điều kiện và không gán xác suất không có dữ liệu.
- **Chỉ thay một biến dù chúng liên quan:** bắt đầu bằng độ nhạy, sau đó dựng kịch bản nhất quán.
- **Thay quá nhiều giả định cùng lúc:** ghi nguồn từng biến, trình bày tác động riêng và kết hợp có giải thích.
- **Dùng mức thấp tùy ý:** dùng lịch sử, báo giá, hợp đồng, xác nhận hoặc dải giả định có lý do.
- **Bỏ qua độ trễ:** đưa ngày dòng tiền vào mô hình; doanh số và tiền thu có thể cách nhau.
- **Coi chi phí đều điều chỉnh theo doanh thu:** phân biệt biến đổi, cố định và cam kết đã phát sinh.
- **Không lưu phiên bản:** chụp dữ liệu trước quyết định và lưu sai lệch sau kỳ.
- **Tự động hóa quyết định rủi ro cao:** dùng kết quả làm tín hiệu xem xét, phê duyệt bởi người có trách nhiệm.

## Checklist

- [ ] Câu hỏi quyết định và đầu ra được viết cụ thể.
- [ ] Công thức, đơn vị, phạm vi và kỳ đo rõ ràng.
- [ ] Dữ kiện có nguồn/ngày; giả định có lý do và độ tin cậy.
- [ ] Biến trọng yếu, tương quan và điểm nghẽn công suất được xác định.
- [ ] Có cơ sở, bất lợi và thuận lợi; không coi kịch bản là cam kết.
- [ ] Dòng tiền được đặt theo ngày/tuần, không chỉ tổng kỳ.
- [ ] Công thức được kiểm tra độc lập và không đếm trùng.
- [ ] Mỗi tín hiệu có người theo dõi, hạn và hành động.
- [ ] Phiên bản cũ và kết quả thực tế được lưu để học.
- [ ] Quy định/hợp đồng/thuế cần xác minh được đánh dấu riêng.

## Lưu ý cuối

Kịch bản nhạy cảm là công cụ đối thoại và chuẩn bị, không phải lời tiên đoán hay căn cứ duy nhất cho quyết định. Mọi con số phụ thuộc giả định; cần cập nhật khi có bằng chứng, xem xét tác động liên quan và tham khảo chuyên gia nếu quyết định liên quan quyền lợi, nghĩa vụ hoặc rủi ro chuyên môn.
