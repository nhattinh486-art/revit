# Revit Nặng / Đầy Đủ — Tự Động Hóa Revit Chuyên Sâu (Dành Cho Máy Mạnh & Tầm Trung)

> **Mục tiêu:** Tận dụng sức mạnh của máy cấu hình tầm trung hoặc mạnh để chạy hệ sinh thái **pyRevit + Python MCP** (hoặc gateway .NET mở rộng), hỗ trợ **nhiều phiên bản Revit (kể cả đời cũ 2020–2022 đến 2027)**, bóc tách khối lượng & lập bảng thống kê chuyên sâu, dễ tùy biến viết thêm lệnh Python/C# và chạy song song đội ngũ AI Agent chuyên sâu.

---

## 1. Cấu Hình Bộ Công Cụ (Đầy Đủ & Mở Rộng Mạnh)

| Thành phần | Công cụ được chọn | Nguồn GitHub | Vai trò & Lý do chọn |
| :--- | :--- | :--- | :--- |
| **Nền tảng mở rộng** | **pyRevit** *(chế độ tối giản)* | [pyrevitlabs/pyRevit](https://github.com/pyrevitlabs/pyRevit) | Antigravity tự động cài kèm pyRevit + bật `pyRevit Routes`. Hỗ trợ rộng từ Revit 2020–2027, cho phép chạy script Python trực tiếp trong Revit. *(Tắt các tab mặc định không dùng để giảm độ trễ mở Revit).* |
| **MCP Server chính** | **RevitMCP (pyRevit + Python)** | [oakplank/RevitMCP](https://github.com/oakplank/RevitMCP) | Kết nối live Revit qua stdio MCP + Web UI (`127.0.0.1:8000`). **Cực mạnh về Schedule & Bóc khối lượng** (`create_schedule`, `update_schedule`, `compare_schedules`, `get_schedule_rows`, xuất ảnh chụp View để AI nhìn trực tiếp mô hình). |
| **MCP mở rộng (tùy chọn cho máy rất mạnh)** | **rvt-mcp** *(250+ tools)* hoặc **RevitCortex** *(170+ tools)* | [bimwright/rvt-mcp](https://github.com/bimwright/rvt-mcp) / [LuDattilo/RevitCortex](https://github.com/LuDattilo/RevitCortex) | Dùng khi cần chạy **C# script trực tiếp (`send_code`)**, tạo tool tùy biến (`ToolBaker`), hoặc tái tạo IFC quy mô lớn. |
| **Bộ Skill Tiếng Việt (Chính)** | **HP Skill Revit VN** | [HuuPhucGL/HP-skill-revit-VN](https://github.com/HuuPhucGL/HP-skill-revit-VN) | 7 skill tiếng Việt chuẩn đơn vị `mm` Việt Nam: quy ước, dựng thô, bổ sung chi tiết, triển khai bản vẽ, bóc tách khối lượng ra Excel có công thức, kiểm tra lỗi, xuất PDF. |
| **Skill Bổ Sung (Nâng cao)** | **Document Revit & Audit Skill** | [bhaveshy/revit-mcp-codex-plugin](https://github.com/bhaveshy/revit-mcp-codex-plugin) & [ProfRino/Nonica-Revit-MCP-Skill](https://github.com/ProfRino/Nonica-Revit-MCP-Skill) | Bổ sung quy trình tự động hóa bộ bản vẽ lớn (`document-revit`), audit hình học, kiểm tra chuẩn BIM và xuất bảng thống kê nâng cao. |
| **Đội ngũ AI Agent** | **1 Đội trưởng + 5 Chuyên viên** | Đóng gói Plugin trong Antigravity | Chạy song song phân tích dữ liệu/ảnh/video, tự chia việc, tổng hợp về Đội trưởng duyệt phương án rồi triển khai từng bước vẽ + kiểm tra bằng ảnh chụp View từ Revit. |

---

## 2. Đáp Ứng 6 Yêu Cầu Cốt Lõi (Ở Mức Chuyên Sâu)

1. **Tự động kết nối & nhận diện Revit:** Antigravity tự kiểm tra máy đã có pyRevit chưa → nếu chưa sẽ tự cài pyRevit, kích hoạt `pyRevit Routes`, và tự động kết nối tới phiên Revit đang mở.
2. **Nhận số liệu, hình ảnh, video & chốt phương án:** AI Phân tích Đầu vào đọc Excel/Word/PDF/ảnh/video → kết hợp khả năng **chụp ảnh View trực tiếp từ Revit** của `oakplank/RevitMCP` để đối chiếu trực quan giữa mô hình đang vẽ và ảnh/video gốc.
3. **Đội ngũ AI Agent tự phân công + AI Đội trưởng:** 5 Agent chuyên biệt làm việc độc lập, báo cáo kết quả cho 1 AI Đội trưởng tổng hợp, chốt phương án và điều phối từng bước vẽ.
4. **Bộ Skill tiếng Việt dễ dùng:** Lấy `HP-skill-revit-VN` làm bộ quy trình chính bằng tiếng Việt, tích hợp thêm các quy tắc audit & lập hồ sơ nâng cao.
5. **Bảng thống kê & bóc tách khối lượng chuyên sâu:**
   * `list_schedules` & `list_schedule_available_fields`: Liệt kê bảng thống kê và toàn bộ tham số có thể lấy.
   * `create_schedule` & `update_schedule`: Tạo mới / chỉnh sửa Schedule và **Material Takeoff** kèm bộ lọc, sắp xếp và cột tính phần trăm.
   * `get_schedule_rows` & `compare_schedules`: Đọc dữ liệu từng dòng và **so sánh chênh lệch khối lượng giữa các phiên bản thiết kế**.
   * Xuất bảng bóc tách khối lượng sang file Excel có sẵn công thức theo chuẩn Việt Nam.
6. **Tối ưu hiệu năng cho máy tầm trung/mạnh:** Dù là bản đầy đủ, lúc cài vẫn áp dụng cơ chế **tắt toàn bộ extension thừa của pyRevit**, chỉ bật lõi `Routes` + `RevitMCP` để Revit chạy mượt nhất có thể.

---

## 3. Kiến Trúc Đội Ngũ AI Agent (6 Agent Chuyên Sâu)

```mermaid
flowchart TD
    U["Người dùng (Số liệu / Ảnh / Video / File CAD)"] --> C["AI Đội Trưởng (Coordinator)"]
    C --> A1["1. AI Phân Tích Đầu Vào\n(Phân tích ảnh, video, CAD, Excel -> Lập phương án)"]
    A1 -->|Gửi phương án & thông số chuẩn| C
    C -->|Duyệt & chia bước vẽ| A2["2. AI Kết Nối & Dựng Thô\n(Kiểm tra pyRevit/MCP, lưới trục, tầng, khung kết cấu)"]
    A2 -->|Chụp ảnh View đối chiếu| C
    C --> A3["3. AI Hoàn Thiện & Chi Tiết\n(Cửa, cầu thang, mái, trần, lan can, MEP/Family)"]
    A3 -->|Chụp ảnh View đối chiếu| C
    C --> A4["4. AI Triển Khai Bản Vẽ\n(View, Dim, Tag, dàn Sheet hàng loạt, xuất PDF)"]
    C --> A5["5. AI Thống Kê & Bóc Khối Lượng\n(Tạo Schedule, Material Takeoff, so sánh & xuất Excel)"]
    A4 & A5 -->|Tổng hợp hồ sơ| C
    C --> QA["Kiểm tra va chạm, lỗi mô hình & Bàn giao"]
```

---

## 4. Hướng Dẫn Cài Đặt (Revit Nặng / Đầy Đủ)

### Yêu cầu hệ thống
* Hệ điều hành: Windows 10 / 11 (64-bit, **có quyền Administrator** khi cài pyRevit).
* Autodesk Revit: **Phiên bản 2020 – 2027**.
* RAM khuyến nghị: Từ **16 GB** trở lên.
* Python 3.10+ (dùng để chạy MCP server cục bộ).

### Bước 1: Cài đặt pyRevit (Tự động hoặc thủ công)
1. Đóng toàn bộ cửa sổ Revit.
2. Tải bộ cài mới nhất từ **[pyrevitlabs/pyRevit/releases](https://github.com/pyrevitlabs/pyRevit/releases)** (file `pyRevit_..._signed.exe`) và chạy cài đặt (hoặc chạy silent `/SILENT` qua PowerShell với quyền Admin).
3. *(Khuyên dùng để giữ nhẹ máy)* Mở **pyRevit CLI** hoặc vào `pyRevit -> Extensions` để tắt các tab công cụ không dùng, chỉ giữ lại lõi pyRevit.
4. Bật **pyRevit Routes** (cổng kết nối local API):
   ```powershell
   pyrevit configs routes:active true
   ```

### Bước 2: Cài đặt `oakplank/RevitMCP`
1. Clone extension trực tiếp vào thư mục Extensions của pyRevit:
   ```powershell
   git clone https://github.com/oakplank/RevitMCP.git "$env:APPDATA\pyRevit\Extensions\RevitMCP.extension"
   ```
2. Cài thư viện Python cần thiết cho `server.py` (theo `requirements.txt` trong thư mục extension vừa tải).
3. Mở Revit → vào tab **pyRevit → Reload** để nạp `RevitMCP.extension` và khởi chạy `Routes`.

*(Tùy chọn mở rộng cho máy mạnh nếu muốn dùng thêm 250+ tools C# không qua pyRevit: tải thêm bản release Windows ZIP của **[bimwright/rvt-mcp](https://github.com/bimwright/rvt-mcp/releases)** và chạy `install.ps1`.)*

### Bước 3: Tải bộ Skill tiếng Việt & Skill mở rộng
1. Tải **[HuuPhucGL/HP-skill-revit-VN](https://github.com/HuuPhucGL/HP-skill-revit-VN)** (bộ skill tiếng Việt chính).
2. *(Tùy chọn)* Tham khảo bổ sung skill lập hồ sơ từ **[bhaveshy/revit-mcp-codex-plugin](https://github.com/bhaveshy/revit-mcp-codex-plugin)** hoặc **[ProfRino/Nonica-Revit-MCP-Skill](https://github.com/ProfRino/Nonica-Revit-MCP-Skill)**.
3. Chép các thư mục `SKILL.md` vào thư mục skills của Antigravity (`~/.gemini/antigravity/skills/`).

### Bước 4: Khai báo MCP Server vào Antigravity
Thêm cấu hình trỏ tới file `server.py` của `RevitMCP.extension` vào file cấu hình MCP của Antigravity:
```json
{
  "mcpServers": {
    "revit-mcp": {
      "command": "python",
      "args": [
        "C:\\Users\\<TenUser>\\AppData\\Roaming\\pyRevit\\Extensions\\RevitMCP.extension\\server.py"
      ]
    }
  }
}
```
Khởi động lại Antigravity, mở một file Revit bất kỳ và kiểm tra kết nối.

---

## 5. Câu Lệnh Mẫu Để Giao Antigravity Tự Cài Đặt

Khi muốn cài sang máy tầm trung/mạnh chưa có pyRevit, bạn chỉ cần mở Antigravity và dán câu lệnh sau:

> *"Hãy cài đặt bộ **Revit Nặng (Đầy đủ)** theo đúng hướng dẫn trong file `revit-nang.md`: tự động kiểm tra và cài đặt `pyRevit` (chế độ tối giản, bật `pyRevit Routes`), cài `oakplank/RevitMCP`, tải bộ skill tiếng Việt `HuuPhucGL/HP-skill-revit-VN`, cấu hình đội ngũ 1 AI Đội trưởng + 5 AI Chuyên viên, rồi kiểm tra kết nối và đọc bảng thống kê từ Revit."*
