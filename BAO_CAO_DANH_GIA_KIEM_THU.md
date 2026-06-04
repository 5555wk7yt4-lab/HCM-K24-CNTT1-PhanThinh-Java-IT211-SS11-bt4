# BÁO CÁO ĐÁNH GIÁ CHẤT LƯỢNG KIỂM THỬ - DỰ ÁN QUẢN LÝ ĐƠN HÀNG
**Người thực hiện:** Trưởng nhóm QA - Rikkei Academy

## PHẦN 1: PHÂN TÍCH LOGIC

### 1. Tại sao Line Coverage 90% vẫn tiềm ẩn nhiều Bug logic?
Chỉ số **Line Coverage** cao đôi khi tạo ra một "cảm giác an toàn giả tạo". Lý do là:
*   **Bỏ sót các nhánh ẩn:** Line Coverage chỉ ghi nhận dòng code đã chạy, nhưng không quan tâm đến việc các điều kiện `if` có được kiểm tra ở cả hai trạng thái `true` và `false` hay không.
*   **Dữ liệu đầu vào đơn điệu:** Một dòng mã có thể chạy đúng với dữ liệu này nhưng gây lỗi (Exception) với dữ liệu khác (ví dụ: chia cho 0, null pointer).
*   **Logic nghiệp vụ (Business Logic) bị trống:** Code có thể chạy hết các dòng nhưng không thực hiện đúng yêu cầu nghiệp vụ do sai sót trong biểu thức điều kiện.

### 2. Phân biệt Line Coverage và Branch Coverage
| Đặc điểm | Line Coverage | Branch Coverage |
| :--- | :--- | :--- |
| **Định nghĩa** | Tỷ lệ dòng mã được thực thi ít nhất một lần. | Tỷ lệ các nhánh quyết định (đúng/sai) được thực thi. |
| **Mục tiêu** | Đảm bảo không có code "chết" (không bao giờ chạy). | Đảm bảo mọi con đường logic đều được kiểm tra. |
| **Độ tin cậy** | Thấp hơn trong việc tìm lỗi logic phức tạp. | Cao hơn, giúp bao phủ các kịch bản thực tế. |

### 3. Tầm quan trọng của Branch Coverage
Theo dõi Branch Coverage giúp QA phát hiện các "lỗ hổng" trong luồng xử lý. Đặc biệt với hệ thống Quản lý Đơn hàng, nơi có nhiều trạng thái (Chờ duyệt, Đã thanh toán, Hủy, Hoàn tiền), việc kiểm thử thiếu các nhánh `else` hoặc các điều kiện kết hợp (AND/OR) là nguyên nhân chính dẫn đến lỗi nghiêm trọng ở môi trường staging.

---

## PHẦN 2: VÍ DỤ MINH HỌA

### Ví dụ 1: Câu lệnh điều kiện đơn (Java)
```java
public void validateDiscount(Order order) {
    if (order.getCouponCode().equals("SUMMER20")) {
        order.applyDiscount(0.2);
    }
    // Thiếu xử lý nếu coupon không hợp lệ hoặc hết hạn
    saveOrder(order);
}
```
*   **Vấn đề với Line Coverage:** Nếu ta test với coupon "SUMMER20", Line Coverage đạt **100%**. Tuy nhiên, nếu khách hàng nhập coupon sai, hệ thống sẽ xử lý thế nào? Có báo lỗi không? Nhánh `false` của `if` chưa được kiểm thử.
*   **Cách Branch Coverage giải quyết:** Yêu cầu 1 test case coupon đúng và 1 test case coupon sai/null để đảm bảo cả hai tình huống đều hoạt động ổn định.

### Ví dụ 2: Logic thanh toán phức tạp (JavaScript)
```javascript
function canShip(order) {
    if (order.isPaid || order.paymentMethod === 'COD') {
        return true;
    }
    return false;
}
```
*   **Vấn đề với Line Coverage:** Một test case với `order.isPaid = true` sẽ phủ được dòng `return true`. Một test case khác trả về `false` sẽ phủ hết các dòng còn lại. Line Coverage đạt **100%**.
*   **Điểm thiếu sót:** Nhánh `order.paymentMethod === 'COD'` khi `isPaid = false` chưa được kiểm tra độc lập. Nếu logic của `COD` có lỗi, Line Coverage thông thường sẽ bỏ sót.
*   **Cách Branch Coverage giải quyết:** Bắt buộc phải có các test case:
    1. `isPaid = true`
    2. `isPaid = false` AND `paymentMethod = 'COD'`
    3. `isPaid = false` AND `paymentMethod != 'COD'`

---

## KẾT LUẬN & ĐỀ XUẤT
Dự án cần chuyển dịch trọng tâm từ việc chỉ theo dõi **Line Coverage** sang giám sát chặt chẽ **Branch Coverage** (mục tiêu tối thiểu 80-85%). Đồng thời, cần bổ sung các Unit Test cho các trường hợp biên và các khối `try-catch` để giảm thiểu lỗi tại môi trường staging.
