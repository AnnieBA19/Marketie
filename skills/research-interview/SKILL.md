---
name: research-interview
description: Phỏng vấn và khảo sát khách hàng thật cho một brand - từ câu hỏi nghiên cứu ra kịch bản phỏng vấn sâu, form khảo sát ngắn, tiêu chí tuyển người và tin nhắn mời; sau đó tổng hợp ghi chú/transcript/kết quả form thành insight có trích dẫn nguyên văn, ghi vào clients/<brand>/research/phong-van/. Dùng khi dữ liệu trên mạng không trả lời được (lý do mua thật, lý do bỏ, giá chấp nhận được, kiểm chứng chân dung), hoặc khi người dùng muốn "hỏi thêm khách hàng".
---

# Phỏng vấn và khảo sát khách hàng

Dữ liệu trên mạng cho biết người ta **nói gì nơi công cộng**. Phỏng vấn cho biết **vì sao họ thật sự mua hay bỏ**. Skill có 2 chế độ: **Chuẩn bị** (agent soạn, người thật đi hỏi) và **Tổng hợp** (người dùng dán kết quả, agent phân tích).

## Đọc trước
- `clients/<brand>/ho-so-brand.md` mục 4.
- `03-khach-hang.md` (chân dung hiện có, giả thuyết cần kiểm).
- Kiến thức: `knowledge/research.md` → `## Phương pháp nghiên cứu` (Phỏng vấn khách hàng, Khảo sát, First-party / zero-party data có consent) và mục "Jobs To Be Done (JTBD)".

## Chế độ 1: Chuẩn bị
1. **Chốt 1 câu hỏi nghiên cứu** (ví dụ "Vì sao người đã tham gia sự kiện miễn phí không mua khoá trả phí?") và 2–3 giả thuyết cần kiểm. Câu hỏi mơ hồ thì hỏi lại người dùng 1 câu.
2. **Chọn phương pháp:**
   | Cần biết | Dùng | Cỡ mẫu mặc định |
   |---|---|---|
   | Vì sao, như thế nào, bối cảnh | Phỏng vấn sâu 20–30 phút | 5–8 người mỗi nhóm (thường đủ để thấy lặp lại) |
   | Bao nhiêu %, ưu tiên cái nào | Form khảo sát ≤ 10 câu, ≤ 3 phút | ≥ 50 câu trả lời mới đọc tỷ lệ |
3. **Kịch bản phỏng vấn** (theo JTBD, hỏi chuyện đã xảy ra, không hỏi giả định):
   - Mở đầu: xin phép ghi âm, nói rõ mục đích, không bán hàng.
   - Bối cảnh: "Kể lại lúc anh/chị bắt đầu nghĩ đến chuyện… Khi đó đang có chuyện gì?"
   - Tìm kiếm: "Anh/chị đã tìm hiểu ở đâu, hỏi ai, cân nhắc những lựa chọn nào?"
   - Quyết định: "Điều gì làm anh/chị chọn / không chọn? Lúc đó lo nhất điều gì?"
   - Sau đó: "Kết quả so với kỳ vọng thế nào? Nếu giới thiệu cho bạn, anh/chị sẽ nói gì?"
   - Kết: "Có điều gì em chưa hỏi mà anh/chị thấy quan trọng?"
   Luật: không hỏi câu dẫn dắt ("Bạn có thấy khoá học hay không?"), không hỏi "bạn có mua không nếu…" (người ta trả lời lịch sự, không đúng thật), hỏi "vì sao" tối đa 2 lần liên tiếp.
4. **Form khảo sát:** câu sàng lọc → câu hành vi (đã làm gì) → câu ưu tiên (chọn tối đa 3) → 1 câu mở → xin đồng ý liên hệ lại để phỏng vấn sâu. Có câu đồng ý xử lý dữ liệu cá nhân (Luật BVDLCN 91/2025).
5. **Tuyển người:** tiêu chí chọn (đúng nhóm, đã ra quyết định trong 6–12 tháng gần nhất), nơi tuyển (danh sách đăng ký sự kiện, group, khách cũ, người đã từ chối mua), quà cảm ơn gợi ý, **tin nhắn mời** ngắn sẵn để gửi.

Đầu ra chế độ 1: `clients/<brand>/research/phong-van/<ngày>-kich-ban.md` gồm câu hỏi nghiên cứu, giả thuyết, kịch bản, form, tiêu chí tuyển, tin nhắn mời. **Không tự gửi tin mời**; người dùng gửi.

## Chế độ 2: Tổng hợp
Đầu vào: transcript, ghi chú, hoặc file kết quả form mà người dùng dán/gửi.
1. Ẩn danh hoá: thay tên bằng mã (P1, P2…), bỏ số điện thoại, email.
2. Với từng người: bối cảnh, lực đẩy (điều làm họ muốn thay đổi), lực kéo (điều hấp dẫn ở giải pháp), lo lắng, thói quen cũ níu lại, câu nguyên văn đắt giá.
3. Gom theo chủ đề; chủ đề nào ≥ 3/5 người nhắc thì coi là mẫu hình, ít hơn thì ghi là tín hiệu.
4. Đối chiếu giả thuyết: **xác nhận / bác bỏ / chưa đủ dữ liệu**, kèm câu nguyên văn làm bằng chứng.
5. Khảo sát: tỷ lệ chỉ báo cáo khi đủ mẫu; dưới 50 câu trả lời thì ghi số tuyệt đối, không ghi %.
6. Cập nhật: thêm câu nguyên văn vào kho V-xx trong `03-khach-hang.md` (nguồn ghi "phỏng vấn P3, <ngày>"), thêm bằng chứng vào sổ bằng chứng với nhãn `KHÁCH CUNG CẤP`.

Đầu ra chế độ 2: `clients/<brand>/research/phong-van/<ngày>-tong-hop.md` gồm: tóm tắt 5 dòng, bảng giả thuyết, mẫu hình, điều bất ngờ, 3 đề xuất cho phòng liên quan, câu hỏi cho vòng sau.
