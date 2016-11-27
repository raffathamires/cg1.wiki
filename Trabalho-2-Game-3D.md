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

> O cenário é composto por quatro objetos: um gato, uma mesa, uma esfera e um teapot. O jogador realiza o controle do personagem pelas teclas direcionais e controle da câmera pelas teclas numéricas de 1 a 6.

> O arquivo main.cpp é o arquivo que possui todo o código fonte do jogo e abaixo pode-se conferir mais detalhes de implementação.
> 
> **Modelagem Gato** - o personagem principal do jogo foi modelado através do instanciamento de primitivas, utilizando esferas e cones como primitivas principais.
> <pre>// Variaveis do gato
> GLint catX = 30;
> GLint catZ = 30;
> GLfloat catRotation = 90.0f;
> GLbyte direction  = 0;
> void drawCat() {
>   //Push
>   glPushMatrix();
>   //Gato
>   rotaciona();
>   glColor3f(0.5f,0.5f,0.4f); //Cor do gato
>   glTranslatef(catX,-10.0f,catZ); //Posicao inicial do gato
>   glScalef(0.5f,0.5f,0.5f); //Escala (Cabeca do gato)
>   glutSolidSphere(8,16,16); //Esfera (Cabeca do gato)
>   glRotatef(catRotation, 0.0f, 1.0f, 0.0f); //Rotacao do gato
>   //Fucinho
>   // cor, translacao, escala e cone do fucinho do gato [...]
>   //Olhos
>   // cor, translacao, escala e esferas dos olhos do gato [...]
>   //Orelhas
>   // cor, translacao, escala, rotacao e cones das orelhas do gato [...]
>   //Iris dos Olhos
>   // cor, translacao, escala, rotacao e esferas das iris  do gato [...]
>   //Pop
    glPopMatrix();
}</pre>
>  
> **Modelagem Teapot** - o objeto Teapot foi modelado através do método nativo da API do OpenGL chamado _glutSolidTeapot_.
> <pre>object {
 Cat
 scale 18.3
 rotate <0,-360*(clock+0.10),0>
 }</pre>
> 
> **Rotação da esfera** - foi incluído no _eixo y_ do atributo rotate o comando _360*clock_, no qual configura
que a esfera irá realizar uma rotação no sentido horário em torno do objeto central gato.
> <pre>sphere { <0,0,0>, 9
  texture { pigment{ rgb<1,0,0>}
  finish { diffuse 0.9
  phong 1}
  }
     translate<31.3, 0, 0>
     rotate <0,360*clock*2,0>
 }</pre>
> 
> **União dos objetos Gato e Esfera** - foi utilizado o comando _union_ para unificar a translação dos
dois objetos, assim fazendo o gato ser o objeto central e a esfera rotar em torno dele, mas sem fazer com que os dois objetos se colidam.
> <pre>union{
 object {
  Cat
   scale 18.3
   rotate <0,-360*(clock+0.10),0>
 }
 sphere { <0,0,0>, 9
   texture { pigment{ rgb<1,0,0> }
   finish { diffuse 0.9 phong 1 } }
 translate<31.3, 0, 0>
 rotate <0,360*clock*2,0>
 }
 translate<-20,0,0>
 }</pre>
> 
> **Geração dos frames** - através do arquivo .ini, a ferramenta gera o frame inicial (1) e incrementa o parâmetro
do clock setado na variável rotate até o último frame setado no _"Final Frame"_(150).
> <pre>Antialias=On
Antialias_Threshold=0.3
Antialias_Depth=3
Input_File_Name=desk.pov
Initial_Frame=1
Final_Frame=150
Initial_Clock=0
Final_Clock=1
Cyclic_Animation=on
Pause_when_Done=off</pre>
>

### Geração do Vídeo

> Após a renderização dos 150 frames, foi utilizada a ferramenta Movie Maker para a criação do vídeo e definido
a transição entre frames de 0,03 segundos.
> Como a temática do vídeo é um gato aterrorizante, foi incluído no projeto a sonorização do filme Psicose e
então foi gerado um **vídeo** de 5 segundos que pode ser conferido clicando na imagem abaixo.

[![](http://i.imgur.com/IeW9GrI.png =188x156)](https://youtu.be/1q2f6gtvxuk)

### Conclusão

> Com este projeto foi possível aprender a manipular a ferramenta POV-Ray e compreender como é realizada
a movimentação dos objetos e câmera em animações de computação gráfica.
> Também foi possível compreender como a renderização de imagens gera os frames destas animações.

### Referências
> - Biblioteca OpenGL/GLUT: [OpenGL](https://www.opengl.org/resources/libraries/glut/)
> - Biblioteca MinGW: [MinGW](https://sourceforge.net/projects/mingw/files/)
> - Gravação GamePlay com ferramenta Fraps: [Fraps](http://www.fraps.com/download.phpm)
> - Resolução de dúvidas: [Fórum OpenGL](https://www.opengl.org/discussion_boards/forum.php)
> - OpenGL - Uma abordagem prática e objetiva; COHEN, Marcelo; MANSSOUR, Isabel Harb; Novatec Editora

### [Relatório PDF](https://github.com/raffathamires/cg1/blob/master/T1.2%20-%20Rendering.pdf)
### [Código Completo](https://github.com/raffathamires/cg1/blob/master/T1.2%20-%20Rendering.zip)
