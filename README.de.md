# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [Nederlands](README.nl.md) · [繁體中文](README.zh-Hant.md) · [Tiếng Việt](README.vi.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md)

**14.12.2026 — 20.12.2026 · 11139 Einträge** · [Vollständige CSV-Tabelle](list.csv) · [CSV herunterladen](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

Die Liste enthält IP-Adressen und Netze, die von Montag bis Sonntag nach Moskauer Zeit zeitweise oder durchgehend lokal gesperrt waren. Auch im Wochenverlauf aufgehobene Sperren sind enthalten. Frühere Berichte stehen im Git-Verlauf.

## Land oder Gebiet (> 2%)

Einzelne IP-Adressen ohne CIDR-Bereiche · 11126 IP · [IP Geolocation by DB-IP](https://db-ip.com/) · 2026-12

| Land oder Gebiet | IP | Anteil |
|---|---:|---:|
| Vereinigte Staaten (US) | 1705 | 15,32% |
| Russland (RU) | 886 | 7,96% |
| China, Festland (CN) | 738 | 6,63% |
| Indien (IN) | 630 | 5,66% |
| Niederlande (NL) | 537 | 4,83% |
| Deutschland (DE) | 437 | 3,93% |
| Hongkong (HK) | 427 | 3,84% |
| Vietnam (VN) | 402 | 3,61% |
| Brasilien (BR) | 374 | 3,36% |
| Indonesien (ID) | 369 | 3,32% |
| Vereinigtes Königreich (GB) | 312 | 2,80% |
| Südkorea (KR) | 309 | 2,78% |
| Singapur (SG) | 298 | 2,68% |
| Frankreich (FR) | 257 | 2,31% |
| Belgien (BE) | 252 | 2,26% |

## Adresse suchen

Wählen Sie die Tabelle anhand des ersten IPv4-Oktetts und suchen Sie mit Ctrl+F oder ⌘F nach der vollständigen Adresse. Prüfen Sie auch die [CIDR-Bereiche](tables/cidr.csv). Bei /8 muss das erste Oktett übereinstimmen, bei /16 die ersten beiden.

## Grundcodes

| reason | Wahrscheinlichster Grund |
|---:|---|
| 0 | Zu wenige Daten |
| 1 | Zugriff auf den SSH-Honeypot |
| 2 | Zugriff auf den SMB-Honeypot |
| 3 | Zugriff auf den FTP-Honeypot |
| 4 | Zugriff auf den Telnet-Honeypot |
| 5 | Zugriff auf den RDP-Honeypot |
| 6 | Zugriff auf den Web-Honeypot |
| 7 | Automatische befristete Sperre nach wiederholten Zugriffen, Dienst unbekannt |
| 8 | Automatische dauerhafte Sperre nach wiederholten Zugriffen, Dienst unbekannt |
| 9 | Manuelle Regel, die ein ganzes Netz umfassen kann |

Pro IP/CIDR zählt die letzte Sperre im Zeitraum. Die Codes 1–6 bezeichnen den häufigsten Ereignistyp in den sechs Minuten vor Erkennung der Sperre. Bei Gleichstand oder fehlenden Daten wird die Sperrart angegeben. Die Prüfung etwa alle fünf Minuten kann kurze Sperren übersehen.

Adressen können gemeinsam genutzt oder neu vergeben werden. Ein Eintrag belegt kein persönliches Fehlverhalten. Eine Netzregel bedeutet nicht, dass jede Adresse aktiv war. Importieren Sie die Liste nicht vollständig in eine Firewall.

## Tabellen

| Erstes IPv4-Oktett | Einträge |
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
