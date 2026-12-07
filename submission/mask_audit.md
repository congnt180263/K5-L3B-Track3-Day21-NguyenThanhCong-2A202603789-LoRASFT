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

Trong dòng dữ liệu này (`decision 3/4`), chỉ phần quyết định cuối của model là khối `<tool_call>` gọi `assign_vehicle` kèm token kết thúc `<|im_end|>` (`37 / 1194` token, chiếm `3.1%`) được tính loss. Toàn bộ phần ngữ cảnh phía trước — gồm system prompt, định nghĩa 6 tool, yêu cầu của người dùng, các lượt gọi tool trước đó, các khối `<tool_response>` và thẻ `<think>\n\n</think>\n\n` — đều bị loại khỏi loss. Không bao giờ được tính loss lên tool result vì đó là phản hồi do hệ thống/môi trường trả về; nếu tính loss lên phần này, model sẽ học cách tự bịa kết quả quan sát (observation) thay vì chờ dữ liệu từ tool thật. Nếu bật `--mode everything` (`1194 / 1194` token, `tool results supervised? = True`), mô hình không chỉ học tự bịa tool result mà còn học cả các lượt assistant giữa hội thoại (nơi Qwen3 không chèn `<think></think>` rỗng, dẫn đến sai lệch prefix so với lúc inference thực tế chỉ đạt `1/4` lượt khớp).
