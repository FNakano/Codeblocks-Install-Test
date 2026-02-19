# Codeblocks: Instalação e teste

Este tutorial apresenta uma forma de instalar e testar Code:blocks com um compilador da linguagem C até a execução de um programa simples escrito em C. 

## Introdução

Code:blocks é um ambiente integrado de desenvolvimento (*Integrated Development Environment - IDE*). Ambientes integrados agilizam processos como compilação, execução e depuração de programas. Por outro lado, ambientes integrados obrigam o programador a organizar o código-fonte, às vezes, de maneira inconveniente, por exemplo, em uma estrutura de diretórios e sub-diretórios diferente da especificada pelo cliente.

A estrutura de diretórios e sub-diretórios é um elemento do que, no code:blocks, são chamados Projetos.

Uma particularidade do code:blocks é a separação entre a IDE e o compilador. Isto permite o uso de vários compiladores. Por outro lado, nenhum compilador específico é instalado quando code:blocks é instalado, por exemplo, através de winget.

Winget é o instalador de aplicativos do Windows. Será através dele que code:blocks será instalado neste tutorial.

## Procedimento

Nesta seção serão apresentados os passos para instalação do compilador, do code:blocks, a criação de um Projeto e a execução do programa-exemplo desse Projeto.

1. Abrir um prompt de comando em modo administrador;
2. Instalar o compilador C com o comando: `winget install --silent --accept-source-agreements --accept-package-agreements --disable-interactivity --id=BrechtSanders.WinLibs.POSIX.UCRT -e`
3. Instalar code:blocks com o comando: `winget install --silent --accept-source-agreements --accept-package-agreements --disable-interactivity --id=CodeBlocks.CodeBlocks -e`
   - Com esses comandos os ícones da área de trabalho e do menu iniciar não são criados
4. Executar o code:blocks, para o programa detectar o compilador C - mensagem *GNU GCC compiler …… Detected* na janela. O comando a digitar no prompt é `codeblocks`. Veja captura de tela abaixo.

![](./4949605348427893697.jpg)

1. No code:blocks, escolher o menu File, ítem New, ítem Project [Captura de Tela](./4949605348427893702.jpg)
2. Clique sobre o ítem - isto abre um pop-up. Escolha Console Application [Captura de tela](./4949605348427893703.jpg)
3. Clique no botão Go - isto abre o assistente de configuração de aplicação para console [Captura de Tela](./4949605348427893704.jpg)
4. Clique em Next - isto abre um pop-up para selecionar a linguagem, escolha C [Captura de tela](./4949605348427893705.jpg)
5. Clique em Next - isto abre um pop-up [Captura de tela](./4949605348427893708.jpg)
6. Preencha o campo Project Title com o nome que desejar, clique no botão com reticências, crie uma nova pasta (botão direito do mouse). O projeto será criado nessa pasta [Captura de tela](./4949605348427893707.jpg)  
7. Clique em Selecionar pasta - isto fecha o pop-up  [Captura de Tela](./4949605348427893708.jpg)
8. Clique em Next - isto abre um pop-up, deixe as configurações como estão [Captura de Tela](./4949605348427893709.jpg)
9. Clique em Finish - isto cria a estrutura de diretórios. Navegue pelos diretórios no frame Management à esquerda do editor de texto. [Captura de Tela](./4949605348427893700.jpg)
10. No diretório *Sources* há um arquivo de nome `main.c` contendo um olá mundo. [Captura de Tela](./4949605348427893701.jpg)
11. Clique no botão *Build and Run* (engrenagem e play) - o programa é compilado e executado, um prompt é aberto e a mensagem é mostrada.  [Captura de Tela](./4949605348427893706.jpg) 

## Comentários e Correções

Caso tenha alguma sugestão ou comentário, no menu do alto da página use *Discussions*. Caso queira informar um erro, no menu do alto da página use *Issues*. Caso queira propor uma nova versão para este documento, faça *Pull Request*. Nos três casos as propostas serão analisadas - não há garantia que a sugestão seja adotada. 
