# Phân tích lỗi: số cách đi trò chơi "Lì xì"

## 1. Liệt kê tay; giá trị đúng của cơ sở

| Số ô | Các cách đi | Số cách |
|---|---|---|
| 2 | 1-1, 2 | 2 |
| 3 | 1-1-1, 1-2, 2-1 | 3 |
| 4 | 1-1-1-1, 1-1-2, 1-2-1, 2-1-1, 2-2 | 5 |

Cơ sở đúng: `route_count(0) = 1` (đã ở đích, có đúng 1 cách là không đi lượt nào) và `route_count(1) = 1` (chỉ có 1 cách tiến 1 ô); với `cells < 0` thì trả về `0`. Trường hợp cơ sở cũ `if cells <= 1: return cells` sai ở chỗ khi `cells == 0` hàm trả về `0` thay vì `1` (làm mất đi 1 cách đi hợp lệ khi bước thẳng 2 ô về đích) và khi `cells < 0` hàm trả về chính số âm đó thay vì `0`.

## 2. Ba câu hỏi kiểm tra (mã hiện tại); cells âm

1. **Trường hợp cơ sở trả đúng chưa?** Chưa đúng. Với `cells == 0` hàm trả về `0` (đúng phải là `1`), và với `cells < 0` hàm trả về số âm thay vì `0`.
2. **Từ kết quả của bài toán nhỏ hơn, phần ghép ra kết quả lớn đúng chưa?** Đúng. Lượt đầu tiến 1 ô thì còn `cells - 1` ô, tiến 2 ô thì còn `cells - 2` ô; hai nhánh này độc lập nên tổng số cách đi bằng `route_count(cells - 1) + route_count(cells - 2)`.
3. **Mỗi lần gọi có tiến về trường hợp cơ sở không?** Có. Mỗi lần gọi đệ quy, tham số `cells` giảm đi 1 hoặc 2 đơn vị nên luôn tiến dần về $\le 1$.
- **Với `cells` âm:** Mã hiện tại thỏa điều kiện `if cells <= 1: return cells` nên trả về chính số âm truyền vào (ví dụ `route_count(-3)` trả về `-3`).

## 3. Cây lời gọi route_count(5)

```text
                        route_count(5)
                       /              \
            route_count(4)          route_count(3)
             /          \            /          \
   route_count(3)  route_count(2)  route_count(2)  route_count(1)
     /        \        /      \        /      \
rc(2)       rc(1)   rc(1)    rc(0)  rc(1)    rc(0)
 /   \
rc(1) rc(0)