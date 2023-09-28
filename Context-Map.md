O código-fonte do Context Map encontra-se na pasta [/docs/ddd/context-map](/docs/ddd/context-map)

![image](https://github.com/Grupo-G03-4SOAT-FIAP/RMS-backend-fase01/assets/5115895/1c651335-41ec-42b2-b758-63a2bcf077e8)

> Legenda\
> U - Upstream\
> D - Downstream\
> OHS - Open Host Service\
> PL - Published Language\
> ACL - Anti Corruption Layer

> _RMS - Restaurant Management System é o nome que o setor de Bares e Restaurantes da para o tipo de sistema que prove autoatendimento, controla pedidos, processa pagamentos, e etc._

# Como gerar o Context Map

Para gerar e visualizar o Context Map utilizando a ferramenta [Context Mapper](https://contextmapper.org/) siga o passo a passo abaixo:

1. Clone o repositório;\
   `git clone https://github.com/Grupo-G03-4SOAT-FIAP/RMS-backend-fase01.git`
2. Instale a extensão [Context Mapper para Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=contextmapper.context-mapper-vscode-extension);
3. Baixe e instale o Java 15 em https://www.oracle.com/java/technologies/javase/jdk15-archive-downloads.html
4. Baixe e instale a última versão do Graphviz de https://graphviz.org/download/
5. Abra o arquivo `context-map.cml` no Visual Studio Code;
6. Clique com o botão direito do mouse sobre o código do Context Map > **Generate Graphical Context Map**.

# Fase 01