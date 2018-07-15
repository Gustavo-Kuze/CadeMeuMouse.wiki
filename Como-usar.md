# Como funciona
É muito simples utilizar o CadeMeuMouse. Tudo que você precisa fazer, são movimentos circulares. Note que a velocidade necessária para fazê-lo funcionar, é relativa ao "intervalo entre varreduras" (100 por padrão) e "modo de sensibilidade" (normal por padrão) que você definiu nas configurações, então continue tentando em diferentes velocidades e tamanhos de circulo que o cursor irá aparecer eventualmente!
Caso você esteja pressionando algum botão principal do mouse (esquerdo, do meio ou direito), o cursor não irá ser redimensionado.

# Instalação
_**Atenção!**_: Antes de mais nada, faça o download na aba de <a href="https://github.com/Gustavo-Kuze/CadeMeuMouse/releases">Releases</a>.

1. Após fazer o download e extrair o arquivo, dê dois cliques para abrir o instalador
2. Na tela que se abre, você terá a opção de escolher onde o programa será instalado, como mostra a figura abaixo:

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/3.PNG" width="900"/>;

3. Clique em instalar e aguarde que o progresso seja finalizado, para em seguida clicar em finalizar
4. Clique duas vezes no ícone do [CadeMeuMouse](https://github.com/Gustavo-Kuze/CadeMeuMouse) para abrir o programa.

_**Obs:**_ Caso ocorra algum erro durante sua execução, por favor reinicie o programa como _administrador_

***


# Janela de configurações
### Como acessar

1. Ao iniciar o programa estará habilitado automaticamente(ícone verde),

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/6.PNG" width="430"/>

 caso queira desabilitá-lo para ter acesso ao menu de contexto, clique duas vezes sobre o ícone na bandeja do sistema. O ícone ficará vermelho, como indica a figura

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/7.PNG" width="430"/>

2. Agora você tem acesso ao menu de contexto e pode acessar as configurações do programa

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/8.png" width="900"/>


3. A janela de configurações é semelhante à mostrada na figura abaixo, podendo mostrar seu idioma em Inglês para o caso de você não estar utilizando um sistema localizado como pt-BR

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/9.PNG" width="900"/>

## Como funcionam as configurações do CadeMeuMouse
A primeira vez que você iniciar o CadeMeuMouse, ele irá criar um arquivo JSON na pasta `[instalação]\resources\settings\cademeumouse.json` com os parâmetros padrão de funcionamento, e logo em seguida carregar estes dados na memória para um acesso rápido durante sua execução. Este carregamento acontece _sempre_, mesmo quando as configurações já tiverem sido alteradas por você.

- **Modo de sensibilidade**: A diferença entre os modos de sensibilidade é o número de vezes que você precisa sacudir o mouse para que ele seja ampliado. Esse número varia de acordo com a velocidade que você faz os movimentos circulares.
- **Intervalo entre varreduras**: A detecção de movimentos do CadeMeuMouse, aguarda um número predefinido de milésimos de segundo (100 por padrão), para que ele possa comparar entre os pontos do mouse. Essa configuração é a predefinição deste aguardo.
- **Tempo de permanência do cursor após a animação**: Quanto tempo o mouse continua na tela após ampliado.
- **Tamanho inicial da animação** e **Tamanho final da animação**: É o tamanho da imagem antes e depois de ser ampliada. O tamanho máximo é 600, em decorrência da forma como o CadeMeuMouse trabalha com a janela.
- **Iniciar CadeMeuMouse junto do Windows**: Quando habilitado (selecionado), inicia o programa no arranque do sistema.
- **Imagem do cursor**: Nessa configuração você pode escolher uma imagem customizada para ser mostrada quando o cursor é ampliado na tela! 
_**Obs**_: Note que quando maior a variedade ou densidade de cores da imagem, mais ela irá demorar para que a animação seja finalizada. Então opte sempre por imagens PNG com poucas cores, para uma melhor experiência.
    