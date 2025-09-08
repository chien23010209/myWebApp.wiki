user story 5
1. Khái Niệm về Route

Route trong thiết kế web là quá trình xác định cách ứng dụng xử lý các yêu cầu HTTP (GET, POST, PUT, DELETE, v.v.) và ánh xạ chúng đến các phương thức hoặc tài nguyên cụ thể. Đây là một thành phần quan trọng trong các framework PHP như Laravel, giúp phân tách rõ ràng giữa giao diện người dùng (UI) và logic xử lý phía backend.

Tóm lại: Route giúp xác định URL nào sẽ được ánh xạ tới đâu và khi người dùng gửi yêu cầu (request), hệ thống sẽ trả về cái gì (view, dữ liệu, etc.).

. Cấu Trúc Route trong Laravel

Laravel hỗ trợ nhiều phương thức route khác nhau để xử lý các yêu cầu. Các loại route phổ biến là:

GET: Dùng để lấy dữ liệu từ server (hiển thị trang).

POST: Dùng để gửi dữ liệu lên server (chẳng hạn gửi form).

PUT/PATCH: Dùng để cập nhật dữ liệu.

DELETE: Dùng để xóa dữ liệu.

Ví Dụ về Route trong Laravel
Cấu trúc của route:
use Illuminate\Support\Facades\Route;

// Route cho trang chủ
Route::get('/', function () {
    return view('welcome');
});

// Route cho trang danh sách sản phẩm
Route::get('/products', 'ProductController@index');

// Route cho chi tiết sản phẩm
Route::get('/products/{id}', 'ProductController@show');

Giải Thích:

Route cho trang chủ:

Route::get('/', function () {
    return view('welcome');
});


Khi người dùng truy cập vào URL /, hệ thống sẽ gọi closure (hàm ẩn danh) trả về view welcome.

Route cho danh sách sản phẩm:

Route::get('/products', 'ProductController@index');


Khi người dùng truy cập vào /products, Laravel sẽ gọi phương thức index() trong ProductController để hiển thị danh sách sản phẩm.

Route cho chi tiết sản phẩm:

Route::get('/products/{id}', 'ProductController@show');


URL /products/{id} sẽ gọi phương thức show() trong ProductController và id sẽ là tham số động (mã sản phẩm) trong URL.

 Middleware trong Route

Middleware là các lớp xử lý nằm giữa yêu cầu HTTP và các phương thức controller. Middleware giúp kiểm tra và xử lý các yêu cầu trước khi chúng được chuyển đến controller hoặc sau khi chúng được trả về từ controller.

Ví Dụ về Route với Middleware
Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware('auth');

Giải Thích:

Middleware auth sẽ kiểm tra xem người dùng đã đăng nhập hay chưa. Nếu chưa, họ sẽ bị chuyển hướng đến trang đăng nhập.
# 2. code
<?php

use Illuminate\Support\Facades\Route;

// Demo hiển thị tất cả các nút điều hướng
Route::get('/demo', function () {
    return '
        <h1>Demo Web Bán Hàng</h1>
        <ul>
            <li><a href="/">Trang chủ</a></li>
            <li><a href="/products">Danh sách sản phẩm</a></li>
            <li><a href="/products/1">Chi tiết sản phẩm (ID=1)</a></li>
            <li><a href="/cart">Giỏ hàng</a></li>
            <li><a href="/checkout">Thanh toán</a></li>
        </ul>
    ';
});

// Trang chủ
Route::get('/', fn() => "Đây là Trang chủ");

// Danh sách sản phẩm
Route::get('/products', fn() => "Đây là Danh sách sản phẩm");

// Chi tiết sản phẩm
Route::get('/products/{id}', fn($id) => "Chi tiết sản phẩm có ID: " . $id);

// Giỏ hàng
Route::get('/cart', fn() => "Đây là Giỏ hàng");

// Thanh toán
Route::get('/checkout', fn() => "Đây là Trang thanh toán");


# # 3 Coment
<img width="1904" height="339" alt="image" src="https://github.com/user-attachments/assets/4575963f-68c0-4878-93e7-681db97320e9" />
