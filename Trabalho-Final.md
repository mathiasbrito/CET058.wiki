## Resumo
 
  * Data de Entrega 31/01/2020;
  * Entregar *parser* feito em Bison/Flex que gere uma árvore sintática e sintática abstrata;
  * Entrega deverá ser feita através do GitHub;
  * Relatório deverá ser entregue até a mesma data e deverá ser parte também do repositório;
  * Atrasos não serão tolerados.

## Requisitos

Com base nos exemplos vistos em sala de aula, o aluno deverá criar um *parser* utilizando Bison/Flex, para reconhecer uma linguagem criada ou escolhida pela dupla. A linguagem deverá suportar as seguintes estruturas:

* Definir a Sintaxe de uma Linguagem que realize:
  * declaração de variáveis
  * atribuição
  * expressões aritméticas básicas
  * expressões relacionais e lógicas
  * contenha uma estrutura de seleção (ex, if...else)
  * contenha uma estrutura de repetição (ex, for)
  * vetores
  * Criar a tabela de símbolos

O programa deverá gerar uma árvore sintática e uma árvore sintática abstrata e a sua saída deve estar na Notação de Colchetes Anotados [Labelled Bracketing Notation], ao usar esta notação vocês poderão utilizar alguns sites para gerar uma versão visual da árvore, ex. este [Syntax Tree Generator](http://mshang.ca/syntree/).

O programa também deverá gerar e imprimir a tabela de símbolos geradas contendo as variáveis declaradas os seus tipos e posição relativa na memória, como visto em sala de aula.

## Relatório

Um relatório deverá ser escrito em Markdown e deverá ser ser salvo com o nome README na diretório raiz da solução do problema. O relatório deverá conter:

* Introdução
  * Os conceitos básicos de compiladores, análise léxica e sintática e o papel no trabalho desenvolvido.
* Ferramentas
  * Introduzir as ferramentas utilizadas, suas características e possíveis uso, especialmente o Bison e o Flex.
* A solução
  * Explicar em detalhes a implementação do seu *parser*, explicar os principais elementos da implementação    
    especialmente o que diz respeito à análise léxica e sintática, como tokens e produções.
* Conclusão

## Da entrega

O código deve ser entregue até o dia 31 de janeiro de 2020 e deverá ser armazenado em um repositório no GitHub, a versão considerada na entrega será a versão da último *commit* feito até o dia 31. O relatório deverá ser o README do diretório raiz da solução e escrito em Markdown, assim o GitHub irá gerar automaticamente a documentação para você no repositório.