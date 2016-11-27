### Descrição
> O trabalho proposto consiste em fazer um jogo 3D utilizando a biblioteca OpenGL/GLUT e os conceitos adquiridos ao longo do semestre. O OpenGL é uma API utilizada na computação gráfica, para desenvolvimento de aplicativos gráficos, ambientes 2D/3D, jogos, entre outros.

> Para desenvolvimento do jogo, foi dada continuidade na temática utilizada no projeto de rendering 
[projeto de rendering](https://github.com/raffathamires/cg1/wiki/Trabalho-1.2---Rendering-Anima%C3%A7%C3%A3o) da disciplina de Computação Gráfica I.

> Regras do jogo:
> - Objetivo: empurrar o teapot para fora dos limites da mesa;
> - O jogador perde a partida se o gato ultrapassar os limites da mesa ou tocar em uma esfera;
> - Cada teapot derrubado é pontuado 100 pontos;
> - A cada 500 pontos acumulados, o jogador sobe um level e também aumenta o nível de dificuldade da partida (velocidade do gato e obstáculos na mesa);
> - Controle do gato é feito pelas teclas direcionais (UP, DOWN, LEFT, RIGHT);
> - Controle da câmera é feito pelas teclas numéricas (1, 2, 3, 4, 5, 6).

### Análise do Código

> O cenário é composto por quatro objetos: um gato, uma mesa de escritório, uma esfera e um teapot. O jogador realiza o controle do personagem pelas teclas direcionais e controle da câmera pelas teclas numéricas de 1 a 6.

> O arquivo main.cpp é o arquivo que possui todo o código fonte do jogo e abaixo pode-se conferir mais detalhes de implementação.
