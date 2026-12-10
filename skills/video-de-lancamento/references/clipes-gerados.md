# Clipes gerados por IA (Higgsfield, Seedance, Kling, Veo…)

Vídeo de lançamento fica muito mais cinematográfico com 3–8 clipes curtos de "mundo real" (atleta correndo, mão tocando o celular, luz de academia, cidade à noite). **Gere esses clipes** por um serviço de vídeo com IA conectado ao Claude por MCP.

## Conectar

- Use um serviço com servidor MCP (ex.: Higgsfield, que dá acesso a modelos como Seedance, Kling e Veo; ou fal.ai/Replicate). Siga a página de MCP do serviço para adicionar no Claude Code (`claude mcp add ...` ou em Configurações → Conectores) e faça login na sua conta.
- Antes do primeiro uso, liste os modelos e os preços pelo próprio MCP. **Sempre mostre o custo estimado e peça um "ok" antes de gerar** — geração gasta créditos da pessoa. Nunca repita uma geração "pra tentar de novo" sem perguntar.
- Se a pessoa não tiver nenhum serviço conectado, siga sem clipes gerados (só interface + tipografia) e diga que dá pra adicionar depois.

## Quando gerar

- Rajadas de 2–3 cortes de ~0,2 s nas batidas fortes.
- Fundo atrás de uma frase (com escurecimento), ou dentro de um componente (a câmera do app mostrando "ao vivo", a capa de um card).
- Um plano-herói de 2–3 s na abertura ou no fechamento.
- Não gere: a interface do app (essa é reconstruída de verdade), texto/logos dentro do vídeo (a IA erra letras), rostos de pessoas reais ou famosas.

## Como pedir (prompt)

Escreva cada prompt como um plano de câmera, em inglês, com:
1. **Sujeito e ação** concreta ("a female athlete pushes a heavy sled across a dark gym floor").
2. **Câmera**: lente e movimento ("low angle, 35mm, slow push-in", "locked-off", "handheld tracking").
3. **Luz e cor**: igual à paleta do vídeo ("high-contrast black and white, hard side light, film grain").
4. **Duração e formato**: 3–5 s; 16:9 para horizontal, 9:16 para vertical (gere no formato final, não recorte).
5. **O que evitar**: "no text, no logos, no watermark, no slow motion artifacts, no extra limbs".

Mantenha um "estilo base" igual em todos os prompts (mesma luz, mesma cor, mesma lente) para os clipes parecerem do mesmo filme. Use imagem de referência (primeiro quadro) quando o modelo aceitar, para consistência.

## Depois de gerar

- Assista cada clipe (extraia quadros) e descarte os com mãos/rostos deformados, física estranha ou cara de "IA genérica". Melhor 3 clipes bons que 8 médios.
- Trate todos igual (ffmpeg): mesma cor (ex.: P&B com contraste), grão leve, 60 fps, corte só o trecho mais estável e forte de cada um (0,2–1 s quase sempre basta).
- Nunca repita um clipe no mesmo vídeo.
- Guarde o prompt de cada clipe junto do arquivo, pra refazer igual se a pessoa pedir ajuste.
