1. Đáp án lựa chọn

Chọn phương án B.

2. Phân tích vì sao phương án B là tối ưu

Phương án B đáp ứng đầy đủ các nguyên tắc đặt prompt cho bài toán kiểm thử logic.

a. Xác định rõ vai trò (Role)

Prompt yêu cầu AI đóng vai:

Senior QA Engineer

Điều này giúp AI tập trung vào tư duy kiểm thử thay vì chỉ viết code.

b. Mô tả rõ nhiệm vụ (Task)

Prompt yêu cầu:

viết JUnit 5
sử dụng Assertions
viết Parameterized Test

AI sẽ không tự ý sinh JUnit 4 hoặc framework khác.

c. Chỉ rõ công nghệ cần sử dụng

Prompt quy định cụ thể:

JUnit 5
@ParameterizedTest
@ValueSource

=> AI biết chính xác phải dùng annotation nào.

d. Bao phủ đầy đủ Edge Cases

Prompt yêu cầu kiểm thử các trường hợp:

null
chuỗi rỗng
chứa khoảng trắng
7 ký tự
21 ký tự
thiếu chữ hoa
thiếu chữ thường
thiếu số
thiếu ký tự đặc biệt

Đây là những trường hợp biên quan trọng giúp tăng độ bao phủ kiểm thử (test coverage).

e. Quy định đầu ra

Prompt yêu cầu:

mã nguồn Java hoàn chỉnh
có giải thích bằng tiếng Việt

=> AI tạo kết quả dễ sử dụng và dễ hiểu.

Đánh giá theo kỹ năng đặt Prompt kiểm thử logic
Tiêu chí	Phương án B
Vai trò rõ ràng	✅
Công nghệ cụ thể	✅
Bao phủ Edge Case	✅
Parameterized Test	✅
Đầu ra rõ ràng	✅
Giảm suy đoán của AI	✅

=> Đây là prompt đầy đủ và tối ưu nhất.

3. Vì sao loại phương án A

Prompt A:

"Hãy viết unit test cho class PasswordValidator của tôi, test các trường hợp mật khẩu hợp lệ và không hợp lệ."

Nhược điểm

❌ Không nói dùng JUnit phiên bản nào.

❌ Không yêu cầu Parameterized Test.

❌ Không yêu cầu Edge Cases.

❌ Không nhắc Assertions.

❌ Không nói phải kiểm thử:

null
rỗng
khoảng trắng
giới hạn 8–20 ký tự

AI có thể chỉ viết vài test đơn giản và bỏ sót nhiều trường hợp.

4. Vì sao loại phương án C

Prompt C:

"Hãy viết lại hàm PasswordValidator sử dụng regex ngắn hơn để tôi không phải viết unit test."

Nhược điểm

Sai hoàn toàn mục tiêu của đề bài.

Đề yêu cầu:

viết Unit Test

Prompt C lại yêu cầu:

sửa code.

Ngoài ra:

Không tạo test case.
Không kiểm thử logic.
Không kiểm tra các trường hợp biên.
Không đánh giá được tính đúng đắn của chương trình.
5. Kết luận
   Prompt	Đánh giá
   A	Thiếu nhiều ràng buộc, AI dễ sinh test chưa đầy đủ
   B	✅ Đầy đủ yêu cầu kiểm thử, công nghệ, Edge Cases và Parameterized Test
   C	Sai mục tiêu bài toán

=> Chọn phương án B.

6. Mã nguồn JUnit 5 Test Class
   import org.junit.jupiter.api.Test;
   import org.junit.jupiter.params.ParameterizedTest;
   import org.junit.jupiter.params.provider.NullAndEmptySource;
   import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

public class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc@1234",
            "Password@1",
            "Java#2025",
            "Strong$Pass9"
    })
    void shouldAcceptValidPasswords(String password) {
        assertTrue(validator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    void shouldRejectNullOrEmptyPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc 123@",
            "Pass word1@"
    })
    void shouldRejectPasswordsContainingSpaces(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Ab1@abc"
    })
    void shouldRejectTooShortPassword(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefghijklmnopqr1@XY"
    })
    void shouldRejectTooLongPassword(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "password1@"
    })
    void shouldRejectMissingUppercase(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD1@"
    })
    void shouldRejectMissingLowercase(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@"
    })
    void shouldRejectMissingDigit(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password123"
    })
    void shouldRejectMissingSpecialCharacter(String password) {
        assertFalse(validator.isValid(password));
    }

    @Test
    void shouldAcceptPasswordWithMinimumLength() {
        assertTrue(validator.isValid("Ab1@defg"));
    }

    @Test
    void shouldAcceptPasswordWithMaximumLength() {
        assertTrue(validator.isValid("Abcd1234@Efgh5678XY"));
    }
}
Giải thích
Sử dụng JUnit 5 với @ParameterizedTest để kiểm thử nhiều dữ liệu đầu vào trong cùng một phương thức.
Dùng @NullAndEmptySource để bao phủ trường hợp null và chuỗi rỗng.
Dùng @ValueSource để kiểm thử các nhóm dữ liệu hợp lệ và không hợp lệ.
Bao phủ đầy đủ các trường hợp biên: độ dài tối thiểu (8 ký tự), tối đa (20 ký tự), quá ngắn (7 ký tự), quá dài (21 ký tự), chứa khoảng trắng, thiếu chữ hoa, thiếu chữ thường, thiếu chữ số và thiếu ký tự đặc biệt.