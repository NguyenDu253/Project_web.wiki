# User Story 1
## PHP
### Khái niệm PHP
PHP là từ viết tắt của "PHP: Hypertext Preprocessor"
PHP là một ngôn ngữ kịch bản mã nguồn mở được sử dụng rộng rãi
Các tập lệnh PHP được thực thi trên máy chủ
PHP có thể tải xuống và sử dụng miễn phí
Lợi ích của việc học PHP
PHP dễ học và có cú pháp tương tự như nhiều ngôn ngữ lập trình khác, giúp người mới bắt đầu dễ dàng tiếp cận.
Cộng đồng lớn và hỗ trợ phong phú từ các thư viện giúp lập trình viên phát triển ứng dụng một cách hiệu quả.
### Cú pháp PHP
Code PHP được đặt trong:
<?php
    // code
?>
Một .phptệp đơn giản có cả mã HTML và mã PHP:
`<!DOCTYPE html>`
`<html>`
`<body>`
`<h1>My first PHP page</h1>`
`<?php`
`echo "Hello World!";`
`?>`
`</body>`
`</html>`
### Biến trong PHP bắt đầu bằng $dấu
`<?php`
`$x = 5;`
`$y = "Thành";`

`echo $x;`
`echo "<br>";`
`echo $y;`
`?>`
### Các kiểu dữ liệu PHP:
Biến có thể lưu trữ dữ liệu có nhiều kiểu khác nhau và mỗi kiểu dữ liệu có thể thực hiện những chức năng khác nhau.

PHP hỗ trợ các kiểu dữ liệu sau:

* Sợi dây
* Số nguyên
* Float (số dấu chấm động - còn gọi là double)
* Boolean
* Mảng
* Sự vật
* VÔ GIÁ TRỊ
* Tài nguyên
`<?php`
`$str = "PHP";`
`$int = 10;`
`$float = 2.5;`
`$bool = false;`
`$arr = ["red", "green", "blue"];`
`$obj = (object) ["x" => 1, "y" => 2];`

`?>`
Vòng lặp
Vòng lặp trong PHP cho phép thực thi mã nhiều lần, với các loại như for, while, và foreach.
`// while`
`$i = 1;`
`while ($i < 6) {`
  `echo $i;`
  `$i++;`
`}`
`// do while`
`$i = 1;`

`do {`
  `echo $i;`
  `$i++;`
`} while ($i < 6);`
`// for`
`for ($x = 0; $x <= 10; $x++) {`
  `echo "The number is: $x <br>";`
`}`
`//foreach`
`$colors = array("skybluue", "green", "blue");`

`foreach ($colors as $x) {`
  `echo "$x <br>";`
`}`
### PHP trong phát triển web
PHP là ngôn ngữ lập trình phía máy chủ, cho phép tạo trang web động bằng cách xử lý mã trên máy chủ.
Được sử dụng rộng rãi trên nhiều trang web lớn như Facebook và WordPress.
PHP tích hợp tốt với MySQL, PostgreSQL và SQLite, hỗ trợ xây dựng ứng dụng dựa trên dữ liệu.
Là nền tảng cho nhiều ứng dụng webvà các framework như Laravel.
# User Story 2
## Lavarel
### Giới thiệu về Lavarel
Laravel là một framework phổ biến cho phát triển web, dựa trên Symfony, giúp tổ chức mã nguồn theo mô hình MVC.
MVC giúp tách biệt dữ liệu, logic và giao diện người dùng, làm cho mã nguồn dễ quản lý và tái sử dụng.
Các tính năng nổi bật của Laravel
Eloquent ORM: Cung cấp khả năng kết nối cơ sở dữ liệu dễ dàng thông qua Object Relational Mapping.
Blade Templating Engine: Giúp tạo ra các trang web động một cách đơn giản và dễ hiểu.
Bảo mật: Laravel có các tính năng bảo mật tích hợp như mã hóa mật khẩu và ngăn chặn các cuộc tấn công XSS, SQL injection.
### Lợi ích của Lavarel
Dễ học và sử dụng, phù hợp cho cả người mới bắt đầu.
Hỗ trợ cộng đồng lớn và nhiều gói mở rộng giúp phát triển ứng dụng nhanh chóng.
Ứng dụng Laravel có khả năng mở rộng tốt và bảo mật cao, giúp bảo vệ ứng dụng khỏi các truy cập trái phép.
