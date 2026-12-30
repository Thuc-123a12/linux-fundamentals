package là gói phần mềm, dependency là thư viện phụ thuộc, repo là kho lưu trữ gói
apt update là tải danh sách mới nhất của kho ứng dụng. apt upgrade là cài các gói trong danh sách của apt update
nếu chưa apt update mà dùng apt install thì hệ thống sẽ không biết gói cần cài là cái nào nằm ở đâu nên sẽ lỗi hoặc tải phiên bản cũ đã bị xóa
apt remove sẽ gỡ ứng dụng nhưng vẫn giữ cấu hình trong /etc phòng trường hợp muốn cài lại
apt purge sẽ gỡ toàn bộ để cài mới hoàn toàn, thường dùng khi đã lỗi nặng
apt autoremove sẽ xóa hết các thư viện phụ thuộc không cần dùng tới
