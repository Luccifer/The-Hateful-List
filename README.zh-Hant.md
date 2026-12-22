# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [Nederlands](README.nl.md) · [繁體中文](README.zh-Hant.md) · [Tiếng Việt](README.vi.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md)

**14.12.2026 — 20.12.2026 · 11139 筆記錄** · [完整 CSV 表格](list.csv) · [下載 CSV](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

本表列出星期一至星期日（莫斯科時間）期間曾被本地系統封鎖的 IP 位址和網段，包括當週已解除的封鎖。過往報告可在 Git 歷史記錄中查閱。

## 國家或地區 (> 2%)

僅統計個別 IP 位址，不含 CIDR 網段 · 11126 IP · [IP Geolocation by DB-IP](https://db-ip.com/) · 2026-12

| 國家或地區 | IP | 佔比 |
|---|---:|---:|
| 美國 (US) | 1705 | 15.32% |
| 俄羅斯 (RU) | 886 | 7.96% |
| 中國大陸 (CN) | 738 | 6.63% |
| 印度 (IN) | 630 | 5.66% |
| 荷蘭 (NL) | 537 | 4.83% |
| 德國 (DE) | 437 | 3.93% |
| 香港 (HK) | 427 | 3.84% |
| 越南 (VN) | 402 | 3.61% |
| 巴西 (BR) | 374 | 3.36% |
| 印尼 (ID) | 369 | 3.32% |
| 英國 (GB) | 312 | 2.80% |
| 南韓 (KR) | 309 | 2.78% |
| 新加坡 (SG) | 298 | 2.68% |
| 法國 (FR) | 257 | 2.31% |
| 比利時 (BE) | 252 | 2.26% |

## 查找位址

按 IPv4 位址的第一組數字選擇表格，用 Ctrl+F 或 ⌘F 搜尋完整位址。另請查看 [CIDR 網段](tables/cidr.csv)。/8 比對第一組數字，/16 比對前兩組數字。

## 原因代碼

| reason | 最可能的原因 |
|---:|---|
| 0 | 資料不足 |
| 1 | 連線至 SSH 蜜罐 |
| 2 | 連線至 SMB 蜜罐 |
| 3 | 連線至 FTP 蜜罐 |
| 4 | 連線至 Telnet 蜜罐 |
| 5 | 連線至 RDP 蜜罐 |
| 6 | 連線至 Web 蜜罐 |
| 7 | 因多次連線而自動暫時封鎖，服務不明 |
| 8 | 因多次連線而自動永久封鎖，服務不明 |
| 9 | 手動規則，可能涵蓋整個網段 |

每個 IP/CIDR 僅列出當週最後一次封鎖。代碼 1–6 表示偵測到封鎖前六分鐘內出現次數最多的事件類型。如次數相同或缺少記錄，則顯示封鎖類型。系統約每五分鐘檢查一次，可能遺漏短暫封鎖。

IP 位址可能由多人共用或重新分配。記錄不能證明某個人有違規行為。網段規則亦不代表每個位址均有連線。請勿將整份清單匯入防火牆。

## 分表

| IPv4 第一組數字 | 記錄數 |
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
