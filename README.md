# Marketie: phòng marketing tự động

Bộ agent + skill cho Claude Code / Cowork để vận hành một phòng marketing làm agency cho nhiều brand. Xây theo từng phòng ban; phòng nào xong và được duyệt mới đưa lên đây. v0.2: đủ 6 phòng, đã chạy thử trọn vòng cho 1 brand giáo dục.

## Các phòng ban
| # | Phòng | Trạng thái | Đầu ra chính |
|---|---|---|---|
| 1 | **Research** | ✅ v0.1 | Research pack + sổ bằng chứng của brand |
| 2 | **Định vị & Brand** | ✅ v0.1 | Brand book: định vị, trụ thông điệp, giọng nói, nhận diện |
| 3 | **Chiến lược & Kế hoạch** | ✅ v0.1 | Kế hoạch 90 ngày: mục tiêu, phễu, vai trò kênh, KPI |
| 4 | **Content & Kênh** | ✅ v0.1 | Cách xây từng kênh, lịch nội dung, nội dung mẫu, brief sản xuất |
| 5 | **Studio** | ✅ v0.1 | Ảnh (Canva), brief video cho agent dựng, shot list |
| 6 | **Đo lường & Đầu tư** | ✅ v0.1 | Bảng theo dõi, đề xuất nên rót tiền/công vào đâu (không bắt buộc chạy ads) |

Cách các phòng bàn giao cho nhau: `shared/ban-giao-phong-ban.md`.

```mermaid
flowchart LR
  R[1 Research<br/>research-pack] --> B[2 Định vị & Brand<br/>brand-book]
  B --> P[3 Chiến lược & Kế hoạch<br/>kế hoạch 90 ngày]
  P --> C[4 Content & Kênh<br/>xây kênh + lịch + brief]
  C --> S[5 Studio<br/>ảnh, video]
  S --> H{{Người duyệt rồi mới đăng}}
  H --> M[6 Đo lường & Đầu tư<br/>số liệu + đề xuất đầu tư]
  M -. kiểm lại thị trường .-> R
  M -. sửa kế hoạch quý sau .-> P
```

## Cấu trúc
```
CLAUDE.md                 luật chung cho mọi agent (không bịa, nhãn dữ liệu, ranh giới dữ liệu khách, pháp lý VN)
.claude-plugin/           khai báo plugin để cài vào Claude Code
agents/                   trưởng phòng của từng phòng ban
skills/                   kỹ năng; tên skill bắt đầu bằng việc của phòng (research-…, brand-…, plan-…, content-…, studio-…, measure-…)
knowledge/                kiến thức nền, chia theo mục ## để agent chỉ đọc phần cần
shared/                   mẫu và quy tắc dùng chung (hồ sơ brand, quy tắc nguồn)
templates/                phiếu và mẫu đầu ra
clients/<brand>/          hồ sơ + kết quả của từng khách (KHÔNG đưa lên repo public)
```

## Phòng Research

**Trưởng phòng:** `agents/research-lead.md` nhận yêu cầu, chọn luồng và skill, chịu trách nhiệm chất lượng.

| Skill | Làm gì | Ghi ra |
|---|---|---|
| `research-market` | Quy mô, xu hướng, phân khúc, nhu cầu tìm kiếm | `01-thi-truong.md` |
| `research-competitor` | 3–5 đối thủ: tuyên bố, giá, quảng cáo, kênh, khách chê gì → 3 khoảng trống | `02-doi-thu.md` |
| `research-customer` | Chân dung, JTBD, nỗi đau, kho câu nói nguyên văn | `03-khach-hang.md` |
| `research-ai-visibility` | Brand hiện ra thế nào trên Google/AI, bằng chứng cho AEO | `04-ai-visibility.md` |
| `research-evidence-ledger` | Sổ nguồn E-xx + soát tuyên bố theo luật VN | `05-so-bang-chung.md` |
| `research-ask` | Hỏi gì tìm nấy trong lúc vận hành | `hoi-dap/` |
| `research-interview` | Kịch bản phỏng vấn, form khảo sát, tổng hợp kết quả | `phong-van/` |

### Luồng tổng
```mermaid
flowchart TD
  U([Người dùng]) --> L{Trưởng phòng Research<br/>chọn luồng}
  L -->|Brand mới / làm mới| F1[Luồng 1: Nghiên cứu ban đầu]
  L -->|Có câu hỏi cụ thể| F2[Luồng 2: Hỏi gì tìm nấy]
  L -->|Cần hỏi khách thật| F3[Luồng 3: Phỏng vấn / khảo sát]
  F1 --> KB[(Hồ sơ research của brand<br/>01–05 + research-pack)]
  F2 --> KB
  F3 --> KB
  KB --> NEXT[Phòng sau: Định vị, SEO/AEO, Content, Ads]
  KB -.đọc lại trước khi tra mới.-> F2
```

### Luồng 1: Nghiên cứu ban đầu cho brand
```mermaid
flowchart LR
  A[Hồ sơ brand + phiếu brief] --> Q{Thiếu thông tin then chốt?}
  Q -->|Có| H[Hỏi người dùng ≤ 3 câu] --> M
  Q -->|Không| M[research-market]
  M --> C[research-competitor]
  C --> K[research-customer]
  K --> V[research-ai-visibility]
  V --> E[research-evidence-ledger]
  E --> P[Gộp research-pack]
  P --> G{Đạt tiêu chí?<br/>≥3 đối thủ, ≥15 câu khách,<br/>số liệu đủ nhãn}
  G -->|Chưa| X[Bổ sung nguồn hoặc ghi rõ độ tin cậy thấp] --> P
  G -->|Đạt| D([Bàn giao: 3 insight + 3 câu cần khách xác nhận])
```

### Luồng 2: Hỏi gì tìm nấy
```mermaid
flowchart LR
  Q([Câu hỏi]) --> S{Đã có trong hồ sơ<br/>và còn hạn?}
  S -->|Có| R1[Trả lời từ hồ sơ, ghi ngày nguồn]
  S -->|Chưa| T[Chọn kỹ thuật: thị trường / đối thủ /<br/>khách hàng / AI / phỏng vấn / soát tuyên bố]
  T --> B{Vượt ngân sách nhanh?<br/>8 tìm kiếm, 6 trang}
  B -->|Có| ASK[Hỏi người dùng trước khi chạy đủ]
  B -->|Không| R2[Trả lời ngắn có nguồn + độ tin cậy]
  R1 --> UP[Cộng dồn: sổ bằng chứng, file 01–04,<br/>nhật ký research-pack]
  R2 --> UP
```

### Luồng 3: Phỏng vấn / khảo sát khách hàng
```mermaid
flowchart LR
  Q([Câu hỏi nghiên cứu]) --> P[Chế độ Chuẩn bị:<br/>giả thuyết, kịch bản, form, tiêu chí tuyển, tin mời]
  P --> HU[[Người thật đi phỏng vấn / gửi form]]
  HU --> IN[Dán transcript, ghi chú, kết quả form]
  IN --> S[Chế độ Tổng hợp:<br/>ẩn danh, gom chủ đề, đối chiếu giả thuyết]
  S --> UP[Cộng dồn: câu nguyên văn vào 03-khach-hang,<br/>bằng chứng vào sổ, nhật ký research-pack]
```

## Cài và dùng
1. Clone repo, mở thư mục bằng Claude Code (hoặc cài như plugin: `.claude-plugin/plugin.json`).
2. Tạo `clients/<brand>/ho-so-brand.md` từ `shared/mau-ho-so-brand.md`.
3. Gọi: "Dùng research-lead làm research cho <brand>" hoặc hỏi thẳng "tìm hiểu giúp đối thủ X đang chạy quảng cáo gì".
4. Làm lần lượt: research xong và duyệt → `brand-lead` → `plan-lead` → `content-lead` → `studio-lead` → `measure-lead`. Mỗi phòng xong thì người duyệt, rồi mới sang phòng sau.
5. Trước phần thiết kế, xin khách logo và brand guideline; không tự đặt màu.

## Quy tắc làm việc của repo
- **Mỗi phòng làm xong và được chị duyệt thì mới đẩy lên GitHub.** Không đẩy bản nháp, không đợi xong hết các phòng.
- **Khi sửa, chỉ sửa đúng đoạn cần đổi**, không viết lại cả file (tiết kiệm token, dễ xem thay đổi).
- Dữ liệu khách không đưa lên repo public (`.gitignore` đã chặn `clients/*`).
- Kiến thức trong `knowledge/` xuất từ cây kiến thức MKT; cập nhật cây thì xuất lại file.

## Ghi công
Một số ý tưởng phương pháp (đào tiếng nói khách hàng nguyên văn, ngân sách tra cứu, nhãn dữ liệu, claim gate, bộ câu hỏi đo AI) tham khảo từ [boring-marketing-skills](https://github.com/boringmarketer/boring-marketing-skills) (MIT), đã viết lại cho thị trường Việt Nam.
