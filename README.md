# Tự Động Hóa Autodesk Revit Bằng AI (MCP + Skill Tiếng Việt + Multi-Agent)

Kho tài liệu tổng hợp **2 phương án** triển khai hệ thống tự động hóa Revit bằng AI Agent (Antigravity / Claude), đáp ứng trọn bộ 6 tiêu chí:
1. Tự động kết nối & nhận diện Revit.
2. Nhận số liệu (Excel/Word/CAD), hình ảnh, video để phân tích và chốt phương án dựng hình đúng nhất.
3. Chia đội ngũ **1 AI Đội trưởng + 5 AI Chuyên viên** tự phân công, báo cáo về Đội trưởng rồi mới triển khai từng bước vẽ.
4. Bộ **Skill tiếng Việt** dễ dùng theo chuẩn đơn vị `mm` Việt Nam.
5. Hỗ trợ đầy đủ **bảng thống kê (Schedules) & bóc tách khối lượng (Material Takeoff / Excel)**.
6. Tách riêng **2 phiên bản theo cấu hình máy** để mọi máy đều cài và chạy ổn định.

---

## Chọn Phiên Bản Phù Hợp Với Máy Của Bạn

| Tiêu chí | [1. Revit Nhẹ (`revit-nhe.md`)](./revit-nhe.md) | [2. Revit Nặng / Đầy đủ (`revit-nang.md`)](./revit-nang.md) |
| :--- | :--- | :--- |
| **Đối tượng máy** | **Máy yếu / máy phổ thông** (RAM từ 8 GB) | **Máy tầm trung / máy mạnh** (RAM từ 16 GB) |
| **Phiên bản Revit** | Revit **2023 – 2027** | Revit **2020 – 2027** |
| **Cần cài pyRevit?** | **Không** (Add-in C# đóng gói sẵn) | **Có** (Antigravity tự cài pyRevit chế độ tối giản) |
| **MCP Server chính** | [`HorizunGroup/horizun-revit-mcp`](https://github.com/HorizunGroup/horizun-revit-mcp) | [`oakplank/RevitMCP`](https://github.com/oakplank/RevitMCP) *(+ tùy chọn `rvt-mcp` / `RevitCortex`)* |
| **Bộ Skill tiếng Việt** | [`HuuPhucGL/HP-skill-revit-VN`](https://github.com/HuuPhucGL/HP-skill-revit-VN) | [`HuuPhucGL/HP-skill-revit-VN`](https://github.com/HuuPhucGL/HP-skill-revit-VN) + Skill Audit/Document mở rộng |
| **Thống kê & Bóc khối lượng** | Đọc/đặt Schedule, Material Takeoff, xuất Excel có công thức | Tạo/sửa/so sánh Schedule & Material Takeoff trực tiếp + xuất Excel |
| **Ưu điểm nổi bật** | Cài 1 phát ăn ngay, mở Revit nhanh, ít lỗi môi trường | Tùy biến thêm lệnh Python cực dễ, chụp ảnh View đối chiếu, hỗ trợ cả Revit đời cũ |

---

## Danh Sách Tài Liệu

* **[`revit-nhe.md`](./revit-nhe.md)** — Kiến trúc, MCP, Skill tiếng Việt và hướng dẫn cài đặt cho **máy yếu**.
* **[`revit-nang.md`](./revit-nang.md)** — Kiến trúc, pyRevit + MCP, Skill tiếng Việt mở rộng và hướng dẫn cài đặt cho **máy mạnh / tầm trung**.
