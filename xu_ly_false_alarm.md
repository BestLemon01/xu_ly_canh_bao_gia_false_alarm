# XỬ LÝ CẢNH BÁO GIẢ (FALSE ALARM) TRONG PROMETHEUS

- Ngưỡng cũ `> 20` và `for: 10s` quá nhạy, bất kỳ tác vụ nhỏ nào cũng kích hoạt spam email cảnh báo.
- Đã nâng ngưỡng lên **`> 85`** (85% CPU) và đặt **`for: 5m`** để lọc bỏ các CPU spike ngắn hạn.
- Kiểm tra cú pháp bằng `promtool check rules alert_rules.yml`.
