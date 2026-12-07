# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mode `decision`, toàn bộ system prompt, câu hỏi của người dùng, lịch sử các bước gọi tool trước đó, kết quả `<tool_response>` từ môi trường và phần prefix `<|im_start|>assistant\n<think>\n\n</think>\n\n` đều bị gán nhãn `-100` để loại khỏi loss; chỉ có quyết định cuối cùng `<tool_call>…</tool_call><|im_end|>` (37 / 1194 token, tương đương 3.1%) được tính loss. Tool result không được tính loss vì đó là dữ liệu do thế giới/hệ thống trả về chứ không phải đầu ra do model quyết định; nếu tính loss lên tool result, model sẽ bị dạy cách tự bịa observation thay vì chờ kết quả thật từ tool. Ngoài ra, việc tách mỗi quyết định thành một dòng giúp prompt lúc inference luôn là prefix chính xác của chuỗi training (100% khớp, trong khi render cả trajectory chỉ khớp ở 1/4 lượt). Nếu dùng mode `everything` (1194/1194 token), model sẽ học thuộc cả system prompt dài, user prompt và các tool response giả lập, gây lãng phí gradient và dễ làm model tự sinh `<tool_response>` thay vì dừng lại ở `<|im_end|>`.
