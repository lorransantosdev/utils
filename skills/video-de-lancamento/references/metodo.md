# Método completo

## 1. Brief (pergunte, não suponha)

- O que é a feature/produto em uma frase, e a **ação principal** do usuário (ex.: "criar a conta e enviar a primeira foto").
- Para quem é, e onde vai ser postado (YouTube/X = 16:9; Instagram/TikTok = 9:16; site = os dois).
- Duração (padrão 30–45 s), idioma e o nome exato da feature.
- Materiais: prints das telas (ou o repositório do app), logo, fonte da marca, música, vídeos/fotos próprios que podem entrar, 1–3 referências.
- O que **não** pode aparecer (dados reais de clientes, preços que vão mudar, cores proibidas).

## 2. Decupar a referência

```bash
ffmpeg -i ref.mp4 -vf "fps=4,scale=320:-2" quadros/f_%03d.jpg     # depois junte numa folha de contato e olhe
ffmpeg -i ref.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null - 2>&1 | grep pts_time   # cortes secos
```

Anote: duração média e variação dos planos (planos todos iguais = cara de slide), quanto tempo a tela fica quase parada (as pausas é que fazem as batidas baterem), tamanho do texto vs. tela, como cada cena **passa** pra seguinte, paleta, e se há interface, gente, ou só tipografia.

## 3. Música

- Use faixa liberada (YouTube Audio Library, Pixabay, NCS) ou a que a pessoa mandar e se responsabilizar.
- Meça BPM e as batidas. Com Python: `librosa.beat.beat_track` e, para separar bateria, `demucs` → onsets de kick/caixa/chimbal.
- Edite a música em **compassos inteiros** para caber na duração (cortes no início do compasso, crossfade de ~4 ms).
- Marque: o drop, quebras sem bateria (bom pra momentos calmos/explicativos), a volta da bateria (virada principal) e as batidas finais (bom pra 2–3 palavras de impacto + logo).

## 4. Roteiro de batidas

Tabela antes de qualquer código:

| tempo | música | tela | o que passa pra próxima |
|---|---|---|---|
| 0–3,4 | intro | nome da feature entrando letra a letra | a câmera entra numa letra |
| 3,4 | drop | ... | ... |

Regras do roteiro:
- Varie a duração dos planos (0,2 s numa rajada, 2–3 s numa explicação).
- Pelo menos um momento de respiro (tela calma) — é ele que faz os impactos baterem.
- Uma história só: a jornada do usuário com a feature, do primeiro toque ao resultado.
- Abra com algo que prende no 1º segundo (contagem, palavra grande, movimento forte) e feche com 2–3 palavras na batida + logo.

## 5. Ideias centrais

Antes de construir, proponha 2–3 ideias que mudam o vídeo inteiro (não 3 variações da mesma):
- **Um componente vira tudo**: o botão principal cresce e vira cada tela seguinte.
- **A câmera atravessa a interface**: tudo está num "mundo" contínuo e a câmera viaja por ele.
- **Antes/depois**: o jeito antigo (bagunçado) se organiza na interface nova.
Escolhida a ideia, todas as transições obedecem a ela.

## 6. Construção (HyperFrames)

```bash
npx hyperframes init meu-lancamento && cd meu-lancamento
npx hyperframes snapshot --at 1.5,4.2,9.8     # quadros pra conferir
npx hyperframes render --fps 60 --output render.mp4
```

- **Tudo é função do tempo**: um `render(t)` que posiciona cada elemento a partir de `t`. Nada de estado acumulado (o render é paralelo e pula quadros).
- Organize por cenas (`[início, fim, função]`), cada uma com sua câmera (`translate + scale` num container).
- Helpers que valem a pena: `pr(t,a,b)` (progresso 0–1), curvas de easing (`o3`, `o4`, `io3`, `expo`), `lerp`, keyframes `[[t, valor, curva]]`.
- Vídeos: elemento `<video class="clip" data-start data-duration muted>` dentro de um container com `object-fit: cover`. Re-tempe e trate os clipes antes (ffmpeg/numpy: P&B, contraste, grão, 60 fps).
- Fontes locais com `@font-face` (o render não tem internet confiável).

## 7. Feedback e versões

- Copie as fontes para `_v1/`, `_v2/`... antes de cada rodada.
- Mude só o que foi apontado. Se o pedido for ambíguo ("mais premium"), proponha 2 caminhos curtos e pergunte.
- Anote cada preferência que a pessoa revelar (tamanho de texto, efeitos que ela ama/odeia) e aplique daí pra frente.
