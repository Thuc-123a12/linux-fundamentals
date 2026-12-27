sự khác nhau của rwx trên file và thư mục là 
r ở file cấp quyền đọc file, ở thư mục là cấp quyền xem bên trong thư mục
w ở file cấp quyền sửa xóa nội dung file, ở thư mục là tạo mới sửa tên xóa file trong thư mục
x ở file cấp quyền chạy file, ở thư mục là được quyền đi vào thư mục và truy cập các file bên trong

quyền 600 là rw-------
       700 là rwx------
	644 là rw-r--r--
	755 là rwxr-xr-x


xóa file thì phải có quyền w và x của thư mục chứa nó vì quyền x để đi vào thư mục và quyền w để xóa file

chmod [ai][+/-][quyền] <tên_file>

sudo chown <chủ_mới>:<nhóm_mới> <tên_file>
