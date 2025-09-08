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

# 3.coment
<img width="1904" height="339" alt="image" src="https://github.com/user-attachments/assets/4575963f-68c0-4878-93e7-681db97320e9" />
# user story 6 controller 
## # 1.Vai trò của Controller

Controller là cầu nối giữa Route (định tuyến URL) và Model + View.

Đảm nhiệm xử lý logic nghiệp vụ:

Nhận request từ Route.

Gọi Model để thao tác dữ liệu.

Trả kết quả cho View hoặc JSON (nếu là API).
 Các loại Controller trong Laravel
a) Controller thường

Tự tạo và viết các hàm (method) xử lý.

Phù hợp cho các logic tùy biến.

b) Resource Controller

Dùng khi cần CRUD (Create, Read, Update, Delete).

Laravel sinh sẵn 7 method chuẩn:

index → danh sách

create → form thêm

store → lưu mới

show → chi tiết

edit → form sửa

update → cập nhật

destroy → xóa

c) API Controller

Dùng cho ứng dụng cung cấp API.

Chỉ có những method cần thiết (không có create, edit).

Thường trả dữ liệu JSON thay vì view.

d) Single Action Controller

Controller chỉ có một hành động duy nhất (__invoke).

Dùng cho các route đơn giản (ví dụ: xử lý thanh toán).

 Kỹ thuật nâng cao trong Controller
a) Dependency Injection

Laravel tự động "tiêm" các class cần thiết vào method của Controller (ví dụ: Request, Service).

Giúp code sạch và dễ test hơn.

b) Middleware trong Controller

Có thể gắn middleware cho toàn bộ controller hoặc từng method.

Ví dụ: chỉ cho phép người dùng đăng nhập mới truy cập create, store, update, destroy.

c) Route Model Binding

Laravel có thể tự tìm bản ghi từ database dựa vào ID trong route.

Giúp code gọn, không cần find($id) thủ công.

d) Tách logic ra Service/Repository

Để Controller nhẹ nhàng, chỉ làm nhiệm vụ điều phối.

Logic nghiệp vụ phức tạp sẽ đưa vào Service hoặc Repository.
## 2.code
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ShopController extends Controller
{
    // Trang chủ
    public function home()
    {
        return "Đây là Trang chủ (ShopController)";
    }

    // Danh sách sản phẩm
    public function products()
    {
        return "Đây là Danh sách sản phẩm (ShopController)";
    }

    // Chi tiết sản phẩm
    public function productDetail($id)
    {
        return "Chi tiết sản phẩm có ID: " . $id . " (ShopController)";
    }

    // Giỏ hàng
    public function cart()
    {
        return "Đây là Giỏ hàng (ShopController)";
    }

    // Thanh toán
    public function checkout()
    {
        return "Đây là Trang thanh toán (ShopController)";
    }

    // Trang demo menu
    public function demo()
    {
        return '
            <h1>Demo Web Bán Hàng (ShopController)</h1>
            <ul>
                <li><a href="/">Trang chủ</a></li>
                <li><a href="/products">Danh sách sản phẩm</a></li>
                <li><a href="/products/1">Chi tiết sản phẩm (ID=1)</a></li>
                <li><a href="/cart">Giỏ hàng</a></li>
                <li><a href="/checkout">Thanh toán</a></li>
            </ul>
        ';
    }
}


## 3.coment
<img width="940" height="400" alt="image" src="https://github.com/user-attachments/assets/2f051420-4ecf-4f66-a076-7cec113227c6" />
# user story 7
1. Khái niệm về View

View là phần giao diện hiển thị dữ liệu cho người dùng.

Trong kiến trúc MVC (Model – View – Controller):

Model: dữ liệu, nghiệp vụ.

Controller: xử lý logic, điều phối.

View: chỉ lo việc trình bày, không chứa logic phức tạp.

Trong Laravel, view thường được viết bằng Blade Template Engine (đuôi .blade.php).

2. Cấu trúc và nguyên tắc thiết kế View nâng cao
a) Template Engine (Blade)

Blade hỗ trợ:

Kế thừa layout:
Ví dụ layouts/app.blade.php làm khung chung (menu, header, footer), các view con kế thừa và chỉ cần viết nội dung.

<!-- layouts/app.blade.php -->
<html>
  <head><title>@yield('title')</title></head>
  <body>
      @include('partials.header')

      <div class="content">
          @yield('content')
      </div>

      @include('partials.footer')
  </body>
</html>

<!-- pages/home.blade.php -->
@extends('layouts.app')

@section('title', 'Trang chủ')

@section('content')
    <h1>Chào mừng đến shop</h1>
@endsection

b) Component & Partial View

Partial: chia nhỏ giao diện (menu, header, form). Dùng @include.

Component: tái sử dụng UI, có tham số truyền vào (giống React/Vue nhưng nhẹ hơn).

Ví dụ component resources/views/components/button.blade.php:

<button class="btn btn-{{ $type ?? 'primary' }}">
    {{ $slot }}
</button>


Dùng trong view:

<x-button type="success">Lưu</x-button>

c) Binding dữ liệu từ Controller sang View

Trong Controller:

public function products() {
    $products = ['Áo thun', 'Quần jeans', 'Giày thể thao'];
    return view('products.index', compact('products'));
}


Trong View:

<ul>
    @foreach($products as $item)
        <li>{{ $item }}</li>
    @endforeach
</ul>

d) View Composer (chia sẻ dữ liệu toàn cục)

Dùng khi muốn mọi view đều có dữ liệu chung (ví dụ: menu, user đang đăng nhập).
Khai báo trong App\Providers\AppServiceProvider:

use Illuminate\Support\Facades\View;

public function boot()
{
    View::share('appName', 'Demo Shop');
}


Trong view:

<h1>{{ $appName }}</h1>

e) Kỹ thuật nâng cao

Conditional Rendering (if-else trong view):

@if($user->isAdmin())
    <a href="/admin">Quản trị</a>
@endif
3.code 
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Trang Chủ</title>
</head>
<body>
    <h1>Đây là Trang chủ (View)</h1>
    <ul>
        <li><a href="/">Trang chủ</a></li>
        <li><a href="/products">Danh sách sản phẩm</a></li>
        <li><a href="/products/1">Chi tiết sản phẩm</a></li>
        <li><a href="/cart">Giỏ hàng</a></li>
        <li><a href="/checkout">Thanh toán</a></li>
    </ul>
</body>
</html>

4.coment
<img width="941" height="502" alt="image" src="https://github.com/user-attachments/assets/59fb4bc4-a1e9-48e0-b1f2-78fc490f92c4" />


