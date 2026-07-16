# BÀI 3: Thực hành Refactor Clean Code – Refinement Process

## 1. Phân tích các lỗi vi phạm Clean Code

Đoạn mã ban đầu tồn tại nhiều vấn đề nghiêm trọng về khả năng bảo trì, đọc hiểu và mở rộng.

### 1.1. Tên biến và phương thức không rõ nghĩa

```java
public double calc(List<Account> list, String branch, boolean activeOnly)
```

Các tên:

* `calc`
* `list`
* `a`
* `total`

không thể hiện rõ ý nghĩa nghiệp vụ.

---

### 1.2. Cấu trúc if-else lồng nhau quá sâu

```java
if (list != null) {
    for (Account a : list) {
        if (a != null) {
            if (a.getBranch().equals(branch)) {
                if (activeOnly) {
                    if (a.getStatus().equals("ACTIVE")) {
                        if (a.getBalance() > 0) {
```

Nhược điểm:

* Khó đọc.
* Khó debug.
* Khó bảo trì.
* Dễ phát sinh lỗi.

---

### 1.3. Không áp dụng Guard Clauses

Code liên tục đi sâu vào các nhánh điều kiện thay vì loại bỏ sớm các trường hợp không hợp lệ.

---

### 1.4. Không có Logging

Không ghi nhận:

* Số lượng tài khoản được xử lý.
* Tổng số dư.
* Các lỗi phát sinh.

---

### 1.5. Chưa tận dụng Java hiện đại

Đoạn mã vẫn sử dụng vòng lặp truyền thống trong khi Java 17 hỗ trợ:

* Stream API
* filter()
* mapToDouble()
* sum()

---

### 1.6. Chưa sẵn sàng cho môi trường Spring Boot

Thiếu:

```java
@Transactional(readOnly = true)
```

đối với nghiệp vụ chỉ đọc dữ liệu.

---

# 2. Vòng 1 – Robustness & Clean Code

```text
Hãy đóng vai trò là Senior Java Developer.

Refactor đoạn code theo các yêu cầu:

1. Đổi tên phương thức và biến theo chuẩn Clean Code.
2. Loại bỏ các if-else lồng nhau.
3. Áp dụng Guard Clauses hoặc Return Early.
4. Giữ nguyên nghiệp vụ.
5. Tăng khả năng đọc và bảo trì mã nguồn.
```

---

# 3. Vòng 2 – Maintainability & OOP

```text
Tiếp tục tối ưu mã nguồn.

Yêu cầu:

1. Sử dụng Java 17 Stream API.
2. Sử dụng filter(), mapToDouble() và sum().
3. Viết code ngắn gọn hơn.
4. Nếu chạy trong Spring Boot, bổ sung:

@Transactional(readOnly = true)

5. Không thay đổi kết quả tính toán.
```

---

# 4. Vòng 3 – Logging & Context Tuning

```text
Tiếp tục tối ưu theo chuẩn Production.

Yêu cầu:

1. Tích hợp Lombok.
2. Sử dụng @Slf4j.
3. Ghi log.info:
   - Số lượng tài khoản được xử lý.
   - Tổng số dư tính được.
4. Ghi log khi bắt đầu xử lý.
5. Sinh mã Java hoàn chỉnh cuối cùng.
```

---

# 5. Minh chứng phản hồi AI (Lượt cuối)

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    public double calculateBranchBalance(
            List<Account> accounts,
            String branchName,
            boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {
            log.info("Account list is empty.");
            return 0;
        }

        log.info(
                "Starting balance calculation for branch: {}",
                branchName);

        long processedAccounts =
                accounts.stream()
                        .filter(Objects::nonNull)
                        .filter(account ->
                                branchName.equals(
                                        account.getBranch()))
                        .filter(account ->
                                account.getBalance() > 0)
                        .filter(account ->
                                !activeOnly ||
                                "ACTIVE".equals(
                                        account.getStatus()))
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
                                !activeOnly ||
                                "ACTIVE".equals(
                                        account.getStatus()))
                        .mapToDouble(
                                Account::getBalance)
                        .sum();

        log.info(
                "Processed accounts: {}",
                processedAccounts);

        log.info(
                "Total balance: {}",
                totalBalance);

        return totalBalance;
    }
}
```

---

# 6. Kết quả sau Refactor

| Tiêu chí         | Trước | Sau     |
| ---------------- | ----- | ------- |
| Tên biến         | Kém   | Rõ ràng |
| If lồng nhau     | Nhiều | Không   |
| Guard Clauses    | Không | Có      |
| Stream API       | Không | Có      |
| Logging          | Không | Có      |
| Spring Ready     | Không | Có      |
| Bảo trì          | Khó   | Dễ      |
| Production-ready | Không | Có      |

---

