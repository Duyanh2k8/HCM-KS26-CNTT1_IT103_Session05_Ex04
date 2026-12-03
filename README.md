# So sánh hai cấu trúc Auto Layout của thẻ xuất kho vật tư
[XEM BÀI LÀM Ở ĐÂY](https://www.figma.com/design/n46mfYp5v8VGAA0zWuB77j/Untitled?node-id=0-1&t=CXW52eSyl1EFiUzJ-1)

### Ảnh bước 2
<img width="1280" height="673" alt="image" src="https://github.com/user-attachments/assets/e31d0ba9-e936-4286-b032-1002ace7f6eb" />

|Tiêu chí|	Cấu trúc A|	Cấu trúc B|
|---|---|---|
|Số tầng Auto Layout (từ thẻ xuống tới chữ "Thiếu 1 kit")|2 thẻ|3 thẻ|
|Ở 343px, mất mấy phần tử?|2 phần tử	|0 phần tử, tất cả đều hiện	|
|Tên dài: đọc đủ hay bị cắt?|Bị cắt, chỉ hiển thị một dòng	|Đọc đủ, xuống 2 dòng	|
|H của thẻ ở 343px với tên dài	|(không cần)|196 px	|

- Tôi chọn `Cấu trúc B` cho màn hình điện thoại để điều dưỡng kho thấy tình trạng thiếu kit và nút “Xuất kho”.
- Ở cột B, ô “Ở 343 px, mất mấy phần tử?” ghi 0, nghĩa là tất cả phần tử vẫn hiển thị trên màn hình hẹp.

Khung 09:00 xuất kho được bệnh nhân cần 3 kit, trong khi kho vẫn còn 4 kit vì khung 08:00 bị khóa và không trừ kho. Sau khi xuất kho còn 1 kit (4 - 3 = 1)
