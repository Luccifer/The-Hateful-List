# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [Nederlands](README.nl.md) · [繁體中文](README.zh-Hant.md) · [Tiếng Việt](README.vi.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md)

**14.12.2026 — 20.12.2026 · 11139 건** · [전체 CSV 표](list.csv) · [CSV 다운로드](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

월요일부터 일요일까지 모스크바 시간 기준으로 한 번이라도 로컬 차단 목록에 오른 IP 주소와 네트워크입니다. 주중에 차단이 해제된 항목도 포함합니다. 이전 목록은 Git 기록에서 확인할 수 있습니다.

## 국가 또는 지역 (> 2%)

CIDR 범위를 제외한 개별 IP 주소 · 11126 IP · [IP Geolocation by DB-IP](https://db-ip.com/) · 2026-12

| 국가 또는 지역 | IP | 비율 |
|---|---:|---:|
| 미국 (US) | 1705 | 15.32% |
| 러시아 (RU) | 886 | 7.96% |
| 중국 본토 (CN) | 738 | 6.63% |
| 인도 (IN) | 630 | 5.66% |
| 네덜란드 (NL) | 537 | 4.83% |
| 독일 (DE) | 437 | 3.93% |
| 홍콩 (HK) | 427 | 3.84% |
| 베트남 (VN) | 402 | 3.61% |
| 브라질 (BR) | 374 | 3.36% |
| 인도네시아 (ID) | 369 | 3.32% |
| 영국 (GB) | 312 | 2.80% |
| 대한민국 (KR) | 309 | 2.78% |
| 싱가포르 (SG) | 298 | 2.68% |
| 프랑스 (FR) | 257 | 2.31% |
| 벨기에 (BE) | 252 | 2.26% |

## 주소 찾기

IPv4 주소의 첫 번째 숫자에 해당하는 표를 열고 Ctrl+F 또는 ⌘F로 전체 주소를 검색하세요. [CIDR 범위](tables/cidr.csv)도 확인하세요. /8은 첫 번째 숫자, /16은 앞의 두 숫자를 비교합니다.

## 사유 코드

| reason | 가장 가능성이 높은 사유 |
|---:|---|
| 0 | 데이터 부족 |
| 1 | SSH 허니팟 접속 |
| 2 | SMB 허니팟 접속 |
| 3 | FTP 허니팟 접속 |
| 4 | Telnet 허니팟 접속 |
| 5 | RDP 허니팟 접속 |
| 6 | Web 허니팟 접속 |
| 7 | 반복 접속으로 인한 일시 자동 차단, 서비스 미상 |
| 8 | 반복 접속으로 인한 영구 자동 차단, 서비스 미상 |
| 9 | 전체 네트워크에도 적용될 수 있는 수동 규칙 |

각 IP/CIDR에 대해 해당 기간의 마지막 차단을 표시합니다. 코드 1–6은 차단 감지 직전 6분 동안 가장 많이 발생한 이벤트 유형입니다. 빈도가 같거나 기록이 없으면 차단 유형을 표시합니다. 약 5분 간격으로 확인하므로 짧은 차단은 누락될 수 있습니다.

주소는 공유되거나 재할당될 수 있습니다. 목록만으로 특정인의 위반을 입증할 수 없습니다. 네트워크 규칙이 모든 주소의 활동을 뜻하지는 않습니다. 전체 목록을 방화벽에 가져오지 마세요.

## 표 목록

| IPv4 첫 번째 숫자 | 항목 수 |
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
