# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [Nederlands](README.nl.md) · [繁體中文](README.zh-Hant.md) · [Tiếng Việt](README.vi.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md)

**14.12.2026 — 20.12.2026 · 11139 vermeldingen** · [Volledige CSV-tabel](list.csv) · [CSV downloaden](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

Deze lijst bevat IP-adressen en netwerken die van maandag tot en met zondag (Moskou-tijd) op enig moment lokaal geblokkeerd waren, ook als de blokkade die week is opgeheven. Eerdere verslagen staan in de Git-geschiedenis.

## Land of gebied (> 2%)

Alleen afzonderlijke IP-adressen zonder CIDR-bereiken · 11126 IP · [IP Geolocation by DB-IP](https://db-ip.com/) · 2026-12

| Land of gebied | IP | Aandeel |
|---|---:|---:|
| Verenigde Staten (US) | 1705 | 15,32% |
| Rusland (RU) | 886 | 7,96% |
| China, vasteland (CN) | 738 | 6,63% |
| India (IN) | 630 | 5,66% |
| Nederland (NL) | 537 | 4,83% |
| Duitsland (DE) | 437 | 3,93% |
| Hongkong (HK) | 427 | 3,84% |
| Vietnam (VN) | 402 | 3,61% |
| Brazilië (BR) | 374 | 3,36% |
| Indonesië (ID) | 369 | 3,32% |
| Verenigd Koninkrijk (GB) | 312 | 2,80% |
| Zuid-Korea (KR) | 309 | 2,78% |
| Singapore (SG) | 298 | 2,68% |
| Frankrijk (FR) | 257 | 2,31% |
| België (BE) | 252 | 2,26% |

## Een adres zoeken

Kies de tabel op basis van het eerste IPv4-octet en zoek met Ctrl+F of ⌘F naar het volledige adres. Controleer ook de [CIDR-bereiken](tables/cidr.csv). Vergelijk voor /8 het eerste octet en voor /16 de eerste twee.

## Redencodes

| reason | Waarschijnlijkste reden |
|---:|---|
| 0 | Onvoldoende gegevens |
| 1 | Contact met de SSH-honeypot |
| 2 | Contact met de SMB-honeypot |
| 3 | Contact met de FTP-honeypot |
| 4 | Contact met de Telnet-honeypot |
| 5 | Contact met de RDP-honeypot |
| 6 | Contact met de Web-honeypot |
| 7 | Tijdelijke automatische blokkade na herhaald contact, dienst onbekend |
| 8 | Permanente automatische blokkade na herhaald contact, dienst onbekend |
| 9 | Handmatige regel die een heel netwerk kan omvatten |

Per IP/CIDR tonen we de laatste blokkade van de week. Codes 1–6 geven het meest voorkomende type gebeurtenis aan in de zes minuten voordat de blokkade werd vastgesteld. Bij gelijke aantallen of ontbrekende gegevens tonen we het type blokkade. Controles om de circa vijf minuten kunnen korte blokkades missen.

Adressen kunnen worden gedeeld of opnieuw toegewezen. Een vermelding bewijst geen persoonlijk wangedrag. Een netwerkregel betekent niet dat alle adressen actief waren. Importeer de lijst niet in haar geheel in een firewall.

## Tabellen

| Eerste IPv4-octet | Aantal |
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
