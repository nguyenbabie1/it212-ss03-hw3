## **Phân tích lý do thất bại của prompt thô**

Prompt:

"Code này có chạy được không?"

thất bại vì quá ngắn gọn và không cung cấp đủ thông tin để AI thực hiện việc kiểm thử chuyên sâu.

### **Thiếu Role (Vai trò)**

* Không yêu cầu AI đóng vai QA Engineer hoặc Tester.  
* AI thường phản hồi dưới góc nhìn lập trình viên, chủ yếu kiểm tra cú pháp.  
* Kết quả là AI chỉ xem code có biên dịch được hay không.

### **Thiếu Goal (Mục tiêu)**

* Không nói rõ cần tìm lỗi logic.  
* Không yêu cầu phân tích trường hợp biên (edge cases).  
* AI chỉ trả lời ở mức "có chạy được".

### **Thiếu Context (Bối cảnh)**

* Không cung cấp bối cảnh rằng đây là bài kiểm thử chất lượng mã nguồn.  
* Không yêu cầu đánh giá độ ổn định khi dữ liệu đầu vào bất thường.

### **Thiếu Constraint (Ràng buộc)**

* Không bắt buộc AI kiểm tra:  
  * numbers \== null  
  * numbers.isEmpty()  
  * chia cho 0  
  * ngoại lệ có thể phát sinh

### **Thiếu Format (Định dạng)**

* Không yêu cầu:  
  * liệt kê lỗi  
  * đề xuất cách sửa  
  * sinh code hoàn chỉnh  
  * sinh test case

\=\> AI dễ đưa ra câu trả lời chung chung như:

"Code đúng cú pháp và có thể chạy được."

trong khi vẫn tồn tại lỗi logic nghiêm trọng.

---

## **Prompt tối ưu mới**

Hãy đóng vai một Chuyên gia Kiểm thử phần mềm (QA Engineer/Tester) có nhiều năm kinh nghiệm trong việc phát hiện lỗi logic và lỗi biên của ứng dụng Java.

Nhiệm vụ của bạn là phân tích đoạn mã Java dưới đây.

Mục tiêu:

1. Xác định tất cả lỗi logic, lỗi runtime và các trường hợp biên có thể làm chương trình thất bại.  
2. Giải thích nguyên nhân gây lỗi.  
3. Đề xuất hướng sửa phù hợp theo Java best practice.  
4. Sinh lại phiên bản mã nguồn đã sửa hoàn chỉnh.  
5. Sinh mã nguồn JUnit 5 test case để kiểm thử tất cả các trường hợp biên.

Bối cảnh:

* Dự án sử dụng Java 17\.  
* Hàm dùng để tính giá trị trung bình của danh sách số nguyên.  
* Chương trình phải hoạt động ổn định với mọi đầu vào hợp lệ và không hợp lệ.

Ràng buộc:

* Phải kiểm tra trường hợp numbers \== null.  
* Phải kiểm tra trường hợp danh sách rỗng.  
* Không được để xảy ra NullPointerException.  
* Không được để xảy ra phép chia cho 0\.  
* Sử dụng IllegalArgumentException khi dữ liệu đầu vào không hợp lệ.  
* JUnit test phải bao phủ:  
  * Danh sách bình thường.  
  * Danh sách có một phần tử.  
  * Danh sách rỗng.  
  * Danh sách null.

Định dạng đầu ra:

1. Danh sách lỗi tìm thấy.  
2. Phiên bản mã nguồn Java đã sửa.  
3. Bộ JUnit 5 test case hoàn chỉnh.

Mã nguồn cần phân tích:

public class AverageCalculator {

public static double calculateAverage(List\<Integer\> numbers) {

    int sum \= 0;

    for (int num : numbers) {

        sum \+= num;

    }

    return (double) sum / numbers.size();

}

}

---

## **Code Java đã sửa**

import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List\<Integer\> numbers) {

        if (numbers \== null) {

            throw new IllegalArgumentException(

                "Danh sách numbers không được null"

            );

        }

        if (numbers.isEmpty()) {

            throw new IllegalArgumentException(

                "Danh sách numbers không được rỗng"

            );

        }

        int sum \= 0;

        for (int num : numbers) {

            sum \+= num;

        }

        return (double) sum / numbers.size();

    }

}

---

## **JUnit 5 Test Case**

import org.junit.jupiter.api.Test;

import java.util.Arrays;

import java.util.Collections;

import static org.junit.jupiter.api.Assertions.\*;

class AverageCalculatorTest {

    @Test

    void testCalculateAverage\_NormalList() {

        double result \=

                AverageCalculator.calculateAverage(

                        Arrays.asList(10, 20, 30\)

                );

        assertEquals(20.0, result);

    }

    @Test

    void testCalculateAverage\_SingleElement() {

        double result \=

                AverageCalculator.calculateAverage(

                        Collections.singletonList(50)

                );

        assertEquals(50.0, result);

    }

    @Test

    void testCalculateAverage\_EmptyList() {

        IllegalArgumentException exception \=

                assertThrows(

                        IllegalArgumentException.class,

                        () \-\> AverageCalculator.calculateAverage(

                                Collections.emptyList()

                        )

                );

        assertEquals(

                "Danh sách numbers không được rỗng",

                exception.getMessage()

        );

    }

    @Test

    void testCalculateAverage\_NullList() {

        IllegalArgumentException exception \=

                assertThrows(

                        IllegalArgumentException.class,

                        () \-\> AverageCalculator.calculateAverage(null)

                );

        assertEquals(

                "Danh sách numbers không được null",

                exception.getMessage()

        );

    }

}

### **Các lỗi mà QA cần phát hiện trong code gốc**

* `numbers == null` → gây `NullPointerException` tại vòng lặp `for`.  
* `numbers.isEmpty()` → mẫu số bằng 0 khi tính trung bình.  
* Không có kiểm tra dữ liệu đầu vào.  
* Không có test case cho các trường hợp biên.  
* Độ tin cậy của hàm thấp khi triển khai trong môi trường thực tế.

