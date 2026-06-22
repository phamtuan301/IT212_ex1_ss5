Phương án B
1. Vì sao chọn Phương án B?

Phương án B là lựa chọn tối ưu nhất vì áp dụng đúng kỹ thuật Chain-of-Thought (CoT) và chứa đầy đủ các thành phần quan trọng của một prompt chất lượng cao.

Phân tích theo cấu trúc 5 thành phần của Prompt
Thành phần	Có trong B?	Phân tích
Role (Vai trò)	✅	"Java Developer chuyên nghiệp kiêm chuyên gia tài chính" giúp AI sử dụng đúng kiến thức lập trình và nghiệp vụ thuế.
Task (Nhiệm vụ)	✅	Yêu cầu rõ ràng: viết class Java tính thuế TNCN lũy tiến.
Context (Ngữ cảnh)	✅	Cung cấp đầy đủ các bậc thuế và các khoản giảm trừ.
Constraints (Ràng buộc)	✅	Java 17, BigDecimal, tránh sai số tiền tệ.
Output Format (Định dạng đầu ra)	✅	Yêu cầu phân tích từng bước → dry-run → sinh code cuối cùng.
2. Vì sao B phù hợp với kỹ thuật Chain-of-Thought (CoT)?
   Bắt AI suy luận từng bước

Prompt yêu cầu:

Bước 1

Phân tích:

Thu nhập tính thuế
= Tổng thu nhập
- Giảm trừ bản thân
- Giảm trừ người phụ thuộc
- Bảo hiểm bắt buộc

AI phải hiểu đúng bài toán trước khi code.

Bước 2

Liệt kê công thức cho từng bậc:

Ví dụ:

Bậc 1:
Tax = Income × 5%

Bậc 2:
Tax = 5M × 5%
+ (Income - 5M) × 10%

Điều này giúp tránh lỗi:

cộng thiếu bậc
tính toàn bộ thu nhập theo 1 mức thuế
sai ranh giới bậc thuế
Bước 3

Dry-run thủ công:

Thu nhập = 30M
Người phụ thuộc = 1
Không bảo hiểm

AI phải tự kiểm chứng kết quả.

Đây là bước cực kỳ quan trọng vì:

Nếu dry-run sai ⇒ thuật toán đang sai.

Bước 4

Sau khi logic đã được xác nhận mới sinh code.

Quy trình:

Hiểu bài toán
↓
Phân tích
↓
Kiểm thử bằng tay
↓
Sinh code

Đây chính là bản chất của Chain-of-Thought Prompting.

3. Tại sao A không tối ưu?
   Prompt A
   Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất.
   Nhược điểm 1: Không có CoT

AI nhảy thẳng vào code.

Không có:

phân tích
kiểm tra công thức
dry-run

=> dễ sinh code sai.

Nhược điểm 2: "Tối ưu nhất" mơ hồ

AI không biết:

tối ưu tốc độ?
tối ưu bộ nhớ?
tối ưu độ chính xác?

Có thể AI dùng:

double

thay vì:

BigDecimal

gây sai số tiền tệ.

Nhược điểm 3: Thiếu dữ liệu nghiệp vụ

Không có:

mức giảm trừ bản thân
mức giảm trừ người phụ thuộc
bảo hiểm

AI phải tự đoán.

Đây là nguồn gốc của lỗi nghiệp vụ.

4. Tại sao C không tối ưu?
   Prompt C
   Hãy đóng vai Senior Developer.
   Hãy viết một class Java tính thuế TNCN lũy tiến sử dụng Java Stream API song song để tính toán cực nhanh các bậc thuế lũy tiến nhằm tối ưu hiệu năng.
   Nhược điểm 1: Tối ưu sai mục tiêu

Bài toán thuế:

7 bậc thuế

Chỉ có vài phép tính số học.

Độ phức tạp:

O(1)

Không có lý do sử dụng:

parallelStream()
Nhược điểm 2: Làm code phức tạp

Ví dụ:

Arrays.stream(brackets)
.parallel()
...

Khó đọc hơn nhiều so với:

for (...)
Nhược điểm 3: Có thể gây lỗi logic

Thuế lũy tiến phụ thuộc thứ tự các bậc:

Bậc 1
→ Bậc 2
→ Bậc 3
...

Parallel Stream không đem lại lợi ích mà còn tăng nguy cơ xử lý sai.

Nhược điểm 4: Không có CoT

AI vẫn nhảy vào code ngay.

Không có:

phân tích
dry-run
kiểm tra biên
5. Kết luận
   Tiêu chí	A	B	C
   Có Role rõ ràng	❌	✅	✅
   Có Context nghiệp vụ	❌	✅	❌
   Có Constraint kỹ thuật	❌	✅	❌
   Có Chain-of-Thought	❌	✅	❌
   Có Dry-run kiểm chứng	❌	✅	❌
   Hạn chế lỗi ranh giới bậc thuế	❌	✅	❌
   Hạn chế sai số tiền tệ	❌	✅	❌
   Phù hợp bài toán thực tế	⚠️	✅	❌

👉 Phương án B là đáp án đúng và tối ưu nhất.

Mã nguồn Java hoàn chỉnh (sinh ra theo Prompt B)


import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal SELF_DEDUCTION =
            new BigDecimal("11000000");

    private static final BigDecimal DEPENDENT_DEDUCTION =
            new BigDecimal("4400000");

    private static final BigDecimal INSURANCE_RATE =
            new BigDecimal("0.105");

    public static BigDecimal calculateTax(
            BigDecimal grossIncome,
            int dependents,
            boolean hasInsurance) {

        // Tính bảo hiểm
        BigDecimal insurance = hasInsurance
                ? grossIncome.multiply(INSURANCE_RATE)
                : BigDecimal.ZERO;

        // Thu nhập tính thuế
        BigDecimal taxableIncome = grossIncome
                .subtract(SELF_DEDUCTION)
                .subtract(DEPENDENT_DEDUCTION.multiply(
                        BigDecimal.valueOf(dependents)))
                .subtract(insurance);

        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        return calculateProgressiveTax(taxableIncome);
    }

    private static BigDecimal calculateProgressiveTax(
            BigDecimal taxableIncome) {

        BigDecimal tax = BigDecimal.ZERO;

        BigDecimal[] limits = {
                new BigDecimal("5000000"),
                new BigDecimal("10000000"),
                new BigDecimal("18000000"),
                new BigDecimal("32000000"),
                new BigDecimal("52000000"),
                new BigDecimal("80000000")
        };

        BigDecimal[] rates = {
                new BigDecimal("0.05"),
                new BigDecimal("0.10"),
                new BigDecimal("0.15"),
                new BigDecimal("0.20"),
                new BigDecimal("0.25"),
                new BigDecimal("0.30"),
                new BigDecimal("0.35")
        };

        BigDecimal previousLimit = BigDecimal.ZERO;

        for (int i = 0; i < limits.length; i++) {

            if (taxableIncome.compareTo(limits[i]) > 0) {

                BigDecimal taxablePart =
                        limits[i].subtract(previousLimit);

                tax = tax.add(
                        taxablePart.multiply(rates[i]));

                previousLimit = limits[i];

            } else {

                BigDecimal taxablePart =
                        taxableIncome.subtract(previousLimit);

                tax = tax.add(
                        taxablePart.multiply(rates[i]));

                return tax.setScale(0, RoundingMode.HALF_UP);
            }
        }

        BigDecimal taxablePart =
                taxableIncome.subtract(previousLimit);

        tax = tax.add(
                taxablePart.multiply(rates[6]));

        return tax.setScale(0, RoundingMode.HALF_UP);
    }

    public static void main(String[] args) {

        BigDecimal income =
                new BigDecimal("30000000");

        BigDecimal tax =
                calculateTax(income, 1, false);

        System.out.println(
                "Thuế TNCN phải nộp: "
                        + tax.toPlainString()
                        + " VND");
    }
}