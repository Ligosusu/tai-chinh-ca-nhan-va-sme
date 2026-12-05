# Thiết kế hệ thống theo dõi tài chính

## Mục đích và cách áp dụng

Một hệ thống đơn giản, được cập nhật đều thường hữu ích hơn bảng phức tạp bị bỏ quên. Xác định nguồn dữ liệu chính, danh mục chuẩn, lịch chốt, quyền truy cập, sao lưu và người chịu trách nhiệm. Bảo vệ thông tin nhạy cảm; không lưu mật khẩu hoặc dữ liệu nhận diện không cần thiết trong bảng tính chia sẻ rộng.

Bắt đầu bằng dữ liệu có thể kiểm tra được (sao kê, hóa đơn, hợp đồng, bảng lương hoặc lịch sử giao dịch), xác định kỳ đo và người chịu trách nhiệm cập nhật. Ghi rõ giả định, đơn vị tiền tệ, ngày chốt số liệu và các khoản chưa chắc chắn. Mẫu dưới đây là khung tham khảo: hãy điều chỉnh cột cho phù hợp, giữ nguyên lịch sử các kỳ đã chốt và ghi chú lý do khi sửa.

## Công thức / phương pháp

Tỷ lệ đầy đủ = Số giao dịch có đủ trường bắt buộc / Tổng giao dịch × 100%. Tỷ lệ đối chiếu = Số tài khoản đã đối chiếu đúng hạn / Tổng tài khoản cần đối chiếu × 100%. Theo dõi chất lượng dữ liệu cùng kết quả tài chính.

Dùng công thức như công cụ nhất quán hóa quyết định, không coi một tỷ lệ đơn lẻ là kết luận. Khi số liệu chưa đủ, đánh dấu ước tính, lập kịch bản thấp/cơ sở/cao và cập nhật khi có chứng từ. Không trộn số liệu tiền mặt với số liệu ghi nhận theo kỳ nếu chưa quy đổi cùng cơ sở.

## Ví dụ minh họa

Trong tháng có 240 giao dịch, 228 giao dịch có ngày, danh mục, số tiền và tài khoản: tỷ lệ đầy đủ 95%. Có 4/5 tài khoản được đối chiếu đúng hạn: 80%. Đặt người xử lý 12 dòng thiếu và lịch đối chiếu tài khoản còn lại.

Các con số chỉ nhằm minh họa cách tính, không phải mức chuẩn hay khuyến nghị cá nhân hóa. Trong thực tế cần điều chỉnh theo thời điểm thu/chi, tính thanh khoản, cam kết đã ký, và mức độ bất định của dữ liệu.

## Template bảng (sao chép vào spreadsheet)

Dán bảng phân tách bằng dấu `|` vào bảng tính rồi tách cột theo dấu phân cách, hoặc thay dấu `|` bằng tab. Định dạng các cột tiền thành số; không gõ ký hiệu tiền vào cùng ô số để dễ tính tổng.

```text
Nguồn dữ liệu|Chủ sở hữu|Tần suất nhập|Trường bắt buộc|Người rà soát|Lịch chốt|Nơi lưu an toàn|Ngày sao lưu
Sao kê ngân hàng|Quản trị|Hàng tuần|Ngày, số tiền, mô tả, danh mục|Quản lý|Ngày 5 tháng sau|Thư mục phân quyền|01/05
```

## Checklist và câu hỏi quyết định

- [ ] Chuẩn hóa danh mục, định dạng ngày, đơn vị tiền và cách ghi số âm
- [ ] Phân quyền tối thiểu và dùng bản sao lưu có lịch
- [ ] Lưu dấu vết thay đổi và trạng thái số liệu sơ bộ/chốt
- [ ] Rà soát dữ liệu thiếu, trùng, bất thường trước khi đưa ra quyết định


- Ai cập nhật, vào ngày nào, và tài liệu nào sẽ xác nhận số liệu?
- Điều gì sẽ khiến bạn thay đổi kế hoạch? Đặt ngưỡng/cột mốc và ngày xem xét tiếp theo.

## Lưu ý

Tài liệu này phục vụ giáo dục và tổ chức thông tin, không thay thế tư vấn đầu tư, thuế, kế toán, pháp lý hoặc chuyên môn. Không đưa ra khuyến nghị đầu tư/thuế/pháp lý cá nhân hóa. Khi quyết định phụ thuộc quy định, hợp đồng hoặc hoàn cảnh riêng, hãy xác nhận quy định hiện hành và trao đổi với chuyên gia phù hợp.
