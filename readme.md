🃏 YU-GI-OH – Mini Duel Game ⚔️

Um mini jogo interativo inspirado no universo Yu-Gi-Oh!, onde o jogador enfrenta o computador em duelos rápidos de cartas!
A mecânica é baseada em uma versão temática de Pedra, Papel e Tesoura, com cartas lendárias como Blue-Eyes White Dragon, Dark Magician e Exodia the Forbidden One 🐉✨

🎮 Demonstração

O jogador escolhe uma carta, o computador seleciona outra aleatoriamente, e o duelo é decidido com base nos atributos de cada carta.
O placar acompanha suas vitórias e derrotas durante o duelo.

🧩 Funcionalidades

✅ Interface dinâmica com animações em vídeo ao fundo.
✅ Sistema de pontuação automática (vitórias e derrotas).
✅ Seleção interativa de cartas com visual clássico de Yu-Gi-Oh.
✅ Mão de 5 cartas aleatórias para jogador e computador.
✅ Botão de reinício do duelo após cada rodada.
✅ Efeitos visuais e tipografia estilo 8-bit retrô.

⚙️ Estrutura do Projeto
📁 projeto-yugioh/
├── index.html
├── src/
│   ├── assets/
│   │   ├── video/
│   │   │   └── yugi.mp4
│   │   ├── icons/
│   │   │   ├── card-back.png
│   │   │   ├── dragon.png
│   │   │   ├── magician.png
│   │   │   ├── exodia.png
│   │   │   └── millenium2.png
│   ├── scripts/
│   │   └── engine.js
│   └── styles/
│       ├── reset.css
│       ├── buttons.css
│       ├── containers_and_frames.css
│       └── main.css

💻 Tecnologias Utilizadas
Tecnologia	Função
HTML5	Estrutura do jogo
CSS3	Estilização, animações e layout responsivo
JavaScript (ES6)	Lógica do jogo e manipulação do DOM
Google Fonts (Press Start 2P)	Tipografia retrô inspirada em jogos clássicos
🧠 Mecânica do Jogo

As cartas seguem uma lógica de força cíclica parecida com “Pedra, Papel e Tesoura”:

Carta	Tipo	Ganha de	Perde para
🐉 Blue-Eyes White Dragon	Paper	Dark Magician (Rock)	Exodia (Scissors)
🧙‍♂️ Dark Magician	Rock	Exodia (Scissors)	Blue-Eyes (Paper)
🕹️ Exodia the Forbidden One	Scissors	Blue-Eyes (Paper)	Dark Magician (Rock)
🕹️ Como Jogar

Abra o arquivo index.html em seu navegador.

O jogo exibirá sua mão com 5 cartas aleatórias.

Passe o mouse sobre uma carta para ver seus detalhes.

Clique em uma carta para jogar contra o computador.

O computador escolhe automaticamente uma carta.

Veja o resultado (Vitória, Derrota ou Empate).

Clique em “Próximo Duelo” para jogar novamente.

🧩 Funções Principais (Resumo do engine.js)
Função	Descrição
init()	Inicializa o jogo e desenha as mãos de cartas
drawCards()	Cria as cartas na tela de forma aleatória
createCardImage()	Gera cada carta com eventos de clique e hover
setCardsField()	Exibe as cartas selecionadas no campo e calcula o resultado
checkDuelResult()	Aplica a lógica de vitória/derrota baseada nos tipos
updateScore()	Atualiza o placar na interface
resetDuel()	Reinicia o duelo mantendo o placar
drawSlectedCard()	Mostra os detalhes da carta no painel esquerdo
🎨 Design e Experiência

Tema visual: Yu-Gi-Oh retrô com molduras douradas e efeitos clássicos.

Tipografia pixelada: dá o toque nostálgico dos jogos antigos.

Fundo em vídeo: cria um ambiente dinâmico e imersivo.

Cores e bordas temáticas: realçam o estilo RPG de cartas.

🚀 Como Executar Localmente

Clone ou baixe o projeto:

git clone https://github.com/seu-usuario/projeto-yugioh.git


Acesse a pasta:

cd projeto-yugioh


Abra o arquivo index.html em qualquer navegador moderno.

💡 Dica: para melhor experiência, use o Google Chrome ou Edge, e mantenha o som do vídeo ativado se quiser o clima completo!

👨‍💻 Autor

Desenvolvido por: Bruna Renner com os ensinamentos do Felipão da Dio-me
💼 Projeto de estudo e prática em JavaScript, lógica de jogos e manipulação de DOM.

🏆 Licença

Este projeto é de uso livre para fins educacionais e não possui vínculo oficial com a marca Yu-Gi-Oh! ou Konami.