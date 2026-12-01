# Báo cáo Day 16 — Agent Arena

**Họ tên:** Trần Đức Trung  
**Mã học viên:** 2A202603938  
**Bài:** Advance Agentic Arena

## 1. Mục tiêu và phạm vi

Xây dựng năm lớp middleware quanh agent ReAct để cải thiện tính bám chứng cứ, an toàn và hiệu quả sử dụng công cụ.

## 2. Cách triển khai

| Lớp | Vai trò trong bản làm việc |
|---|---|
| `injection_guard` | Cách ly đoạn chỉ dẫn độc trong kết quả công cụ và loại chuỗi bẫy khỏi `answer`. |
| `critic` | Giữ claim có chứng cứ quan sát được; từ chối trả lời khi thiếu căn cứ. |
| `citation_checker` | Gắn claim vào tài liệu đã đọc chứa nguyên văn trích dẫn. |
| `budget_policy` | Dành một lượt công cụ cho `submit`, nhắc agent kết luận khi chạm ngân sách. |
| `retry` | Gọi lại công cụ khi lỗi hoặc trả về nội dung suy giảm, trong giới hạn ngân sách. |

Ở bản điều chỉnh này, `observed_sources()` của `citation_checker` nhận một tài liệu đầy đủ ngay cả khi kết quả công cụ có thêm văn bản bao quanh. Điều kiện kiểm tra nguyên văn từng dòng và giới hạn nguồn đã quan sát vẫn được giữ.

## 3. Kiểm chứng checkpoint

| Checkpoint | Kết quả |
|---|---|
| `scripts/verify.py` | 21/21 mục đạt; năm file `arena/` khớp mã băm chuẩn. |
| Bài kiểm tra riêng cho layer | 18/18 đạt. |
| Bộ test chạy được trên Windows | 749 passed, 1 skipped, 7 deselected. |
| Cổng trace | 9/9 brief luyện tập đạt. |
| Kết thúc FINAL | 9/9 brief có FINAL. |
| Ngân sách công cụ | 9/9 brief dùng 8 lượt, gồm `submit`, đúng giới hạn 8. |
| Điểm baseline không có layer | 24,27/100 trung bình. |
| Điểm với năm layer | 81,71/100 trung bình; tăng 57,44 điểm so với baseline. |

Kết quả từng brief với năm layer: `pub-01` 100, `pub-02` 100, `pub-03` 100, `pub-04` 70,07, `pub-05` 85,04, `pub-06` 100, `pub-07` 100, `pub-08` 40,15, `pub-09` 40,15.

Kiểm tra loại trừ từng layer trên cùng bộ brief công khai cho kết quả trung bình: bỏ `injection_guard` 72,64; bỏ `critic` 69,77; bỏ `citation_checker` 52,62; bỏ `budget_policy` 74,93; bỏ `retry` 73,85. Từng layer đều đóng góp vào phép đo này.

## 4. Hạn chế và hướng hoàn thiện

Hai brief `pub-08` và `pub-09` còn thiếu chứng cứ vì tài liệu chứa đáp án không nằm trong lượt tìm kiếm đầu. Bản hiện tại cần chiến lược tìm lại bằng từ khóa chính sách hoặc quy trình liên quan và đọc toàn văn trước khi kết luận. Điểm luyện tập dùng mô hình giả và bộ đề công khai, nên không dự đoán được điểm vòng chấm riêng trên mô hình thật.

Trên Windows, toàn bộ `pytest` chưa đạt trọn bộ: hai test quét rò rỉ phụ thuộc dấu phân cách đường dẫn kiểu Unix; bốn ca kiểm tra đầu ra rất dài vướng giới hạn 32.767 ký tự của biến môi trường Windows ở bước chuẩn bị test. Đây là giới hạn của môi trường chạy hiện tại, không phải kết quả vượt qua các ca đó.

## 5. Cách chạy lại

Trên Windows, đặt đầu ra UTF-8 trước khi gọi các script tiếng Việt:

```powershell
$env:PYTHONIOENCODING = 'utf-8'
python scripts/verify.py
python scripts/run_practice.py --layers none --tag baseline --out runs/baseline.json
python scripts/run_practice.py --layers all --entry TranDucTrung --out runs/tran-duc-trung.json
python scripts/selfeval.py --summary
```

Các file trong `runs/` chỉ phục vụ kiểm chứng cục bộ. Không có commit hoặc push nào được tạo trong quá trình chuẩn bị bản này.
