Vòng lặp render > • Dồn các phép tính trùng (như distance(player,z)) vào biến tạm.
DOM update > Trong updateUI() vẫn cập nhật innerText mọi 16 ms; bạn có cờ lastScore, nhưng với stat-moveSpeed\* vẫn thay liên tục. Nên gom vào requestAnimationFrame/setInterval 250 ms.

- Nút: tất cả <button> chưa có aria-label; icon emoji không đọc được bởi screen-reader.
- Bàn phím: Bạn đã map phím X/Z/M/C, nhưng thiếu focus outline khi ẩn UI (WCAG 2.1). > giải thích đoạn này

Mobile: thiếu <meta name="viewport"> → canvas bị phóng to. > Thêm <meta viewport> và scale canvas theo window.devicePixelRatio.
Chơi lại: location.reload() mất cache; nên reset state thay vì reload trang.
Lag ở wave cao: Xem xét Web Worker cho AI

Const/Enum: Các chuỗi “wave”, “boss”, “miniBoss”… nên gom về const TYPE = {BOSS:'boss', …}.
Dynamic data: Bảng levelBackgrounds 50 dòng → có thể sinh tự động (HSL) để giảm code.
