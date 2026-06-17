# BÀI 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

---

## Đáp án lựa chọn

**Prompt 2**

---

## Lý do chọn Prompt 2

Prompt 2 tốt hơn vì có mục tiêu cụ thể (chuyển sang Java Stream API) và ràng buộc rõ ràng (code ngắn gọn, dễ bảo trì, giải thích lý do). Prompt 1 quá chung chung, chỉ yêu cầu "chạy nhanh hơn" nhưng không định hướng cách thức, dễ khiến AI đưa ra các tối ưu vi mô không cần thiết hoặc không phù hợp với ngữ cảnh.

---

## Minh chứng thực nghiệm (thảo luận với AI)

**Prompt gửi tới AI (Prompt 2):**

> "Hãy chuyển đổi hàm Java duyệt mảng bằng vòng lặp for dưới đây sang sử dụng Java Stream API để code ngắn gọn và dễ bảo trì hơn. Giải thích lý do tối ưu."

**Phản hồi từ AI:**

> Code sử dụng Java Stream API:
>
> ```java
> import java.util.List;
>
> public class NumberFinder {
>     public static boolean hasLargeNumber(List<Integer> numbers) {
>         return numbers.stream().anyMatch(n -> n > 100);
>     }
> }
> ```
>
> Giải thích: Sử dụng `stream().anyMatch()` giúp code ngắn gọn, dễ đọc và tận dụng tính năng short-circuiting (dừng ngay khi tìm thấy phần tử thỏa mãn), đảm bảo hiệu năng tương đương với vòng lặp for truyền thống nhưng code rõ ràng và dễ bảo trì hơn.
