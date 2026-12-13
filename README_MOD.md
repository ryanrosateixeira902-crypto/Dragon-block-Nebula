# Mod DanteHD — v1.1

Mod de texturas em alta resolução para **Dante's Inferno** rodando no port
nativo do PC (**Hell's Gate**).

## O que tem dentro

- **80 texturas do Dante**
- **8 texturas redesenhadas à mão em 1024² nativo** (v1.1):
  armadura completa, corpo/torso, cabeça/elmo e coldre
- 72 texturas restantes extraídas da ISO original e ampliadas **2x**
- Armadura base, armadura das Cruzadas, cinemáticas, 4 trajes DLC
  (Anime, Disco, Florentine, Isaac) + Cruz e Espada
- Formatos BC1/BC3 com cadeia completa de mipmaps
- Normal maps no layout nativo do jogo (X no alpha, Y no verde, R=B=0)
- **146 MB** no total

## Instalação

1. Feche o jogo
2. Copie a pasta `DanteHD` inteira para:
   ```
   C:\Games\Dante's Inferno\mods\
   ```
   Deve ficar assim:
   ```
   C:\Games\Dante's Inferno\mods\DanteHD\mod.toml
   C:\Games\Dante's Inferno\mods\DanteHD\textures\*.dds
   ```
3. Abra o jogo normalmente
4. No log (`C:\Users\Oliveira\Documents\dantes_inferno\logs`), procure a linha:
   ```
   ModLoader: 80 replacement textures in C:\Games\Dante's Inferno\mods
   ```

Se aparecer `0 replacement textures`, a pasta está no lugar errado.

## Como instalar (passo a passo)

1. **Feche o jogo** (senão o arquivo fica travado)
2. Copie a pasta `mods/DanteHD` inteira para dentro de `mods` do jogo:
   ```
   C:\Games\Dante's Inferno\mods\DanteHD\
   ```
   Dentro dela deve existir `mod.toml` e a pasta `textures` com os 80 `.dds`.
3. Abra o jogo normalmente
4. Confira o log em `C:\Users\Oliveira\Documents\dantes_inferno\logs`:
   ```
   ModLoader: 80 replacement textures in C:\Games\Dante's Inferno\mods
   ```
   Se aparecer `0 replacement textures`, a pasta está no nível errado
   (não pode ficar `mods\DanteHD\DanteHD`).
5. Desinstalar = apagar a pasta `mods\DanteHD`. Nenhum arquivo do jogo é alterado.

## Onde baixar

GitHub → aba **Code** → *Download ZIP*. Depois de extrair, use só a pasta
`mods/DanteHD` — o resto do ZIP (`texturas_originais/`, `docs/`) é material de
referência e não precisa ir pro jogo.

## Texturas originais

A pasta `texturas_originais/` tem os PNGs extraídos da ISO, sem modificação.
Servem para comparar, editar ou usar como base para novas versões.

## Detalhes técnicos

| Item | Valor |
|---|---|
| Origem | `bigfile0.viv` (3,0 GB) e `bigfile1.viv` (2,6 GB) da ISO Xbox 360 |
| Texturas no jogo | 4295 únicas |
| Texturas no mod | 80 (Dante) |
| Ampliação | 2x em cor e normal, 1x em especular |
| Formato | BC1 (cor sem alpha) / BC3 (com alpha e normal) |
| Hash | XXH3-64 do conteúdo original, semente = largura\|altura\|formato |

## Próximos passos possíveis

Expandir para cenários (Limbo, Luxúria, Gula, Ganância, Ira, Violência,
Fraude, Heresia) e inimigos.
