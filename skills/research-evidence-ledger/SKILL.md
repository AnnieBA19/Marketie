---
name: research-evidence-ledger
description: Sổ bằng chứng của brand - ghi mọi nguồn và số liệu mà phòng Research tìm được với mã E-xx, chấm độ tin cậy, và soát các câu tuyên bố (claim) như "số 1", "lớn nhất", "duy nhất", "cam kết việc làm" xem được dùng, dùng có điều kiện, hay cấm theo Luật Quảng cáo VN. Ghi vào clients/<brand>/research/05-so-bang-chung.md. Luôn chạy cuối mỗi lần có phát hiện mới, và trước khi bất kỳ phòng nào đưa một con số hay tuyên bố ra ngoài.
---

# Sổ bằng chứng và soát tuyên bố (claim gate)

Một con số sai trên quảng cáo tốn kém hơn mười con số thiếu. Sổ này là **nơi duy nhất** các phòng khác được lấy số liệu và câu tuyên bố để dùng ra ngoài.

## Đọc trước
- Các file `01`→`04` vừa cập nhật (chỉ phần có mã `[E-xx]` mới).
- `clients/<brand>/ho-so-brand.md` mục 2 (định vị, lý do để tin).
- Kiến thức: `knowledge/strategy.md` → `## Pháp lý & Niềm tin` (Luật Quảng cáo 75/2025, Luật BVDLCN 91/2025, khuyến mại).

## Phần 1: Sổ nguồn
Mỗi dòng 1 bằng chứng. Không xoá dòng cũ; hết hạn thì đổi trạng thái.

| Mã | Nội dung (1 câu) | Nhãn dữ liệu | Nguồn (URL / tài liệu) | Ngày truy cập | Độ tin cậy A/B/C | Hết hạn sau |
|---|---|---|---|---|---|---|

- **A**: nguồn gốc độc lập, có phương pháp (cơ quan nhà nước, tổ chức nghiên cứu, số liệu nền tảng công khai có thể kiểm lại).
- **B**: trang chính thức, báo lớn, số liệu nội bộ của khách có chứng từ.
- **C**: review, bình luận, blog, vendor, ước tính. Chỉ dùng nội bộ.
- Hết hạn mặc định: số liệu thị trường 12 tháng; giá, quảng cáo, follow 3 tháng; luật đến khi có văn bản thay thế.

## Phần 2: Soát tuyên bố
Liệt kê mọi câu tuyên bố brand đang dùng hoặc định dùng (từ hồ sơ brand, fanpage, website, brief).

| Tuyên bố | Bằng chứng (mã E) | Kết luận | Cách nói an toàn thay thế |
|---|---|---|---|
| "Cộng đồng BA lớn nhất VN" | E-03 (số thành viên, B), chưa có so sánh độc lập | ⚠️ Có điều kiện | "Cộng đồng BA gần 100 nghìn thành viên" |

Kết luận chỉ có 3 mức:
- ✅ **Dùng được**: có bằng chứng A/B còn hạn, câu nói không vượt quá bằng chứng.
- ⚠️ **Có điều kiện**: phải kèm nguồn/thời điểm, hoặc đổi sang con số cụ thể.
- ⛔ **Cấm**: không có bằng chứng, hoặc thuộc nhóm rủi ro pháp lý.

Nhóm luôn đánh ⛔ nếu thiếu bằng chứng độc lập: "nhất / số 1 / duy nhất / hàng đầu / dẫn đầu / tốt nhất", cam kết kết quả ("đảm bảo có việc", "hoàn tiền 100% nếu…" mà không có điều khoản), so sánh trực tiếp hạ thấp đối thủ, dùng hình ảnh/lời của người khác khi chưa có đồng ý.

## Phần 3: Nhắc việc
- Tuyên bố ⚠️/⛔ quan trọng với định vị: ghi **cần thu bằng chứng gì** để nâng lên ✅ (ví dụ: khảo sát độc lập, xác nhận của đối tác, số liệu nền tảng có ngày chụp).
- Bằng chứng sắp hết hạn trong 30 ngày: liệt kê để làm mới.

## Đầu ra: `clients/<brand>/research/05-so-bang-chung.md`
```
# Sổ bằng chứng – <brand> (cập nhật <ngày>)
## Sổ nguồn (E-01…)
## Soát tuyên bố
## Cần thu thêm bằng chứng
## Sắp hết hạn
```
