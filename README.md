# PyDOOM

Projeto de Estudo: Uma versão de Doom que roda em Python, usando Pygame!
Baseado na [série de tutoriais pelo Coder Space](https://youtube.com/playlist?list=PLi77irUVkDasNAYQPr3N8nVcJLQAlANva&si=MZWF8rbvM0PHNsRK) no Youtube. 

> (OBS.: Essa série só detalha como fazer a parte de renderização, é um map
> viewer.)

No momento consiste em um leitor de arquivos WAD (o formato de arquivo dos mapas de Doom) e os mostra na tela. O formato WAD tem 3 containers principais, sendo o Header, os Lumps (assets do jogo) e o Directory. Esse programa faz o parsing desse formato usando `struct.unpack`, que converte os valores binários do arquivo original em valores legíveis para o Python. É o começo da engine do jogo, basicamente (o .WAD de Doom1 vem incluso :D).

Dentro do `main.py`, dá pra editar o valor do mapa procurado dentro do header (e.g.: "E1M1" pro primeiro mapa do jogo, "E1M3" pro terceiro, etc.)
