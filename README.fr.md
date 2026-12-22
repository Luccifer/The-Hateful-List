# The Hateful List

[English](README.md) · [简体中文](README.zh.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)

**14.12.2026 — 20.12.2026 · 11139 entrées** · [Tableau CSV complet](list.csv) · [Télécharger le CSV](https://raw.githubusercontent.com/Luccifer/The-Hateful-List/main/list.csv)

Cette liste recense les adresses IP et les réseaux bloqués localement à un moment quelconque du lundi au dimanche, heure de Moscou. Elle inclut les blocages levés en cours de semaine. Les rapports précédents sont dans l’historique Git.

## Rechercher une adresse

Choisissez le tableau selon le premier octet IPv4 et recherchez l’adresse complète avec Ctrl+F ou ⌘F. Vérifiez aussi les [plages CIDR](tables/cidr.csv). Comparez le premier octet pour /8 et les deux premiers pour /16.

## Codes des motifs

| reason | Motif le plus probable |
|---:|---|
| 0 | Données insuffisantes |
| 1 | Accès au leurre SSH |
| 2 | Accès au leurre SMB |
| 3 | Accès au leurre FTP |
| 4 | Accès au leurre Telnet |
| 5 | Accès au leurre RDP |
| 6 | Accès au leurre Web |
| 7 | Blocage automatique temporaire après des accès répétés, service inconnu |
| 8 | Blocage automatique permanent après des accès répétés, service inconnu |
| 9 | Règle manuelle pouvant couvrir un réseau entier |

Seul le dernier blocage de chaque IP/CIDR sur la période est retenu. Les codes 1–6 indiquent le type d’événement le plus fréquent dans les six minutes précédant la détection du blocage. En cas d’égalité ou de données manquantes, le type de blocage est indiqué. Les contrôles espacés d’environ cinq minutes peuvent manquer les blocages brefs.

Les adresses peuvent être partagées ou réattribuées. Une entrée ne prouve aucune faute individuelle. Une règle réseau ne signifie pas que chaque adresse a été active. N’importez pas la liste entière dans un pare-feu.

## Tableaux

| Premier octet IPv4 | Entrées |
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
