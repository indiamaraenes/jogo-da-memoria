# Jogo da Memória

Jogo da memória em HTML, CSS e JavaScript, publicado em https://jogo-da-memoria-iaenes.vercel.app. O objetivo é encontrar todos os pares de cartas iguais: as cartas mostram letras de A a Z, embaralhadas a cada partida.

## Como jogar

1. Clique em uma carta para virá-la e ver a letra.
2. Clique em uma segunda carta. Se as letras forem iguais, o par fica virado; se forem diferentes, as duas cartas voltam a ficar viradas para baixo após um curto intervalo.
3. Encontre todos os pares para vencer. Ao vencer, aparece um modal de parabéns com o tempo, o número de movimentos e o recorde da dificuldade, e o botão **Jogar novamente**.
4. Para começar de novo a qualquer momento, clique em **Reiniciar**. O cronômetro só começa a contar no primeiro movimento.

## Dificuldades

Escolha a dificuldade no seletor, antes ou durante a partida (trocar a dificuldade reinicia o jogo):

| Dificuldade | Pares |
|---|---|
| Fácil | 6 |
| Normal | 8 |
| Intermediário | 10 |
| Clássico | 12 |
| Avançado | 15 |
| Difícil | 20 |
| Insano | 26 |

A dificuldade padrão é **Clássico**, com 12 pares.

## Recursos

- **Contador de movimentos**: cada par de cartas viradas conta como um movimento.
- **Cronômetro**: mostra o tempo da partida no formato `MM:SS` e só começa no primeiro movimento.
- **Recorde por dificuldade**: o melhor tempo de cada dificuldade fica salvo no navegador (localStorage) e é exibido no painel e no modal de vitória; quando o tempo é melhor que o recorde anterior, o modal informa que é um novo recorde.
- **Cartas acessíveis por teclado**: as cartas podem ser viradas com Enter ou Espaço, e o modal de vitória pode ser fechado com Esc ou clicando fora dele.
- **Layout responsivo**: o tabuleiro é dimensionado para caber na altura disponível da janela, sem rolagem.

## Tecnologias utilizadas

- **HTML5** (`index.html`): estrutura da página, seletor de dificuldade, painel com movimentos, tempo e recorde, tabuleiro e modal de vitória.
- **CSS** (`style.css`): visual do jogo, incluindo a animação de virar as cartas.
- **JavaScript** (`script.js`): embaralhamento das cartas, virada e comparação dos pares, contagem de movimentos, cronômetro e recorde salvo no navegador.
- **Google Fonts**: fontes Noto Sans JP e Noto Serif JP.

## Estrutura do projeto

```plaintext
├── index.html  # Página do jogo
├── style.css   # Estilos e animação das cartas
├── script.js   # Lógica do jogo
└── README.md   # Documentação do projeto
```

## Como executar

Não há instalação nem build: basta abrir o arquivo `index.html` no navegador, ou acessar a versão publicada em https://jogo-da-memoria-iaenes.vercel.app.

## Origem

O jogo foi criado a partir de um Pen no CodePen de Indiamara Enes: https://codepen.io/indiamaraenes/pen/MYaoNKY
