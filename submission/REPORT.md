# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Thành Công (cá nhân) · Máy: Google Colab T4 GPU (15 GB, fp16) · Adapter: live do cá nhân tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenThanhCong-2A202603789-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1jL9w3vrJFKe_HFcRG2Ui5V_WWU5Ikym9?usp=sharing · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Ở mode `decision`, loss chỉ tính lên đúng quyết định cuối của assistant (`<tool_call>…</tool_call><|im_end|>`, chiếm `37 / 1194` token = `3.1%` ở mẫu `A-0002` bước `3/4`). Toàn bộ system prompt, tool schema, câu hỏi người dùng, các lượt trước đó và `<tool_response>` đều bị loại (`tool results supervised? = False`) vì tool result là lời của môi trường, train lên đó sẽ khiến model tự bịa observation; đồng thời kiểm tra cho thấy prompt lúc inference là prefix của text train (`True`), còn nếu render cả trajectory cùng lúc thì chỉ `1/4` lượt có prefix khớp.

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0`, `effective_batch=8`, `max_length=1536` (10,092,544 / 606,142,464 tham số train = 1.67%) · rows: `1040` (`34,400 / 1,118,648` token supervised = `3.08%`, lọc từ `1058 → 782 PASS → 727` sau dedupe và tách theo `task_id`) · thời gian: `11.3` phút (`680.4` giây, `130` steps).
Train loss giảm từ `0.6453` (step 5) xuống `0.0056` (step 130), nhưng loss giảm trên tập train không đảm bảo model tuân thủ đúng 5 quy tắc vận hành và gọi đúng tham số tool trên dev held-out — chỉ bước đánh giá end-state ở Bước 3 mới kiểm chứng được hiệu quả thực tế.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3, 60 dev task mỗi contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.98 | 3434 |
| regression: contract còn lại (`sql`) | base → adapted (`few`) | 0.17 → 0.32 | |

Kết luận: LoRA SFT thắng áp đảo baseline mạnh nhất của base (`few-shot`) trên contract `tool` (`pass^k` tăng từ `0.27` lên `0.98`, `pass^1` từ `0.30` lên `0.99`, chỉ còn `2/180` lượt lỗi `số ticket = 0, cần 1`), đồng thời giảm ~3.9 lần chi phí token cho mỗi lượt giải đúng (`13,283 → 3,434`, prompt trung bình giảm từ `1,920` xuống `1,056` token/call). Trên contract không được train (`sql` few-shot), không xảy ra hiện tượng quên/hỏng năng lực mà ngược lại `pass^k` tăng từ `0.17` lên `0.32` (`delta = +0.15`), chủ yếu nhờ tỷ lệ đúng format ```` ```sql ```` tăng từ `0.68` lên `0.96`.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 8 task) | — | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 |

Trên tập con 8 dev task (`A-0019`..`A-0053`, `k=3`), bản `n21-f16.gguf` giữ nguyên điểm tuyệt đối `pass^k = 1.00` (`pass^1 = 1.00`, `format = 1.00`) không bị suy giảm so với bản HF trước export, và chat template Qwen3 (`4168` ký tự) được nhúng đầy đủ trong GGUF (`template_in_gguf = true`). Các file lượng tử hóa `n21-Q8_0.gguf` và `n21-Q4_K_M.gguf` đã được export và tải lên Drive, nhưng chưa kịp hoàn tất đánh giá live qua `llama-server` trước hạn nộp 23h59 nên chỉ báo cáo kết quả đo live của `n21-f16.gguf`.

## 5 · Điều chúng tôi chưa chắc
Phép đo mới kiểm chứng trên `60` dev task mỗi contract với `k = 3` và một seed cố định (`seed = 21`) trong môi trường synthetic LogiX-VN nên chưa phản ánh hết phương sai ở dữ liệu thực tế hoặc đa miền. Ngoài ra, ở Bước 4, do thời gian chạy `llama-server` trên Colab kéo dài sát giờ nộp bài, round-trip mới đo được hoàn chỉnh trên `8` dev task với bản `f16`, chưa đánh giá kịp trên đủ `30` task và chưa kiểm chứng mức suy giảm độ chính xác của hai bản lượng tử hóa `Q8_0` và `Q4_K_M`.
