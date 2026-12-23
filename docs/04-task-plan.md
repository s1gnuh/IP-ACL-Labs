# Phân công và thứ tự thực hiện

| Vai trò | Phần phụ trách | Việc làm đầu tiên |
| --- | --- | --- |
| Leader | 3.1–3.2, demo, ghép bài | Dựng topology trên Packet Tracer |
| Thành viên 2 | Chapter 1 | Đọc nguồn gợi ý, viết 1.1–1.2 |
| Thành viên 3 | 2.1–2.2 | Chốt ma trận truy cập |
| Thành viên 4 | 2.3–2.4, Introduction, Conclusion, Abstract | Vẽ topology, lập bảng địa chỉ IP |
| Thành viên 5 | 3.3–3.5 | Viết test case theo 3 scenario |

## Đầu việc chi tiết

Việc ở cột "Chờ" phải xong thì mới bắt đầu được. TV2–TV5 là Thành viên 2–5.

| Mã | Đầu việc | Phụ trách | Hạn | Chờ | Sản phẩm |
| --- | --- | --- | --- | --- | --- |
| T1 | Chốt đề tài, ma trận truy cập; hỏi hạn nộp report và tiêu chí chấm | Cả nhóm | 23/12 | — | Ma trận đã chốt |
| T2 | Vẽ topology, lập bảng địa chỉ IP và cổng | TV4 | 24/12 | T1 | Sơ đồ, bảng IP |
| T3 | Lập bảng rule và vị trí đặt ACL; viết 2.3–2.4 | TV4 | 26/12 | T2 | Bảng rule, 2.3–2.4 |
| T4 | Viết lý thuyết ACL (2.1) | TV3 | 26/12 | — | 2.1 kèm hình |
| T5 | Phân tích mối đe dọa (2.2) | TV3 | 26/12 | T1 | 2.2 |
| T6 | Viết tổng quan và nghiên cứu liên quan (1.1, 1.3) | TV2 | 26/12 | — | 1.1, 1.3 |
| T7 | Viết yêu cầu và hướng tiếp cận (1.2, 1.4) | TV2 | 26/12 | T1 | 1.2, 1.4 |
| T8 | Viết test case cho 3 scenario | TV5 | 25/12 | T1 | Bảng test case |
| T9 | Dựng lab, cấu hình mạng và SSH, chưa có ACL | Leader | 26/12 | T2 | File lab gốc |
| T10 | Chạy test case trước khi có ACL | TV5, Leader | 27/12 | T8, T9 | Ảnh baseline |
| T11 | Áp ACL từng lớp | Leader | 28/12 | T3, T10 | File lab hoàn chỉnh |
| T12 | Kiểm thử sau ACL, chụp bộ đếm rule | TV5 | 29/12 | T11 | Ảnh kết quả |
| T13 | Viết 3.1–3.2 | Leader | 30/12 | T11 | 3.1–3.2 |
| T14 | Viết 3.3–3.5 | TV5 | 30/12 | T12 | 3.3–3.5 |
| T15 | Viết Introduction | TV4 | 26/12 | T1 | Introduction |
| T16 | Viết Conclusion và Abstract | TV4 | 31/12 | T14 | Conclusion, Abstract |
| T17 | Ghép report, mục lục, References | Leader | 1/1 | T3–T7, T13–T16 | Report hoàn chỉnh |
| T18 | Mỗi người làm slide phần mình | Cả nhóm | 2/1 | T17 | Bộ slide |
| T19 | Tập demo, quay video dự phòng | Leader, cả nhóm | 2/1 | T12 | Video dự phòng |
| T20 | Tổng duyệt, tập trả lời câu hỏi | Cả nhóm | 3/1 | T18, T19 | Sẵn sàng báo cáo |

## Chuỗi làm lab (quyết định tiến độ)

```mermaid
flowchart TD
  T1[T1 Chốt yêu cầu] --> T2[T2 Topology, IP]
  T1 --> T8[T8 Test case]
  T2 --> T3[T3 Bảng rule]
  T2 --> T9[T9 Dựng lab]
  T8 --> T10[T10 Chụp baseline]
  T9 --> T10
  T3 --> T11[T11 Áp ACL]
  T10 --> T11
  T11 --> T12[T12 Test sau ACL]
  T12 --> W[T13-T16 Viết bài]
  W --> T17[T17 Ghép report]
  T12 --> T19[T19 Tập demo]
  T17 --> T18[T18 Làm slide]
  T18 --> T20[T20 Tổng duyệt]
  T19 --> T20
```
