# Movimento

## Curvas

- **Entrada**: ease-out forte (`1-(1-u)^4`, expo-out). Chega rápido e assenta devagar — parece caro.
- **Saída**: ease-in (`u^2`, `u^3`), curta (0,15–0,3 s).
- **Câmera e transformações grandes**: ease-in-out (`io3`) de 0,5–1 s.
- **Evite**: linear em qualquer coisa que o olho acompanha; mola/quique exagerado (parece template); a mesma curva suave em tudo.

## Texto

- Entrada padrão premium: cada letra (ou palavra) sobe 10–20 px, sai de opacidade 0 e de **blur 10–16 px até 0**, com 0,02–0,05 s entre letras. Palavras de uma frase caem uma por batida de chimbal.
- Variações (use cada uma no máximo uma vez):
  - **Espaçamento fechando**: letras começam espalhadas e desfocadas e se juntam.
  - **Contador de rolo**: cada dígito é uma tira 0–9 que gira até o número, com desfoque vertical pela velocidade.
  - **Palavra que vira outra**: letras em comum deslizam pro lugar novo, as diferentes saem por cima e as novas entram por baixo ("posta" → "conta").
  - **Foco de câmera**: a frase inteira começa muito desfocada e "acerta o foco".
  - **Frase que se monta no centro**: cada palavra que chega reposiciona a linha pra continuar centralizada.
  - **Zoom dentro da letra**: a câmera centraliza o "o"/"O" e atravessa o miolo; do outro lado está a próxima cena (recorte com o contorno exato da letra, tirado da fonte com fontTools).
- Linhas de uma frase em duas linhas: entrelinha justa (~0,95–1,0 do tamanho da letra).
- Traço à mão (sublinhado/círculo): fino, em poucos lugares, cada um diferente. Nunca em tudo.

## Câmera

- A câmera **persegue** o que cada batida mostra: centraliza o elemento da vez, chega um pouco antes da ação.
- Zoom lento (1 → 1,05) em momentos parados dá vida sem chamar atenção.
- Proibido: tremer, dar soco na batida, girar. Se precisar de energia, ponha nos elementos (entrando nas batidas), não na câmera.

## Transições (continuidade)

- Componente cresce e vira a próxima tela (o retângulo anima posição, tamanho, raio e cor; o conteúdo antigo some em 0,1 s, o novo entra com blur).
- Algo encolhe e voa pra dentro de outro elemento (a foto vira o ícone da meta cumprida).
- A lista vira outra forma (linhas do ranking viram o pódio).
- A tela é inundada por uma cor que vem de um elemento (o card branco cresce e vira o fundo da próxima cena).
- Corte seco: só em rajadas de 2–3 planos de ~0,2 s nas batidas fortes, ou antes do logo.

## O que parece amador (evite)

- Partículas, confete, brilhos genéricos.
- Vídeo inteiro rodando dentro de um card por segundos.
- Texto espalhado pela tela (esquerda, direita, cantos) — mantenha no centro.
- Mesmo efeito repetido; tudo com a mesma duração; tela sempre em movimento sem respiro.
- Fonte fina demais em tamanho gigante; texto minúsculo que ninguém lê no celular.
