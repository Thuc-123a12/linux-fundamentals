 +program là chương trình sẽ không chiếm cpu và ram khi chưa khởi chạy
 +process là tiến trình nó là trạng thái hoạt động của chương trình có chiếm dụng cpu và ram
 +pid và ppid là process id và parent process id, pid là mã của tiến trình ppid là mã của tiến trình cha sinh ra 
tiến trình hiện tại vì mỗi tiến trình đều có tiến trình sinh ra nó trừ tiến trình hệ thống pid bằng 1
 +trong lệnh ps stat có các trạng thái của tiến trình gồm R là run nghĩa là tiến trình đang chạy đang 
chiếm dụng cpu và ram, S là đang sleep nghĩa là không chiếm dụng cpu và ram tiến trình chỉ đang nằm chờ hẹn giờ 
hoặc chờ input từ người dùng, D là đang ngủ sâu, T là bị cắt ngang giữa chừng và z là đã chết. 
 +lệnh kill thì sẽ để tiến trình dừng từ từ, đợi cho tiến trình làm nốt các phần việc còn dang dở. còn lệnh kill -9
sẽ ép tiến trình dừng để lấy lại cpu và ram
