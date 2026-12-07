# LAB 21 · Báo cáo (1 trang)

Nhóm: Mai Tuấn Anh (2A202603574) · Máy: GPU cục bộ (NVIDIA GeForce RTX 3050 Ti Laptop GPU 4GB VRAM) · Adapter: live do nhóm train (`adapters/n21-lora`)
Đường: LogiX (dữ liệu và benchmark mặc định của buổi lab) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-MaiTuanAnh-2A202603574-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/12vDrKlhO1c8S4DPagzItdVfkVYlo7q6J?usp=sharing · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Ở mode `decision` trên mẫu `A-0002` (decision 3/4), chỉ có phần quyết định cuối `<tool_call>…</tool_call><|im_end|>` (37 / 1194 token, 3.1%) được tính loss; toàn bộ system prompt, user prompt, lịch sử các lượt trước và `<tool_response>` đều được gán `-100` để loại khỏi loss. Tool result không được tính loss vì đó là phản hồi từ môi trường bên ngoài, không phải quyết định của model; tính loss lên phần này sẽ khiến model học cách tự bịa observation. Ngoài ra, tách mỗi quyết định thành một dòng giúp prompt lúc inference luôn là prefix của chuỗi training (`eval prompt is a prefix: True`).

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0`, `effective_batch=8` (`batch_size=1`), `bf16` · rows: `1040` (từ 1058 trajectory đọc vào → 782 sau lọc verdict → 727 sau khử trùng; tách theo `task_id`, không rò rỉ dev) · thời gian: `18.5` phút (`10,092,544` trainable params / 1.67%).
Train loss giảm từ `0.679` (step 5) xuống `0.0043` (step 130, trung bình toàn epoch `0.0638`), nhưng loss thấp chỉ phản ánh mức khớp dữ liệu train chứ chưa chứng minh model gọi đúng chuỗi tool và đạt end-state đúng trên tập dev chưa thấy, nên cần bước 3 để kết luận.

## 3 · Base vs adapted trên cùng dev task IDs (`k = 3`, `limit = 20` task / contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | `few` | 0.35 | 10432 |
| adapted | `zero` | 0.95 | 3038 |
| regression: contract còn lại (`sql`, `few`) | base → adapted | 0.10 → 0.20 | |

Kết luận: LoRA SFT thắng vượt trội so với prompt tốt nhất của base trên contract `tool` (`pass^k` tăng từ `0.35` lên `0.95`, `pass^1` từ `0.38` lên `0.98`), đồng thời giảm lượng token tiêu tốn cho mỗi task giải được hơn 3.4 lần (`10432 → 3038` tokens/solved) do bỏ được 4 ví dụ few-shot trong system prompt. Trên contract không được train (`sql`, dùng cùng prompt `few`), `adapted` không bị regression mà còn tăng nhẹ (`0.10 → 0.20`, format `0.67 → 0.87`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.95 |
| `n21-f16.gguf` | 1198.2 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.90 |

Export sang GGUF giữ nguyên được năng lực của model ở `f16` và `Q8_0` (`pass^k = 1.00` trên cùng 20 dev task), chỉ giảm nhẹ khi lượng tử hoá mạnh xuống `Q4_K_M` (`0.90`, `pass^1 = 0.9167`). Chat template đã được nhúng đầy đủ vào file GGUF (`template_in_gguf: true`, 4168 ký tự) và `llama-server --jinja` chạy round-trip thành công.

## 5 · Điều chúng tôi chưa chắc
Phép đo mới chạy trên `--limit 20` task dev cho mỗi contract (thay vì toàn bộ 60 task dev) với `k = 3`, một seed cố định (`seed = 21` lúc train, `temperature = 0.7` lúc eval), nên sai số lấy mẫu vẫn tồn tại (chẳng hạn `n21-f16.gguf` đạt `1.00` so với `0.95` của HF trước export có thể do dao động ngẫu nhiên khi `temperature = 0.7` trên 20 task). Ngoài ra, quá trình export `llama-server` chạy trên CPU (`llama.cpp` `b12977` win-cpu-x64) trong khi train/eval HF chạy trên GPU RTX 3050 Ti (`bf16`).
