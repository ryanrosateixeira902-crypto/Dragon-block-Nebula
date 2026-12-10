# Status do projeto

Mod de texturas para **Dante's Inferno** rodando no port nativo do PC (**Hell's Gate**).

## Ambiente confirmado (pelo log do jogo)

| Item | Valor |
|---|---|
| Port | Hell's Gate `0.8.6-beta-hotfix` |
| Executavel | `C:\Games\Dante's Inferno\dantes_inferno.exe` |
| Pasta do jogo | `C:\Games\Dante's Inferno\game` |
| Pasta de mods | `C:\Games\Dante's Inferno\mods` |
| Renderer | `dante` (nativo) - suporta mods de textura |
| ModLoader | ativo, `0 replacement textures` (pasta vazia) |
| Hardware | Ryzen 5 4600G, video integrado, 15,7 GB RAM, 1366x768 @ 60 fps |

## Pipeline

```
PNG exportado (Texture Studio)  ->  processamento  ->  DDS + mipmaps  ->  mod  ->  teste no jogo
```

## Ferramentas verificadas

- `git clone` / `git push` no repositorio: OK
- Pillow 13.0 + numpy 2.3 + ImageMagick: OK
- Gerador de DDS BC1/BC3 com cadeia completa de mipmaps: OK (testado em 2048x2048, 12 niveis)
- Validador de header DDS: OK

## Pendente

- [ ] Texturas exportadas do jogo (PNG) - nao estao no repositorio ainda
- [ ] Montagem do mod com `mod.toml` + DDS
- [ ] Teste em jogo

## Como enviar as texturas

1. No seu PC: abrir `TextureStudio.exe`
   - Game folder: `C:\Games\Dante's Inferno\game`
   - Project folder: uma pasta vazia nova
   - Scan game -> filtrar `hero_*` -> Export selected
2. Compactar a pasta do projeto em ZIP
3. Neste repositorio: **Releases** -> *Create a new release* -> anexar o ZIP -> *Publish release*
   (o upload comum do site limita a 25 MB por arquivo; Releases aceita ate 2 GB)

## Observacoes tecnicas

- Formatos de DDS aceitos pelo jogo: RGBA8, BGRA8, BC1, BC2, BC3, BC4, BC5, BC7 (com ou sem mipmaps)
- Normal maps usam layout proprio: **X no canal alpha, Y no canal verde** - nao comprimir como imagem comum
- Sufixos: `_c` cor, `_ca` cor com alpha, `_n` normal, `_s` especular
- Mod nao altera arquivos originais: remover = apagar a pasta do mod
