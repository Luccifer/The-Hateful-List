# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [Nederlands](README.nl.md) · [繁體中文](README.zh-Hant.md) · [Tiếng Việt](README.vi.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md)

**14.12.2026 — 20.12.2026 · 11139 entri** · [Tabel CSV lengkap](list.csv) · [Unduh CSV](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

Daftar ini memuat alamat IP dan jaringan yang pernah diblokir secara lokal dari Senin hingga Minggu waktu Moskow, termasuk yang blokirnya dicabut pada minggu itu. Laporan sebelumnya tersedia di riwayat Git.

## Negara atau wilayah (> 2%)

Hanya alamat IP tunggal, tanpa rentang CIDR · 11126 IP · [IP Geolocation by DB-IP](https://db-ip.com/) · 2026-12

| Negara atau wilayah | IP | Persentase |
|---|---:|---:|
| Amerika Serikat (US) | 1705 | 15,32% |
| Rusia (RU) | 886 | 7,96% |
| Tiongkok daratan (CN) | 738 | 6,63% |
| India (IN) | 630 | 5,66% |
| Belanda (NL) | 537 | 4,83% |
| Jerman (DE) | 437 | 3,93% |
| Hong Kong (HK) | 427 | 3,84% |
| Vietnam (VN) | 402 | 3,61% |
| Brasil (BR) | 374 | 3,36% |
| Indonesia (ID) | 369 | 3,32% |
| Inggris Raya (GB) | 312 | 2,80% |
| Korea Selatan (KR) | 309 | 2,78% |
| Singapura (SG) | 298 | 2,68% |
| Prancis (FR) | 257 | 2,31% |
| Belgia (BE) | 252 | 2,26% |

## Mencari alamat

Pilih tabel berdasarkan angka pertama IPv4 dan cari alamat lengkap dengan Ctrl+F atau ⌘F. Periksa juga [rentang CIDR](tables/cidr.csv). Untuk /8 cocokkan angka pertama dan untuk /16 dua angka pertama.

## Kode alasan

| reason | Alasan paling mungkin |
|---:|---|
| 0 | Data tidak cukup |
| 1 | Akses ke honeypot SSH |
| 2 | Akses ke honeypot SMB |
| 3 | Akses ke honeypot FTP |
| 4 | Akses ke honeypot Telnet |
| 5 | Akses ke honeypot RDP |
| 6 | Akses ke honeypot Web |
| 7 | Blokir otomatis sementara karena akses berulang, layanan tidak diketahui |
| 8 | Blokir otomatis permanen karena akses berulang, layanan tidak diketahui |
| 9 | Aturan manual yang dapat mencakup seluruh jaringan |

Setiap IP/CIDR menampilkan pemblokiran terakhir pada minggu tersebut. Kode 1–6 menunjukkan jenis peristiwa paling sering dalam enam menit sebelum pemblokiran terdeteksi. Jika jumlahnya sama atau data tidak tersedia, jenis pemblokiran ditampilkan. Pemeriksaan sekitar lima menit sekali dapat melewatkan pemblokiran singkat.

Alamat dapat digunakan bersama atau dialihkan ke pengguna lain. Entri tidak membuktikan pelanggaran oleh seseorang. Aturan jaringan tidak berarti semua alamat aktif. Jangan mengimpor seluruh daftar ke firewall.

## Tabel

| Angka pertama IPv4 | Jumlah |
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
