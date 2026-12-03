# Revit Nhẹ — Tự Động Hóa Revit Bằng AI (Dành Cho Máy Yếu / Phổ Thông)

> **Mục tiêu:** Cài đặt nhanh 1 lượt là chạy ngay trên các máy phổ thông hoặc máy yếu, **KHÔNG cần cài pyRevit, KHÔNG cần Git, KHÔNG cần .NET SDK hay Visual Studio**, mở Revit nhanh không bị giật lag, nhưng vẫn đầy đủ 6 yêu cầu: tự kết nối Revit, phân tích ảnh/video/số liệu, đội ngũ AI Agent + AI Đội trưởng, bộ Skill tiếng Việt, bảng thống kê và bóc tách khối lượng.

---

## 1. Cấu Hình Bộ Công Cụ (Siêu Nhẹ)

| Thành phần | Công cụ được chọn | Nguồn GitHub | Vai trò & Lý do chọn |
| :--- | :--- | :--- | :--- |
| **MCP Server** | **Horizun Revit MCP** | [HorizunGroup/horizun-revit-mcp](https://github.com/HorizunGroup/horizun-revit-mcp) | Add-in C# thuần đóng gói sẵn bộ cài Windows (Revit 2023–2027). Tự nhận diện Revit đang mở, không cần pyRevit, nhẹ RAM, không làm chậm lúc khởi động Revit, số lượng tool tinh gọn không làm nặng context AI. |
| **Bộ Skill Tiếng Việt** | **HP Skill Revit VN** | [HuuPhucGL/HP-skill-revit-VN](https://github.com/HuuPhucGL/HP-skill-revit-VN) | Thuần tiếng Việt (chuẩn đơn vị `mm` Việt Nam), chỉ gồm 7 file `.md` (tổng dung lượng < 1 MB): quy ước, dựng mô hình, bổ sung chi tiết, triển khai bản vẽ, bóc khối lượng xuất Excel có công thức, kiểm tra lỗi, xuất PDF. |
| **Đội ngũ AI Agent** | **1 Đội trưởng + 5 Chuyên viên** | Đóng gói dạng cấu hình `.md` trong Antigravity | Không cài thêm framework/Docker nặng. Chỉ gọi đúng Agent và đúng tool ở từng bước để tiết kiệm RAM và token. |

---

## 2. Đáp Ứng 6 Yêu Cầu Cốt Lõi

1. **Tự động kết nối & nhận diện Revit:** `HorizunGroup/horizun-revit-mcp` tự động dò phiên bản Revit (2023–2027) khi cài đặt và tự bắt kết nối với phiên Revit đang mở.
2. **Nhận số liệu, hình ảnh, video & chốt phương án:** AI Phân tích Đầu vào đọc trực tiếp file Excel/Word/text, ảnh chụp bản vẽ, PDF hoặc video hướng dẫn → trích xuất hệ lưới trục, cao độ tầng, kích thước cấu kiện và đề xuất phương án dựng tối ưu.
3. **Đội ngũ AI Agent tự phân công + AI Đội trưởng:** Chia 5 chuyên viên độc lập báo cáo về 1 AI Đội trưởng; Đội trưởng duyệt phương án rồi mới cho triển khai từng bước vẽ vào Revit.
4. **Bộ Skill tiếng Việt dễ dùng:** Dùng toàn bộ 7 skill tiếng Việt từ `HP-skill-revit-VN`.
5. **Bảng thống kê & bóc tách khối lượng:** Dùng tool `horizun_list_schedules`, `horizun_get_schedule_data` kết hợp skill `hp-revit-boc-khoi-luong` để lập bảng Schedule/Material Takeoff trong Revit và xuất Excel có sẵn công thức.
6. **Siêu nhẹ cho máy yếu:** Không chạy Python runtime trong Revit, không nạp thanh công cụ pyRevit, tổng dung lượng bộ skill & agent < 1 MB.

---

## 3. Kiến Trúc Đội Ngũ AI Agent (6 Agent Gọn Nhẹ)

```mermaid
flowchart TD
    U["Người dùng (Số liệu / Ảnh / Video / Yêu cầu)"] --> C["AI Đội Trưởng (Coordinator)"]
    C --> A1["1. AI Phân Tích Đầu Vào\n(Đọc ảnh, video, Excel/PDF -> Chốt phương án)"]
    A1 -->|Gửi phương án chuẩn| C
    C -->|Duyệt & giao việc từng bước| A2["2. AI Kết Nối & Dựng Thô\n(Kiểm tra Revit, lưới trục, tầng, cột, dầm, sàn, tường)"]
    A2 -->|Báo cáo xong phần thô| C
    C --> A3["3. AI Hoàn Thiện & Chi Tiết\n(Cửa, cầu thang, mái, trần, lan can, phòng)"]
    A3 -->|Báo cáo xong chi tiết| C
    C --> A4["4. AI Triển Khai Bản Vẽ\n(View, Dim, Tag, Sheet, xuất PDF)"]
    C --> A5["5. AI Thống Kê & Bóc Khối Lượng\n(Schedule, Material Takeoff, xuất Excel)"]
    A4 & A5 -->|Tổng hợp kết quả| C
    C --> R["Kiểm tra lỗi mô hình & Bàn giao"]
```

### Danh sách 7 Skill tiếng Việt đi kèm (`HP-skill-revit-VN`)
1. `hp-revit-quy-uoc`: Kiểm tra kết nối, khảo sát dự án, chuẩn hóa đơn vị `mm`, quy tắc đặt tên và sao lưu.
2. `hp-revit-dung-mo-hinh`: Dựng lưới trục, tầng, tường, sàn, cửa, phòng từ CAD, hình ảnh hoặc văn bản.
3. `hp-revit-bo-sung-chi-tiet`: Bổ sung cột, dầm, cầu thang, mái, lan can, trần và cấu kiện phụ.
4. `hp-revit-trien-khai-ban-ve`: Tạo view, đặt khung tên, đánh kích thước (dim) và gắn nhãn (tag).
5. `hp-revit-boc-khoi-luong`: Thống kê & bóc khối lượng phần thô ra file Excel có sẵn công thức.
6. `hp-revit-kiem-tra-mo-hinh`: Rà soát lỗi tường trùng, phòng hở, sai quy ước.
7. `hp-revit-xuat-ho-so-pdf`: Tự động xuất hồ sơ bản vẽ sang PDF.

---

## 4. Hướng Dẫn Cài Đặt (Revit Nhẹ)

### Yêu cầu hệ thống
* Hệ điều hành: Windows 10 / 11 (64-bit).
* Autodesk Revit: **Phiên bản 2023 – 2027**.
* RAM khuyến nghị: Từ **8 GB** trở lên (không cần pyRevit, không cần Git, không cần .NET SDK).

### Bước 1: Cài đặt Horizun Revit MCP
1. Tải bộ cài mới nhất từ trang Releases của **[HorizunGroup/horizun-revit-mcp](https://github.com/HorizunGroup/horizun-revit-mcp/releases)** (chọn file cài đặt Windows `.exe` / `.msi` hoặc chạy script PowerShell `install-release.ps1` đi kèm repo).
2. Đóng toàn bộ cửa sổ Revit trước khi cài.
3. Chạy bộ cài — trình cài đặt sẽ tự động:
   * Dò phiên bản Revit đang cài trên máy (2023–2027).
   * Cài Add-in vào thư mục `%AppData%\Autodesk\Revit\Addins\<PhiênBản>\`.
   * Cài sẵn runtime đi kèm (không cần cài thêm .NET SDK).
4. Mở lại Revit → kiểm tra trên thanh Ribbon (mục **Add-Ins**) đã xuất hiện biểu tượng Horizun MCP.

### Bước 2: Tải bộ Skill tiếng Việt (`HP-skill-revit-VN`)
Tải hoặc clone repo **[HuuPhucGL/HP-skill-revit-VN](https://github.com/HuuPhucGL/HP-skill-revit-VN)** và chép các thư mục skill (`SKILL.md`) vào thư mục skills của Antigravity / Claude Code (ví dụ: `~/.gemini/antigravity/skills/` hoặc thư mục `.agents/skills/` trong dự án).

### Bước 3: Kết nối MCP vào Antigravity / AI Client
Thêm cấu hình MCP server (đường dẫn thực tế do trình cài đặt Horizun tạo ra) vào file cấu hình MCP của Antigravity, sau đó khởi động lại AI Client.

### Bước 4: Kiểm tra hoạt động
1. Mở một dự án mẫu bất kỳ trong Revit.
2. Nhắn cho AI:
   > *"Kiểm tra kết nối Revit, đọc danh sách tầng, lưới trục và các bảng thống kê hiện có."*
3. Nếu AI trả về đúng thông tin dự án đang mở → **Cài đặt thành công!**

---

## 5. Câu Lệnh Mẫu Để Giao Antigravity Tự Cài Đặt

Khi cần cài sang máy khác, bạn chỉ cần mở Antigravity và dán câu lệnh này:

> *"Hãy cài đặt bộ **Revit Nhẹ** theo đúng hướng dẫn trong file `revit-nhe.md`: tải và cài bản release mới nhất của `HorizunGroup/horizun-revit-mcp` cho phiên bản Revit đang có trên máy, tải bộ skill tiếng Việt `HuuPhucGL/HP-skill-revit-VN`, thiết lập cấu hình 1 AI Đội trưởng + 5 AI Chuyên viên, rồi kiểm tra kết nối Revit."*
