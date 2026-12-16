---
name: research-customer
description: Nghiên cứu khách hàng của một brand từ nơi họ thật sự nói chuyện (group Facebook, review Google Maps, bình luận YouTube/TikTok, forum, tin tuyển dụng) - ra chân dung tối đa 3 nhóm, JTBD, nỗi đau, rào cản, mức nhận biết, và kho câu nói nguyên văn - ghi vào clients/<brand>/research/03-khach-hang.md. Dùng trước khi định vị hoặc viết copy, hoặc khi copy không "chạm" vì không ai biết khách nói về vấn đề bằng từ gì.
---

# Nghiên cứu khách hàng

Tìm những nơi khách **than phiền, so sánh, tâm sự**, và mang về **đúng từ ngữ của họ**. Diễn giải lại không được tính là tiếng nói khách hàng.

## Đọc trước
- `clients/<brand>/ho-so-brand.md` mục 4.
- `01-thi-truong.md` (phân khúc ★), `02-doi-thu.md` (tên đối thủ để đọc review của họ).
- Kiến thức: `knowledge/research.md` → `## Nghiên cứu khách hàng` và `## Hành trình khách hàng`; khi cần phương pháp: `## Phương pháp nghiên cứu` (Voice of Customer, Social Listening).

## Ngân sách
5–8 nguồn, mỗi nguồn ≤ 5 trang đọc. Đạt **25 câu nguyên văn từ ≥ 3 loại nguồn** thì dừng. Dưới 15 thì chạy thêm 1 vòng ở 2 nguồn giàu nhất. Vẫn thiếu thì vẫn tổng hợp, ghi `Data: LIVE (n câu, dưới chuẩn)`.

## Chọn nguồn theo loại hội thoại (VN)
| Loại hội thoại | Nguồn VN nên đào | Cho biết gì |
|---|---|---|
| Trước khi mua: bối rối, so sánh | Group Facebook công khai của ngành, Voz, Tinh tế, Reddit r/vozforums, Quora/Viblo/Spiderum | Câu hỏi, nỗi sợ, tiêu chí chọn |
| Sau khi mua: đánh giá | Review Google Maps (2–4 sao) của brand **và đối thủ**, review trên Shopee/TikTok Shop nếu bán hàng | Kỳ vọng vs thực tế, lý do bỏ đi |
| Khát vọng và hoài nghi | Bình luận YouTube/TikTok ở video của ngành (không phải kênh brand) | Ước mơ, câu "có thật không?" |
| Nghề nghiệp / B2B | Tin tuyển dụng (TopCV, ITviec, LinkedIn Jobs), bình luận LinkedIn | Yêu cầu thật của thị trường |
| Câu khách hỏi máy | Gợi ý Google, "Mọi người cũng hỏi", AnswerThePublic | Câu hỏi cho SEO/AEO |

- **Facebook (nguồn lớn nhất ở VN, nhất là giáo dục):** Meta không cho API đọc group. Cách lấy theo thứ tự ưu tiên: (1) fanpage của chính khách: khách cấp quyền trang qua Meta Business, đọc bài và bình luận qua API; (2) group: khách (admin) xuất hoặc chụp các bài hỏi đáp nhiều tương tác rồi gửi vào `clients/<brand>/research/nguon-khach-gui/`; (3) công cụ social listening trả phí nếu khách có. Không đăng nhập tài khoản cá nhân để cào group.
- **Review của đối thủ quý hơn review của mình**: review 1 sao của đối thủ là lý do chuyển đổi, nguyên văn.
- Không vào group kín, không cần đăng nhập. Không thu thập tên, số điện thoại, ảnh của cá nhân (Luật BVDLCN): chỉ ghi nguyên văn câu nói + nguồn + bối cảnh ẩn danh.

## Ghi mỗi câu nguyên văn
```
- id: V-01
  cau: "<nguyên văn, giữ lỗi chính tả>"
  nguon: <URL>
  ngay: <ngày hoặc "không rõ">
  boi_canh: <ai nói, trả lời cái gì, mấy sao>
  loai: noi-dau | mong-muon | ran-can | tu-ngu | ly-do-chuyen
  muc_do: 1-5
  nhom: <tín hiệu nhóm khách, hoặc "không rõ">
```

## Tổng hợp
1. **Gom nỗi đau theo tần suất × mức độ.** Đau nhẹ nhưng ai cũng nói là sự thật của ngành; đau dữ dội dù ít người nói thường là ý tưởng chiến dịch.
2. **Tách luật chơi tối thiểu khỏi khác biệt.** Câu than này có xuất hiện ở review của mọi đối thủ không? Có → luật chơi tối thiểu.
3. **Tối đa 3 nhóm khách**, mỗi nhóm: họ là ai, JTBD ("Khi tôi…, tôi muốn…, để…"), nỗi đau chính, rào cản mua, **cảm xúc chủ đạo** (1 từ, kèm 2–3 câu nguyên văn làm bằng chứng), **mức nhận biết** (chưa biết vấn đề / biết vấn đề / biết giải pháp / biết sản phẩm / sẵn sàng mua), kênh họ ở, câu họ hỏi Google/AI.
4. **Cụm từ lặp lại:** cụm nào ≥ 3 người không liên quan cùng dùng thì ghi kèm số lần. Đây là nguyên liệu headline, chuyển thẳng cho phòng Content.
5. **Hành trình rút gọn:** nhận biết → cân nhắc → quyết định → sau mua, mỗi chặng 1 dòng: họ làm gì, hỏi gì, rơi ở đâu.
6. **Điều bất ngờ:** thứ trái với điều brand đang tin. Không có gì bất ngờ nghĩa là đào chưa đủ sâu; ghi rõ nên đào thêm nguồn nào.

## Đầu ra: `clients/<brand>/research/03-khach-hang.md`
```
# Khách hàng – <brand> (<ngày>)
Data: LIVE (n câu, k loại nguồn)
## Bản đồ nguồn đã đào
## Chân dung (tối đa 3 nhóm)
## Nỗi đau xếp hạng (tần suất × mức độ)
## Cụm từ khách hay dùng
## Câu khách hỏi Google/AI (chuyển cho research-ai-visibility)
## Hành trình rút gọn
## Điều bất ngờ
## Kho câu nguyên văn (V-01…)
```
