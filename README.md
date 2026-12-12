# 🧮 Chương Trình Tính Toán Python (Python Calculator)

Một ứng dụng dòng lệnh (CLI) / giao diện đơn giản được viết bằng Python nhằm thực hiện các phép tính từ cơ bản đến nâng cao một cách nhanh chóng và chính xác.

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## ✨ Tính năng nổi bật

- **Phép tính cơ bản:** Cộng (`+`), Trừ (`-`), Nhân (`*`), Chia (`/`).
- **Phép tính nâng cao:** Lũy thừa ($x^y$), Căn bậc hai ($\sqrt{x}$), Phần trăm (`%`), Chia lấy dư.
- **Lịch sử tính toán:** Lưu lại các phép tính vừa thực hiện trong phiên làm việc (tùy chọn).
- **Xử lý lỗi thông minh:** Tự động phát hiện và thông báo các lỗi như chia cho 0 hoặc nhập sai định dạng dữ liệu.

## 🛠️ Yêu cầu hệ thống

- **Python:** Phiên bản 3.8 trở lên.
- **Thư viện:** Chỉ sử dụng thư viện chuẩn của Python (`math`), không cần cài đặt thêm thư viện ngoài (hoặc liệt kê các thư viện như `numpy` nếu dự án của bạn có dùng).

## 🚀 Cài đặt và Sử dụng

1. **Clone dự án về máy của bạn:**
   ```bash
   git clone https://github.com/ten-tai-khoan-cua-ban/ten-du-an.git
   cd ten-du-an
   ```

2. **Chạy chương trình:**
   ```bash
   python main.py
   ```
   *(Lưu ý: Thay `main.py` bằng tên file chạy chính của bạn).*

## 💡 Ví dụ minh họa

```text
--- CHƯƠNG TRÌNH TÍNH TOÁN PYTHON ---
1. Cộng (+)
2. Trừ (-)
3. Nhân (*)
4. Chia (/)
5. Thoát

Chọn phép tính (1/2/3/4/5): 1
Nhập số thứ nhất: 15
Nhập số thứ hai: 27
Kết quả: 15.0 + 27.0 = 42.0
```

## 📂 Cấu trúc thư mục

```text
ten-du-an/
│
├── main.py          # File mã nguồn chính của chương trình
├── calculator.py    # Module chứa các hàm xử lý tính toán (nếu có)
└── README.md        # Tài liệu hướng dẫn sử dụng
```

## 🤝 Đóng góp (Contributing)

Mọi đóng góp đều được hoan nghênh! Nếu bạn có ý tưởng cải thiện chương trình:
1. Fork dự án này.
2. Tạo một nhánh tính năng mới (`git checkout -b feature/TinhNangMoi`).
3. Commit các thay đổi (`git commit -m 'Thêm tính năng mới'`).
4. Push lên nhánh đó (`git push origin feature/TinhNangMoi`).
5. Tạo một **Pull Request**.

## 📝 Giấy phép (License)

Dự án này được phân phối dưới giấy phép MIT. Xem file `LICENSE` để biết thêm chi tiết.
