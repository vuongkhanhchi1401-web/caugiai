# MAZE QUEST — Demo & Thuyết trình Thuật toán Giải Mê Cung

Trang web tương tác trực quan hóa và so sánh 3 thuật toán tìm đường trong mê cung 4 hướng (**BFS**, **DFS khử đệ quy `std::stack`**, và **A\* heuristic Manhattan**) kèm bộ kiểm chứng `validatePath()` — phục vụ thuyết trình **BTL Cấu trúc dữ liệu & Giải thuật (Đề tài 02)**.

- **Demo trực tiếp (GitHub Pages):** https://vuongkhanhchi1401-web.github.io/caugiai/

## Tính năng chính
- **Màn chơi & AI Giải:** Chạy từng bước có lời tường thuật chi tiết, làm rõ sự khác biệt giữa BFS (loang sóng FIFO), DFS (đào sâu nhánh & quay lui Stack) và A\* (Min-Heap + tia Manhattan `f = g + h`), kèm chế độ **Tự chơi (WASD / D-Pad)**.
- **Đua cả 3 AI toàn màn hình:** So sánh song song 3 bản đồ phóng to cùng lúc với huy chương thứ hạng thời gian thực, thanh tiến trình, độ dài đường đi và tỷ lệ tiết kiệm số ô khảo sát.
- **Cơ chế & Kiểm lỗi:** So sánh 3 chiến lược, lưới tương tác tính `g + h = f` và trình kiểm tra 5 loại lỗi đầu vào (`MissingStart`, `MultipleStarts`, `InvalidCharacter`, `NonRectangular`, `MissingEnd`).
- **Đua 4 hướng DFS:** So sánh trực tiếp ảnh hưởng của 4 thứ tự duyệt (`U-R-D-L`, `R-D-L-U`, `D-L-U-R`, `L-U-R-D`).
- **Benchmark & Số liệu:** Số liệu chuẩn đối chiếu 100% C++17 (`-O2`, 200 lần lặp, `13/13` khớp `expected.csv`) và chế độ chạy đo trực tiếp ngay trên trình duyệt.
