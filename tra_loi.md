| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
|---|---|
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | auto (khớp theo khung 390 px, nhớ đối chiếu lại số px thực tế ở Computed) |
| Chiều cao tính đến viền | Xem trực tiếp ở Computed (tùy font Work Sans và cách ngắt dòng) |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px (nếu cỡ chữ gốc lên 20 px, kiểm tra lại ở Computed cho chắc) |

- Về `box-sizing: border-box`: lúc đầu mình chưa để ý kỹ, nhưng bật cái này thì `width: 20rem` của `.dish-card` đã tính luôn cả `padding` lẫn viền bên trái `6px` bên trong, nên thẻ không bị phình ra ngoài khung hẹp và phần nội dung còn `273 px`.
- Về Cỡ chữ Lớn: khi đổi cỡ chữ gốc của trình duyệt (ví dụ lên `20 px`) rồi reload lại trang, mấy chỗ dùng `rem` như chiều rộng thẻ sẽ giãn ra theo tỷ lệ mới (tầm `400 px`), nhờ vậy đọc đỡ mỏi mắt hơn là khóa cứng `px`.
```[cite: 1, 2, 3, 4]
