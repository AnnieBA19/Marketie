# Luồng phối hợp và bàn giao giữa các phòng

```
1 Research ──research-pack──▶ 2 Định vị & Brand ──brand-book──▶ 3 Chiến lược & Kế hoạch
                                                                     │ ke-hoach-90-ngay
                                                                     ▼
6 Đo lường & Đầu tư ◀──số liệu── (kênh chạy thật) ◀── 5 Studio ◀──brief sản xuất── 4 Content & Kênh
        │                                                                              ▲
        └──── đề xuất đầu tư / điều chỉnh ──▶ 3 (kế hoạch quý sau) · câu hỏi mới ──▶ 1 ┘
```

| Từ phòng | Giao file | Cho phòng | Phòng nhận dùng để |
|---|---|---|---|
| 1 Research | `research/research-pack.md` + `05-so-bang-chung.md` | 2, 3, 4 | Định vị, chọn kênh, viết nội dung có bằng chứng |
| 2 Định vị & Brand | `dinh-vi-brand/brand-book.md` | 3, 4, 5 | Thông điệp, giọng nói, nhận diện |
| 3 Chiến lược & Kế hoạch | `ke-hoach/ke-hoach-90-ngay.md` | 4, 6 | Lịch nội dung, KPI cần đo |
| 4 Content & Kênh | `content/lich-noi-dung.md` + `content/brief-san-xuat-*.md` | 5 | Biết cần làm ảnh/video gì |
| 5 Studio | `studio/` (ảnh, video, link) | 4 (đăng), 6 | Đăng bài; đo hiệu quả từng loại sản phẩm |
| 6 Đo lường & Đầu tư | `do-luong/bao-cao-<ky>.md` + đề xuất đầu tư | 3 (và người duyệt) | Điều chỉnh kế hoạch, xin ngân sách |
| Bất kỳ phòng | Câu hỏi cần tìm hiểu | 1 (luồng hỏi gì tìm nấy) | Trả lời có nguồn |

## Luật bàn giao
- Phòng nhận **chỉ đọc file bàn giao**, không đọc lại toàn bộ hồ sơ hay lịch sử chat (tiết kiệm token).
- Thiếu thông tin thì ghi `[cần từ phòng X]` và gửi câu hỏi ngược, không tự đoán.
- Mọi con số và tuyên bố ra ngoài phải có mã trong sổ bằng chứng (`research/05-so-bang-chung.md`).
- Mỗi output có dòng đầu: `Phòng · Ngày · Trạng thái (nháp / chờ duyệt / đã duyệt) · Người duyệt`.

## Thư mục khách
```
clients/<brand>/
  ho-so-brand.md
  research/  dinh-vi-brand/  ke-hoach/  content/  studio/  do-luong/
```
