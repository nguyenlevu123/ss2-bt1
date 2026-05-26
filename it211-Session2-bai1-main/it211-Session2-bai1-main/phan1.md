Phần 1 - Phân tích logic

Vấn đề không nằm ở việc danh sách products không có dữ liệu.
Danh sách thực tế đã chứa 2 sản phẩm rồi. Cái “kẹt bánh răng” nằm ở dòng này:

return products.toString();
Vì sao đây là lỗi?

products.toString() chỉ gọi phương thức toString() mặc định của Java Collection.

Kết quả trả về sẽ có dạng kiểu như:

[ProductController$Product@1a2b3c, ProductController$Product@4d5e6f]

hoặc nếu override thì cũng chỉ là chuỗi text thông thường:

[{id=HP001, name=Áo thun, price=199.0}]

⚠️ Đây không phải JSON hợp lệ.

Trong khi các ứng dụng frontend/mobile đang mong đợi dữ liệu JSON dạng:

[
{
"id": "HP001",
"name": "Áo thun 'Code is Life'",
"price": 199000
}
]
Nguyên nhân gốc rễ

Bạn đã:

Trả về kiểu String
Tự ép danh sách thành text bằng toString()

Nên nó gửi raw text về client thay vì serialize object sang JSON.

Điều đúng cần làm

Với @RestController, Spring Boot có sẵn thư viện Jackson để:

chuyển Java Object
thành JSON tự động

✨ Chỉ cần trả về trực tiếp:

List<Product>

thay vì String.