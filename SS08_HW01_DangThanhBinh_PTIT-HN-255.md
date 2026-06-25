# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi đọc dữ liệu JSON từ hệ thống cũ

Khi tích hợp dữ liệu từ hệ thống Core Banking cũ, có thể xuất hiện nhiều trường hợp dữ liệu không hợp lệ:

### 1.1. Lỗi cấu trúc JSON

- Chuỗi JSON bị thiếu dấu ngoặc.
- JSON không đúng cú pháp.
- Giá trị trường bị sai kiểu dữ liệu.

Ví dụ:

```json
[
  {
    "id": "TX001",
    "amount": 1000,
```

### 1.2. Thiếu thông tin bắt buộc

- Thiếu trường `id`.
- `id` rỗng hoặc chỉ chứa khoảng trắng.
- Thiếu `amount`.
- Thiếu `status`.
- Thiếu `transactionDate`.

Ví dụ:

```json
{
  "amount": 1000,
  "status": "SUCCESS"
}
```

### 1.3. Dữ liệu amount không hợp lệ

- amount là số âm.
- amount bằng 0.
- amount là chuỗi ký tự.
- amount chứa ký tự đặc biệt.

Ví dụ:

```json
{
  "amount": -100
}
```

```json
{
  "amount": "abc"
}
```

### 1.4. Dữ liệu status không hợp lệ

Hệ thống chỉ cho phép:

- SUCCESS
- FAILED

Các giá trị khác phải bị loại bỏ:

```json
{
  "status": "PENDING"
}
```

```json
{
  "status": "DONE"
}
```

### 1.5. Dữ liệu ngày giờ không hợp lệ

- Sai định dạng ISO DateTime.
- Ngày không tồn tại.
- Chuỗi rỗng.

Ví dụ:

```json
{
  "transactionDate": "2025-99-99"
}
```

```json
{
  "transactionDate": "abc"
}
```

### 1.6. Yêu cầu xử lý lỗi

- Không được làm sập chương trình.
- Ghi log chi tiết dòng lỗi.
- Bỏ qua bản ghi lỗi.
- Tiếp tục xử lý các bản ghi hợp lệ còn lại.

---

# 2. Prompt tối ưu thiết kế cho AI

## Vai trò

Bạn là Senior Java Developer có kinh nghiệm Spring Boot, Java 17, Jackson ObjectMapper và xử lý dữ liệu tích hợp từ hệ thống ngân hàng.

## Nhiệm vụ

Sinh mã nguồn Java 17 cho lớp TransactionParser dùng để đọc dữ liệu giao dịch từ một chuỗi JSON thô và chuyển đổi thành danh sách TransactionDTO.

## Input

Một chuỗi JSON chứa danh sách giao dịch:

```json
[
  {
    "id": "TX001",
    "amount": 1000,
    "status": "SUCCESS",
    "transactionDate": "2025-06-01T10:30:00"
  }
]
```

Dữ liệu có thể chứa lỗi:

- Thiếu id
- id rỗng
- amount âm
- amount bằng 0
- amount là chuỗi "abc"
- status khác SUCCESS hoặc FAILED
- transactionDate sai định dạng
- JSON lỗi cú pháp

## Output

Trả về:

```java
List<TransactionDTO>
```

Trong đó:

```java
public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
) {}
```

## Ràng buộc kỹ thuật

1. Sử dụng Java 17.
2. Sử dụng Jackson ObjectMapper của Spring Boot.
3. Dùng LocalDateTime.
4. amount phải > 0.
5. status chỉ được:
   - SUCCESS
   - FAILED

6. Nếu dữ liệu không hợp lệ:
   - ghi log lỗi
   - bỏ qua record đó
   - không được throw exception làm dừng toàn bộ tiến trình.

7. Nếu JSON lỗi hoàn toàn thì trả về danh sách rỗng.
8. Code phải clean code, dễ bảo trì.

## Dry-run CoT bắt buộc

Trước khi sinh code:

1. Phân tích yêu cầu.
2. Liệt kê các bước xử lý.
3. Trình bày thuật toán dưới dạng pseudocode.
4. Giải thích các bước validate dữ liệu.
5. Sau đó mới sinh mã Java hoàn chỉnh.

## Định dạng đầu ra AI

1. Requirement Analysis
2. Algorithm Dry Run
3. Java Source Code
4. TransactionDTO Record
5. TransactionParser Class
6. Example Input/Output

---

# 3. Minh chứng chạy thực tế (Mô phỏng phản hồi AI)

## Requirement Analysis

Mục tiêu là đọc chuỗi JSON chứa danh sách giao dịch và chuyển thành List<TransactionDTO>.

Các quy tắc kiểm tra:

- id không được null hoặc rỗng.
- amount phải lớn hơn 0.
- status phải là SUCCESS hoặc FAILED.
- transactionDate phải parse được thành LocalDateTime.
- Bản ghi lỗi bị loại bỏ.
- Hệ thống tiếp tục xử lý các bản ghi khác.

---

## Algorithm Dry Run

### Bước 1

Đọc chuỗi JSON bằng ObjectMapper.

### Bước 2

Chuyển dữ liệu thành JsonNode.

### Bước 3

Duyệt từng phần tử.

### Bước 4

Lấy:

- id
- amount
- status
- transactionDate

### Bước 5

Validate:

```text
Nếu id null hoặc rỗng
    ghi log
    bỏ qua

Nếu amount <= 0
    ghi log
    bỏ qua

Nếu status không thuộc SUCCESS hoặc FAILED
    ghi log
    bỏ qua

Nếu transactionDate parse lỗi
    ghi log
    bỏ qua
```

### Bước 6

Tạo TransactionDTO hợp lệ.

### Bước 7

Thêm vào danh sách kết quả.

### Bước 8

Trả về danh sách.

---

## Pseudocode

```text
parse(jsonString)

result = []

try
    root = objectMapper.readTree(jsonString)

    for each node in root

        validate id

        validate amount

        validate status

        validate transactionDate

        create DTO

        add DTO to result

catch exception
    log error

return result
```

---

## Java Source Code

### TransactionDTO.java

```java
package com.example.parser;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

---

### TransactionParser.java

```java
package com.example.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String json) {

        List<TransactionDTO> result = new ArrayList<>();

        try {

            JsonNode root = objectMapper.readTree(json);

            for (JsonNode node : root) {

                try {

                    String id = node.path("id").asText();

                    if (id == null || id.isBlank()) {
                        System.err.println("Invalid id");
                        continue;
                    }

                    BigDecimal amount;

                    try {
                        amount = new BigDecimal(
                                node.path("amount").asText()
                        );
                    } catch (Exception ex) {
                        System.err.println(
                                "Invalid amount for transaction: " + id
                        );
                        continue;
                    }

                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        System.err.println(
                                "Amount must be > 0 : " + id
                        );
                        continue;
                    }

                    String status =
                            node.path("status").asText();

                    if (!"SUCCESS".equals(status)
                            && !"FAILED".equals(status)) {

                        System.err.println(
                                "Invalid status: " + id
                        );

                        continue;
                    }

                    LocalDateTime localDateTime;

                    try {

                        localDateTime =
                                LocalDateTime.parse(
                                        node.path("transactionDate")
                                                .asText()
                                );

                    } catch (Exception ex) {

                        System.err.println(
                                "Invalid date: " + id
                        );

                        continue;
                    }

                    TransactionDTO dto =
                            new TransactionDTO(
                                    id,
                                    amount,
                                    status,
                                    localDateTime
                            );

                    result.add(dto);

                } catch (Exception ex) {

                    System.err.println(
                            "Record processing failed: "
                                    + ex.getMessage()
                    );
                }
            }

        } catch (Exception ex) {

            System.err.println(
                    "JSON parsing failed: "
                            + ex.getMessage()
            );
        }

        return result;
    }
}
```

---

## Example Input

```json
[
  {
    "id": "TX001",
    "amount": 1000,
    "status": "SUCCESS",
    "transactionDate": "2025-06-01T10:30:00"
  },
  {
    "id": "",
    "amount": 200,
    "status": "SUCCESS",
    "transactionDate": "2025-06-01T10:30:00"
  },
  {
    "id": "TX003",
    "amount": "abc",
    "status": "SUCCESS",
    "transactionDate": "2025-06-01T10:30:00"
  }
]
```

---

## Example Log Output

```text
Invalid id
Invalid amount for transaction: TX003
```

---

## Example Result

```java
[
    TransactionDTO[
        id=TX001,
        amount=1000,
        status=SUCCESS,
        localDateTime=2025-06-01T10:30
    ]
]
```
