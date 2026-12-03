# Revit Nhẹ — Dành Cho Máy Yếu / Phổ Thông

> Toàn bộ mã nguồn MCP, bộ Skill tiếng Việt và cấu hình 6 AI Agent đã được tải sẵn ngay trong thư mục này — không cần tìm rời trên mạng.

## Cấu trúc thư mục

```text
revit-nhe/
├── README.md                  # Tài liệu & hướng dẫn cài đặt (file này)
├── mcp/
│   └── horizun-revit-mcp/     # Mã nguồn & script cài Horizun Revit MCP (C# thuần, không cần pyRevit)
├── skills/
│   └── HP-skill-revit-VN/     # Bộ 7 Skill tiếng Việt chuẩn đơn vị mm Việt Nam
└── agents/                    # Cấu hình đội ngũ 6 AI Agent (1 Đội trưởng + 5 Chuyên viên)
    ├── 00-revit-doi-truong.md
    ├── 01-revit-phan-tich-dau-vao.md
    ├── 02-revit-dung-tho.md
    ├── 03-revit-hoan-thien.md
    ├── 04-revit-ban-ve.md
    └── 05-revit-thong-ke-khoi-luong.md
```

## Vì sao bản này phù hợp cho máy yếu?
1. **Không cần cài pyRevit, không cần Git, không cần .NET SDK:** `mcp/horizun-revit-mcp/` chạy Add-in C# thuần, mở Revit nhanh không bị nạp Python runtime.
2. **Tự động nhận diện & kết nối Revit** (hỗ trợ **Revit 2023 – 2027**).
3. **Bộ 7 Skill tiếng Việt siêu nhẹ** (`skills/HP-skill-revit-VN/`): quy ước, dựng mô hình từ CAD/ảnh/text, bổ sung chi tiết, triển khai bản vẽ, **bóc tách khối lượng xuất Excel có công thức**, kiểm tra lỗi mô hình, xuất PDF.
4. **6 AI Agent gọn nhẹ** (`agents/`): 1 AI Đội trưởng + 5 AI Chuyên viên tự chia việc, duyệt phương án trước khi vẽ từng bước.

## Hướng dẫn cài đặt

### Yêu cầu
* Windows 10 / 11 (64-bit), RAM từ **8 GB**.
* Autodesk Revit **2023 – 2027**.

### Các bước cài đặt
1. **Cài MCP Server (`horizun-revit-mcp`):**
   * Đóng toàn bộ Revit.
   * Chạy script cài đặt hoặc bộ cài Release trong thư mục [`mcp/horizun-revit-mcp/`](./mcp/horizun-revit-mcp/) (ví dụ script PowerShell cài đặt đi kèm trong repo hoặc tải bản `.exe` từ Releases của `HorizunGroup/horizun-revit-mcp`).
   * Mở lại Revit → kiểm tra mục **Add-Ins** đã có Horizun MCP.
2. **Nạp bộ Skill tiếng Việt:**
   * Chép toàn bộ thư mục skill trong [`skills/HP-skill-revit-VN/`](./skills/HP-skill-revit-VN/) vào thư mục skills của Antigravity (`~/.gemini/antigravity/skills/`).
3. **Nạp 6 AI Agent:**
   * Chép 6 file trong [`agents/`](./agents/) vào thư mục agents của Antigravity (`~/.gemini/antigravity/agents/`).
4. **Kiểm tra kết nối:**
   * Mở 1 dự án mẫu trong Revit và nhắn AI: *"Kiểm tra kết nối Revit, đọc danh sách tầng, lưới trục và bảng thống kê hiện có."*

## Câu lệnh để giao Antigravity tự cài đặt từ thư mục này
> *"Hãy cài đặt bộ **Revit Nhẹ** từ thư mục `revit-nhe/`: cài `mcp/horizun-revit-mcp` cho phiên bản Revit đang có trên máy, nạp toàn bộ skill tiếng Việt trong `skills/HP-skill-revit-VN/` và 6 agent trong `agents/`, sau đó kiểm tra kết nối Revit."*
