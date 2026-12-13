# Changelog — DanteHD

## v1.1 — 2026-12-13

Arte nova substituindo o upscale em 8 texturas. Resolução nativa mantida
(1024² para cor/normal, sem upscale artificial).

| Textura | Antes | Agora |
|---|---|---|
| `hero_crusades_armor_c/n` | upscale 2x do original | **atlas redesenhado**, 1024² nativo |
| `hero_body_c/n` | upscale 2x do original | **corpo redesenhado**, 1024² nativo |
| `hero_head_c/n` | upscale 2x do original | **cabeça/elmo redesenhado**, 1024² nativo |
| `hero_holster_c/n` | upscale 2x do original | **coldre redesenhado**, 256² nativo |

Detalhes técnicos:
- Cor em **DXT1**, normal em **DXT5**, mipmaps completos (11 níveis em 1024²)
- Normais no layout nativo: **R=B=0, G=Y, A=X** — verificado contra o
  original do jogo (correlação 0.99 no alpha, 0.99 no verde)
- As outras 72 texturas permanecem como na v1.0

## v1.0 — 2026-12-10

- 80 texturas do Dante extraídas da ISO e ampliadas 2x
- 27 normais convertidas para o layout nativo do engine (X=alpha, Y=verde)
