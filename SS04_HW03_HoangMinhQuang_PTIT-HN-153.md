1. Phân tích lý do prompt thô dễ bỏ sót lỗi logic
Prompt chung chung như "Mã này bị lỗi gì?" rất dễ khiến AI bỏ qua lỗi này vì:

Đúng cú pháp (Syntax Correct): Đoạn mã hoàn toàn hợp lệ về mặt ngữ pháp Java, không gây lỗi biên dịch (Compile error) và không làm sập chương trình khi chạy (Runtime exception).

Thiếu dữ liệu kiểm thử (Test Case): AI sẽ đọc code theo luồng tĩnh. Nếu không bị ép buộc chạy thử với một tập dữ liệu cụ thể, AI có xu hướng hiểu nhầm rằng logic j = i là ý đồ thiết kế cố ý của lập trình viên (ví dụ: tự so sánh để làm một việc gì đó) chứ không nhận ra đó là một lỗi sơ suất.

2. Thiết kế Prompt tối ưu mới (Code Auditor)
Vai trò: Hãy đóng vai trò là một chuyên gia kiểm toán mã nguồn (Code Auditor).

Ngữ cảnh & Lỗi logic: Tôi có một hàm tìm phần tử trùng lặp đầu tiên trong mảng nhưng đang bị lỗi logic nghiêm trọng. Do vòng lặp bên trong chạy sai chỉ số, phần tử luôn tự so sánh với chính nó.
Ví dụ ca kiểm thử (Test Case): Khi truyền vào mảng không có phần tử trùng là {1, 2, 3, 4}, hàm vẫn lập tức trả về 1 (sai nghiệp vụ).

Mã nguồn lỗi:
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}
Mục tiêu & Ràng buộc: Hãy giải thích ngắn gọn tại sao lỗi này xảy ra. Sau đó, viết lại hàm này bằng cách sử dụng cấu trúc dữ liệu HashSet để tối ưu hiệu năng, đưa độ phức tạp thời gian từ $O(N^2)$ xuống $O(N)$.
Định dạng: Trình bày rõ phần phân tích nguyên nhân và cung cấp mã nguồn Java mới trong khối mã markdown sạch đẹp.

3. Mã nguồn Java hoàn chỉnh
import java.util.HashSet;

public class DuplicateFinder {
    
    // Tối ưu hiệu năng từ O(N^2) xuống O(N) bằng HashSet
    public static Integer findDuplicate(int[] arr) {
        if (arr == null || arr.length == 0) {
            return null;
        }

        HashSet<Integer> seenNumbers = new HashSet<>();

        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong Set, nghĩa là nó bị trùng lặp đầu tiên
            if (seenNumbers.contains(num)) {
                return num;
            }
            // Nếu chưa có, thêm phần tử vào Set để đánh dấu đã gặp
            seenNumbers.add(num);
        }

        // Trả về null nếu duyệt hết mảng mà không tìm thấy phần tử trùng
        return null; 
    }
}