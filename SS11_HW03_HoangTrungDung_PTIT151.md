# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Vì sao prompt cũ dễ thất bại?

Prompt cũ: Tìm lỗi và sửa code giúp tôi.

- Prompt này dễ thất bại vì:
  * AI không được cung cấp **luật nghiệp vụ**: đơn hàng từ 500.000 VNĐ trở lên mới được freeship.
  * AI chỉ nhìn code theo mặt kỹ thuật, nên có thể nghĩ điều kiện > 500000 là hợp lý.
  * Lỗi nằm ở toán tử logic, không phải lỗi cú pháp.
  * AI có thể tập trung refactor hình thức, ví dụ rút gọn if-else, nhưng bỏ qua lỗi nghiệp vụ.
  * Không có tiêu chí rõ ràng để AI đối chiếu giữa code và yêu cầu thật.

---

## 2. Prompt nâng cao

## Vai trò: Hãy đóng vai trò là Senior Java Developer kiêm Business Analyst.

## Bối cảnh:
Tôi đang kiểm tra tính năng freeship của hệ thống TechShop. Khách hàng phản ánh rằng đơn hàng đúng 500.000 VNĐ vẫn bị tính phí ship.

## Luật nghiệp vụ bắt buộc:
Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên, tức là totalAmount >= 500000, phải được freeship.

Mã nguồn hiện tại:
```
public boolean isFreeShipping(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}

Yêu cầu:
1. Đối chiếu code với luật nghiệp vụ.
2. Chỉ ra lỗi logic nếu có.
3. Giải thích vì sao toán tử hiện tại gây lỗi với đơn hàng đúng 500.000 VNĐ.
4. Refactor hàm theo chuẩn Clean Code.
5. Loại bỏ if-else thừa.
6. Bổ sung kiểm tra null an toàn cho order.
7. Đặt hằng số cho ngưỡng freeship để tránh hardcode.
8. Trả về mã nguồn Java sau khi refactor trong code block.
```

---

## 3. Kết quả Refactor của AI

```
public class ShippingPolicy {

    private static final double FREE_SHIPPING_MIN_AMOUNT = 500_000;

    /**
     * Kiểm tra đơn hàng có đủ điều kiện freeship hay không.
     *
     * Business Rule:
     * Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên sẽ được freeship.
     *
     * @param order đơn hàng cần kiểm tra
     * @return true nếu đơn hàng đủ điều kiện freeship, ngược lại false
     */
    public boolean isFreeShipping(Order order) {
        if (order == null) {
            return false;
        }

        return order.getTotalAmount() >= FREE_SHIPPING_MIN_AMOUNT;
    }
}
```

---

## 4. Giải thích lỗi logic

Code cũ dùng: "order.getTotalAmount() > 500000"

Điều kiện này chỉ đúng khi tổng tiền **lớn hơn** 500.000 VNĐ. Vì vậy đơn hàng đúng bằng 500.000 VNĐ sẽ không được freeship.

Theo luật nghiệp vụ, điều kiện đúng phải là: "order.getTotalAmount() >= 500000"

Tức là đơn hàng **bằng hoặc lớn hơn** 500.000 VNĐ đều được freeship.
