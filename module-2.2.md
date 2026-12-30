/etc/passwd là nơi lưu danh sách user

/etc/shadow là nơi lưu mật khẩu

/etc/group là nơi lưu danh sách nhóm

primary group là group chính được tạo ra khi user được tạo

supgroup là nhóm phụ user tham gia vào để được cấp quyền nhất định

cơ chế của usermod khi chỉ dùng -G thì sẽ có ý nghĩa là thêm user vào các group có trong danh sách được liệt kê sau câu lệnh nên là sẽ đá ra khỏi tất cả các nhóm không được liệt kê kể cả sudo nên sẽ mất quyền. luôn phải có tham số -a viết chung là -aG để lệnh hiểu rằng thêm các group được liệt kê vào cuối danh sách nhóm phụ của user. -a ở đây ý nghĩa là append
