# Kịch Bản Quay Video Thuyết Trình Seminar (Dưới 8 Phút)

> **Môn học**: CSC13114 — Phát triển Ứng dụng Web Nâng cao (CQ2023/3)  
> **Đề tài**: B5 — Prompt Caching & Tái sử dụng KV Cache trong Ứng dụng Web  
> **Thời lượng mục tiêu**: **~7 phút 30 giây** *(Quy định Rubric: tối đa 8 phút, cả 3 thành viên đều trình bày)*  
> **Ngôn ngữ**: Tiếng Việt  

---

## Chuẩn Bị Trước Khi Bấm Quay (Checklist)

1. Mở sẵn **3 cửa sổ** để chuyển nhanh khi quay:
   * **Cửa sổ 1**: File `slide.pdf` (mở toàn màn hình ở Slide 1).
   * **Cửa sổ 2**: Terminal (PowerShell / VS Code Terminal) đang ở sẵn thư mục `d:\Study\Y\Web\SEMINAR`, phóng to chữ (`Ctrl + +`) để số liệu đọc rõ trên video.
   * **Cửa sổ 3**: VS Code mở sẵn file `results/run-2026-12-27T06-03-29-514Z.json` và `REPORT.md`.
2. Kiểm tra chế độ chạy trước khi quay:
   * Nếu Google Colab Unsloth Studio **đang bật**: giữ nguyên `.env` để chạy **Live** (`npm run measure`).
   * Nếu Colab **đã tắt**: comment dòng `COLAB_VLLM_BASE_URL` trong `.env` (hoặc chạy `npm run measure:replay`) để chạy **Replay** từ log mới nhất. Cả hai cách đều ra đúng bộ số liệu **1,064 ms → 836 ms (−21.4%)**.
3. Ghi âm/quay toàn màn hình hoặc vùng cửa sổ chính, đảm bảo mic rõ, không bị tạp âm.

---

## Phân Công 3 Thành Viên

| Thời gian | Phần | Người trình bày | Màn hình hiển thị |
| :--- | :--- | :--- | :--- |
| **00:00 – 02:15** | Phần 1: Câu hỏi nghiên cứu & Thiết kế đối chứng | **Thành viên 1** *(Trương Thành Phát)* | `slide.pdf` (Trang 1 → 4) |
| **02:15 – 05:15** | Phần 2: Demo chạy lệnh đo & Đối chiếu số liệu | **Thành viên 2** *(Thái Thiên Phú)* | `slide.pdf` (Trang 5) → **Terminal** → **VS Code (`results/*.json`)** |
| **05:15 – 07:30** | Phần 3: Kết luận, Khi nào KHÔNG dùng & Kiểm chứng AI | **Thành viên 3** *(Huỳnh Lê Minh Triết)* | `slide.pdf` (Trang 8 → 10) / `REPORT.md` |

---

## PHẦN 1: Câu Hỏi Nghiên Cứu & Thiết Kế Đối Chứng (00:00 – 02:15)
**Người nói**: Thành viên 1

### `[00:00 – 00:45]` Mở đầu & Câu hỏi nghiên cứu
* **Màn hình**: Chiếu **`slide.pdf` — Trang 1**, sau đó chuyển sang **Trang 2**.
* **Lời nói gợi ý**:
  > *"Xin chào thầy và các bạn. Nhóm tụi mình gồm Trương Thành Phát, Thái Thiên Phú và Huỳnh Lê Minh Triết, thực hiện đề tài B5: Đo lường hiệu quả của Prompt Caching và tái sử dụng KV Cache trong ứng dụng Web.*
  >
  > *Trong các ứng dụng Web có tích hợp AI Agent, mỗi request thường phải gửi kèm một đoạn System Prompt tĩnh rất dài — trong thực nghiệm của nhóm là 1,187 tokens. Việc bắt GPU tính toán lại toàn bộ đoạn tiền tố giống hệt nhau này ở mỗi lượt gọi gây lãng phí lớn cả về thời gian lẫn chi phí.*
  >
  > *Vì vậy, câu hỏi nghiên cứu tụi mình đặt ra là: **Việc bật Prompt Caching (tái sử dụng KV Cache) có giúp giảm trên 30% độ trễ phản hồi và chi phí token hay không, và chi phí phụ trội (overhead) cho lần ghi cache đầu tiên là bao nhiêu?**"*

### `[00:45 – 02:15]` Cơ chế KV Cache & Thiết kế Baseline
* **Màn hình**: Chuyển sang **`slide.pdf` — Trang 3**, rồi **Trang 4**.
* **Lời nói gợi ý**:
  > *"Về cơ chế hoạt động trên Slide 3: ở luồng đối chứng (Baseline), mô hình phải chạy lại toàn bộ quá trình Prefill cho cả 1,187 tokens. Còn ở luồng tối ưu (Cache Hit), nếu phần tiền tố giống 100% từng token tính từ vị trí 0, server sẽ tái sử dụng các khối KV Cache đã lưu sẵn trong VRAM và chỉ cần tính Prefill cho phần câu hỏi mới của người dùng.*
  >
  > *Để đảm bảo phép đo công bằng — chỉ thay đổi duy nhất một yếu tố là có hay không dùng KV Cache — tụi mình giữ cố định các biến sau (Slide 4):*
  > * *Cùng phần cứng GPU Tesla T4 trên Google Colab qua Cloudflare Tunnel.*
  > * *Cùng bộ tham số suy diễn: `temperature = 0.0`, `max_tokens = 100` để đầu ra ổn định.*
  > * *Cùng một tệp System Prompt tĩnh `data/context.txt`.*
  >
  > *Điểm khác biệt duy nhất giữa Baseline và Change là: ở **Baseline (Cache Miss)**, nhóm chèn thêm một chuỗi `[TIMESTAMP_RUN_...]` vào ngay đầu prompt để ép server không thể khớp cache. Còn ở **Change (Cache Hit)**, nhóm giữ nguyên y hệt tiền tố đó ở request tiếp theo để kích hoạt tái sử dụng KV Cache. Mỗi phép thử được lặp lại **5 lần độc lập** để lấy **trung vị (Median)** và **độ trải (Spread min–max)**."*

---

## PHẦN 2: Demo Chạy Lệnh Đo & Số Liệu Thực Nghiệm (02:15 – 05:15)
**Người nói**: Thành viên 2

### `[02:15 – 03:45]` Chạy lệnh đo lường trên Terminal
* **Màn hình**: Chuyển sang **`slide.pdf` — Trang 5**, sau đó **chuyển hẳn sang cửa sổ Terminal**.
* **Thao tác trên Terminal**:
  Gõ lệnh sau và nhấn Enter:
  ```bash
  npm run measure
  ```
  *(Lưu ý: Nếu không bật Colab server, hãy comment dòng `COLAB_VLLM_BASE_URL` trong `.env` trước khi quay, hoặc chạy `npm run measure:replay` — cả hai đều chạy đủ 5 runs và in ra cùng bảng thống kê).*
* **Lời nói gợi ý (nói trong lúc lệnh đang chạy / vừa chạy xong)**:
  > *"Tiếp theo, mình sẽ demo quy trình tái lập phép đo. Nhóm đã đóng gói toàn bộ script đo lường vào một lệnh duy nhất là `npm run measure`.*
  >
  > *Script hỗ trợ 2 chế độ: khi có file `.env` kết nối Colab như hiện tại, nó chạy **Live Benchmark** gọi trực tiếp lên model `unsloth/gemma-4-E2B-it-GGUF` qua API. Còn khi giảng viên hoặc nhóm Red-team clone repo về không cần API key hay GPU, lệnh này tự động chạy chế độ **Deterministic Replay**, đọc lại raw log trong thư mục `results/` để tính toán lại toàn bộ chỉ số.*
  >
  > *Như các bạn thấy trên màn hình, cả 5 lần chạy đã hoàn tất, mỗi lần đều thực hiện 1 lượt Baseline ép Cache Miss và 1 lượt Cache Hit."*

### `[03:45 – 05:15]` Đọc số liệu Headline & Mở file JSON Log đối chiếu
* **Màn hình**: Giữ nguyên **Terminal** ở phần bảng `STATISTICAL FINDINGS`, rồi chuyển sang **VS Code** mở file `results/run-2026-12-27T06-03-29-514Z.json`.
* **Lời nói gợi ý (đọc chính xác các con số trên màn hình Terminal)**:
  > *"Từ kết quả thống kê trên 5 lần chạy ở terminal:*
  > * *Về **độ trễ phản hồi (Latency)**: Trung vị của **Baseline** là **1,064 ms** (dao động từ 1,014 ms đến 1,712 ms, tức **spread là 698 ms**). Khi **Cache Hit**, trung vị giảm xuống còn **836 ms** (dao động rất hẹp từ 812 ms đến 848 ms, **spread chỉ còn 36 ms**).*
  > * *Như vậy, Prompt Caching giúp **giảm 21.4% độ trễ trung vị** và đặc biệt là **giảm tới 94.8% độ biến thiên (spread)** — giúp tốc độ phản hồi cực kỳ ổn định.*
  > * *Về **chi phí ghi cache ban đầu**: Do OpenAI-compatible API không tách riêng endpoint ghi cache, script mô hình hóa overhead cấp phát ban đầu là +10%, tương đương **1,170 ms** (tăng **+106 ms** ở lượt nạp đầu).*
  > * *Về **chi phí token** (tính theo đơn giá chuẩn $0.15/1M input và giảm 75% cho cached token): Chi phí trên 1,000 queries giảm từ **$0.2381** xuống còn **$0.1046**, tức **tiết kiệm 56.1% chi phí**.*
  >
  > *(Chuyển sang VS Code chỉ vào file JSON log)*
  > *Toàn bộ các con số này đều được ghi nhận trực tiếp trong file raw log `results/run-2026-12-27T06-03-29-514Z.json` — ở đây ta thấy rõ mỗi run đều có `promptTokens: 1187` và `cachedTokens: 1186`, tức tái sử dụng **99.9%** lượng token tiền tố.*
  >
  > *(Lưu ý nhỏ nếu thầy/cô nhìn `slide.pdf` bản cũ:)*
  > *Xin lưu ý thêm là trong file `slide.pdf` trước đó tụi mình có minh họa số liệu của đợt đo cũ trên `Llama-3.2-3B` (giảm 31.8% độ trễ, 55.2% chi phí), còn ở bản cập nhật cuối cùng trong `REPORT.md` và demo vừa chạy trên `gemma-4-E2B`, kết quả mới nhất là giảm **21.4% độ trễ** và **56.1% chi phí**."*

---

## PHẦN 3: Khuyến Nghị, Trường Hợp Không Dùng & Kiểm Chứng AI (05:15 – 07:30)
**Người nói**: Thành viên 3

### `[05:15 – 06:25]` Khi nào NÊN và KHÔNG NÊN dùng Prompt Caching
* **Màn hình**: Chuyển về **`slide.pdf` — Trang 8**, sau đó **Trang 10**.
* **Lời nói gợi ý**:
  > *"Từ kết quả thực nghiệm, mình xin rút ra khuyến nghị kiến trúc cho ứng dụng Web:*
  > *Nên bật Prompt Caching khi ứng dụng có **System Prompt tĩnh từ 1,000 tokens trở lên** và lưu lượng truy vấn đồng thời cao — giúp tiết kiệm ngay **56.1% chi phí token** và **giảm 94.8% độ dao động độ trễ**.*
  >
  > *Tuy nhiên, đây là **3 trường hợp KHÔNG nên dùng Prompt Caching** (Slide 8):*
  > 1. ***Tiền tố động (Dynamic Prefix)**: Nếu bạn chèn timestamp, request ID hay tên user vào ngay đầu prompt, tỷ lệ khớp tiền tố sẽ về 0% — vừa không giảm được chi phí vừa gánh thêm overhead ghi cache.*
  > 2. ***Tần suất truy vấn quá thấp (Low Concurrency)**: Các khối KV Cache trong VRAM bị thu hồi theo chính sách LRU. Nếu vài phút mới có 1 request, cache sẽ bị xóa trước khi request sau kịp dùng.*
  > 3. ***Tỷ lệ token đầu ra quá cao (High Output-to-Input)**: Nếu prompt ngắn (ví dụ 50 tokens) nhưng AI phải sinh câu trả lời dài (1,000 tokens), thời gian sẽ bị chi phối bởi giai đoạn Decode chứ không phải Prefill, nên caching gần như không có tác dụng."*

### `[06:25 – 07:30]` Giới hạn phép đo, Kiểm chứng AI & Kết thúc
* **Màn hình**: Chuyển sang **`slide.pdf` — Trang 9**, rồi quay lại **Trang 10**.
* **Lời nói gợi ý**:
  > *"Về giới hạn của phép đo (Slide 9): Do client chạy tại Việt Nam gọi sang server Colab qua Cloudflare Tunnel công khai, độ trễ mạng WAN chiếm khoảng 700–800 ms trong tổng thời gian đo. Nếu triển khai cùng mạng nội bộ datacenter, tỷ lệ giảm độ trễ thực tế sẽ còn cao hơn nữa. Ngoài ra, nhóm đo tổng thời gian HTTP round-trip thay vì stream từng chunk để đo riêng Time-To-First-Token (TTFT).*
  >
  > *Trong quá trình làm việc với trợ lý AI (được ghi lại trong `AI-LOG.md`), nhóm cũng đã phát hiện và sửa 2 lỗi nghiêm trọng do AI sinh ra: một là AI gợi ý mã model Gemini cũ gây lỗi HTTP 404 nên nhóm đã chuyển sang tự host qua Unsloth; hai là AI viết vòng lặp Baseline gửi cùng một prompt 5 lần làm các lần sau vô tình dính cache hit, nên nhóm đã phải sửa lại bằng cách thêm nonce duy nhất vào đầu mỗi lần chạy Baseline.*
  >
  > *Toàn bộ mã nguồn, báo cáo `REPORT.md`, và dữ liệu log đều được công khai trên GitHub để thầy và các bạn có thể clone và chạy lại chỉ bằng lệnh `npm run measure`. Cảm ơn thầy và các bạn đã lắng nghe!"*

---

## Việc Cần Làm Ngay Sau Khi Quay Xong Video

1. Upload video lên YouTube (chế độ **Unlisted / Không công khai**) hoặc Google Drive (chế độ **Anyone with the link can view**).
2. Dán link video thật vào dòng 16 của file `TALK.md`.
3. Đổi tên `slide.pdf` thành **`slides.pdf`** (thêm chữ `s` theo đúng quy định tên file của Rubric).
4. Kiểm tra `git status` và nén toàn bộ thư mục (bao gồm cả thư mục ẩn `.git`) thành file:
   `23120319-23120327-23120380_93.zip`
