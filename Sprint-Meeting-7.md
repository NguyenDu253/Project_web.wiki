# User Story 14 — Phát triển RESTful API trong Laravel
## Mục tiêu ngắn gọn:
* Cung cấp API chuẩn REST (index, show, store, update, destroy) theo phiên bản (/api/v1).
* Trả về JSON nhất quán, dùng HTTP status đúng.
* Bảo mật bằng authentication (Sanctum/Passport), CSRF không áp dụng cho token API.
* Validation bằng FormRequest, transform bằng API Resource, rate limiting, test bằng HTTP assertions.
## Best practices (tóm tắt)
* Route versioning: /api/v1/...
* Dùng Route::apiResource cho CRUD.
* Các đầu vào validate bằng FormRequest.
* Dùng Http Resource (App\Http\Resources) để chuẩn hoá response.
* Bảo vệ route bằng auth:sanctum hoặc auth:api.
* Trả lỗi chuẩn: { "message": "...", "errors": {...} } + mã lỗi HTTP.
* Thử nghiệm bằng php artisan test với HTTP assertions.
## Ví dụ cấu hình route (versioned + auth middleware):
```
<?php
// ...existing code...
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\Api\V1\QuestionController;

Route::prefix('v1')->group(function () {
    // public
    Route::get('questions', [QuestionController::class, 'index']);
    Route::get('questions/{question}', [QuestionController::class, 'show']);

    // protected (token-based, e.g. sanctum)
    Route::middleware('auth:sanctum')->group(function () {
        Route::post('questions', [QuestionController::class, 'store']);
        Route::put('questions/{question}', [QuestionController::class, 'update']);
        Route::delete('questions/{question}', [QuestionController::class, 'destroy']);
    });
});
```
## Ví dụ Controller API (sử dụng FormRequest + Resource):
```
<?php
// ...existing code...
<?php

namespace App\Http\Controllers\Api\V1;

use App\Http\Controllers\Controller;
use App\Models\Question;
use App\Http\Requests\StoreQuestionRequest;
use App\Http\Resources\QuestionResource;
use Illuminate\Http\JsonResponse;

class QuestionController extends Controller{
    public function index(){
        return QuestionResource::collection(Question::with('choices')->paginate(15));
    }
    public function show(Question $question){
        return new QuestionResource($question->load('choices'));
    }
    public function store(StoreQuestionRequest $request): JsonResponse{
        $q = Question::create($request->validated());
        return (new QuestionResource($q))->response()->setStatusCode(201);
    }
    public function update(StoreQuestionRequest $request, Question $question): JsonResponse{
        $question->update($request->validated());
        return (new QuestionResource($question))->response();
    }
    public function destroy(Question $question): JsonResponse{
        $question->delete();
        return response()->json(null, 204);
    }
}
```
## Ví dụ FormRequest (validation):
```
<?php
// ...existing code...
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreQuestionRequest extends FormRequest{
    public function authorize(): bool
        return true; // thay bằng authorization logic nếu cần
    }
    public function rules(): array{
        return [
            'topic_id' => 'required|integer|exists:topics,id',
            'content'  => 'required|string|max:2000',
        ];
    }
}
```
# User Story 15: API Controller
## Miêu tả
**RESTful API là kiến trúc giúp hệ thống giao tiếp với nhau thông qua giao thức HTTP, sử dụng các phương thức như GET, POST, PUT, PATCH, DELETE để thao tác dữ liệu (CRUD).**
**Mỗi tài nguyên (resource) như user, product, order... được đại diện bởi một URL duy nhất (endpoint).**
* GET /api/products → lấy danh sách sản phẩm
* POST /api/products → thêm sản phẩm mới
* GET /api/products/1 → xem chi tiết sản phẩm có id=1
* PUT /api/products/1 → cập nhật toàn bộ sản phẩm
* DELETE /api/products/1 → xóa sản phẩm
## Code
### Api của Topics
```
public function index()
    {
        $topics = \App\Models\Topic::all();
        return response()->json($topics);
    }
```
### Api của Questions
```
public function index(){
        $questions = Question::with('choices')->get();
        return response()->json($questions);
    }
    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request){
        $data = $request->validate([
            'topic_id' => ['required','integer','exists:topics,id'],
            'content'  => ['required','string','max:1000'],
            'choices'  => ['nullable','array'],
            'choices.*.content' => ['required_with:choices','string','max:1000'],
            'choices.*.is_correct' => ['nullable','boolean'],
        ]);
        $question = Question::create([
            'topic_id' => $data['topic_id'],
            'content'  => $data['content'],
        ]);
        if (!empty($data['choices'])) {
            foreach ($data['choices'] as $choiceData) {
                $question->choices()->create([
                    'content' => $choiceData['content'],
                    'is_correct' => (bool)($choiceData['is_correct'] ?? false),
                ]);
            }
        }

        return response()->json($question->load('choices'), 201);
    }

    /**
     * Display the specified resource.
     */
    public function show(string $id){
        $question = Question::with('choices')->find($id);
        if (!$question) {
            return response()->json(['error' => 'Question not found'], 404);
        }
        return response()->json($question);
    }
```
### Api của Choices
```
public function index(){
        $choices = Choice::all();
        return response()->json($choices);
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request){
        $data = $request->validate([
            'question_id' => ['required','integer','exists:questions,id'],
            'content' => ['required','string','max:1000'],
            'is_correct' => ['nullable','boolean'],
        ]);

        $choice = Choice::create([
            'question_id' => $data['question_id'],
            'content' => $data['content'],
            'is_correct' => (bool)($data['is_correct'] ?? false),
        ]);

        return response()->json($choice, 201);
    }
    /**
     * Display the specified resource.
     */
    public function show(string $id){
        $choice = Choice::find($id);
        if (!$choice) {
            return response()->json(['error' => 'Choice not found'], 404);
        }
        return response()->json($choice);
    }
```