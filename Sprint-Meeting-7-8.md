# User Story 13: Restful API Request GET 
Mô tả Lý thuyết
Người dùng hoặc hệ thống client gửi yêu cầu GET đến máy chủ để lấy dữ liệu hiện có (ví dụ: danh sách trái cây, người dùng, sản phẩm…). API GET không làm thay đổi dữ liệu trên máy chủ mà chỉ đọc và trả về dữ liệu ở định dạng JSON. Kết quả trả về phụ thuộc vào endpoint – có thể là một danh sách hoặc một đối tượng cụ thể.

Code Code (Laravel / PHP)
routes/api.php
<img width="765" height="91" alt="image" src="https://github.com/user-attachments/assets/bca23fbd-3254-480e-9ab7-1a8d84e9d806" />
app/Http/Controllers/FruitController.php
<img width="671" height="448" alt="image" src="https://github.com/user-attachments/assets/68b9e3e6-57ca-4415-95dd-1dc4281d551d" />

app/Models/Fruit.php


<img width="689" height="258" alt="image" src="https://github.com/user-attachments/assets/e618c1c8-8c1c-4655-a916-4af73251f00c" />
Demo (Trái cây) - Ảnh chụp màn hình mô tả
<img width="714" height="619" alt="image" src="https://github.com/user-attachments/assets/ce250194-1c5f-4a51-87c4-aedb55ef9e5d" />
### User Story 14: Restful API Request POST (Tạo mới dữ liệu) 
Mô tả Lý thuyết
Người dùng hoặc hệ thống client gửi yêu cầu POST đến máy chủ để tạo mới dữ liệu (ví dụ: thêm trái cây mới, đăng ký tài khoản…). Yêu cầu này thường đi kèm body chứa dữ liệu đầu vào (JSON/form-data). Sau khi xử lý thành công, API trả về đối tượng vừa được tạo cùng mã trạng thái 201 (Created) hoặc thông báo lỗi nếu dữ liệu không hợp lệ.

Code (Laravel / PHP)
routes/api.php
PHP

use App\Http\Controllers\FruitController;

Route::post('/fruits', [FruitController::class, 'store']); // Đổi từ /books sang /fruits
// Route::get('/fruits', [FruitController::class, 'index']); // (Đã có ở trên)
app/Http/Controllers/FruitController.php (Thêm phần store)
PHP

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Fruit; // Đổi từ Book sang Fruit
use Illuminate\Support\Facades\Validator;

class FruitController extends Controller
{
    // ... phần index đã có ở User Story 13

    /**
     * Tạo trái cây mới
     */
    public function store(Request $request)
    {
        // 1. Validate dữ liệu
        $validator = Validator::make($request->all(), [
            'fruitName' => 'required|string|max:255',
            'fruitCode' => 'required|string|max:50|unique:fruits,fruitCode', // Mã trái cây duy nhất
            'fruitPrice' => 'required|numeric|min:0' // Giá trái cây
        ]);

        if ($validator->fails()) {
            return response()->json([
                'success' => false,
                'errors' => $validator->errors()
            ], 400); // 400 Bad Request cho lỗi validation
        }

        // 2. Tạo bản ghi
        $fruit = Fruit::create([
            'fruitName' => $request->fruitName,
            'fruitCode' => $request->fruitCode,
            'fruitPrice' => $request->fruitPrice
        ]);

        // 3. Trả về thông tin đã tạo
        return response()->json([
            'success' => true,
            'data' => $fruit
        ], 201); // 201 Created cho tạo mới thành công
    }
}
Demo (Trái cây) 
<img width="719" height="595" alt="image" src="https://github.com/user-attachments/assets/22c96686-be6a-4a9c-a28e-3b6c5a6418f7" />
# User story 15 Hoan thien Laravel project

