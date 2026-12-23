# Đề tài và hướng làm lab

**Securing a Small Enterprise Network Using IP Access Control Lists**

Lab dựng một công ty nhỏ trên Cisco Packet Tracer: mô phỏng mối đe dọa, áp ACL, rồi kiểm chứng lại.
Công ty có phòng Sales, phòng IT, một web server nội bộ và đường ra Internet.

| Lớp bảo vệ | Mối đe dọa | Loại ACL |
| --- | --- | --- |
| Phân vùng nội bộ | Máy Sales bị xâm nhập, lan sang IT và server | Extended |
| Bảo vệ quản trị | Truy cập trái phép vào router | Standard |
| Lọc biên | Dò quét và giả mạo IP từ Internet | Extended |

## Ma trận truy cập

Chính sách chung để thiết kế, demo và kiểm thử cùng bám theo.

| Từ \ Đến | Web server | Mạng IT | Quản trị router (SSH) |
| --- | --- | --- | --- |
| Sales | Chỉ web (HTTP) | Chặn | Chặn |
| IT | Cho phép | Cho phép | Cho phép |
| Internet | Chỉ web (HTTP) | Chặn kết nối mới | Chặn |

ACL không theo dõi trạng thái, nên IT ping sang Sales cũng sẽ thất bại vì gói trả lời bị chặn.

## Sơ đồ mạng

```mermaid
flowchart LR
  S["Sales (VLAN 10)<br/>192.168.10.0/24"] --- SW[Switch]
  I["IT (VLAN 20)<br/>192.168.20.0/24"] --- SW
  SW --- R1["Router R1<br/>Áp ACL"]
  R1 --- W["Web server<br/>192.168.30.10"]
  R1 ---|203.0.113.0/24| ISP[Router ISP]
  ISP --- A["Attacker<br/>198.51.100.10"]
```
