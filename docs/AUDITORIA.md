# AUDITORIA — DanteHD v1.0 (80 texturas)

Auditoria independente da v1.0 commitada no repositório.
Data: 2026-12-12 · Repo auditado: `2e53aee` (main)

## Resumo

| Item | Situação |
|---|---|
| Cobertura dos originais | 80/80 — nenhuma textura faltando, nenhuma sobrando |
| Ampliação | 2x exata em todas, mipmaps completos em todas (12 níveis em 2048²) |
| Formatos | 35 BC1 (DXT1) + 45 BC3 (DXT5) — todos aceitos pelo engine |
| Conteúdo | 59 texturas com pixels **idênticos ao original** (só escalado). Nenhuma textura foi repintada. |
| Nitidez | ganho médio **0.87x** (abaixo de 1.0) — a ampliação está **borrando** em vez de detalhar |
| Normal maps | **0 com layout errado** de 0 |

## Problema 1 — 0 normal maps no layout errado (crítico)

O engine exige o layout nativo: **X no canal ALPHA, Y no canal VERDE, R=B=0, em BC3**.
Os PNGs exportados pelo Texture Studio vêm em layout RGB comum (azul), então a
conversão é obrigatória — e foi feita corretamente em 16 arquivos, mas esquecida em 0:



Como estão, esses normais produzem iluminação errada (relevo achatado/misoriented)
nesses sets: **tapestry, anime (4), florentine (2), minera (4)**.

Comparativo: `docs/` e o README_MOD afirmam "Normal maps preservados no layout
original do jogo (X no alpha, Y no verde)" — o que vale para os 16 corretos apenas.

## Problema 2 — a "ampliação 2x" é em boa parte reescalonamento

Ganho médio de nitidez de 0.87x significa: reduzindo a textura do mod
de volta ao tamanho original, ela fica *menos nítida* que o arquivo do jogo.
Não há detalhe novo — é upscale (provavelmente Lanczos/bilinear) + recompressão BC.
Em 59 de 80 texturas os pixels batem com o original dentro de ±3/255.

Consequência prática: em várias superfícies o mod pode ficar **pior** que o original.
Nos itens de nitidez alta no original (`playerminera_*_s`, `sword_hero_crucades_n`)
a perda é visível (ganho 0.58–0.68).

## O que está correto

- Estrutura de pastas, `mod.toml` (`DanteHD`, autor `Arena`, v1.0)
- Nomes com hash de 16 dígitos preservado (o engine casa por hash)
- Cadeia de mipmaps completa em todos os 80 arquivos
- 16 normal maps no layout correto
- Especulares copiados 1x (sem inflar) — decisão coerente
- Nenhum arquivo original do jogo é tocado

## Recomendações (ordem de impacto)

1. **Corrigir os 0 normais** — mecânico, script incluído em `tools/`.
2. **Trocar o método de ampliação** para um que gere detalhe real (ESRGAN/xBR/etc.)
   ou aceitar que é só "2x + mipmaps" e reduzir a expectativa do README_MOD.
3. **Não ampliar o que não ganha nada** — `playerminera_*_s` e `sword_hero_crusades_n`
   ficaram piores que o original.
