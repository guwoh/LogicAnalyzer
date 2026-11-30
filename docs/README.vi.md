# LogicAnalyzer

[English](../README.md)

Dự án cá nhân phát triển máy phân tích logic số dựa trên RP2350B, phục vụ embedded và nghiên cứu giao thức GPIO.

## Trạng thái

Baseline Altium R49 khoảng 70% hoàn thiện, dùng để đối chiếu khi thiết kế lại. Mạch vật lý trước đây đã hoạt động theo xác nhận của chủ dự án, nhưng chưa xác định chính xác revision sản xuất. Chưa có benchmark cho phiên bản mới.

## Phân công

- Chủ dự án: schematic, PCB, bring-up phần cứng bằng KiCad.
- Firmware: PIO, DMA, trigger, buffer và giao thức USB.
- Software: CLI, trình mô phỏng thiết bị, hiển thị waveform và decoder.

Mục tiêu: 24 kênh, 50 MS/s, PSRAM, USB và LCD tùy chọn. Ưu tiên capture hữu hạn trước streaming.

Xem [kiến trúc](architecture.md), [baseline](baseline.md) và [kế hoạch hardware](../hardware/kicad/README.md). Chưa có firmware hay ứng dụng mới có thể chạy ở snapshot này.
