khi mở cổng với 127.0.0.1 thì mạng chỉ lắng nghe trong nội bộ hệ thống, muốn nghe từ bên ngoài cần mở ở 0.0.0.0
ví dụ dịch vụ web chạy ở 0.0.0.0:8080 thì thiết bị bên ngoài mới có thể truy cập được qua cổng 8080, nếu mở ở 127.0.0.1:8080 thì chỉ có thể truy cập được trong nội bộ ubuntu
dns giống như cơ chế uid, mỗi tên miền gắn với ip( uid thì mỗi user gắn với 1 id)
khi cần gửi gói tin hệ thống sẽ dò trong /etc/hosts và /etc/resolv.conf
khi ping tên miền rớt mà ping ip thông thì ta sẽ nghi ngờ lỗi dns
sudo ss -tulpn là đê xem thông tin -t là tcp -u là udp -l là listen -p là process -n nummeric. khi có -p cần sudo vì -p sẽ vào process để xem tiến trình nào đang giữ cổng nên mới in ra được nếu không có sudo thì sẽ không biết tiến trình nào vì không hiện kết quả, nguyên nhân do user thường không có quyền vào /proc chạy dưới quyền root, đó là nguyên nhân cần sudo khi soi dịch vụ hệ thống
