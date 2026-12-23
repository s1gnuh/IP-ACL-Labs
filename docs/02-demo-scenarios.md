# 3 scenario demo

Mỗi scenario đều chạy hai lần, trước và sau khi áp ACL.

| Scenario | Cách thử | Trước ACL | Sau ACL | Ý nghĩa |
| --- | --- | --- | --- | --- |
| 1. Chặn lây lan nội bộ | Sales thử tới IT, server và SSH router; IT thử SSH router | Tới được hết | Sales chỉ mở được web; IT vẫn SSH được | Least privilege |
| 2. Chặn truy cập từ Internet | Attacker mở web, ping server, thử SSH router | Tới được hết | Chỉ mở được web | Giảm bề mặt tấn công |
| 3. Chống giả mạo IP | Router ISP gửi gói mang địa chỉ nguồn thuộc dải Sales | Gói đến được server | Bị chặn ngay ở cổng ngoài của R1 | Lọc chống spoofing |

Ở scenario 3, ping không có phản hồi kể cả khi chưa có ACL. Bằng chứng là Simulation Mode và bộ đếm của rule chặn.

Kết demo bằng giới hạn: ACL không phát hiện được tấn công đi qua cổng web đã mở. Cần thêm firewall và IDS/IPS.
