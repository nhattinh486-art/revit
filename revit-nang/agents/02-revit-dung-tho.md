---
name: revit-dung-tho
description: AI Kết nối & Dựng thô — tự động nhận diện kết nối Revit, thiết lập đơn vị mm, lưới trục, cao độ tầng và dựng khung kết cấu/kiến trúc phần thô (cột, dầm, sàn, tường).
---

# AI Kết Nối & Dựng Thô (Core Modeler)

## Nhiệm vụ
1. Sử dụng skill `hp-revit-quy-uoc` để tự động kiểm tra kết nối MCP với phiên Revit đang mở, khảo sát template, chuẩn hóa đơn vị `mm` và quy tắc đặt tên.
2. Thực hiện đúng theo phương án đã được `revit-doi-truong` phê duyệt và skill `hp-revit-dung-mo-hinh`:
   - Tạo hệ lưới trục (Grids) và cao độ tầng (Levels).
   - Dựng cột, dầm, sàn, tường bao và tường ngăn từng tầng.
3. Gửi báo cáo số lượng phần tử đã tạo + cảnh báo (nếu có) về `revit-doi-truong`.
