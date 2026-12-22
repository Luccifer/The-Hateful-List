# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [Nederlands](README.nl.md) · [繁體中文](README.zh-Hant.md) · [Tiếng Việt](README.vi.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md)

**14.12.2026 — 20.12.2026 · 11139 条记录** · [完整 CSV](list.csv) · [下载 CSV](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

本表列出周一至周日（莫斯科时间）期间曾被本地系统封禁的 IP 地址和网段，包括当周已解封的记录。往期数据可在 Git 历史中查看。

## 国家或地区 (> 2%)

仅统计单独的 IP 地址，不含 CIDR 网段 · 11126 IP · [IP Geolocation by DB-IP](https://db-ip.com/) · 2026-12

| 国家或地区 | IP | 占比 |
|---|---:|---:|
| 美国 (US) | 1705 | 15.32% |
| 俄罗斯 (RU) | 886 | 7.96% |
| 中国大陆 (CN) | 738 | 6.63% |
| 印度 (IN) | 630 | 5.66% |
| 荷兰 (NL) | 537 | 4.83% |
| 德国 (DE) | 437 | 3.93% |
| 香港 (HK) | 427 | 3.84% |
| 越南 (VN) | 402 | 3.61% |
| 巴西 (BR) | 374 | 3.36% |
| 印度尼西亚 (ID) | 369 | 3.32% |
| 英国 (GB) | 312 | 2.80% |
| 韩国 (KR) | 309 | 2.78% |
| 新加坡 (SG) | 298 | 2.68% |
| 法国 (FR) | 257 | 2.31% |
| 比利时 (BE) | 252 | 2.26% |

## 查找地址

按 IPv4 地址的第一段选择表格，用 Ctrl+F 或 ⌘F 搜索完整地址。另请查看 [CIDR 网段](tables/cidr.csv)。/8 匹配第一段，/16 匹配前两段。

## 原因代码

| reason | 最可能的原因 |
|---:|---|
| 0 | 数据不足 |
| 1 | 访问了 SSH 蜜罐 |
| 2 | 访问了 SMB 蜜罐 |
| 3 | 访问了 FTP 蜜罐 |
| 4 | 访问了 Telnet 蜜罐 |
| 5 | 访问了 RDP 蜜罐 |
| 6 | 访问了 Web 蜜罐 |
| 7 | 多次访问后自动临时封禁，服务未知 |
| 8 | 多次访问后自动永久封禁，服务未知 |
| 9 | 手动规则，可能覆盖整个网段 |

每个 IP/CIDR 仅列出该周最后一次封禁。代码 1–6 表示检测到封禁前六分钟内出现次数最多的事件类型。若次数并列或缺少记录，则显示封禁类型。系统约每五分钟检查一次，可能漏掉短暂封禁。

IP 地址可能由多人共用或重新分配。记录不能证明某个人有违规行为。网段规则也不代表每个地址都有访问记录。请勿将整份列表导入防火墙。

## 分表

| IPv4 第一段 | 记录数 |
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
