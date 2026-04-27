### Phần 1 - Phân tích logic

Trong Spring Data JPA, mặc định các phương thức khai báo bằng `@Query` sẽ được engine (như Hibernate) hiểu và thực thi dưới dạng lệnh truy vấn đọc dữ liệu (SELECT).

Khi bạn viết một câu lệnh DML (Data Manipulation Language) làm thay đổi dữ liệu như `UPDATE` hay `DELETE` thông qua `@Query`, bạn bắt buộc phải đánh dấu nó để framework thay đổi cách thực thi (gọi `executeUpdate()` thay vì `executeQuery()`). Nếu thiếu cờ đánh dấu này, lệnh update sẽ bị bỏ qua hoặc văng lỗi ở runtime (như `InvalidDataAccessApiUsageException`), dẫn đến việc dữ liệu trong CSDL không hề thay đổi dù ứng dụng có thể không báo lỗi văng ra màn hình.

Hai Annotation bắt buộc bị thiếu là:
1. **`@Modifying`**: Chỉ thị cho Spring Data JPA biết đây là lệnh cập nhật dữ liệu.
2. **`@Transactional`**: Đảm bảo thao tác cập nhật được bọc trong một transaction và có thể commit xuống Database.
### Phần 2 - Thực thi & Bẫy dữ liệu

**Đề xuất xử lý bẫy dữ liệu (Edge cases):**

1. **Trường hợp `orderId` là số âm:** Không nên để dữ liệu rác xuống tận Database. Hãy chặn ngay từ tầng Controller bằng annotation `@Positive` của Jakarta Validation, hoặc kiểm tra và ném `IllegalArgumentException` ngay đầu tầng Service.
2. **Trường hợp đơn hàng đã `DELIVERED`:** Bổ sung điều kiện vào câu lệnh JPQL để Database tự động từ chối cập nhật. Đổi kiểu trả về của hàm từ `void` sang `int` (trả về số dòng bị ảnh hưởng). Ở tầng Service, nếu kết quả trả về là `0`, ta ném ra lỗi để báo lại cho Admin.


```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {

    // 1. Bổ sung @Modifying để báo Spring Data JPA đây là lệnh thay đổi dữ liệu
    // 2. Bổ sung @Transactional để mở giao dịch (transaction) cho tác vụ UPDATE
    @Transactional
    @Modifying
    // 3. Xử lý bẫy dữ liệu: Bổ sung điều kiện "AND o.status != 'DELIVERED'" để chặn hủy đơn đã giao
    @Query("UPDATE Order o SET o.status = 'CANCELLED' WHERE o.id = :orderId AND o.status != 'DELIVERED'")
    int cancelFraudulentOrder(@Param("orderId") Long orderId); 
    // Đổi kiểu trả về thành int (số dòng bị tác động) để tầng Service dễ dàng kiểm tra logic
}