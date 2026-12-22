# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)

**14.12.2026 — 20.12.2026 · 11139 registros** · [Tabla CSV completa](list.csv) · [Descargar CSV](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

Esta lista incluye las direcciones IP y redes bloqueadas localmente en algún momento de lunes a domingo, hora de Moscú, incluso si el bloqueo se levantó durante la semana. Los informes anteriores están en el historial de Git.

## Buscar una dirección

Elige la tabla según el primer octeto de la IPv4 y busca la dirección completa con Ctrl+F o ⌘F. Revisa también los [rangos CIDR](tables/cidr.csv). Para /8 compara el primer octeto y para /16 los dos primeros.

## Códigos de motivo

| reason | Motivo más probable |
|---:|---|
| 0 | Datos insuficientes |
| 1 | Acceso a la trampa SSH |
| 2 | Acceso a la trampa SMB |
| 3 | Acceso a la trampa FTP |
| 4 | Acceso a la trampa Telnet |
| 5 | Acceso a la trampa RDP |
| 6 | Acceso a la trampa Web |
| 7 | Bloqueo automático temporal por accesos repetidos, servicio desconocido |
| 8 | Bloqueo automático permanente por accesos repetidos, servicio desconocido |
| 9 | Regla manual que puede abarcar una red completa |

Para cada IP/CIDR se muestra el último bloqueo del periodo. Los códigos 1–6 indican el tipo de evento más frecuente durante los seis minutos anteriores a la detección del bloqueo. En caso de empate o falta de datos se indica el tipo de bloqueo. Las comprobaciones cada cinco minutos aproximadamente pueden pasar por alto bloqueos breves.

Las direcciones pueden compartirse o reasignarse. Un registro no demuestra que una persona concreta haya cometido una infracción. Una regla de red no implica actividad desde todas sus direcciones. No importes toda la lista al cortafuegos.

## Tablas

| Primer octeto IPv4 | Registros |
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
