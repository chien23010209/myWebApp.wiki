Route trong Thiết kế Web Nâng cao (PHP)
1. Route là gì?

Trong thiết kế web, route (định tuyến) là cách ánh xạ đường dẫn URL từ trình duyệt tới một đoạn mã xử lý cụ thể. Trong PHP, route giúp phân tách rõ ràng giữa URL và các chức năng xử lý, thường được sử dụng để xây dựng các hệ thống theo mô hình MVC (Model - View - Controller).

2. Route trong PHP thuần (Vanilla PHP)
 Ví dụ đơn giản:

Giả sử bạn có cấu trúc thư mục:

project/
│
├── index.php
├── about.php
└── contact.php

 index.php (đóng vai trò như Router):
<?php
$route = $_GET['route'] ?? '/';

switch ($route) {
    case '/':
        echo "Trang chủ";
        break;
    case 'about':
        include 'about.php';
        break;
    case 'contact':
        include 'contact.php';
        break;
    default:
        http_response_code(404);
        echo "404 - Không tìm thấy trang";
}
?>

 Truy cập URL:

http://localhost/project/index.php?route=/ → Trang chủ

http://localhost/project/index.php?route=about → About

http://localhost/project/index.php?route=contact → Contact

⚠ Đây là ví dụ cơ bản. Trong thực tế, bạn nên sử dụng .htaccess để viết lại URL (URL Rewriting).

3. Route trong Laravel (PHP Framework)

Laravel hỗ trợ định tuyến mạnh mẽ, dễ sử dụng.

 Ví dụ: routes/web.php
use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('welcome');
});

Route::get('/about', function () {
    return 'Trang giới thiệu';
});

Route::get('/products/{id}', function ($id) {
    return "Chi tiết sản phẩm: " . $id;
});

 Giải thích:

Route::get() dùng để xử lý các yêu cầu GET.

{id} là tham số động được truyền từ URL.

4. Route với Controller (Laravel)

Bạn có thể tách logic xử lý sang controller để mã gọn gàng hơn.

 routes/web.php:
use App\Http\Controllers\ProductController;

Route::get('/products/{id}', [ProductController::class, 'show']);

 app/Http/Controllers/ProductController.php:
namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ProductController extends Controller
{
    public function show($id)
    {
        return "Chi tiết sản phẩm với ID: " . $id;
    }
}

5. Route nâng cao trong Laravel
Đặt tên route:
Route::get('/dashboard', function () {
    return view('dashboard');
})->name('dashboard');

 Route có middleware:
Route::get('/admin', function () {
    return 'Khu vực quản trị';
})->middleware('auth');