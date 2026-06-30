## **1\. Giải thích lý do thất bại của Prompt cũ**

* Prompt cũ chỉ viết: *"Tìm lỗi và sửa code giúp tôi"* → quá chung chung, không cung cấp **ngữ cảnh nghiệp vụ**.  
* AI thường chỉ nhìn vào cú pháp hoặc tối ưu hóa code (ví dụ rút gọn if-else thành toán tử 3 ngôi), mà bỏ qua **luật nghiệp vụ** cần đối chiếu.  
* Vì không biết quy tắc *“\>= 500.000 VNĐ mới được freeship”*, AI không thể phát hiện lỗi toán tử logic (`>` thay vì `>=`).  
* Kết quả: AI sửa code theo hướng kỹ thuật, nhưng **không giải quyết đúng vấn đề nghiệp vụ**.

## **2\. Prompt nâng cao đã thiết kế**

Mã

Đóng vai Senior Java Developer.  

Nhiệm vụ: Phân tích và refactor hàm kiểm tra điều kiện freeship.  

Ngữ cảnh: Hệ thống E-commerce TechShop. Luật nghiệp vụ:  

\- Đơn hàng từ 500.000 VNĐ trở lên (\>=) mới được freeship.


Yêu cầu:  

\- Đối chiếu code hiện tại với luật nghiệp vụ để tìm lỗi logic.  

\- Chỉ ra lỗi toán tử (đang dùng \> thay vì \>=).  

\- Refactor toàn bộ hàm theo chuẩn Clean Code, loại bỏ if-else thừa.  

\- Output: Chỉ trả về mã nguồn Java trong code block, có Javadoc và comment ngắn gọn.


## **3\. Kết quả chạy thử (ví dụ AI sinh ra)**

/\*\*

 \* Determines whether an order is eligible for free shipping.

 \*

 \* \<p\>Business rule:

 \* An order qualifies for free shipping when its total value is

 \* greater than or equal to 500,000 VNĐ.

 \*

 \* \<p\>Refactor notes:

 \* \<ul\>

 \*     \<li\>Fixed the logic bug: replaced {@code \>} with {@code \>=}.\</li\>

 \*     \<li\>Removed unnecessary {@code if-else} by returning the boolean expression directly.\</li\>

 \* \</ul\>

 \*

 \* @param orderAmount total order value in VNĐ

 \* @return {@code true} if the order is eligible for free shipping; otherwise {@code false}

 \* @throws IllegalArgumentException if {@code orderAmount} is negative

 \*/

public static boolean isEligibleForFreeShipping(double orderAmount) {

    // Reject invalid order amounts.

    if (orderAmount \< 0\) {

        throw new IllegalArgumentException("Order amount must not be negative.");

    }

    // Business rule:

    // Orders from 500,000 VNĐ (inclusive) qualify for free shipping.

    return orderAmount \>= 500\_000;

}

