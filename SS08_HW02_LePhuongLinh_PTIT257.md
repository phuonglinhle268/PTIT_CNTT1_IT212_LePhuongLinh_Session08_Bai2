# Bài 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Nội dung Prompt gỡ lỗi do thiết kế

### Prompt

> Hãy đóng vai trò là một Java Debugger và Senior Backend Developer có kinh nghiệm làm việc 
với Spring Boot, JDBC và cơ sở dữ liệu quan hệ.
Tôi đang gặp lỗi khi lưu giao dịch vào cơ sở dữ liệu.
>
> ## Mã nguồn gây lỗi
>
> ```java
> import java.sql.Connection;
> import java.sql.PreparedStatement;
>
> public class TransactionRepository {
>     private Connection connection;
>
>     public void saveTransaction(
>             String transactionId,
>             Long userId,
>             double amount) throws Exception {
>
>         String sql =
>                 "INSERT INTO transactions " +
>                 "(id, user_id, amount) " +
>                 "VALUES (?, ?, ?)";
>
>         PreparedStatement ps = connection.prepareStatement(sql);
>         ps.setString(1, transactionId);
>         ps.setLong(2, userId);
>         ps.setDouble(3, amount);
>         ps.executeUpdate();
>     }
> }
> ```
>
> ## Stack Trace thực tế
>
> ```text
> org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
> Referential integrity constraint violation:
>
> "CONSTRAINT_FOREIGN_KEY_USER:
> PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
> REFERENCES PUBLIC.USERS(ID) (99)";
>
> SQL statement:
> INSERT INTO transactions
> (id, user_id, amount)
> VALUES (?, ?, ?)
>
> [23506-214]
>
> at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
> at TransactionRepository.saveTransaction(TransactionRepository.java:13)
> at Main.main(Main.java:10)
> ```
>
> ## Yêu cầu
>
> 1. Giải nghĩa chi tiết Stack Trace.
> 2. Xác định nguyên nhân gốc rễ (Root Cause).
> 3. Chỉ ra chính xác dòng code gây lỗi.
> 4. Giải thích tại sao lỗi Foreign Key xảy ra.
> 5. Refactor lại mã nguồn theo hướng an toàn.
>
> ## Ràng buộc kỹ thuật
>
> Trước khi INSERT vào bảng transactions:
>
> * Kiểm tra userId có tồn tại trong bảng users hay không.
> * Nếu không tồn tại:
>
> ```java
> throw new UserNotFoundException(...)
> ```
>
> * Không để Database ném lỗi Foreign Key.
> * Sử dụng JDBC thuần.
> * Sử dụng try-with-resources.
> * Giữ nguyên chữ ký hàm.
>
> ## Đầu ra mong muốn
>
> 1. Phân tích lỗi.
> 2. Root Cause.
> 3. Mã nguồn UserNotFoundException.
> 4. Mã nguồn TransactionRepository đã sửa hoàn chỉnh.
> 5. Giải thích tại sao phiên bản mới an toàn hơn.

# 2. Minh chứng chạy thực tế (Log Chat)

## User

Hãy phân tích lỗi và sửa mã nguồn theo prompt trên.

## AI

### Phân tích Stack Trace

Lỗi:

```text
JdbcSQLIntegrityConstraintViolationException
```

thuộc nhóm:

```text
Integrity Constraint Violation
```

của cơ sở dữ liệu.

Thông báo quan trọng:

```text
FOREIGN KEY(USER_ID)
REFERENCES USERS(ID)
(99)
```

cho biết:

```text
user_id = 99
```

đang được chèn vào bảng:

```text
transactions
```

nhưng trong bảng:

```text
users
```

không tồn tại:

```text
id = 99
```

### Dòng gây lỗi

```java
ps.executeUpdate();
```

Khi thực hiện:

```sql
INSERT INTO transactions
(id, user_id, amount)
VALUES (?, ?, ?)
```

Database kiểm tra ràng buộc:

```text
Foreign Key
```

và phát hiện:

```text
USER_ID không tồn tại.
```

Do đó H2 Database ném:

```text
JdbcSQLIntegrityConstraintViolationException
```

### Root Cause

Nguyên nhân gốc rễ:

```text
Repository không xác thực userId
trước khi thực hiện INSERT.
```

Luồng hiện tại:

```text
Nhận userId

↓

INSERT trực tiếp

↓

Database kiểm tra Foreign Key

↓

Lỗi
```

Luồng này khiến:

```text
Business Validation
bị đẩy xuống Database.
```

Đây là thiết kế không tốt.

# UserNotFoundException.java

```java
public class UserNotFoundException extends Exception {
    public UserNotFoundException(String message) {
        super(message);
    }

}
```

# TransactionRepository.java (Phiên bản đã sửa)

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount)
            throws Exception {

        if (!userExists(userId)) {
            throw new UserNotFoundException("User not found: " + userId);
        }

        String insertSql =
                "INSERT INTO transactions " +
                "(id, user_id, amount) " +
                "VALUES (?, ?, ?)";

        try (
                PreparedStatement ps = connection.prepareStatement(insertSql)
        ) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }
    private boolean userExists(Long userId) throws Exception {

        String sql =
                "SELECT 1 " +
                "FROM users " +
                "WHERE id = ?";

        try (
                PreparedStatement ps = connection.prepareStatement(sql)
        ) {

            ps.setLong(1, userId);

            try (
                    ResultSet rs = ps.executeQuery()
            ) {
                return rs.next();
            }
        }
    }
}
```

### Vì sao phiên bản mới an toàn hơn?

#### Phiên bản cũ

```text
INSERT trực tiếp

↓

Database phát hiện lỗi

↓

Sập giao dịch
```

Nhược điểm:

* Phụ thuộc Database để validate.
* Thông báo lỗi khó hiểu.
* Khó xử lý nghiệp vụ.

#### Phiên bản mới

```text
Kiểm tra user tồn tại

↓

Có
   ↓
 INSERT

Không
   ↓
 UserNotFoundException
```

Ưu điểm:

* Fail Fast.
* Lỗi nghiệp vụ rõ ràng.
* Không vi phạm Foreign Key.
* Dễ log.
* Dễ unit test.
* Tuân thủ Clean Architecture.

# Kết luận
Lỗi xuất hiện do:

```text
Foreign Key Constraint Violation
```

vì:

```text
userId không tồn tại
trong bảng USERS.
```

Giải pháp đúng là:

```text
Validate userId trước khi INSERT
```

và ném:

```java
UserNotFoundException
```

thay vì để Database phát hiện lỗi ở thời điểm thực thi SQL.

Điều này giúp hệ thống ổn định hơn, dễ bảo trì hơn 
và phù hợp với các dự án Java/Spring Boot trong môi trường doanh nghiệp.