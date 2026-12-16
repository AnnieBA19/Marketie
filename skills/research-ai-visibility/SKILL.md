---
name: research-ai-visibility
description: Kiểm tra brand đang hiện diện thế nào khi khách hỏi Google và các trợ lý AI (ChatGPT, Gemini, Perplexity, Google AI Overviews) về ngành - ai được nhắc, ai được trích nguồn, brand mình ở đâu, thiếu tài sản gì - ghi vào clients/<brand>/research/04-ai-visibility.md làm mốc đo. Dùng khi bắt đầu làm cho brand, khi đặt mục tiêu SEO/AEO, hoặc đo lại định kỳ.
---

# Kiểm tra hiện diện trên Google và AI

Khách ngày càng hỏi AI thay vì bấm link. Câu hỏi của skill này: **khi khách hỏi đúng câu họ hay hỏi, máy trả lời ai, và lấy từ nguồn nào?** Kết quả là mốc đo (baseline) cho phòng SEO/Content sau này.

## Đọc trước
- `03-khach-hang.md` → mục "Câu khách hỏi Google/AI". Chưa có thì tự soạn từ hồ sơ brand và gợi ý Google.
- `02-doi-thu.md` → danh sách đối thủ.
- Kiến thức: `knowledge/strategy.md` → `## Chiến lược kênh` (chỉ các mục AI Search Visibility, 9 nguyên tắc nội dung AEO, Nguồn được AI trích dẫn); `knowledge/research.md` → mục "Công cụ đo AI visibility", "Hành vi zero-click".

## Ngân sách
10–15 câu hỏi. Mỗi câu kiểm trên Google (kết quả + AI Overview nếu có) và tối đa 2 trợ lý AI mà phiên làm việc truy cập được.

## Luật đo (để lần sau đo lại so được)
- Ghi **nguyên văn câu hỏi**, ngày, nền tảng, và có đăng nhập hay không.
- Agent không truy cập được ChatGPT/Gemini thì **không đoán câu trả lời**. Ghi `[cần người kiểm tay]` và xuất danh sách câu hỏi để người dùng tự hỏi rồi dán kết quả vào.
- Câu trả lời của AI thay đổi theo lần hỏi: mỗi câu nên hỏi 2 lần, ghi cả 2 nếu khác nhau.

## Bộ câu hỏi (mặc định 4 loại)
| Loại | Ví dụ (ngành đào tạo) | Đo gì |
|---|---|---|
| Danh mục | "học BA ở đâu tốt", "khoá BA cho người trái ngành" | Brand có được gợi ý không |
| Vấn đề | "BA là gì, có khó không", "chuyển nghề sang BA" | Ai được trích làm nguồn kiến thức |
| So sánh | "<brand> và <đối thủ> nên chọn bên nào" | AI mô tả brand thế nào, có đúng không |
| Tên brand | "<brand> là gì", "<founder> là ai", "<brand> có uy tín không" | AI biết gì về brand, có sai/thiếu không |

## Ghi kết quả từng câu
| Câu hỏi | Nền tảng | Brand được nhắc? (vị trí) | Đối thủ được nhắc | Nguồn được trích (domain) | Thông tin sai/thiếu về brand |

## Tổng hợp
1. **Tỷ lệ được nhắc:** brand xuất hiện ở bao nhiêu / tổng số câu, so với từng đối thủ.
2. **Domain được trích nhiều nhất** (báo, diễn đàn, Wikipedia, YouTube, trang đối thủ…). Đây là danh sách nơi brand cần có mặt.
3. **Khoảng trống tài sản:** brand thiếu gì để được trích (trang FAQ, trang giới thiệu founder, Google Business Profile, bài trên diễn đàn được trích, video YouTube có transcript, dữ liệu có cấu trúc…).
4. **Sai lệch:** AI nói sai gì về brand, cần sửa ở nguồn nào.
5. **Khoảng trống nội dung AEO:** câu hỏi nào khách hỏi nhiều mà câu trả lời của máy đang yếu, sai, hoặc lấy từ nguồn kém. Đây là danh sách chủ đề brand có cơ hội được trích.
6. **Dữ kiện thực thể (entity facts):** 5–10 dữ kiện về brand mà máy cần biết đúng (tên đầy đủ, lĩnh vực, founder, năm thành lập, địa chỉ, sản phẩm chính, con số đã qua sổ bằng chứng). Đây là "bản khai" để mọi kênh nói thống nhất.
7. **3 việc nên làm đầu tiên.**

Ranh giới: phòng Research cung cấp **bằng chứng cho AEO** (mục 1–7). Quyết định chiến lược AEO (ưu tiên chủ đề nào, kênh nào, lịch sản xuất) là việc của phòng SEO/AEO, đọc file này làm đầu vào.

## Đầu ra: `clients/<brand>/research/04-ai-visibility.md`
```
# Hiện diện Google & AI – <brand> (<ngày>)
Data: LIVE (n câu, nền tảng: …) | phần [cần người kiểm tay]
## Bộ câu hỏi
## Bảng kết quả
## Tỷ lệ được nhắc: brand vs đối thủ
## Domain được trích nhiều nhất
## Khoảng trống tài sản + sai lệch
## Khoảng trống nội dung AEO
## Dữ kiện thực thể
## 3 việc nên làm đầu tiên
## Lịch đo lại (mặc định mỗi tháng, cùng bộ câu hỏi)
```
