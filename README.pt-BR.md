# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [Nederlands](README.nl.md) · [繁體中文](README.zh-Hant.md) · [Tiếng Việt](README.vi.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md)

**14.12.2026 — 20.12.2026 · 11139 registros** · [Tabela CSV completa](list.csv) · [Baixar CSV](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

Esta lista inclui os endereços IP e as redes que estiveram na lista de bloqueio local em algum momento de segunda a domingo, no horário de Moscou, mesmo que o bloqueio tenha sido removido na semana. Os relatórios anteriores estão no histórico do Git.

## País ou território (> 2%)

Apenas endereços IP individuais, sem intervalos CIDR · 11126 IP · [IP Geolocation by DB-IP](https://db-ip.com/) · 2026-12

| País ou território | IP | Percentual |
|---|---:|---:|
| Estados Unidos (US) | 1705 | 15,32% |
| Rússia (RU) | 886 | 7,96% |
| China continental (CN) | 738 | 6,63% |
| Índia (IN) | 630 | 5,66% |
| Países Baixos (NL) | 537 | 4,83% |
| Alemanha (DE) | 437 | 3,93% |
| Hong Kong (HK) | 427 | 3,84% |
| Vietnã (VN) | 402 | 3,61% |
| Brasil (BR) | 374 | 3,36% |
| Indonésia (ID) | 369 | 3,32% |
| Reino Unido (GB) | 312 | 2,80% |
| Coreia do Sul (KR) | 309 | 2,78% |
| Singapura (SG) | 298 | 2,68% |
| França (FR) | 257 | 2,31% |
| Bélgica (BE) | 252 | 2,26% |

## Buscar um endereço

Escolha a tabela pelo primeiro octeto do IPv4 e procure o endereço completo com Ctrl+F ou ⌘F. Confira também os [intervalos CIDR](tables/cidr.csv). Para /8 compare o primeiro octeto e para /16 os dois primeiros.

## Códigos de motivo

| reason | Motivo mais provável |
|---:|---|
| 0 | Dados insuficientes |
| 1 | Acesso ao honeypot SSH |
| 2 | Acesso ao honeypot SMB |
| 3 | Acesso ao honeypot FTP |
| 4 | Acesso ao honeypot Telnet |
| 5 | Acesso ao honeypot RDP |
| 6 | Acesso ao honeypot Web |
| 7 | Bloqueio automático temporário por acessos repetidos, serviço desconhecido |
| 8 | Bloqueio automático permanente por acessos repetidos, serviço desconhecido |
| 9 | Regra manual que pode abranger toda uma rede |

Para cada IP/CIDR mostramos o último bloqueio do período. Os códigos 1–6 indicam o tipo de evento mais frequente nos seis minutos anteriores à detecção do bloqueio. Em caso de empate ou falta de dados, mostramos o tipo de bloqueio. As verificações a cada cinco minutos aproximadamente podem deixar passar bloqueios breves.

Os endereços podem ser compartilhados ou reatribuídos. Um registro não comprova infração individual. Uma regra de rede não significa que houve atividade em todos os endereços. Não importe a lista inteira para o firewall.

## Tabelas

| Primeiro octeto do IPv4 | Registros |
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
