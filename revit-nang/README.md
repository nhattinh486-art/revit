# Revit Nặng / Đầy Đủ — Dành Cho Máy Mạnh & Tầm Trung

> Toàn bộ mã nguồn MCP (pyRevit + Python), bộ Skill tiếng Việt, Skill Audit nâng cao và cấu hình 6 AI Agent chuyên sâu đã được tải sẵn ngay trong thư mục này.

## Cấu trúc thư mục

```text
revit-nang/
├── README.md                        # Tài liệu & hướng dẫn cài đặt (file này)
├── mcp/
│   └── RevitMCP/                    # Mã nguồn oakplank/RevitMCP (pyRevit extension + Python MCP server)
├── skills/
│   ├── HP-skill-revit-VN/           # Bộ 7 Skill tiếng Việt chuẩn đơn vị mm Việt Nam
│   └── Nonica-Revit-MCP-Skill/      # Skill mở rộng kiểm tra (audit) mô hình, hình học & quản lý View/Sheet
└── agents/                          # Cấu hình đội ngũ 6 AI Agent chuyên sâu (1 Đội trưởng + 5 Chuyên viên)
    ├── 00-revit-doi-truong.md
    ├── 01-revit-phan-tich-dau-vao.md
    ├── 02-revit-dung-tho.md
    ├── 03-revit-hoan-thien.md
    ├── 04-revit-ban-ve.md
    └── 05-revit-thong-ke-khoi-luong.md
```

## Điểm mạnh của bản Revit Nặng / Đầy đủ
1. **Hỗ trợ rộng mọi phiên bản Revit (2020 – 2027)** nhờ nền tảng **pyRevit** (cài ở chế độ tối giản, tắt tab thừa để vẫn mượt).
2. **Thống kê & Bóc tách khối lượng cực mạnh** (`mcp/RevitMCP/`):
   * Tạo mới, chỉnh sửa, lọc, sắp xếp và **so sánh chênh lệch khối lượng giữa các bảng Schedule / Material Takeoff** (`create_schedule`, `update_schedule`, `compare_schedules`, `get_schedule_rows`).
   * Xuất bảng bóc khối lượng ra Excel có sẵn công thức theo `skills/HP-skill-revit-VN/`.
3. **Chụp ảnh View trực tiếp từ Revit** để AI Đội trưởng tự đối chiếu mô hình đang dựng với hình ảnh/video gốc.
4. **Dễ tùy biến thêm lệnh bằng Python** ngay trong `mcp/RevitMCP/` mà không cần biên dịch lại C#.

## Hướng dẫn cài đặt

### Yêu cầu
* Windows 10 / 11 (64-bit, có quyền **Administrator** khi cài pyRevit), RAM từ **16 GB**.
* Autodesk Revit **2020 – 2027**, Python 3.10+.

### Các bước cài đặt
1. **Cài đặt pyRevit (chế độ tối giản):**
   * Đóng Revit. Tải và cài đặt `pyRevit` (từ `pyrevitlabs/pyRevit/releases`).
   * Bật `pyRevit Routes`:
     ```powershell
     pyrevit configs routes:active true
     ```
   * *(Khuyên dùng)* Tắt các extension/tab mặc định không dùng trong pyRevit để Revit mở nhanh nhất.
2. **Cài đặt MCP Server từ thư mục có sẵn (`mcp/RevitMCP/`):**
   * Copy toàn bộ thư mục [`mcp/RevitMCP/`](./mcp/RevitMCP/) vào:
     ```text
     %APPDATA%\pyRevit\Extensions\RevitMCP.extension
     ```
   * Cài thư viện Python trong `requirements.txt` (nếu có).
   * Mở Revit → vào tab **pyRevit → Reload**.
3. **Nạp bộ Skill & 6 AI Agent:**
   * Chép các thư mục skill trong [`skills/`](./skills/) vào `~/.gemini/antigravity/skills/`.
   * Chép 6 file trong [`agents/`](./agents/) vào `~/.gemini/antigravity/agents/`.
4. **Khai báo MCP vào Antigravity:**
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

## Câu lệnh để giao Antigravity tự cài đặt từ thư mục này
> *"Hãy cài đặt bộ **Revit Nặng** từ thư mục `revit-nang/`: kiểm tra nếu máy chưa có `pyRevit` thì tự tải và cài `pyRevit` (bật `pyRevit Routes`, tắt tab thừa), copy `mcp/RevitMCP/` vào thư mục Extensions của pyRevit, nạp toàn bộ skill trong `skills/` và 6 agent trong `agents/`, cấu hình MCP rồi kiểm tra kết nối Revit."*
