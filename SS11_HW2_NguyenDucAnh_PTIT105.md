# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của Prompt thô sơ hiện tại
Prompt cũ: *"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"*

**Các lỗ hổng cụ thể:**
*   **Thiếu Ngữ cảnh (Context) & Vai trò (Role):** AI không biết đoạn code thuộc hệ thống nào (E-commerce), được viết để phục vụ nghiệp vụ gì. AI sẽ giải thích mang tính "dịch code sang lời nói" (ví dụ: "nếu a lớn hơn 0, b bằng 1 thì...") thay vì dùng ngôn ngữ nghiệp vụ.
*   **Thiếu Ánh xạ quy tắc kinh doanh (Business Rules):** Việc thiếu thông tin mapping (`b=1` là Silver, `c` là voucher freeship...) khiến AI chỉ có thể sinh ra comment vô nghĩa tương tự code gốc, hoàn toàn không hỗ trợ việc tìm hiểu nghiệp vụ bị mất của đội ngũ hiện tại.
*   **Thiếu Định dạng & Ràng buộc (Format/Constraints):** Không yêu cầu tạo Javadoc chuẩn hay quy định ngôn ngữ comment (tiếng Anh/tiếng Việt). AI sẽ trả về kết quả rườm rà, format lộn xộn, rất khó để developer trực tiếp tích hợp lại vào codebase dự án mà không phải sửa thủ công.

## 2. Prompt Tối Ưu (Áp dụng đủ 5 thành phần)

```text
Đóng vai một Senior Java Developer. 
Nhiệm vụ: Dịch ngược logic (reverse-engineer) hàm tính toán chiết khấu (hàm cD) đang bị đặt tên biến vô nghĩa (obfuscated) thành mã nguồn dễ đọc, có Javadoc chuẩn xác phục vụ bảo trì. 
Ngữ cảnh: Đây là module tính toán giá trị đơn hàng trong dự án E-commerce. Hiện tại team không có tài liệu và cần comment chuẩn để tránh regression bug.
Ràng buộc (Rules):
1. Đổi tên hàm và biến sang tiếng Anh mang ý nghĩa đúng với nghiệp vụ.
2. Dựa vào các quy tắc nghiệp vụ sau để viết logic/comment: 
   - Tham số thứ nhất (ví dụ a) là tổng tiền đơn hàng.
   - Tham số 'b': b=1 tương ứng với hạng thành viên Silver, b=2 tương ứng với hạng thành viên Gold.
   - Tham số 'c': Là cờ boolean xác định có áp dụng voucher freeship hay không.
3. Sinh Javadoc hoàn chỉnh cho hàm (chứa @param, @return) mô tả rõ nghiệp vụ.
4. Thêm comment inline tại các khối lệnh IF/ELSE để giải thích logic.
Định dạng: Chỉ trả về mã nguồn Java trong duy nhất một block code. Tuyệt đối không thêm bất kỳ văn bản giải thích nào nằm ngoài block code.
```

## 3. Kết quả mô phỏng đoạn mã nguồn do AI sinh ra (đã áp dụng Prompt tối ưu)

Giả định đoạn code gốc (hàm cD) được mô phỏng lại thông qua tư duy của AI khi nhận Prompt tối ưu:

```java
/**
 * Calculates the final total amount of an order after applying membership discounts and freeship vouchers.
 * 
 * This method ensures that the order total is discounted based on the customer's membership tier 
 * and handles the deduction for free shipping. The final amount is guaranteed to be non-negative.
 *
 * @param orderTotal    The original total amount of the order before any deductions.
 * @param memberTier    The membership tier identifier (1 for Silver, 2 for Gold).
 * @param hasFreeship   A boolean flag indicating whether a freeship voucher is applied to the order.
 * @return              The final calculated amount to be paid by the customer.
 */
public double calculateFinalOrderAmount(double orderTotal, int memberTier, boolean hasFreeship) {
    double finalAmount = orderTotal;
    
    // Apply discount percentage based on the customer's membership tier.
    // Tier 1 (Silver): 5% discount (multiply by 0.95)
    // Tier 2 (Gold): 10% discount (multiply by 0.90)
    if (memberTier == 1) {
        finalAmount = orderTotal * 0.95; 
    } else if (memberTier == 2) {
        finalAmount = orderTotal * 0.90;
    }
    
    // Deduct standard shipping fee equivalent if the freeship voucher is applied.
    // Note: Assuming standard shipping discount value is 20 for this logic.
    if (hasFreeship) {
        finalAmount = finalAmount - 20; 
    }
    
    // Safety check: The final payable amount should never drop below 0.
    return finalAmount > 0 ? finalAmount : 0;
}
```
