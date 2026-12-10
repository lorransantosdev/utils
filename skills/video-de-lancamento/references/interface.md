# Interface do produto

## De onde tirar

- **Código do app** (melhor): leia os componentes da feature (cards, botões, folhas, listas), as cores do tema, raios, tamanhos de fonte e os textos reais do arquivo de tradução. Ícones: se o app usa uma biblioteca (Phosphor, SF Symbols, Lucide), extraia os SVGs dela.
- **Prints**: meça proporções e copie textos exatamente. Reconstrua em HTML/CSS — nunca cole o print parado.
- Nunca use dados reais de clientes. Nomes e fotos de perfil devem ser de quem autorizou ou fictícios.

## Escala

- Componentes de celular em vídeo 1920×1080: 1 pt do app ≈ 2,2–2,6 px. Um card de 360 pt vira ~860 px.
- Em 9:16 o card ocupa ~80% da largura; mantenha tudo dentro da área segura.

## A história contada pela interface

Monte a jornada do usuário como uma tomada só, por exemplo:

1. O card da feature sobe e se abre na tela dela (o título "voa" com a capa).
2. A lista de benefícios/regras entra item por item nas batidas.
3. Um **dedo** (círculo cinza translúcido com anel) aparece, aperta o botão principal: o botão afunda 3%, mostra "Carregando..." com spinner e depois a confirmação com ✓.
4. O botão **cresce e vira** a próxima tela (folha, modal, câmera).
5. Cada ação gera a próxima: a foto tirada vira o post, o post publicado voa pro item que ele completa, o item completo dispara o progresso.
6. O resultado final (ranking, conquista, número) fecha a história e passa pras palavras de impacto + logo.

## Detalhes que vendem

- Estados reais: carregando, sucesso, vazio → cheio.
- Notificações no estilo do sistema (sem som, deslizando de cima, empilhando).
- Contadores que sobem até o valor final e travam na batida.
- Linha do usuário destacada ("Você") e subindo de posição nas batidas.
- Quando a cena troca de fundo, faça a nova cena "casar no pixel" com a anterior (mesma posição e tamanho do elemento que carrega a transição).
