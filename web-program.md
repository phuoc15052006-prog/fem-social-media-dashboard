# Hướng Dẫn Sử Dụng Git Cơ Bản

## Giới Thiệu
Git là một hệ thống kiểm soát phiên bản phân tán, cho phép bạn theo dõi và quản lý các thay đổi trong mã nguồn.

## Cài Đặt
1. Tải và cài đặt Git từ [git-scm.com](https://git-scm.com/).
2. Kiểm tra cài đặt bằng cách sử dụng lệnh:
   ```bash
   git --version
   ```

## Khởi Tạo Repository Mới
Để khởi tạo một repository mới, sử dụng lệnh:
```bash
git init ten-repo
```

## Clone Repository
Để sao chép một repository hiện có, sử dụng lệnh:
```bash
git clone url-repo
```

## Theo Dõi Thay Đổi
- Thêm tệp vào staging area:
  ```bash
git add ten-tep
  ```
- Lưu các thay đổi:
  ```bash
git commit -m "Nội dung tin nhắn"
  ```

## Xem Lịch Sử
Để xem lịch sử commit:
```bash
git log
```

## Làm Việc Với Nhánh
- Tạo nhánh mới:
  ```bash
git branch ten-nhanh
  ```
- Chuyển đổi giữa các nhánh:
  ```bash
git checkout ten-nhanh
  ```

## Đẩy Thay Đổi Lên Remote
Để gửi các thay đổi lên repository từ xa:
```bash
git push origin ten-nhanh
```

## Kéo Cập Nhật Từ Remote
Để kéo các cập nhật từ repository từ xa:
```bash
git pull origin ten-nhanh
```

## Kết Luận
Git là công cụ mạnh mẽ giúp quản lý mã nguồn hiệu quả. Hãy tìm hiểu thêm và thực hành để làm quen với nó!