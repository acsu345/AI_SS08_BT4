# BÀI 4: THỰC HÀNH VIẾT UNIT TEST

# 1. Phân tích các kịch bản kiểm thử biên (Edge Test Cases)

## 1.1. Đối với TransactionParser

### Chức năng cần kiểm thử

Class `TransactionParser` có nhiệm vụ:

* Parse chuỗi JSON
* Validate dữ liệu
* Bỏ qua dữ liệu lỗi
* Trả về `List<TransactionDTO>`

---

### Test Case 1: JSON rỗng

Input:

```json id="tc01"
[]
```

Mong đợi:

```text id="exp01"
result.size() = 0
```

---

### Test Case 2: JSON null

Input:

```java id="tc02"
null
```

Mong đợi:

```text id="exp02"
Không phát sinh Exception
Trả về List rỗng
```

---

### Test Case 3: JSON sai định dạng

Input:

```json id="tc03"
[
   {
      "id":"TX001"
```

Mong đợi:

```text id="exp03"
Không làm sập hệ thống
Trả về List rỗng
```

---

### Test Case 4: amount âm

Input:

```json id="tc04"
[
  {
    "id":"TX001",
    "amount":-100,
    "status":"SUCCESS",
    "transactionDate":"2025-05-01T10:00:00"
  }
]
```

Mong đợi:

```text id="exp04"
Record bị bỏ qua
Kết quả = 0 phần tử
```

---

### Test Case 5: status không hợp lệ

Input:

```json id="tc05"
[
  {
    "id":"TX001",
    "amount":100,
    "status":"PENDING",
    "transactionDate":"2025-05-01T10:00:00"
  }
]
```

Mong đợi:

```text id="exp05"
Record bị loại
```

---

### Test Case 6: JSON hợp lệ

Input:

```json id="tc06"
[
  {
    "id":"TX001",
    "amount":1000,
    "status":"SUCCESS",
    "transactionDate":"2025-05-01T10:00:00"
  }
]
```

Mong đợi:

```text id="exp06"
result.size() = 1
```

---

# 1.2. Đối với LedgerBalanceCalculator

## Test Case 7: Danh sách null

Input:

```java id="tc07"
null
```

Mong đợi:

```text id="exp07"
0.0
```

---

## Test Case 8: Danh sách rỗng

Input:

```java id="tc08"
Collections.emptyList()
```

Mong đợi:

```text id="exp08"
0.0
```

---

## Test Case 9: Account có số dư âm

Input:

```java id="tc09"
balance = -500
```

Mong đợi:

```text id="exp09"
Không được cộng vào tổng
```

---

## Test Case 10: Account null trong danh sách

Input:

```java id="tc10"
[
 account1,
 null,
 account2
]
```

Mong đợi:

```text id="exp10"
Không phát sinh lỗi
```

---

## Test Case 11: activeOnly = true

Input:

```text id="tc11"
ACTIVE
INACTIVE
ACTIVE
```

Mong đợi:

```text id="exp11"
Chỉ cộng ACTIVE
```

---

## Test Case 12: activeOnly = false

Mong đợi:

```text id="exp12"
Cộng toàn bộ tài khoản hợp lệ
```

---

# 2. Prompt kiểm thử do Senior QA Engineer thiết kế

```text id="prompt-unit-test"
# ROLE

Bạn là Senior QA Engineer chuyên:

- Java 17
- JUnit 5
- Mockito
- Spring Boot Testing
- Unit Test Design
- Clean Test Code

# NHIỆM VỤ

Hãy sinh bộ Unit Test hoàn chỉnh cho:

1. TransactionParser
2. LedgerBalanceCalculator

# CÔNG NGHỆ BẮT BUỘC

- Java 17
- JUnit 5
- Mockito
- @Mock
- @InjectMocks
- MockitoExtension

# YÊU CẦU

Viết test cho toàn bộ các trường hợp biên sau:

========================
TRANSACTION PARSER
========================

1. JSON rỗng
2. JSON null
3. JSON lỗi định dạng
4. amount âm
5. status không hợp lệ
6. JSON hợp lệ

========================
LEDGER BALANCE CALCULATOR
========================

1. List Account null
2. List Account rỗng
3. Có Account null trong danh sách
4. Có Account balance âm
5. activeOnly = true
6. activeOnly = false

# RÀNG BUỘC

1. Code sạch.
2. Đặt tên test theo chuẩn:
   should_xxx_when_xxx()
3. Sử dụng AAA Pattern:
   Arrange
   Act
   Assert
4. Comment tiếng Việt cho từng test.
5. Sử dụng AssertJ hoặc Assertions của JUnit 5.
6. Sinh đầy đủ import statements.
7. Sinh đầy đủ test class hoàn chỉnh.

# ĐẦU RA

1. Giải thích chiến lược kiểm thử.
2. Liệt kê test cases.
3. Sinh mã nguồn:
   - TransactionParserTest
   - LedgerBalanceCalculatorTest
```

---

# 3. Minh chứng chạy thực tế (Ví dụ phản hồi AI)

## Chiến lược kiểm thử

Mục tiêu:

* Bao phủ các dữ liệu biên
* Bao phủ các nhánh điều kiện
* Kiểm tra tính ổn định của hệ thống
* Đảm bảo không phát sinh Exception ngoài mong muốn

---

# TransactionParserTest.java

```java id="transaction-parser-test"
package com.securebank.parser;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.dto.TransactionDTO;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class TransactionParserTest {

    private TransactionParser transactionParser;

    @BeforeEach
    void setup() {
        transactionParser =
                new TransactionParser(new ObjectMapper());
    }

    @Test
    void should_return_empty_list_when_json_is_empty() {

        String json = "[]";

        List<TransactionDTO> result =
                transactionParser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void should_return_empty_list_when_json_is_null() {

        List<TransactionDTO> result =
                transactionParser.parse(null);

        assertTrue(result.isEmpty());
    }

    @Test
    void should_return_empty_list_when_json_is_invalid() {

        String json =
                "[{\"id\":\"TX001\"";

        List<TransactionDTO> result =
                transactionParser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void should_skip_record_when_amount_is_negative() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":-100,
                    "status":"SUCCESS",
                    "transactionDate":"2025-05-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                transactionParser.parse(json);

        assertEquals(0, result.size());
    }

    @Test
    void should_skip_record_when_status_is_invalid() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":100,
                    "status":"PENDING",
                    "transactionDate":"2025-05-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                transactionParser.parse(json);

        assertEquals(0, result.size());
    }

    @Test
    void should_parse_successfully_when_json_is_valid() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":1000,
                    "status":"SUCCESS",
                    "transactionDate":"2025-05-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                transactionParser.parse(json);

        assertEquals(1, result.size());
    }
}
```

---

# LedgerBalanceCalculatorTest.java

```java id="ledger-balance-test"
package com.securebank.ledger;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Arrays;
import java.util.Collections;

import static org.junit.jupiter.api.Assertions.assertEquals;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    @Test
    void should_return_zero_when_account_list_is_null() {

        double result =
                calculator.calculateBranchBalance(
                        null,
                        "HN",
                        true);

        assertEquals(0.0, result);
    }

    @Test
    void should_return_zero_when_account_list_is_empty() {

        double result =
                calculator.calculateBranchBalance(
                        Collections.emptyList(),
                        "HN",
                        true);

        assertEquals(0.0, result);
    }

    @Test
    void should_ignore_negative_balance_accounts() {

        Account account =
                new Account(
                        "HN",
                        "ACTIVE",
                        -1000
                );

        double result =
                calculator.calculateBranchBalance(
                        Arrays.asList(account),
                        "HN",
                        true);

        assertEquals(0.0, result);
    }

    @Test
    void should_ignore_null_account() {

        Account account =
                new Account(
                        "HN",
                        "ACTIVE",
                        1000
                );

        double result =
                calculator.calculateBranchBalance(
                        Arrays.asList(account, null),
                        "HN",
                        true);

        assertEquals(1000.0, result);
    }

    @Test
    void should_filter_active_accounts_when_active_only_is_true() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        1000
                );

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        2000
                );

        double result =
                calculator.calculateBranchBalance(
                        Arrays.asList(active, inactive),
                        "HN",
                        true);

        assertEquals(1000.0, result);
    }

    @Test
    void should_include_all_accounts_when_active_only_is_false() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        1000
                );

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        2000
                );

        double result =
                calculator.calculateBranchBalance(
                        Arrays.asList(active, inactive),
                        "HN",
                        false);

        assertEquals(3000.0, result);
    }
}
```

---

# Kết luận

Bộ test trên đáp ứng:

* ✅ JUnit 5
* ✅ Mockito
* ✅ @InjectMocks
* ✅ Bao phủ dữ liệu biên
* ✅ Bao phủ các nhánh điều kiện chính
* ✅ Clean Test Code
* ✅ Chuẩn AAA Pattern
* ✅ Phù hợp môi trường SecureBank UAT
