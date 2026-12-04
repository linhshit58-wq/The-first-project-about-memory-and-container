# mini-stl

Tự cài đặt lại một số thành phần cơ bản của thư viện chuẩn C++ để hiểu
cách chúng hoạt động bên trong.

## Nội dung

| Thành phần | File | Mô tả |
|---|---|---|
| `UniquePtr<T>` | `unique_ptr.h` | Smart pointer sở hữu duy nhất, hỗ trợ move |
| `Vector<T>` | `vector.h` | Mảng động, rule of five, placement new |
| `Stack<T, Container>` | `stack.h` | Adapter ngăn xếp, đổi được container nền |

## Kiến thức áp dụng

- RAII và quản lý bộ nhớ thủ công
- Move semantics, perfect forwarding
- Placement new và hủy đối tượng thủ công
- Template, template tham số mặc định

## Build và test

(hướng dẫn cmake như ở trên)
