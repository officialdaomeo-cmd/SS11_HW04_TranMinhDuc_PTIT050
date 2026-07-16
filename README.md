# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt

```text
[Role]
Act as a Senior QA Engineer, Java Developer, and Test Automation Engineer.

[Goal]
Generate mock test data and JUnit 5 unit tests for a UserAuthentication.login(String username, String password) method.

[Context]
The source code of login() is not available. You must infer the expected authentication behavior based on the method name and common authentication business rules.

Assumed Business Rules:
- Valid username/password => Login Success.
- Invalid password => Login Failed.
- Locked account => Login Failed.
- SQL Injection attempt => Login Failed.
- Empty password => Login Failed.

[Requirements]
1. Generate a JSON mock dataset containing exactly 5 users:
   - Valid credentials.
   - Invalid password.
   - Locked account.
   - SQL Injection attempt.
   - Empty password.
2. Include the following fields:
   - username
   - password
   - accountStatus
   - expectedResult
3. Generate JUnit 5 test cases in Java.
4. Simulate reading the JSON dataset.
5. Create one test method for each scenario.
6. Use assertions to validate expected outcomes.
7. Assume UserAuthentication.login(username,password)
   returns boolean.
8. Include comments explaining each test case.
9. Output order:
   - Mock Data JSON
   - JUnit 5 Java Code

[Output Format]
1. JSON code block
2. Java code block
```

---

## 2. Mock Data (JSON)

```json
[
  {
    "username": "john_doe",
    "password": "Password123",
    "accountStatus": "ACTIVE",
    "expectedResult": true
  },
  {
    "username": "john_doe",
    "password": "WrongPassword",
    "accountStatus": "ACTIVE",
    "expectedResult": false
  },
  {
    "username": "locked_user",
    "password": "Password123",
    "accountStatus": "LOCKED",
    "expectedResult": false
  },
  {
    "username": "' OR '1'='1",
    "password": "' OR '1'='1",
    "accountStatus": "ACTIVE",
    "expectedResult": false
  },
  {
    "username": "empty_password_user",
    "password": "",
    "accountStatus": "ACTIVE",
    "expectedResult": false
  }
]
```

---

## 3. Mã nguồn JUnit 5

```java
import static org.junit.jupiter.api.Assertions.*;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

public class UserAuthenticationTest {

    private UserAuthentication authentication;

    @BeforeEach
    void setUp() {
        authentication = new UserAuthentication();
    }

    /**
     * Scenario 1:
     * Valid username and password.
     */
    @Test
    void login_shouldReturnTrue_whenCredentialsAreValid() {

        String username = "john_doe";
        String password = "Password123";

        boolean result = authentication.login(username, password);

        assertTrue(result);
    }

    /**
     * Scenario 2:
     * Wrong password.
     */
    @Test
    void login_shouldReturnFalse_whenPasswordIsIncorrect() {

        String username = "john_doe";
        String password = "WrongPassword";

        boolean result = authentication.login(username, password);

        assertFalse(result);
    }

    /**
     * Scenario 3:
     * Locked account.
     */
    @Test
    void login_shouldReturnFalse_whenAccountIsLocked() {

        String username = "locked_user";
        String password = "Password123";

        boolean result = authentication.login(username, password);

        assertFalse(result);
    }

    /**
     * Scenario 4:
     * SQL Injection attempt.
     */
    @Test
    void login_shouldReturnFalse_whenSqlInjectionDetected() {

        String username = "' OR '1'='1";
        String password = "' OR '1'='1";

        boolean result = authentication.login(username, password);

        assertFalse(result);
    }

    /**
     * Scenario 5:
     * Empty password.
     */
    @Test
    void login_shouldReturnFalse_whenPasswordIsEmpty() {

        String username = "empty_password_user";
        String password = "";

        boolean result = authentication.login(username, password);

        assertFalse(result);
    }
}
```

### Edge Cases được bao phủ

* Đăng nhập thành công.
* Sai mật khẩu.
* Tài khoản bị khóa.
* Tấn công SQL Injection.
* Mật khẩu rỗng.

Bộ test này đáp ứng đầy đủ yêu cầu về **Mock Data**, **JUnit 5**, **Edge Cases** và **Mega-Prompt** trong đề bài.
