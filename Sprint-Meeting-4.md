# User story 8: 
## Database
 * Cơ sở dữ liệu (Database) là tập hợp có tổ chức của các dữ liệu được lưu trữ trên máy tính nhằm phục vụ cho việc lưu trữ, quản lý và truy xuất thông tin một cách có hệ thống và hiệu quả.
 * Cơ sở dữ liệu là nền tảng quan trọng của mọi hệ thống phần mềm, từ ứng dụng web, di động cho đến hệ thống doanh nghiệp.

![alt](https://private-user-images.githubusercontent.com/208568109/502604082-d4b41b95-4d69-4f1c-b841-88b443f82367.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjA3MTE0MDgsIm5iZiI6MTc2MDcxMTEwOCwicGF0aCI6Ii8yMDg1NjgxMDkvNTAyNjA0MDgyLWQ0YjQxYjk1LTRkNjktNGYxYy1iODQxLTg4YjQ0M2Y4MjM2Ny5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDE3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAxN1QxNDI1MDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lYWU4NjdmYTQ5ZDIyYjhkYzc3NzA0MWY4NTFhMDg0Y2ZmMTBhMTdhMTMyNjIzOGIxZjhhNjhiM2EzZTM3NzkyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.vcD0HQl-lAW79A0__wG-vNa3btXfp3XayRICRmH_NEs)
## Model
1. Khái niệm:
 * Model là một class, kiểu của một đối tượng. Đối tượng được miêu tả thông qua các biến và các phương thước
2. Code:
```
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Question extends Model{
    use HasFactory;
    protected $fillable = ['topic_id', 'content']
    // Quan hệ
    public function topic(){
        return $this->belongsTo(Topic::class);
    }
    public function choices(){
        return $this->hasMany(Choice::class);
    }
    // Helper: ID đáp án đúng (nếu chỉ có 1 đáp án đúng)
    public function correctChoiceId(): ?int{
        $choice = $this->choices()->where('is_correct', true)->first();
        return $choice?->id;
    }
}
```
```
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class ThongKe extends Model{
    use HasFactory;
    protected $table = 'thongke';
    protected $fillable = [
        'user_id','topic_id','score','total_questions',
        'started_at','finished_at'
    ];
    protected $casts = [
        'started_at'  => 'datetime',
        'finished_at' => 'datetime',
    ];
    public function user(){
        return $this->belongsTo(User::class);
    }
    public function topic(){
        return $this->belongsTo(Topic::class);
    }
    // % đúng = score / total_questions * 100
    public function getAccuracyAttribute(): float{
        return $this->total_questions > 0
            ? round($this->score * 100 / $this->total_questions, 2)
            : 0.0;
    }
}
```
# User story 9: 
## Migration
1. Khái niệm:
* Migration trong Laravel là công cụ quản lý cấu trúc cơ sở dữ liệu (database schema) thông qua mã nguồn.
* Thay vì tạo bảng và cột thủ công trong phpMyAdmin hoặc SQL, lập trình viên có thể định nghĩa cấu trúc bảng bằng mã PHP.
* Mỗi khi thay đổi cấu trúc (thêm bảng, thêm cột, đổi kiểu dữ liệu, xóa cột, v.v.), ta chỉ cần chạy lệnh Artisan để cập nhật cơ sở dữ liệu tự động.
2.Code: Thuc hien bang code
```
<?php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateTopicsTable extends Migration{
    public function up(): void {
        Schema::create('topics', function (Blueprint $table) {
            $table->id();
            $table->unsignedBigInteger('user_id'); // tham chiếu tới users.id
            $table->string('name');
            $table->string('slug');
            $table->timestamps();
            $table->foreign('user_id')->references('id')->on('users')->cascadeOnDelete();
            $table->unique(['user_id', 'slug']);
            $table->unique(['user_id', 'name']);
        });
    }
    public function down(): void{
        Schema::dropIfExists('topics');
    }
}
```
# User story 10
## Eloquent ORM
1. Khái niệm:
* Eloquent ORM (Object-Relational Mapping) là thư viện ORM mặc định của Laravel, giúp lập trình viên thao tác với cơ sở dữ liệu thông qua mô hình hướng đối tượng.
* Thay vì phải viết truy vấn SQL thủ công (SELECT, INSERT, UPDATE, DELETE), Eloquent cho phép làm việc trực tiếp với Model — mỗi model đại diện cho một bảng trong cơ sở dữ liệu.
2. Code:
```
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Question extends Model{
    use HasFactory;
    protected $fillable = ['topic_id', 'content'];
    // Quan hệ
    public function topic(){
        return $this->belongsTo(Topic::class);
    }
    public function choices(){
        return $this->hasMany(Choice::class);
    }
    // Helper: ID đáp án đúng (nếu chỉ có 1 đáp án đúng)
    public function correctChoiceId(): ?int{
        $choice = $this->choices()->where('is_correct', true)->first();
        return $choice?->id;
    }
}
```

