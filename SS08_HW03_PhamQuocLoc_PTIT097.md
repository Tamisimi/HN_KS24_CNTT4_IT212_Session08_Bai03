# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã nguồn ban đầu tuy hoạt động được nhưng vi phạm nhiều nguyên tắc Clean Code và tiêu chuẩn phát triển phần mềm doanh nghiệp.

### 1.1. Tên biến không rõ nghĩa

Các tên biến:

```java
double total
Account a
List<Account> list
String branch
boolean activeOnly
```

và đặc biệt:

```java
calc(...)
```

không mô tả đầy đủ mục đích sử dụng.

Ví dụ:

```java
a
list
calc
```

làm giảm khả năng đọc hiểu mã nguồn.

---

### 1.2. Quá nhiều if-else lồng nhau

Đoạn code có nhiều tầng điều kiện:

```java
if (list != null) {
    for (...) {
        if (a != null) {
            if (...) {
                if (...) {
                    if (...) {
                        ...
                    }
                }
            }
        }
    }
}
```

Đây là hiện tượng:

```text
Arrow Code
```

làm tăng độ phức tạp nhận thức (Cognitive Complexity).

---

### 1.3. Hardcode giá trị trạng thái

```java
a.getStatus().equals("ACTIVE")
```

Giá trị:

```text
ACTIVE
```

được hardcode trực tiếp trong mã nguồn.

Nên sử dụng:

```java
enum AccountStatus
```

hoặc constant.

---

### 1.4. Không có Logging

Khi xử lý hàng nghìn tài khoản ngân hàng:

```java
total += a.getBalance();
```

không có bất kỳ log nào ghi nhận:

* số lượng tài khoản được xử lý
* tổng tiền tính được
* lỗi dữ liệu phát sinh

gây khó khăn khi vận hành Production.

---

### 1.5. Chưa tận dụng Java 17

Code đang sử dụng vòng lặp truyền thống:

```java
for (...)
```

thay vì:

```java
Stream API
```

giúp mã ngắn gọn và dễ bảo trì hơn.

---

## 2. Chuỗi Prompt Cải tiến đầu ra (Refinement Chain)

### Vòng 1 – Robustness & Clean Code

```text
Hãy đóng vai trò là Senior Java Developer.

Refactor class LedgerBalanceCalculator theo các yêu cầu:

1. Loại bỏ toàn bộ if-else lồng nhau sâu bằng kỹ thuật Guard Clauses hoặc Return Early.

2. Đổi tên:
   - calc -> calculateBranchBalance
   - list -> accounts
   - a -> account

3. Giữ nguyên nghiệp vụ hiện tại.

4. Không sử dụng Stream API ở bước này.

5. Giải thích ngắn gọn các thay đổi Clean Code đã áp dụng.
```

---

### Vòng 2 – Maintainability & OOP

```text
Tiếp tục cải tiến kết quả ở vòng trước.

Yêu cầu:

1. Chuyển logic xử lý sang Java 17 Stream API.

2. Mã nguồn phải ngắn gọn và dễ đọc hơn.

3. Nếu class chạy trong Spring Boot:
   - thêm @Service
   - thêm @Transactional(readOnly = true)

4. Giữ nguyên hành vi nghiệp vụ.

5. Giải thích lợi ích của Stream API so với vòng lặp truyền thống.
```

---

### Vòng 3 – Logging & Context Tuning

```text
Tiếp tục cải tiến kết quả ở vòng trước.

Yêu cầu:

1. Tích hợp Lombok:
   - @Slf4j
   - @RequiredArgsConstructor nếu cần

2. Log ở cấp INFO:
   - số lượng tài khoản được duyệt
   - tên chi nhánh
   - tổng số dư được tính

3. Nếu phát hiện account null thì bỏ qua.

4. Trình bày mã nguồn Java hoàn chỉnh cuối cùng theo chuẩn Production-ready.
```

---

# 3. Minh chứng chạy thực tế

## Phản hồi cuối cùng của AI

### Phân tích cải tiến

```text
Đã loại bỏ toàn bộ cấu trúc if lồng nhau bằng Stream API.

Đổi tên phương thức và biến theo chuẩn Clean Code.

Tích hợp Spring Boot @Transactional(readOnly = true).

Tích hợp Lombok @Slf4j.

Bổ sung log theo dõi quá trình tính toán số dư.
```

---

## Mã nguồn Java hoàn chỉnh sau tối ưu

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    public double calculateBranchBalance(
            List<Account> accounts,
            String branchName,
            boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {

            log.info(
                    "No accounts found for branch={}",
                    branchName);

            return 0;
        }

        long processedAccounts =
                accounts.stream()
                        .filter(Objects::nonNull)
                        .count();

        double totalBalance =
                accounts.stream()
                        .filter(Objects::nonNull)
                        .filter(account ->
                                branchName.equals(
                                        account.getBranch()))
                        .filter(account ->
                                account.getBalance() > 0)
                        .filter(account ->
                                !activeOnly
                                        || ACTIVE_STATUS.equals(
                                        account.getStatus()))
                        .mapToDouble(
                                Account::getBalance)
                        .sum();

        log.info(
                "Processed {} accounts for branch {}. Total balance={}",
                processedAccounts,
                branchName,
                totalBalance);

        return totalBalance;
    }
}
```

---

# Kết luận

Sau ba vòng Refinement Process, lớp LedgerBalanceCalculator đã được nâng cấp theo tiêu chuẩn doanh nghiệp:

* Loại bỏ hoàn toàn cấu trúc if-else lồng nhau sâu.
* Đổi tên biến và phương thức rõ nghĩa theo chuẩn Clean Code.
* Tận dụng Java 17 Stream API để tăng khả năng đọc hiểu và bảo trì.
* Tích hợp Spring Boot với @Transactional(readOnly = true).
* Bổ sung Lombok @Slf4j và log.info để hỗ trợ giám sát vận hành Production.
* Giữ nguyên logic nghiệp vụ ban đầu nhưng cải thiện đáng kể chất lượng mã nguồn.
