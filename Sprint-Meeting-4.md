# User story 7 Database
1 Mieu ta
<html>
<body>
<!--StartFragment--><h2 data-start="190" data-end="241">A. Khái niệm cơ sở dữ liệu trong thiết kế web</h2>
<ul data-start="243" data-end="475">
<li data-start="243" data-end="336">
<p data-start="245" data-end="336">Cơ sở dữ liệu (Database) là <strong data-start="273" data-end="304">hệ thống lưu trữ có tổ chức</strong> các dữ liệu mà website sử dụng.</p>
</li>
<li data-start="337" data-end="475">
<p data-start="339" data-end="475">Trong web động, mọi thông tin như người dùng, sản phẩm, bài viết… đều được lưu trong database để có thể cập nhật và truy xuất linh hoạt.</p>
</li>
</ul>
<hr data-start="477" data-end="480">
<h2 data-start="482" data-end="532"> B. Các loại hệ quản trị cơ sở dữ liệu (DBMS)</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group w-fit _tableWrapper_1rjym_13 flex flex-col-reverse">
Loại DBMS | Đặc điểm | Ứng dụng phổ biến
-- | -- | --
MySQL/MariaDB | Dữ liệu dạng quan hệ, dùng SQL | WordPress, Laravel, Joomla
PostgreSQL | Mạnh, mở rộng tốt | Django, hệ thống lớn
SQLite | Nhẹ, lưu file .db | Mobile apps, demo
MongoDB | Dữ liệu dạng NoSQL (JSON-like) | Node.js, real-time apps

</div></div>
<h3 data-start="1801" data-end="1836">3. <strong data-start="1808" data-end="1836">Khóa chính và khóa ngoại</strong></h3>
<ul data-start="1837" data-end="1993">
<li data-start="1837" data-end="1904">
<p data-start="1839" data-end="1904"><strong data-start="1839" data-end="1867">Khóa chính (Primary key)</strong>: Duy nhất cho mỗi dòng (ví dụ: <code data-start="1899" data-end="1903">id</code>)</p>
</li>
<li data-start="1905" data-end="1993">
<p data-start="1907" data-end="1993"><strong data-start="1907" data-end="1935">Khóa ngoại (Foreign key)</strong>: Liên kết với bảng khác (ví dụ: <code data-start="1968" data-end="1977">user_id</code> trong <code data-start="1984" data-end="1992">orders</code>)</p>
</li>
</ul>
<hr data-start="1995" data-end="1998">
<h2 data-start="2000" data-end="2026"> E. Kỹ thuật nâng cao</h2>
<h3 data-start="2028" data-end="2070">1. <strong data-start="2035" data-end="2070">ORM (Object Relational Mapping)</strong></h3>
<ul data-start="2071" data-end="2227">
<li data-start="2071" data-end="2139">
<p data-start="2073" data-end="2139">Cho phép thao tác với DB bằng đối tượng thay vì viết SQL thủ công.</p>
</li>
<li data-start="2140" data-end="2227">
<p data-start="2142" data-end="2148">Ví dụ:</p>
<ul data-start="2151" data-end="2227">
<li data-start="2151" data-end="2171">
<p data-start="2153" data-end="2171">Laravel → Eloquent</p>
</li>
<li data-start="2174" data-end="2203">
<p data-start="2176" data-end="2203">Node.js → Sequelize, Prisma</p>
</li>
<li data-start="2206" data-end="2227">
<p data-start="2208" data-end="2227">Django → Django ORM</p>
</li>
</ul>
</li>
</ul>
<pre class="overflow-visible!" data-start="2229" data-end="2321"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-php"><span><span><span class="hljs-comment">// Laravel - Eloquent</span></span><span>
</span><span><span class="hljs-variable">$user</span></span><span> = </span><span><span class="hljs-title class_">User</span></span><span>::</span><span><span class="hljs-title function_ invoke__">where</span></span><span>(</span><span><span class="hljs-string">'email'</span></span><span>, </span><span><span class="hljs-string">'example@gmail.com'</span></span><span>)-&gt;</span><span><span class="hljs-title function_ invoke__">first</span></span><span>();
</span></span></code></div></div></pre>
<hr data-start="2323" data-end="2326">
<h3 data-start="2328" data-end="2358">2. <strong data-start="2335" data-end="2358">Prepared Statements</strong></h3>
<ul data-start="2359" data-end="2424">
<li data-start="2359" data-end="2400">
<p data-start="2361" data-end="2400">Tránh lỗi bảo mật như <strong data-start="2383" data-end="2400">SQL Injection</strong></p>
</li>
<li data-start="2401" data-end="2424">
<p data-start="2403" data-end="2424">Ví dụ (PHP – MySQLi):</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="2426" data-end="2549"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-php"><span><span><span class="hljs-variable">$stmt</span></span><span> = </span><span><span class="hljs-variable">$conn</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">prepare</span></span><span>(</span><span><span class="hljs-string">"SELECT * FROM users WHERE email = ?"</span></span><span>);
</span><span><span class="hljs-variable">$stmt</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">bind_param</span></span><span>(</span><span><span class="hljs-string">"s"</span></span><span>, </span><span><span class="hljs-variable">$email</span></span><span>);
</span><span><span class="hljs-variable">$stmt</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">execute</span></span><span>();
</span></span></code></div></div></pre>
<hr data-start="2551" data-end="2554">
<h3 data-start="2556" data-end="2586">3. <strong data-start="2563" data-end="2586">Migration và Seeder</strong></h3>
<ul data-start="2587" data-end="2682">
<li data-start="2587" data-end="2643">
<p data-start="2589" data-end="2643">Migration: Tạo bảng, cập nhật cấu trúc bảng bằng code.</p>
</li>
<li data-start="2644" data-end="2682">
<p data-start="2646" data-end="2682">Seeder: Tạo dữ liệu mẫu nhanh chóng.</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="2684" data-end="2764"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>php artisan make:migration create_products_table
php artisan db:seed
</span></span></code></div></div></pre>
<hr data-start="2766" data-end="2769">
<h3 data-start="2771" data-end="2797">4. <strong data-start="2778" data-end="2797">Caching dữ liệu</strong></h3>
<ul data-start="2798" data-end="2929">
<li data-start="2798" data-end="2860">
<p data-start="2800" data-end="2860">Dùng Redis/Memcached để cache kết quả truy vấn, giảm tải DB.</p>
</li>
<li data-start="2861" data-end="2929">
<p data-start="2863" data-end="2929">Tăng hiệu suất website (ví dụ: trang sản phẩm hot truy cập nhiều).</p>
</li>
</ul>
<hr data-start="2931" data-end="2934">
<h2 data-start="2936" data-end="2966"> F. Bảo mật cơ sở dữ liệu</h2>
<ol data-start="2968" data-end="3302">
<li data-start="2968" data-end="3080">
<p data-start="2971" data-end="3030"><strong data-start="2971" data-end="3007">Không để lộ thông tin kết nối DB</strong> (host, user, password)</p>
<ul data-start="3034" data-end="3080">
<li data-start="3034" data-end="3080">
<p data-start="3036" data-end="3080">Dùng file <code data-start="3046" data-end="3052">.env</code> để lưu cấu hình môi trường.</p>
</li>
</ul>
</li>
<li data-start="3081" data-end="3178">
<p data-start="3084" data-end="3117"><strong data-start="3084" data-end="3117">Sử dụng chuẩn mã hóa mật khẩu</strong></p>
<ul data-start="3121" data-end="3178">
<li data-start="3121" data-end="3178">
<p data-start="3123" data-end="3178">Ví dụ: <code data-start="3130" data-end="3138">bcrypt</code> hoặc <code data-start="3144" data-end="3152">argon2</code> thay vì lưu mật khẩu gốc.</p>
</li>
</ul>
</li>
<li data-start="3179" data-end="3272">
<p data-start="3182" data-end="3209"><strong data-start="3182" data-end="3209">Giới hạn quyền truy cập</strong></p>
<ul data-start="3213" data-end="3272">
<li data-start="3213" data-end="3272">
<p data-start="3215" data-end="3272">Người dùng database chỉ nên có quyền tối thiểu cần thiết.</p>
</li>
</ul>
</li>
<li data-start="3273" data-end="3302">
<p data-start="3276" data-end="3302"><strong data-start="3276" data-end="3302">Backup dữ liệu định kỳ</strong></p>
</li>
</ol>
<hr data-start="3304" data-end="3307">
<h2 data-start="3309" data-end="3364"> G. Ví dụ thực tế (Web bán hàng - Laravel + MySQL)</h2>
<p data-start="3366" data-end="3384"><strong data-start="3366" data-end="3384">Cấu trúc bảng:</strong></p>
<pre class="overflow-visible!" data-start="3386" data-end="3799"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">CREATE</span></span><span> </span><span><span class="hljs-keyword">TABLE</span></span><span> users (
  id </span><span><span class="hljs-type">INT</span></span><span> AUTO_INCREMENT </span><span><span class="hljs-keyword">PRIMARY</span></span><span> KEY,
  name </span><span><span class="hljs-type">VARCHAR</span></span><span>(</span><span><span class="hljs-number">255</span></span><span>),
  email </span><span><span class="hljs-type">VARCHAR</span></span><span>(</span><span><span class="hljs-number">255</span></span><span>),
  password </span><span><span class="hljs-type">VARCHAR</span></span><span>(</span><span><span class="hljs-number">255</span></span><span>)
);

</span><span><span class="hljs-keyword">CREATE</span></span><span> </span><span><span class="hljs-keyword">TABLE</span></span><span> products (
  id </span><span><span class="hljs-type">INT</span></span><span> AUTO_INCREMENT </span><span><span class="hljs-keyword">PRIMARY</span></span><span> KEY,
  name </span><span><span class="hljs-type">VARCHAR</span></span><span>(</span><span><span class="hljs-number">255</span></span><span>),
  price </span><span><span class="hljs-type">DECIMAL</span></span><span>(</span><span><span class="hljs-number">10</span></span><span>, </span><span><span class="hljs-number">2</span></span><span>),
  description TEXT
);

</span><span><span class="hljs-keyword">CREATE</span></span><span> </span><span><span class="hljs-keyword">TABLE</span></span><span> orders (
  id </span><span><span class="hljs-type">INT</span></span><span> AUTO_INCREMENT </span><span><span class="hljs-keyword">PRIMARY</span></span><span> KEY,
  user_id </span><span><span class="hljs-type">INT</span></span><span>,
  created_at DATETIME,
  </span><span><span class="hljs-keyword">FOREIGN</span></span><span> KEY (user_id) </span><span><span class="hljs-keyword">REFERENCES</span></span><span> users(id)
);
</span></span></code></div></div></pre>
<hr data-start="3801" data-end="3804">
<h2 data-start="3806" data-end="3841">🧾 H. Một số lưu ý trong thực tế</h2>
<ul data-start="3843" data-end="4042">
<li data-start="3843" data-end="3874">
<p data-start="3845" data-end="3874">Luôn backup database định kỳ.</p>
</li>
<li data-start="3875" data-end="3991">
<p data-start="3877" data-end="3925">Theo dõi performance query bằng các công cụ như:</p>
<ul data-start="3928" data-end="3991">
<li data-start="3928" data-end="3953">
<p data-start="3930" data-end="3953"><strong data-start="3930" data-end="3941">EXPLAIN</strong> trong MySQL</p>
</li>
<li data-start="3956" data-end="3991">
<p data-start="3958" data-end="3991"><strong data-start="3958" data-end="3975">Query Monitor</strong> trong WordPress</p>
</li>
</ul>
</li>
<li data-start="3992" data-end="4042">
<p data-start="3994" data-end="4042">Dùng <strong data-start="3999" data-end="4008">index</strong> đúng chỗ để tăng tốc độ truy vấn.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>
# User Story 8: Migration
## Miêu tả
Migration (di chuyển, chuyển đổi) là quá trình chuyển dữ liệu, hệ thống, hoặc nền tảng từ nơi này sang nơi khác — thường với mục tiêu nâng cấp, tối ưu, hoặc thay đổi công nghệ.
## Code
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        // Bảng users (giữ nguyên)
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });

        // Bảng fruits - thông tin các loại trái cây
        Schema::create('fruits', function (Blueprint $table) {
            $table->id();
            $table->string('name');              // Tên trái cây
            $table->string('category');          // Loại: nhiệt đới, ôn đới, hàn đới
            $table->decimal('price', 10, 2);     // Giá tiền
            $table->string('origin')->nullable();// Xuất xứ
            $table->integer('stock')->default(0);// Số lượng tồn kho
            $table->timestamps();
        });

        // Bảng orders - đơn hàng
        Schema::create('orders', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->onDelete('cascade'); // Người mua
            $table->decimal('total_price', 12, 2);                            // Tổng tiền đơn
            $table->string('status')->default('pending');                     // Trạng thái: pending, completed, cancelled
            $table->timestamps();
        });

        // Bảng order_items - chi tiết từng loại trái cây trong đơn hàng
        Schema::create('order_items', function (Blueprint $table) {
            $table->id();
            $table->foreignId('order_id')->constrained()->onDelete('cascade'); // Liên kết đến đơn hàng
            $table->foreignId('fruit_id')->constrained('fruits')->onDelete('cascade'); // Liên kết đến trái cây
            $table->integer('quantity');        // Số lượng mua
            $table->decimal('price', 10, 2);    // Giá tại thời điểm mua
            $table->timestamps();
        });

        // Nếu bạn muốn giữ bảng password_reset_tokens và sessions thì giữ nguyên hoặc xoá
        // Dưới đây là ví dụ giữ lại:
        Schema::create('password_reset_tokens', function (Blueprint $table) {
            $table->string('email')->primary();
            $table->string('token');
            $table->timestamp('created_at')->nullable();
        });

        Schema::create('sessions', function (Blueprint $table) {
            $table->string('id')->primary();
            $table->foreignId('user_id')->nullable()->index();
            $table->string('ip_address', 45)->nullable();
            $table->text('user_agent')->nullable();
            $table->longText('payload');
            $table->integer('last_activity')->index();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('sessions');
        Schema::dropIfExists('password_reset_tokens');
        Schema::dropIfExists('order_items');
        Schema::dropIfExists('orders');
        Schema::dropIfExists('fruits');
        Schema::dropIfExists('users');
    }
};
# User story 9: ORM
## Miêu tả
ORM là một kỹ thuật lập trình cho phép bạn làm việc với cơ sở dữ liệu quan hệ (như MySQL, PostgreSQL, SQL Server…) bằng cách sử dụng các đối tượng trong ngôn ngữ lập trình thay vì phải viết các câu lệnh SQL thủ công.

## Thực hiện
Bước 1: key generate
php artisam key:generate

@chien23010209 ➜ /workspaces/myWebApp/WebBanTraiCay (main) $ php artisan key:generate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Application key set successfully.  
Bước 2: migrate
@chien23010209 ➜ /workspaces/myWebApp/WebBanTraiCay (main) $ php artisan migrate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Nothing to migrate.  

Bước 3: db:seed
Dữ liệu trong databaseseed

@chien23010209 ➜ /workspaces/myWebApp/WebBanTraiCay (main) $ php artisan db:seed
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Seeding database. 
# Review
## Controller
<?php

namespace App\Http\Controllers;

use App\Models\Fruit;
use Illuminate\Http\Request;

class FruitController extends Controller
{
    public function index()
    {
        $fruits = Fruit::all(); // ORM lấy từ DB
        return view('fruits', compact('fruits'));
    }
}

## View
<!DOCTYPE html>
<html>
<head>
    <title>Danh sách trái cây</title>
</head>
<body>
    <h1>Danh sách trái cây (ORM)</h1>

    <table border="1" cellpadding="8">
        <tr>
            <th>ID</th>
            <th>Tên trái cây</th>
            <th>Giá (VNĐ)</th>
        </tr>
        @foreach($fruits as $fruit)
            <tr>
                <td>{{ $fruit->id }}</td>
                <td>{{ $fruit->name }}</td>
                <td>{{ number_format($fruit->price, 0, ',', '.') }}</td>
            </tr>
        @endforeach
    </table>
</body>
</html>

## Route
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\FruitController;

Route::get('/fruits', [FruitController::class, 'index']);

## Screenshot
<img width="944" height="336" alt="image" src="https://github.com/user-attachments/assets/cbc71a4e-906b-4623-b2d0-30957256f45f" />
