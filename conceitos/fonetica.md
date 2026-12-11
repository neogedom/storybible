---
type: Concept
title: Dicionário Fonético
description: Pronúncia canônica dos nomes de Ornick. Substituir termos originais pela versão fonética na leitura (humana ou TTS).
tags: [conceito, fonetica, pronuncia, nomes]
timestamp: 2026-12-10T22:45:00-03:00
---

# Dicionário Fonético

> Ao ler ou gerar áudio, substituir os termos originais pela **Versão Fonética**
> para pronúncia canônica dos nomes.

| Original        | Fonética      | Notas |
| --------------- | ------------- | ----- |
| Genocydo        | Ghenócido     |       |
| Deltëra         | Deltéra       |       |
| Vonos           | Vônos         |       |
| Cressadar       | Cressadár     |       |
| Guenayer        | Ghenáier      |       |
| Daërunmege      | Daérunmedh    |       |
| Künervs         | Kúnervs       |       |
| Saramant        | Saramânt      |       |
| Mesmia          | Mésmia        |       |
| Souhma          | Sôuma         |       |
| Gaviorn'l       | Gaviorn'l     |       |
| Lakand          | Lêikand       |       |
| Vitysh          | Vitísh        |       |
| rampillas       | rampílas      |       |
| Devour d'Tirath | Devôr d Tirat |       |
| Charles         | Tcharles      |       |
| Opium           | Ópium         |       |
| Gornads         | Gornáds       |       |
| Rohdis          | Róhdis        |       |
| Koda            | Kôda          |       |
| Gerikhad        | Jerikádh      |       |
| Lupe'i          | Lupêi         |       |
| Decian          | Décian        |       |
| Kenod           | Kenód         |       |
| d'Teraghar      | Dhteragár     |       |
| Valinor         | Valinór       |       |
| Addorbek        | Adôrbék       |       |
| Godi            | Godí          |       |
| Devour          | Devôr         |       |
| Ornick          | Orníck        |       |
| Nuh             | Nú            |       |
| Gerdialias      | Gerdiálias    |       |
| Dagmar          | Dagmár        |       |
| Ornickenho      | Ornikênho     |       |
| Cerdän          | Cerdán        | Baronia de Elysia; trema marca a sílaba tônica (decisão 2026-12-10) |
| Hïcse           | Hícse         | Forma futura para o congelamento do L1 (atualmente `Hícse` em 14 ocorrências; pendência #21) |

---

## Ortografia do ornickenho — regra do trema (decisão do autor, 2026-12-10)

- A língua ornickenha não usa acento agudo (`´`) nem circunflexo (`^`).
- Quando a grafia de um termo ou nome próprio ornickenho precisa indicar a sílaba tônica, usa-se **trema** (`ä, ë, ï, ö, ü`), **sem alterar o timbre da vogal** (como já ocorre em `Deltëra` / *Deltéra*, `Daërunmege` / *Daérunmedh*, `Künervs` / *Kúnervs* e `Cerdän` / *Cerdán*).
- Regra econômica: não exige inserir trema em nomes ornickenhos consolidados sem diacrítico (`Vonos`, `Valoran`, `Saramant`, `Valinor`, `Elysia` etc.).
- A troca retroativa de `Hícse` → `Hïcse` (único nome ornickenho com acento agudo no L1, 14 ocorrências em 8 arquivos + Story Bible) foi adiada pelo autor para o passe em lote do congelamento do L1 (`Livro/docs/handoff/pendencias-adiadas.md`, pendência `#21`).

---

## Acentuação de Tritongos (processo — não é canon)

As regras de acentuação fonética aplicadas no pipeline de áudio (ex.: alcateia →
alcatéia) **não** fazem parte deste dicionário: são um workaround operacional do
TTS, não um fato do mundo. A fonte única dessas regras é a skill
`Livro/.claude/skills/preparar-audiochapter/SKILL.md` (seção 3). Não duplicar
aqui: este arquivo guarda apenas a **pronúncia canônica dos nomes** (tabela
acima).
