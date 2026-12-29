cơ chế đường ống nối lệnh( | ) là dữ liệu đi ra của lệnh trước fd1 sẽ chảy vào dữ liệu đi vào của lệnh sau fd0.
báo lỗi fd2 sẽ mặc định in ra màn hình nếu muốn fd2 theo đường ống vào fd0 của lệnh sau thì phải có 2>&1 trước ống,
để fd2 đi đến nơi giống fd1.

grep là tìm dòng theo từ khóa ví dụ grep -i "error" ( -i là không phân biệt hoa thường)
wc là đếm số dòng ( -l), số từ ( -w), số byte ( -c )
sort là sắp xếp theo thứ tự chữ cái
tee là ghi dữ liệu vào file nhưng đồng thời vẫn in ra màn hình để trong khi làm việc vẫn có bản sao lưu. khác với dấu > chỉ ghi file chứ không in ra màn hình
