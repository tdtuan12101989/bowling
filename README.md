# 🎳 Bowling 2 người

TV (hoặc laptop chiếu lên TV) làm màn hình làn bowling, mỗi người dùng một điện thoại.
Đến lượt, dùng ngón tay vẽ một đoạn ngắn ở đầu làn (tới vạch vàng): sau đó bóng tự lăn thẳng theo hướng vừa vẽ. Vẽ nhanh thì bóng lăn nhanh.

- `tv.html`: màn hình chính, hiện mã phòng và 2 mã QR
- `phone.html`: trang điện thoại để vẽ đường bóng
- Mỗi ván 5 lượt, tính điểm strike/spare như bowling thật. Người chơi không có điện thoại thì máy ném thay.

Kết nối giống game Đua Xe: điện thoại nối thẳng tới TV (WebRTC qua PeerJS), mã phòng đổi mỗi lần mở TV.
