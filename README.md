# Tự Động Hóa Autodesk Revit Bằng AI (MCP + Skill Tiếng Việt + 6 AI Agent)

Kho lưu trữ đóng gói sẵn **toàn bộ mã nguồn MCP, bộ Skill tiếng Việt và cấu hình 6 AI Agent** được chia rõ thành **2 thư mục theo cấu hình máy** — chỉ cần tải về là cài đặt và sử dụng ngay:

```text
revit/
├── README.md        # So sánh nhanh 2 phiên bản (file này)
├── revit-nhe/       # Hướng 1: Dành cho MÁY YẾU / PHỔ THÔNG (không cần pyRevit)
│   ├── mcp/         #   └── horizun-revit-mcp (C# Add-in)
│   ├── skills/      #   └── HP-skill-revit-VN (7 Skill tiếng Việt)
│   └── agents/      #   └── 6 AI Agent (1 Đội trưởng + 5 Chuyên viên)
└── revit-nang/      # Hướng 2: Dành cho MÁY MẠNH / TẦM TRUNG (kèm pyRevit + Python)
    ├── mcp/         #   └── RevitMCP (oakplank/RevitMCP)
    ├── skills/      #   └── HP-skill-revit-VN + Nonica-Revit-MCP-Skill
    └── agents/      #   └── 6 AI Agent chuyên sâu (1 Đội trưởng + 5 Chuyên viên)
```

---

## So Sánh Nhanh 2 Thư Mục

| Tiêu chí | [`revit-nhe/`](./revit-nhe/) *(Máy yếu)* | [`revit-nang/`](./revit-nang/) *(Máy mạnh / tầm trung)* |
| :--- | :--- | :--- |
| **Cấu hình máy** | RAM từ **8 GB** | RAM từ **16 GB** |
| **Phiên bản Revit** | Revit **2023 – 2027** | Revit **2020 – 2027** |
| **Cần pyRevit?** | **Không** (Add-in C# đóng gói sẵn) | **Có** (Antigravity tự cài pyRevit tối giản) |
| **MCP có sẵn trong folder** | `revit-nhe/mcp/horizun-revit-mcp` | `revit-nang/mcp/RevitMCP` |
| **Skill có sẵn trong folder** | `HP-skill-revit-VN` (tiếng Việt) | `HP-skill-revit-VN` + `Nonica-Revit-MCP-Skill` |
| **Đội ngũ AI Agent** | 1 Đội trưởng + 5 Chuyên viên (`revit-nhe/agents/`) | 1 Đội trưởng + 5 Chuyên viên (`revit-nang/agents/`) |
| **Bảng thống kê & Bóc khối lượng** | Schedule, Material Takeoff, xuất Excel có công thức | Tạo/sửa/so sánh Schedule & Material Takeoff, chụp ảnh View đối chiếu, xuất Excel |

---

## Truy Cập Nhanh

* **[Vào thư mục `revit-nhe/` (Dành cho máy yếu)](./revit-nhe/)**
* **[Vào thư mục `revit-nang/` (Dành cho máy mạnh / tầm trung)](./revit-nang/)**
