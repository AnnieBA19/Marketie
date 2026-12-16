---
name: research-ask
description: Nghiên cứu theo yêu cầu trong lúc vận hành - nhận một câu hỏi bất kỳ của người dùng về brand, thị trường, đối thủ, khách hàng, xu hướng, kênh, luật..., tự chọn kỹ thuật phù hợp (tra web, soi đối thủ, đào bình luận khách, kiểm tra AI, phỏng vấn), trả về bản trả lời ngắn có nguồn và cập nhật vào hồ sơ research của brand. Dùng khi người dùng hỏi "tìm hiểu giúp…", "check xem…", "vì sao…", "đối thủ đang…", "khách nghĩ gì về…".
---

# Nghiên cứu theo yêu cầu

Phòng Research không chỉ chạy một lần lúc đầu. Mỗi câu hỏi trong lúc vận hành là một nghiên cứu nhỏ: **trả lời nhanh, có nguồn, và cộng dồn vào hiểu biết chung của brand** để lần sau không phải tìm lại.

## Bước 1: Hiểu câu hỏi (không tốn tra cứu)
- Xác định brand. Đọc `clients/<brand>/ho-so-brand.md` và `research-pack.md`.
- **Kiểm tra đã có câu trả lời chưa:** tìm (grep) từ khoá trong `clients/<brand>/research/`. Đã có và còn hạn (theo sổ bằng chứng) thì trả lời luôn từ đó, ghi "theo research ngày …", không tra lại.
- Viết lại câu hỏi thành 1 câu cụ thể + quyết định mà câu trả lời sẽ phục vụ (ví dụ "để chọn có mở kênh TikTok không"). Không rõ quyết định thì hỏi người dùng 1 câu, hoặc tự giả định và đánh dấu ★.

## Bước 2: Chọn kỹ thuật
| Loại câu hỏi | Kỹ thuật (lấy cách làm từ skill tương ứng, chế độ nhanh) |
|---|---|
| Thị trường, xu hướng, quy mô, luật | `research-market` |
| Đối thủ đang làm gì, giá, quảng cáo | `research-competitor` |
| Khách nghĩ gì, nói gì, sợ gì | `research-customer` |
| Brand hiện ra thế nào trên Google/AI | `research-ai-visibility` |
| Cần biết "vì sao" mà trên mạng không có | `research-interview` (chế độ Chuẩn bị) |
| Câu tuyên bố có dùng được không | `research-evidence-ledger` (phần soát tuyên bố) |
Câu hỏi chéo nhiều loại thì kết hợp tối đa 2 kỹ thuật.

## Ngân sách (chế độ nhanh)
Mặc định ≤ 8 lượt tìm kiếm + 6 trang đọc. Câu hỏi lớn hơn mức này thì báo người dùng trước: "Câu này cần chạy đủ skill X, khoảng n lượt tra cứu, chạy không?"

## Bước 3: Trả lời
Ghi vào `clients/<brand>/research/hoi-dap/<ngày>-<chu-de>.md` và gửi người dùng bản tóm tắt:
```
Câu hỏi: …
Trả lời ngắn (2–3 câu): …
Bằng chứng: 3–5 gạch đầu dòng, mỗi dòng có [E-xx] hoặc URL
Độ tin cậy: cao / trung bình / thấp + vì sao
Gợi ý hành động: 1–2 việc
Còn chưa biết: … (và cách tìm, ví dụ phỏng vấn 5 khách)
```

## Bước 4: Cộng dồn
- Nguồn mới → sổ bằng chứng (`05-so-bang-chung.md`).
- Phát hiện làm thay đổi hiểu biết cũ (đối thủ đổi giá, khách có nỗi đau mới…) → sửa mục tương ứng trong file `01`→`04` và ghi 1 dòng vào mục `## Nhật ký cập nhật` cuối `research-pack.md`.
- Phát hiện chỉ dùng cho lần hỏi này → chỉ để trong file hỏi đáp.
