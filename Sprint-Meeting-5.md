# User Story 11
## CRUD
* Người dùng có thể tạo, xem, chỉnh sửa và xóa dữ liệu (như người dùng, chủ đề, câu hỏi, v.v.) trong hệ thống học tập.
* Laravel hỗ trợ toàn bộ các thao tác này thông qua Controller, Model, và Blade Template.
## Create
* Sử dụng CSRF Token (@csrf) để phòng chống tấn công Cross-Site Request Forgery.
* Áp dụng Validation để kiểm tra dữ liệu trước khi thêm vào cơ sở dữ liệu.
```
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreQuestionRequest extends FormRequest{
    public function authorize(): bool{
        return true; // thay đổi theo logic quyền nếu cần
    }
    public function rules(): array{
        return [
            'topic_id' => ['required', 'integer', 'exists:topics,id'],
            'content'  => ['required', 'string', 'max:2000'],
        ];
    }
    public function messages(): array{
        return [
            'topic_id.required' => 'Chọn chủ đề.',
            'topic_id.exists'   => 'Chủ đề không tồn tại.',
            'content.required'  => 'Nội dung câu hỏi không được để trống.',
        ];
    }
}
```
## Read
* Dữ liệu được lấy bằng phương thức all() hoặc paginate() của Eloquent.
* Ví dụ: xem danh sách người dùng, chủ đề, câu hỏi, v.v.
```
public function index()
    {
        $topics = Topic::where('user_id', auth()->id())
            ->latest()->get();

        return view('topics.index', compact('topics'));
    }
```
## Update
* Khi người dùng muốn chỉnh sửa thông tin, Laravel yêu cầu CSRF token để đảm bảo an toàn.
* Kết hợp validation để kiểm tra dữ liệu hợp lệ trước khi lưu.
```
<?php
// Controller (sử dụng FormRequest UpdateQuestionRequest)
public function update(UpdateQuestionRequest $request, Question $question)
{
    $data = $request->validated();
    $question->update($data);
    return redirect()->route('questions.show', $question)->with('success','Cập nhật thành công.');
}
```
## Delete
* Laravel yêu cầu xác nhận @csrf và dùng phương thức DELETE.
```
<?php
public function destroy(Question $question)
{
    $question->delete();
    return redirect()->route('questions.index')->with('success','Đã xóa.');
}
```
# User Story 12
## Authentication
* Dự án sử dụng xác thực (authentication) để quản lý việc đăng nhập và đăng xuất của người dùng.
* Demo
```
<?php
Route::middleware('auth')->group(function () {
    Route::resource('questions', QuestionController::class);
});
```
## Sesion
* Sau khi người dùng đăng nhập thành công, hệ thống sử dụng session để lưu trạng thái đăng nhập.
* Session giúp bảo vệ thông tin người dùng, ngăn chặn truy cập trái phép vào các chức năng quan trọng.
## User Validation
### Frontend validation:
* Kiểm tra dữ liệu đầu vào trên giao diện, ví dụ:
* Trường email phải đúng định dạng.
* Các trường không được để trống.
* Hiển thị thông báo nếu dữ liệu chưa hợp lệ.
```
<input type="email" name="email" required>
<input type="text" name="name" required maxlength="255">
```
### Backend validation:
* Kiểm tra dữ liệu ở phía server, ví dụ:
* Email hoặc username đã tồn tại trong hệ thống thì không cho phép đăng ký mới.
* Sử dụng hàm validate của Laravel để kiểm tra và trả về lỗi nếu có.
```
<?php
class StoreUserRequest extends FormRequest{
    public function rules(): array{
        return [
            'name'     => 'required|string|max:255',
            'email'    => 'required|email|unique:users,email',
            'password' => 'required|string|min:8|confirmed',
        ];
    }
}
```