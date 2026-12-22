# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [Nederlands](README.nl.md) · [繁體中文](README.zh-Hant.md) · [Tiếng Việt](README.vi.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md)

**14.12.2026 — 20.12.2026 · 11139 mục** · [Bảng CSV đầy đủ](list.csv) · [Tải CSV](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

Danh sách gồm các địa chỉ IP và mạng từng bị chặn cục bộ từ thứ Hai đến Chủ nhật theo giờ Moskva, kể cả những trường hợp đã được bỏ chặn trong tuần. Xem các báo cáo trước trong lịch sử Git.

## Quốc gia hoặc vùng lãnh thổ (> 2%)

Chỉ tính địa chỉ IP riêng lẻ, không tính dải CIDR · 11126 IP · [IP Geolocation by DB-IP](https://db-ip.com/) · 2026-12

| Quốc gia hoặc vùng lãnh thổ | IP | Tỷ lệ |
|---|---:|---:|
| Hoa Kỳ (US) | 1705 | 15,32% |
| Nga (RU) | 886 | 7,96% |
| Trung Quốc đại lục (CN) | 738 | 6,63% |
| Ấn Độ (IN) | 630 | 5,66% |
| Hà Lan (NL) | 537 | 4,83% |
| Đức (DE) | 437 | 3,93% |
| Hồng Kông (HK) | 427 | 3,84% |
| Việt Nam (VN) | 402 | 3,61% |
| Brazil (BR) | 374 | 3,36% |
| Indonesia (ID) | 369 | 3,32% |
| Vương quốc Anh (GB) | 312 | 2,80% |
| Hàn Quốc (KR) | 309 | 2,78% |
| Singapore (SG) | 298 | 2,68% |
| Pháp (FR) | 257 | 2,31% |
| Bỉ (BE) | 252 | 2,26% |

## Tìm địa chỉ

Chọn bảng theo số đầu tiên của địa chỉ IPv4 rồi tìm địa chỉ đầy đủ bằng Ctrl+F hoặc ⌘F. Kiểm tra cả [các dải CIDR](tables/cidr.csv). Với /8, so sánh số đầu tiên. Với /16, so sánh hai số đầu tiên.

## Mã lý do

| reason | Lý do có khả năng cao nhất |
|---:|---|
| 0 | Không đủ dữ liệu |
| 1 | Truy cập bẫy SSH |
| 2 | Truy cập bẫy SMB |
| 3 | Truy cập bẫy FTP |
| 4 | Truy cập bẫy Telnet |
| 5 | Truy cập bẫy RDP |
| 6 | Truy cập bẫy Web |
| 7 | Tự động chặn tạm thời do truy cập nhiều lần, chưa rõ dịch vụ |
| 8 | Tự động chặn vĩnh viễn do truy cập nhiều lần, chưa rõ dịch vụ |
| 9 | Quy tắc thủ công có thể áp dụng cho cả mạng |

Mỗi IP/CIDR chỉ hiển thị lần chặn cuối cùng trong tuần. Mã 1–6 biểu thị loại sự kiện phổ biến nhất trong sáu phút trước khi phát hiện lệnh chặn. Nếu số lần bằng nhau hoặc thiếu dữ liệu, bảng hiển thị loại chặn. Việc kiểm tra khoảng năm phút một lần có thể bỏ sót các lần chặn ngắn.

Địa chỉ có thể được dùng chung hoặc cấp lại. Một mục không chứng minh cá nhân nào vi phạm. Quy tắc cho cả mạng không có nghĩa mọi địa chỉ đều đã truy cập. Không nhập toàn bộ danh sách vào tường lửa.

## Các bảng

| Số đầu tiên của IPv4 | Số mục |
|---|---:|
| [0–7](tables/000.csv) | 266 |
| [8–15](tables/008.csv) | 231 |
| [16–23](tables/016.csv) | 583 |
| [24–31](tables/024.csv) | 93 |
| [32–39](tables/032.csv) | 604 |
| [40–47](tables/040.csv) | 924 |
| [48–55](tables/048.csv) | 266 |
| [56–63](tables/056.csv) | 253 |
| [64–71](tables/064.csv) | 546 |
| [72–79](tables/072.csv) | 299 |
| [80–87](tables/080.csv) | 527 |
| [88–95](tables/088.csv) | 625 |
| [96–103](tables/096.csv) | 827 |
| [104–111](tables/104.csv) | 359 |
| [112–119](tables/112.csv) | 509 |
| [120–127](tables/120.csv) | 320 |
| [128–135](tables/128.csv) | 163 |
| [136–143](tables/136.csv) | 160 |
| [144–151](tables/144.csv) | 205 |
| [152–159](tables/152.csv) | 319 |
| [160–167](tables/160.csv) | 248 |
| [168–175](tables/168.csv) | 303 |
| [176–183](tables/176.csv) | 562 |
| [184–191](tables/184.csv) | 672 |
| [192–199](tables/192.csv) | 405 |
| [200–207](tables/200.csv) | 310 |
| [208–215](tables/208.csv) | 299 |
| [216–223](tables/216.csv) | 248 |
| [CIDR](tables/cidr.csv) | 13 |
