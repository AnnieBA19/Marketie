---
name: research-market
description: Nghiên cứu thị trường cho một brand - quy mô (TAM/SAM/SOM), xu hướng, phân khúc, nhu cầu tìm kiếm, rào cản và cơ hội tại Việt Nam - ghi ra clients/<brand>/research/01-thi-truong.md có nguồn. Dùng khi bắt đầu làm cho brand mới, khi brand mở sản phẩm/thị trường mới, hoặc khi cần trả lời "thị trường này có đáng đánh không, đánh phân khúc nào".
---

# Nghiên cứu thị trường

Mục tiêu không phải ra một con số đẹp, mà là **chọn được phân khúc đáng đánh và biết vì sao**. Một con số TAM không có nguồn tệ hơn không có con số.

## Đọc trước
- `clients/<brand>/ho-so-brand.md` mục 1, 3, 4.
- `clients/<brand>/research/00-brief.md`.
- Kiến thức (chỉ đọc mục này): `knowledge/research.md` → `## Nghiên cứu thị trường`; khi cần công cụ: `## Công cụ nghiên cứu`.

## Ngân sách
Tối đa 15 lượt tìm kiếm + 10 trang đọc. Hết thì viết với những gì có, ghi `budget-capped`.

## Cách làm (mặc định, được đổi nếu ngành cần, ghi lý do 1 dòng)
1. **Xác định "ngành" theo cách khách nghĩ, không theo cách brand nghĩ.** Ví dụ trung tâm đào tạo BA thì ngành là "học để chuyển nghề/lên nghề trong IT", đối thủ gián tiếp gồm cả khoá tester, PM, data.
2. **Quy mô:** làm cả 2 cách và đối chiếu:
   - Top-down: số liệu ngành từ báo cáo có phương pháp (ưu tiên nguồn VN: Q&Me, Decision Lab, Bộ/Tổng cục, TopCV/ITviec cho thị trường lao động, Statista).
   - Bottom-up: số khách tiềm năng × tỷ lệ mua × giá. Mỗi tham số ghi nguồn hoặc ghi `ƯỚC TÍNH ~` + lý do.
   - Không tìm được số tin cậy thì ghi `[cần bổ sung]` và dùng chỉ báo thay thế (lượng tìm kiếm, số thành viên group, số tin tuyển dụng).
3. **Nhu cầu thật:** Google Trends (12–24 tháng, so 3–5 từ khoá), gợi ý tìm kiếm Google, "Mọi người cũng hỏi", số tin tuyển dụng nếu là ngành nghề. Ghi lại **cụm từ khách thật sự gõ**.
4. **Xu hướng:** PESTEL rút gọn, chỉ giữ 3–5 yếu tố thật sự ảnh hưởng tới brand trong 12 tháng tới. Mỗi yếu tố: chuyện gì đang xảy ra → tác động tới brand → nguồn.
5. **Phân khúc:** đề xuất 2–4 phân khúc, chấm theo 4 tiêu chí (đo được, đủ lớn, tiếp cận được, khác biệt rõ) thang 1–3, kèm lý do. Đánh dấu ★ phân khúc nên ưu tiên.
6. **Rào cản và cơ hội:** mỗi bên tối đa 3 ý, mỗi ý gắn bằng chứng.

## Phán đoán của người làm nghề
- Thị trường nhỏ nhưng tăng nhanh thường đáng hơn thị trường to nhưng bão hoà với brand nhỏ.
- Nếu mọi đối thủ cùng nhắm một phân khúc, phân khúc bị bỏ ngỏ thường là cơ hội. Ghi lại để `research-competitor` kiểm chứng.
- Số liệu báo chí hay dẫn lại một nguồn gốc duy nhất. Lần ngược về nguồn gốc, đừng đếm 5 bài báo là 5 nguồn.

## Đầu ra: `clients/<brand>/research/01-thi-truong.md`
```
# Thị trường <ngành> – <brand> (<ngày>)
Data: LIVE (n nguồn) | budget-capped?
## Định nghĩa ngành theo góc nhìn khách
## Quy mô (top-down / bottom-up / đối chiếu)
## Nhu cầu tìm kiếm (bảng từ khoá + xu hướng)
## 3–5 xu hướng tác động
## Phân khúc (bảng chấm điểm, ★ ưu tiên)
## Rào cản / Cơ hội
## Câu hỏi còn mở
```
Ghi mọi nguồn vào sổ bằng chứng (xem `research-evidence-ledger`), trong file chỉ ghi mã `[E-xx]`.
