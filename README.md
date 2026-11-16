# Khai_Nhan

Dự án thiết kế mạch in (PCB) bằng KiCad, gồm nhiều sheet mạch (NODE 1 → NODE 6).

## Cấu trúc

| File | Mô tả |
| --- | --- |
| `Khai_Nhan.kicad_pro` | Project file của KiCad |
| `Khai_Nhan.kicad_sch` | Sheet gốc (hierarchical) |
| `NODE 1.kicad_sch` … `NODE 6.kicad_sch` | Các sheet con |
| `Khai_Nhan.kicad_pcb` | Board layout |
| `New_symbols_Library.kicad_sym` | Symbol library tự tạo |
| `Library.pretty/` | Footprint library tự tạo (ESP32-C3) |
| `fp-lib-table` | Bảng thư viện footprint của project |

## Mở project

```bash
kicad Khai_Nhan.kicad_pro
```

Yêu cầu KiCad 10.0 trở lên (file được tạo với `generator_version 10.0`).

## Ghi chú

- Các file tạm (`*.lck`, `*.kicad_prl`), lịch sử `.history/` và các bản backup tự động không được đưa vào repo (xem `.gitignore`).
