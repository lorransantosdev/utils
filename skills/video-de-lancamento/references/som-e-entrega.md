# Som e entrega

## Efeitos sonoros

- Menos é mais: um som por ação importante, não por evento.
- Toque → clique suave. Foto → obturador. Conquista/meta → "pop" curto. Transição grande → whoosh leve. Contagem subindo → tique em sequência.
- Notificações aparecendo: em geral **sem som** (o som de notificação real incomoda).
- Volume dos efeitos 10–20 dB abaixo da música; nada de pico estourando.
- Use bibliotecas com licença livre (Kenney, Pixabay SFX, freesound CC0). Não redistribua pacotes pagos.

## Mixagem

- Abaixe a música (~-6 dB) só quando um som específico precisa aparecer (ex.: contagem do começo).
- Loudness final: -14 a -16 LUFS integrado, pico verdadeiro ≤ -1 dBTP (ffmpeg `loudnorm` em duas passadas).

## Formatos

- 16:9: 1920×1080, 60 fps (ou 30). 9:16: 1080×1920.
- Para 9:16, **recomponha**, não recorte: refaça os planos a partir de fontes verticais quando existirem, reposicione cada cena e reenquadre a câmera.
- Área segura no 9:16 (Instagram/TikTok): conteúdo importante entre y 250 e 1500 e x 90–940 (o topo tem a barra; embaixo, legenda e botões).
- Exporte H.264, `yuv420p`, `-movflags +faststart`. Nomes sem acento, espaço ou parênteses (AirDrop e upload quebram com eles).
- Cópia leve pra mandar no celular: ~4 Mbps.
- Música comercial pode bloquear o vídeo em algumas plataformas — prefira faixas liberadas.
