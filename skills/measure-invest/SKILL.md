---
name: measure-invest
description: Đo lường hiệu quả marketing và đề xuất đầu tư - bảng KPI so với baseline, đánh giá từng kênh/loại nội dung/hoạt động, quy tắc giữ-bỏ-mở rộng, và danh sách đề xuất đầu tư (tiền hoặc công) có lý do, chi phí, kết quả kỳ vọng, cách kiểm - ghi vào clients/<brand>/do-luong/. Dùng hằng tháng, cuối quý, sau chiến dịch, hoặc khi cần trình sếp xin ngân sách.
---

# Đo lường & Đầu tư

Câu hỏi của phòng này: **đồng tiền và giờ công tiếp theo nên đặt vào đâu?** Không phải quảng cáo mới là đầu tư: một agent, một người quay, một website gộp lại cũng là đầu tư.

## Đọc
- `ke-hoach-90-ngay.md` mục KPI, Nguồn lực.
- Số liệu khách gửi trong `do-luong/so-lieu/`.
- Kiến thức: `knowledge/strategy.md` → `## Đánh giá chiến lược` (Phân tích hiệu suất, Đánh giá ROI, MMM & Incrementality testing, Đo lường AI visibility).

## Cách làm
1. **Bảng KPI:** chỉ số · baseline · mục tiêu · thực tế · % đạt · nguồn · ghi chú. Thiếu số thì ghi `[chưa có dữ liệu]` và cách lấy.
2. **Đánh giá theo đơn vị hoạt động** (mỗi sự kiện, mỗi loại nội dung, mỗi kênh): chi phí (tiền + giờ) → kết quả (reach mới, lead, học viên/đơn hàng, lượt được AI/Google nhắc) → chi phí trên mỗi kết quả.
3. **Quy tắc giữ - sửa - bỏ - mở rộng:** top 20% theo kết quả/chi phí → mở rộng; giữa → giữ hoặc sửa 1 biến; đáy → bỏ sau 2 kỳ liên tiếp.
4. **Kiểm tra tăng thêm thật (incrementality)** khi có thể: tạm dừng 1 hoạt động 2–4 tuần xem kết quả có giảm không, trước khi kết luận nó hiệu quả.
5. **Đề xuất đầu tư** (tối đa 3 mỗi kỳ), mỗi đề xuất:
```
Đề xuất · Vì sao (số liệu) · Chi phí (tiền/giờ, hoặc [cần báo giá]) · Kết quả kỳ vọng (có mốc)
Cách kiểm sau 30/60/90 ngày · Điều kiện dừng · Mức ưu tiên
```
6. **Câu hỏi cho phòng Research** khi số liệu bất thường mà không rõ nguyên nhân.

## Đầu ra: `do-luong/bao-cao-<ky>.md`
Tóm tắt 5 dòng cho sếp · Bảng KPI · Đánh giá hoạt động · Giữ/sửa/bỏ/mở rộng · Đề xuất đầu tư · Câu hỏi mở.
Khi chưa có số liệu (brand mới): làm **bản thiết lập đo lường**: KPI, nơi lấy số, ai lấy, mẫu bảng theo dõi, và đề xuất đầu tư ban đầu dựa trên research.
