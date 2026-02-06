# HƯỚNG DẪN SỬ DỤNG ỨNG DỤNG PHÂN LOẠI ẢNH

## Bước 1: Chuyển đổi file .h5 sang TensorFlow.js

File .h5 từ Google Colab cần được chuyển đổi sang format TensorFlow.js để có thể chạy trên web.

### Cách 1: Sử dụng Python (Khuyên dùng)

1. Cài đặt tensorflowjs:
```bash
pip install tensorflowjs
```

2. Chuyển đổi model:
```bash
```

Lệnh này sẽ tạo thư mục `user_classifier/` chứa:
- model.json
- group1-shard1of1.bin (hoặc nhiều file .bin)

### Cách 2: Trên Google Colab

Thêm code sau vào cuối notebook Colab của bạn:

```python
# Cài đặt tensorflowjs
!pip install tensorflowjs

# Chuyển đổi model
!tensorflowjs_converter --input_format=keras user_classifier.h5 user_classifier/

# Download về máy
from google.colab import files
!zip -r user_classifier.zip user_classifier/
files.download('user_classifier.zip')
```

## Bước 2: Cấu trúc thư mục

Tạo cấu trúc thư mục như sau:

```
project/
│
├── image_classifier.html
│
└── user_classifier/
    ├── model.json
    └── group1-shard1of1.bin
```

## Bước 3: Chạy ứng dụng

### Quan trọng: PHẢI chạy qua Local Server

Không thể mở trực tiếp file HTML do CORS policy. Sử dụng một trong các cách sau:

### Cách 1: Sử dụng Python
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Truy cập: http://localhost:8000/image_classifier.html

### Cách 2: Sử dụng Live Server trong VS Code

1. Cài extension "Live Server" trong VS Code
2. Clic phải vào file `image_classifier.html`
3. Chọn "Open with Live Server"

### Cách 3: Sử dụng Node.js
```bash
npx http-server
```

## Bước 4: Điều chỉnh code (nếu cần)

### Nếu model của bạn có input size khác 224x224:

Tìm dòng này trong HTML:
```javascript
.resizeNearestNeighbor([224, 224]) // Thay đổi size nếu model của bạn khác
```

Thay 224 bằng size mà bạn đã train (ví dụ: 128, 256, v.v.)

### Nếu model output khác (ví dụ: 2 nodes output thay vì 1):

Thay đổi phần prediction:
```javascript
// Nếu model có 2 output nodes (softmax)
const isHuman = score[1] > score[0];
const confidenceValue = (Math.max(score[0], score[1]) * 100).toFixed(2);
```

### Nếu model cần preprocessing khác:

Điều chỉnh phần này:
```javascript
const tensorImg = tf.browser.fromPixels(img)
    .resizeNearestNeighbor([224, 224])
    .toFloat()
    .div(255.0) // Normalize về [0, 1]
    // Thêm các bước preprocessing khác nếu cần
    // Ví dụ: .sub(mean).div(std) cho standardization
    .expandDims(0);
```

## Kiểm tra lỗi thường gặp

### Lỗi: "Failed to fetch"
- Nguyên nhân: Không chạy qua local server
- Giải pháp: Sử dụng một trong các cách chạy server ở Bước 3

### Lỗi: "Model not found"
- Nguyên nhân: Đường dẫn đến model.json không đúng
- Giải pháp: Kiểm tra cấu trúc thư mục và đường dẫn

### Lỗi: "Shape mismatch"
- Nguyên nhân: Input size không khớp với model
- Giải pháp: Điều chỉnh size trong resizeNearestNeighbor()

### Model dự đoán sai
- Kiểm tra preprocessing: đảm bảo giống với khi train
- Kiểm tra output format của model
- Test với ảnh đã biết kết quả để verify

## Tối ưu hóa

### Giảm kích thước model:
```bash
tensorflowjs_converter --input_format=keras --quantization_bytes 2 user_classifier.h5 user_classifier/
```

### Tăng tốc độ:
- Sử dụng WebGL backend (đã tích hợp sẵn)
- Cache model sau lần load đầu tiên

## Liên hệ & Debug

Nếu gặp lỗi, kiểm tra Console (F12 trong browser) để xem thông báo lỗi chi tiết.
