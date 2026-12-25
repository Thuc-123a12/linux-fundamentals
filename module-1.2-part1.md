+thư mục gốc gồm có /etc chứa file cấu hình hệ thống và dịch vụ
 /var là dữ liệu biến đổi
/tmp là file tạm 
/proc chứa thông tin tiến trình
+ tên file chỉ là nhãn tên dẫn về inode mới là nơi chứa thông tin, link count là cho biết
có bao nhiêu nhãn tên dẫn về inode
+ hardlink là nhãn tên trỏ thẳng về inode làm cho link count phải đếm thêm 1 còn soft link chỉ chứa nội dung là trỏ 
về một nhãn tên gắn với inode
    ví dụ file gốc có inode là 1 thì nhãn tên hardlink sẽ trỏ về inode 1 còn nhãn tên soft có chứa nội dung dẫn 
về file gốc và nhãn tên soft có số inode của riêng nó
