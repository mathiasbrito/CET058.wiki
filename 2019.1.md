Bem-vindos ao nosso wiki para a disciplina CET058!

- [Slides](#slides)
- [Exercícios](#exercicios)
- [Avaliações](#avaliacoes)
- [Detalhes do Projeto](#detalhes-do-projeto)
   - [Analisador Léxico](#analisador-lexico)
   - [Equipes 2019.1](#equipes_2019.1)
- [Seminários](#seminarios)
   - [Material de Apoio](#material-de-apoio)
   - [Equipes e Apresentações](#equipes-e-apresentacoes)
- [Bibliografia e Referências](#bibliografia-e-referencias)
   - [Material de Apoio para Seminários](#material-de-apoio-para-seminarios)

# Slides

O link para os slides vocês podem encontrar abaixo. Note que quando atualizados, os novos slides estarão disponíveis neste mesmo link. Ative as notificações para este repositório.

* [Download dos Slides](https://github.com/CET058/2019.1/raw/master/slides.pptx)
* [Introdução ao GIT](https://github.com/cet058/2019.1/raw/master/introducao_ao_git.pptx)

<a name="exercicios"></a>
# Exercícios

Abaixo os exercícios que servirão de base para as avaliações.

## Análise Léxica e Expressões Regulares
- [Exercício sobre AWK](https://github.com/cet058/2019.1/tree/master/expressoes_regulares/awk/exercicios/ex01)
- [Exercício sobre Flex](https://github.com/cet058/2019.1/tree/master/flex/exercicio1)
- Fazer exercícios da seção 3.3 do livro (AHO, 1995; p. 78)
- Fazer exercícios da página 88 e 89 do livro (AHO, 1995)
- Fazer os Exercícios das Páginas 96 e 97 do livro (AHO, 1995)

<a name="avaliacoes"></a>
# Avaliações

| Tipo                    | Data                     |
|-------------------------|--------------------------|
|Seminários               | ao longo do semestre     | 
|Projeto Final            | Aguardar novo calendário | 
|Prova                    | Aguardar novo calendário |

# Detalhes do Projeto

Regras Básicas

- Projeto será feito em duplas
- Cada dupla deverá criar um repositório no GitHub
- Definir a Sintaxe de uma Linguagem que realize:
  * atrubuição
  * expressões aritiméticas básicas
  * expressões relacionais e lógicas
  * contenha uma estrutura de seleção (ex, if...else)
  * cotenha uma estrutura de repetição (ex, for)
- Implemente um analisador Léxico     ( Parte 1 )
- Implemente um analisador Sintático  ( Parte 2 )
- Implemente um analisador Semântico  ( Parte 2 )
- Documentação no Wiki do repositório ( Parte 3 )
- Avaliação Oral                      ( Parte 3 )

O projeto será dividido em 3 fases, que serão avaliadas independemente, cada uma compondo 1/3 do trabalho. Parte da avaliação será feita com base no código dentro dos repositórios.

O repositório deve conter em sua raiz, três diretórios e sua estrutura deve ser a seguinte.

```
 _ /parte_1
|  |_ /src
|  |_ /experimentos
|_ /parte_2
|_ ...
|_ /parte_3
|_ ...
```

A definição da linguagem é chave e poderá mudar com o tempo visto que complexidades podem ser adicionadas/removidas. Medir a complexidade em uma fase inicial é muito difícil e por isso a definição da linguagem poderá variar com o tempo, contanto que contemple as especificações.

Adição de funcionalidades é bem-vinda poderá melhorar a nota da dupla.


<a name="analisador-lexico"></a>
## Analisador Léxico (Entrega 24/04)

Para criação do analisador léxico utilize o Flex. Defina os lexemas da sua linguagem e extraia os tokens do mesmo.
O código deverá ser enviado para o repositório do grupo e deve consistir de uma arquivo flex (.l). A documentação
da linguagem deve ser feita no Wiki do seu repositório.

Como entrada, dê um programa que recebe como entrada um vetor e faz uma busca sequencial por um número específico.
O analisador léxico deverá então identificar os tokens.

### Avaliação

Abaixo os critérios de avaliação para o Analisador Léxico.

1. Documentação descrevendo os tokens e lexemas da linguage, motivação para a linguagem escolhida/criada, Wiki ou README do repositório.
2. Código fonte em Flex no GitHub + Exemplos de Entrada + Arquivos com Saídas esperadas;
3. Legibilidade do Código;
4. Reconhecimento de todos os Tokes;
5. Entradas customizadas por mim, baseadas na descrição da linguagem definida na documentação, para análise de casos não previstos nos exemplos fornecidos.

<a name="equipes"></a>
## Equipes 2019.1

1. Eduardo Reis Nobre (reisnobre) e Raí Sales Pereira (pqnotavel) - 
<https://github.com/pqnotavel/compiladores>
2. Eduardo Dantas (edantasn) e Ítalo Ramos - <https://github.com/edantasn/proj-comp>
3. Higor Belém (higorbelem) e Isaac Allef (isaac-allef)  - <https://github.com/isaac-allef/compiladores_CET058>
4. Camila Dias (cdbarbosa) e Ian Moreira (ianmoreira) - <https://github.com/cdbarbosa/Projeto-CET058>
5. Jefson Matos (jefson19) e Thales Augusto (tarv7) - <https://github.com/jefson19/compiladores>
6. Marcos Rogério (mrpsousa) e Felipe Cardoso () - <https://github.com/felipe250/compiladores_2019.1>
7. Thiago Bomfim da Silva (thiago-bomfim) e Adonias Alcântra (AdoniasAcantara) - <https://github.com/thiago-bomfim/CET058-2019.1>
8. Brandon Ribeiro (ribeirobrandon) e Bruna Oliveira (xXxMadnessxXx) - <https://github.com/ribeirobrandon/projetocomp>
9. Valber Francisco (valberf) e Daniel Lucas (danlss) - <https://github.com/valberf/projeto_compiladores>
10. Matheus Almeida (matalmeida) e Alexandre Pedrecal (pedrecal) - <https://github.com/CET058-AM>
11. Gabriel Figueiredo (gfgoes) e Marcos Fortuna (MarcosFortuna) - <https://github.com/MarcosFortuna/CET-058-2019.1->
12. Márcio André (androca) e Victor Batista? - <https://github.com/androca/compiladores> (Wiki <https://github.com/batista-victor/CET058/wiki>)
13. 

<a name="seminarios"></a>
# Seminários

Seguiremos com a disciplina em um esquema de seminários, que irão valer uma nota. O seminário deverá ser realizado na data e com o tema definido na seção [Equipes e Apresentações](#equipes-e-apresentacoes). O seminário deverá discorrer sobre o tema selecionado em um conjunto de slides. Além da teoria o aluno deverá escolher 3 exercícios que ele considere essêncial para o entendimento do tópico abordado, estes exercícios deverão ser resolvidos pelo aluno na ordem que achar mais adequada durante a apresentação. Será avaliada a fluidez da apresentação, o conteúdo, a estrutura dos slides bem como a escolha e resolução dos exercícios (A escolha de somente exercícios básicos, ou aqueles que não se encaixem com o as principais características do tópico receberão menor pontuação.

Os alunos poderão enviar os Slides com 2 dias de antecedência para uma pré-análise do Professor, que irá indicar pontos que necessitam ser aprefeiçoados ou revistos.

## Material de Apoio

Os alunos deverão sugerir materiais de suporte que poderão ser utilizados pela equipe no seminário. A catalogação deste material deve ser feita neste wiki na seção [Material de Apoio para Seminários](material-de-apoio-para-seminarios). Vamos tentar com isso criar um extenso catálogo de materiais didáticos que poderão melhorar o entendimento dos tópicos abordados.

<a name="equipes-e-apresentacoes"></a>
## Equipes e Apresentações

**Atenção: Nos restam 8 semanas de aulas e temos 13 grupos, sendo assim deveremos fazer duas apresentações de 50 minutos nas quartas-feiras (ao todo 8 dias para apresentações). As apresentações deverão se encerrarão no dia 21/08.**

| Aluno                              | Tópico                           | Livro           | Data  |
|------------------------------------|----------------------------------|-----------------|-------|
| Adonias Alcantara De Souza Neto    | Tradução Dirigida por Sintaxe    | Seções 5.1, 5.2, 5.3 e 5.4 | 29/06 |
| Adriano De Jesus Passos            |                                  |                 |       |
| Alexandre Pedrecal Campos          | Geração de Código                | Seções 8.1 a 8.4|       |
| Brandon Antunes Neri Ribeiro       | Autômatos e Analisadores Léxicos | Seções 4.1, 4.2 e 4.3 | 19/06 |
| Bruna Oliveira Hermenegildo        | Autômatos e Analisadores Léxicos | Seções 4.1, 4.2 e 4.3 | 19/06 |
| Camila Dias Barbosa                | Análise sintática ascendente e descendente|Seções 4.4 e 4.5| 24/06 |
| Daniel Lucas Santana Santos        | Geração de Código Intermediário  | Seções 6.1 à 6.5 | 31/07 |
| Eduardo Dantas Do Nascimento       |                                  |                 |       |
| Eduardo Jose Dos Reis Nobre Junior | Ambientes de Execução            |                 |       |
| Felipe Oliveira Cardoso            | Coleta de Lixo                   |                 |       |
| Gabriel Figueiredo Góes            | Análise LR e Gramáticas Ambiguas | Seções 4.6, 4.7 e 4.8 | 24/06 |
| Higor Belem De Oliveira            | Geração de Código                | Seções 8.5 a 8.9|       |
| Ian Andrade Moreira                | Análise sintática ascendente e descendente|Seções 4.4 e 4.5| 24/06 |
| Isaac Állef Santos Cruz            | Geração de Código                | Seções 8.5 a 8.9|       |
| Italo Ramos Pinto Da Conceição     |                                  |                 |       |
| Janio De Jesús Carvalho Júnior     |Análise sintática ascendente e descendente|Seções 4.4 e 4.5| 24/06 |
| Jefson Alves Matos                 |Autômatos e Analisadores Léxicos  | Seções 3.6 e 3.7 | 10/07 |
| Marcio Andre Oliveira Santos       |                                  |                 |       |
| Marcos Rogerio Pinheiro Sousa      | Coleta de Lixo                   |                 |       |
| Marcos Vinicius Fortuna Figueiredo | Análise LR e Gramáticas Ambiguas | Seções 4.6, 4.7 e 4.8 | 24/06 |
| Matheus Almeida Santos Anjos       | Geração de Código                | Seções 8.1 a 8.4|       |
| Raí Sales Pereira Bizerra          | Ambientes de Execução            |                 |       |
| Thales Augusto Ramos Vieira        |Autômatos e Analisadores Léxicos  | Seções 3.6 e 3.7 | 10/07 |
| Thiago Bomfim Da Silva             | Tradução Dirigida por Sintaxe    | Seções 5.1, 5.2, 5.3 e 5.4 | 29/06 |
| Valber Francisco Dos Santos        | Geração de Código Intermediário  | Seções 6.1 à 6.5 | 31/07 |
| Victor Batista De Oliveira         |                                  |                 |       |

<a name="bibliografia-e-referencias"></a>
# Bibliografia e Referências 

## Bibliografia Primária

[AHO, Alfred V. .. [et al.]. Compiladores: princípios, técnicas e ferramentas - 2ª edição. Pearson 648 ISBN 9788588639249]() - Disponível na Biblioteca

<a name="material-de-apoio-para-seminarios"></a>
## Material de Apoio para Seminários

### Autômatos e Analisadores Léxicos (Parte 1)

- Capítulos 3.6 e 3.8 do livro texto - (AHO, 2019)

## Tutoriais

[Slides sobre Análise Sintática com Bison](https://elearning.dei.unipd.it/pluginfile.php/104625/mod_resource/content/1/04%20-%20Syntax%20Analysis%20%28part%20II%20-%20Bison%29.pdf)

## Ferramentas

[Visualizador de Árvore Sintática](http://mshang.ca/syntree/)

# Perguntas e Respostas <a name="perguntas-e-respostas"></a>