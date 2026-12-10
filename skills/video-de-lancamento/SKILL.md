---
name: video-de-lancamento
description: Cria vídeos de lançamento premium de app, feature ou produto (nível Apple/Linear) com Claude Code — interface real do produto virando uma coisa na outra, tipografia na batida da música, câmera lisa, som de interface, entrega em 16:9 e 9:16. Use quando pedirem vídeo de lançamento, launch video, teaser de feature, vídeo de produto, motion de app, "vídeo igual ao da Apple", anúncio de funcionalidade, ou quiserem transformar prints/telas do app num filme — mesmo sem dizer "lançamento".
---

# Vídeo de lançamento premium

Você vai editar um vídeo de lançamento de 15–50 s que pareça feito por estúdio. O que separa o premium do amador não é efeito: é **continuidade** (tudo nasce do que veio antes), **ritmo** (a música manda), **contenção** (pouco texto, um truque de cada vez) e **a interface de verdade** do produto.

Ferramenta padrão: **HyperFrames** (HTML → vídeo, `npx hyperframes`; precisa de Node.js 22+ e ffmpeg — se faltarem, ajude a pessoa a instalar antes de começar). Se ela não estiver disponível, qualquer stack em que cada quadro seja função do tempo serve (Remotion, canvas + ffmpeg). Leia `references/` conforme precisar:

- `references/metodo.md` — o passo a passo completo, do brief ao render.
- `references/movimento.md` — curvas, entradas de texto, câmera, transições que funcionam e as que parecem template.
- `references/interface.md` — como reconstruir a UI do produto e fazer um componente virar o outro.
- `references/som-e-entrega.md` — trilha, efeitos sonoros, loudness, formatos, área segura das redes.
- `references/clipes-gerados.md` — gerar clipes cinematográficos com IA (Higgsfield, Seedance, Kling, Veo) por MCP.
- `references/checklist.md` — conferência antes de mostrar.

## Regras que não se quebram

1. **Pergunte antes de começar o que só a pessoa sabe:** o que é a feature (em 1 frase), qual a ação principal do usuário, o público, a duração, o formato (16:9, 9:16 ou os dois), e peça **prints ou o código do app**, **a música** e **1–3 vídeos de referência** que ela ama. Pergunte também se ela tem um serviço de vídeo com IA conectado por MCP (Higgsfield etc.) para gerar clipes. Não invente funcionalidade.
2. **Estude a referência antes de criar.** Extraia quadros (ffmpeg, 4 por segundo), monte uma folha de contato e anote em números: quanto tempo cada plano dura, onde há cortes secos, quanto tempo a tela fica parada, tamanho do texto em relação à tela, cores, como cada cena passa pra próxima. Use a referência como inspiração de ritmo e estilo.
3. **Música primeiro.** Meça BPM e batidas (kick, caixa, chimbal) e monte a linha do tempo em cima delas. Cada mudança importante cai numa batida; a volta da bateria depois de uma quebra é o melhor lugar pra virada principal.
4. **Continuidade acima de tudo.** Nenhuma cena simplesmente some pra outra aparecer. Sempre algo sobrevive e se transforma: o botão cresce e vira a próxima tela, a foto encolhe e vira o post, a linha da lista vira o pódio, a câmera entra numa letra e do outro lado está a próxima cena. Corte seco só em rajada de impacto ou no fim.
5. **Interface real.** Use os textos, botões, ícones e fluxo que existem no produto (leia o código ou os prints). UI inventada parece genérica. Reconstrua em HTML/CSS a partir dos prints — nada de print estático colado.
6. **Um truque, uma vez.** Zoom dentro da letra, rolo de números, palavra que vira outra: cada efeito aparece no máximo uma vez no vídeo. O mesmo efeito repetido parece preguiça.
7. **Texto: pouco, centralizado e no tamanho certo.** Em 1920×1080: frase de destaque ~100–120 px, palavra de impacto ~170–200 px, legenda/UI ~30–40 px (no 9:16, a mesma escala relativa à largura). Abaixo disso some no celular; acima disso fica gritado e barato. Fonte do sistema/da marca em peso médio (500–600), nunca fina demais.
8. **Texto nunca aparece pronto.** Entra letra por letra ou palavra por palavra, subindo de leve e saindo do desfoque (blur → nítido). É a entrada mais "premium" e a que as pessoas mais gostam.
9. **Câmera lisa.** Movimentos suaves (ease in-out), seguindo o que importa. Nada de tremor, soco de câmera na batida ou rotação — o ritmo vem dos elementos entrando nas batidas, não da câmera chacoalhando.
10. **Cor contida.** Uma paleta curta (ex.: preto e branco + a cor real das fotos/telas). Destaque de cor só onde tem significado.
11. **Mostre quadros, não descreva.** Depois de cada mudança, tire snapshots dos momentos alterados e olhe antes de renderizar. Corrija o que estiver cortado, sobreposto ou fora da área segura.
12. **Ajuste só o que foi pedido.** Quando a pessoa der feedback, mude aquilo e preserve o que ela já aprovou. Guarde uma cópia de cada versão.

## Fluxo curto

1. Brief + materiais (regra 1).
2. Decupar referência (regra 2) e medir a música (regra 3).
3. Roteiro de batidas: tabela `tempo · o que aparece · o que se move · o que passa pra próxima cena`.
4. Proponha 2–3 ideias centrais diferentes em uma frase cada (ex.: "o botão de entrar vira tudo", "a câmera atravessa a interface", "um número que cresce o filme inteiro") e deixe a pessoa escolher.
5. Construa cena por cena, conferindo quadros.
6. Clipes: se houver um serviço de vídeo com IA conectado, gere 3–8 clipes curtos no estilo do filme (mostre o custo e peça ok antes) — `references/clipes-gerados.md`.
7. Som: trilha + efeitos sutis de interface (clique no toque, obturador na foto, "pop" em conquistas). Mixagem em -14 a -16 LUFS.
8. Render 1080p (16:9 e/ou 1080×1920), conferir folha de contato do vídeo inteiro, entregar com nome sem acento/espaço.

Detalhes de cada passo em `references/metodo.md`.
