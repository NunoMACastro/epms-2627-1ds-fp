![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Estado, sequência e representações

Nesta ficha, escolhes tipos, segues o estado numa tabela de trace, e escreves e corriges algoritmos sequenciais. Os exercícios 1 a 10 são obrigatórios. Trabalha em papel. Podes escrever os algoritmos em pseudocódigo ou em frases claras, numeradas: o que conta é a lógica. No trace, cada frase é um passo, e cada valor que guardas tem uma coluna. Para rever: o [guia do tema](../02-estado-sequencia-representacoes.md).

## Valores e contas

### Exercício 1: Escolher o tipo

Para cada valor, escolhe o tipo, `int`, `float`, `string` ou `bool`, e justifica numa frase pelo que o valor representa:

a) o número de alunos de uma turma;

b) a altura de uma pessoa, em metros;

c) o nome de uma cidade;

d) a resposta à pergunta "o portão da escola está aberto?";

e) o preço de um gelado, em euros;

f) o código postal de uma morada, como 4000-123.

Rever: [O tipo diz que valores uma variável guarda](../02-estado-sequencia-representacoes.md#o-tipo-diz-que-valores-uma-variável-guarda).

<details>
<summary>Pista</summary>

Pergunta-te o que farias com o valor. Se fosses fazer contas com ele, é um número: tem parte decimal? Se não fosses, que tipo serve?

</details>

### Exercício 2: Prever o estado

Lê este algoritmo:

```text
int x = 5
int y = x + 2
x = x * 3
y = y - x
```

a) Copia esta tabela de trace e completa as colunas `x` e `y` nos passos 2 a 4. Quanto valem `x` e `y` no fim?

| Passo | Instrução executada | x | y | Ecrã |
| ---: | --- | ---: | ---: | --- |
| 0 | antes de começar | sem valor | sem valor | nada |
| 1 | `int x = 5` | 5 | sem valor | nada |
| 2 | `int y = x + 2` | | | nada |
| 3 | `x = x * 3` | | | nada |
| 4 | `y = y - x` | | | nada |

b) Agora imagina que a segunda e a terceira linhas trocam de lugar, ficando `x = x * 3` antes de `int y = x + 2`. Faz a tabela de trace de raiz, com as mesmas colunas. Quanto valem `x` e `y` no fim? Explica numa frase porque é que o resultado mudou, se as instruções são as mesmas.

Rever: [Atribuição: dar um valor não é perguntar se é igual](../02-estado-sequencia-representacoes.md#atribuição-dar-um-valor-não-é-perguntar-se-é-igual), [Numa sequência, a ordem importa](../02-estado-sequencia-representacoes.md#numa-sequência-a-ordem-importa) e [Tabela de trace](../02-estado-sequencia-representacoes.md#tabela-de-trace).

<details>
<summary>Pista</summary>

Copia os valores da linha de cima e muda só a coluna da variável à esquerda do `=`. Numa conta, usa os valores que as variáveis têm nesse momento.

</details>

### Exercício 3: Contas com `div` e `resto`

Calcula à mão e confirma cada par: o divisor vezes a divisão inteira, mais o resto, tem de dar o número de partida.

a) `47 div 6` e `47 resto 6`

b) `6 div 47` e `6 resto 47`

c) `0 div 9` e `0 resto 9`

d) Quantas semanas completas há em 23 dias, e quantos dias sobram? Escreve as duas contas, com `div` e `resto`, e calcula-as.

e) Na alínea b), o divisor é maior do que o número de partida. Explica, numa frase, o resultado das duas contas.

Rever: [Operadores aritméticos](../02-estado-sequencia-representacoes.md#operadores-aritméticos).

<details>
<summary>Pista</summary>

Na alínea d), as semanas são grupos de dias. Pergunta-te quantos dias tem cada grupo.

</details>

## Escrever algoritmos

### Exercício 4: A ida ao cinema

Escreve um algoritmo que lê o preço de um bilhete, em euros, e quantos amigos vão ao cinema, e mostra quanto custa ao todo. Com 6,50 euros e 4 amigos, mostra "Total: 26 euros".

Rever: [Entrada e saída: `ler valor` e `Escreve:`](../02-estado-sequencia-representacoes.md#entrada-e-saída-ler-valor-e-escreve).

### Exercício 5: As moedas do jogo

Num jogo, cada moeda vale 5 pontos. Escreve um algoritmo, com esse número numa constante, que lê quantas moedas apanhaste e mostra quantos pontos ganhaste. Com 7 moedas, mostra "Pontos: 35".

Rever: [Uma constante dá nome a uma regra do problema](../02-estado-sequencia-representacoes.md#uma-constante-dá-nome-a-uma-regra-do-problema).

### Exercício 6: O álbum de cartas

Cada página de um álbum leva 9 cartas. Escreve um algoritmo, com esse número numa constante, que lê quantas cartas tens. O algoritmo mostra quantas páginas ficam cheias e quantas cartas sobram. Com 23, são 2 páginas cheias e sobram 5 cartas. Diz também o que mostra com 18 e com 4.

Rever: [Uma constante dá nome a uma regra do problema](../02-estado-sequencia-representacoes.md#uma-constante-dá-nome-a-uma-regra-do-problema) e [Operadores aritméticos](../02-estado-sequencia-representacoes.md#operadores-aritméticos).

### Exercício 7: A maratona de séries

Cada episódio de uma série dura 45 minutos. Escreve um algoritmo que lê quantos episódios queres ver e mostra quanto tempo vais demorar, em horas e minutos. Há dois números que são sempre os mesmos, seja qual for o número de episódios. Guarda-os em constantes. Com 5 episódios, mostra "3 h e 45 min". Diz também o que mostra com 1 e com 4.

Rever: [Uma constante dá nome a uma regra do problema](../02-estado-sequencia-representacoes.md#uma-constante-dá-nome-a-uma-regra-do-problema) e [Exemplo guiado: converter minutos em horas e minutos](../02-estado-sequencia-representacoes.md#exemplo-guiado-converter-minutos-em-horas-e-minutos).

<details>
<summary>Pista</summary>

Faz primeiro à mão as contas para 5 episódios. Cada conta passa a uma linha do algoritmo.

</details>

### Exercício 8: A secretária

> Queres decorar o tampo da tua secretária, que é retangular. Vais colar uma fita de luzes LED à volta do rebordo. Precisas de saber quantos metros de fita são, ou seja, o perímetro do tampo. Vais também cobrir o tampo com vinil autocolante, e precisas de saber a área. Medes o comprimento e a largura do tampo em metros, e podem ter parte decimal, como 1,2 metros.

a) Escreve o contrato: as entradas, com a unidade e os limites, as saídas, com a unidade, e três exemplos concretos calculados à mão. O que o enunciado não disser, decides e escreves. Um dos exemplos tem de ser um tampo quadrado.

b) Escreve o algoritmo. O resultado tem de aparecer no ecrã com as unidades: o perímetro em metros e a área em metros quadrados.

c) Faz o trace do teu algoritmo para um dos teus exemplos e confirma que dá o que o contrato previu.

Rever: [Exemplo guiado: converter minutos em horas e minutos](../02-estado-sequencia-representacoes.md#exemplo-guiado-converter-minutos-em-horas-e-minutos).

<details>
<summary>Pista</summary>

Para o perímetro, pensa nos quatro lados do tampo. Para o ecrã, as unidades vão dentro das aspas do `Escreve:`.

</details>

## Corrigir e decidir

### Exercício 9: Encontrar o erro

Esta semana, a gelataria faz um desconto de 0,50 euros em cada gelado. Este algoritmo devia calcular quanto paga um grupo de amigos, já com o desconto:

```text
const DESCONTO_POR_GELADO = 0.5
Escreve: "Preço de um gelado, em euros?"
float preco = ler valor
Escreve: "Quantos gelados?"
int quantidade = ler valor
float total = preco * quantidade
preco = preco - DESCONTO_POR_GELADO
Escreve: "Total a pagar: ", total, " euros"
```

a) Calcula à mão quanto devia pagar quem compra 4 gelados de 2 euros, já com o desconto. Depois faz o trace com esses valores. Em que passo é que um valor passa a ser diferente do que devia, e o que diz a tabela nesse passo?

b) Corrige o algoritmo, mudando o menos possível e sem deixar linhas inúteis. Faz outra vez o trace com os mesmos valores e confirma que dá o que calculaste.

Rever: [Tabela de trace](../02-estado-sequencia-representacoes.md#tabela-de-trace).

<details>
<summary>Pista</summary>

Faz cada conta com os valores que estão na linha de cima, e não com os que achas que deviam estar. Quando o total não for o que calculaste, procura a linha onde foi calculado e vê que valores usou.

</details>

### Exercício 10: Andares do elevador

Num prédio, o rés-do-chão é o andar 0 e a garagem é o andar -1. Os andares de cima são 1, 2, 3 e assim por diante. O elevador está num andar, e alguém o chama de outro.

a) Escreve o algoritmo que lê o andar onde o elevador está e o andar de onde foi chamado. O algoritmo mostra quantos andares o elevador vai percorrer.

b) Testa-o com três casos: o elevador no 3 chamado do 7, no 7 chamado do 3, e no 2 chamado da garagem. Escreve o que aparece no ecrã em cada um. Compara os dois primeiros: o que aparece faz sentido para um elevador? Explica numa frase. Se não fizer, corrige o algoritmo e testa outra vez os três casos.

Rever: [Exemplo guiado: converter minutos em horas e minutos](../02-estado-sequencia-representacoes.md#exemplo-guiado-converter-minutos-em-horas-e-minutos).

<details>
<summary>Pista</summary>

Experimenta o teu algoritmo com os dois primeiros casos. Pode um elevador percorrer esse número de andares? Se não pode, revê [Uma função predefinida já vem feita](../02-estado-sequencia-representacoes.md#uma-função-predefinida-já-vem-feita).

</details>

## Desafios

### Desafio 1: Trocar os valores de duas variáveis

No guia, viste que as duas linhas `a = b` e `b = a` não trocam os valores de duas variáveis.

Escreve as linhas que trocam mesmo os valores de duas variáveis inteiras `a` e `b`, sem perder nenhum. Depois faz o trace com `a` a valer 4 e `b` a valer 9. No fim, `a` tem de valer 9 e `b` tem de valer 4.

## Critérios de conclusão

- No exercício 1, escolheste cada tipo pelo que o valor representa, e justificaste.
- Nas tabelas de trace, mudaste em cada linha só a variável da esquerda do `=` e fizeste as contas que estavam escritas.
- No exercício 2, as duas versões têm o estado final certo, e a tua explicação fala da ordem.
- No exercício 3, calculaste os quatro pares e verificaste cada um, e explicaste o resultado da alínea b).
- Os algoritmos dos exercícios 4 a 7 dão o que o enunciado pede, em todos os casos. Os do 5 ao 7 têm constantes.
- No exercício 8, o contrato tem unidades, limites e um tampo quadrado. O ecrã mostra as unidades, e o trace deu o que o contrato previa.
- No exercício 9, encontraste o passo onde o algoritmo se engana e corrigiste-o, e a versão corrigida dá o que calculaste à mão.
- No exercício 10, o ecrã mostra, nos três casos, os andares que o elevador percorre mesmo, e explicaste o que viste nos dois primeiros.

![Rodapé](../../imagens/rodape.png)
