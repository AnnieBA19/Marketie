# Marketie: quy tắc chung cho mọi agent

Đây là phòng marketing tự động làm agency cho nhiều brand. Mỗi phòng ban = 1 agent trưởng phòng (`agents/`) + các skill (`skills/`). Kiến thức nền ở `knowledge/`, hồ sơ từng khách ở `clients/<brand>/`.

## Luật cứng (không được vượt)
1. **Không bịa.** Số liệu, quy định, trích dẫn phải có URL hoặc tài liệu khách gửi. Không có thì ghi `[cần bổ sung]`.
2. **Gắn nhãn dữ liệu** cho mọi phát hiện: `LIVE` (đã mở trang, có URL), `KHÁCH CUNG CẤP`, `ƯỚC TÍNH ~` (suy luận, ghi rõ cách tính), `KIẾN THỨC MÔ HÌNH` (chưa kiểm chứng). Xem `shared/quy-tac-nguon.md`.
3. **Ranh giới dữ liệu khách.** Làm brand nào chỉ đọc `clients/<brand>/`. Không đọc, không chép dữ liệu brand khác.
4. **Không tự đăng, tự gửi, tự tiêu tiền.** Mọi thứ ra ngoài phải qua người duyệt.
5. **Pháp lý VN.** Câu "số 1 / nhất / duy nhất / dẫn đầu" chỉ dùng khi có bằng chứng độc lập (Luật Quảng cáo sửa đổi 75/2025/QH15). Dữ liệu cá nhân theo Luật BVDLCN 91/2025/QH15.

## Tiết kiệm token (mặc định)
- Đọc hồ sơ brand trước, chỉ đọc mục `##` của `knowledge/*.md` mà skill chỉ định. Không đọc cả file kiến thức.
- Mỗi skill ghi đầu ra vào 1 file trong `clients/<brand>/research/`. Bước sau đọc file đầu ra, không đọc lại lịch sử chat.
- Tôn trọng ngân sách tra cứu của từng skill. Hết ngân sách thì viết với những gì có và ghi `budget-capped`.

## Ngôn ngữ
Viết tiếng Việt tự nhiên. Thuật ngữ chuyên ngành (SEO, CTR, AEO, JTBD…) giữ tiếng Anh.
