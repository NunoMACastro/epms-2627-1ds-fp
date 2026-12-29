![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Decisões e validação

Nesta ficha, avalias condições, escreves seleções e validas uma entrada, com os casos de teste nas fronteiras. Os exercícios 1 a 12 são obrigatórios. Trabalha em papel. Podes escrever os algoritmos em frases claras, que digam o que acontece em cada caso, e os limites podem ir na condição ou numa constante. Para rever: o [guia do tema](../03-decisoes-e-validacao.md).

## Condições

### Exercício 1: Verdadeiro ou falso

A variável `idade` vale 16. Para cada condição, diz se dá `true` ou `false`:

a) `idade >= 16`

b) `idade > 16`

c) `idade == 18`

d) `idade != 16`

e) `idade < 18`

f) `idade <= 15`

Há duas condições que só diferem no sinal de igual e deram resultados diferentes. Quais são? Explica numa frase.

Rever: [Seis operadores comparam dois valores](../03-decisoes-e-validacao.md#seis-operadores-comparam-dois-valores).

<details>
<summary>Pista</summary>

Substitui `idade` por 16 e lê cada condição por palavras: "dezasseis é maior ou igual a dezasseis?".

</details>

### Exercício 2: Juntar condições

Num parque de diversões, a montanha-russa tem duas regras: só entra quem tiver pelo menos 12 anos e pelo menos 1,40 metros de altura.

a) A variável `idade` vale 15 e a variável `altura` vale `1.45`. Diz se cada condição dá `true` ou `false`:

- `idade >= 12 e altura >= 1.40`
- `idade >= 18 e altura >= 1.40`
- `idade >= 12 ou altura >= 1.40`
- `não (idade >= 18)`

b) Qual das quatro é a regra da montanha-russa? Para cada uma das outras três, inventa uma pessoa, com idade e altura, com quem a condição se engana. Pode deixar entrar quem não devia, ou deixar de fora quem devia entrar.

Rever: [Operadores lógicos: `e`, `ou` e `não`](../03-decisoes-e-validacao.md#operadores-lógicos-e-ou-e-não).

<details>
<summary>Pista</summary>

Avalia primeiro cada comparação sozinha, e só depois junta com a tabela de verdade do `e` ou do `ou`.

</details>

## Seleções

### Exercício 3: Prever o ramo

Lê este algoritmo de um cinema:

```text
Escreve: "Idade?"
int idade = ler valor
Se idade < 12
    Escreve: "Bilhete de criança"
Senão se idade < 65
    Escreve: "Bilhete normal"
Senão
    Escreve: "Bilhete sénior"
```

a) Diz que mensagem aparece para cada uma destas idades: 5, 11, 12, 40, 64 e 65.

b) A condição do `Senão se` é só `idade < 65`. Porque é que não precisa de dizer também `idade >= 12`?

Rever: [Seleção encadeada](../03-decisoes-e-validacao.md#seleção-encadeada).

<details>
<summary>Pista</summary>

Para cada idade, começa na primeira condição e desce, uma de cada vez.

</details>

### Exercício 4: O aviso da energia

Escreve um algoritmo que lê a energia de uma personagem e escreve "Energia baixa" quando ela está abaixo de 15. Com 15 ou mais, não escreve nada. Segue-o com 14, 15 e 16. Aqui e nos exercícios seguintes, chega uma linha por valor, com o que dá cada condição e o que aparece no ecrã.

Rever: [A seleção simples executa um bloco ou salta-o](../03-decisoes-e-validacao.md#a-seleção-simples-executa-um-bloco-ou-salta-o).

### Exercício 5: O empate

Escreve um algoritmo que lê os golos de duas equipas e escreve "Empate" ou "Há um vencedor". Segue-o com 2 e 2, com 3 e 1, e com 0 e 0.

Rever: [A seleção composta escolhe entre dois blocos](../03-decisoes-e-validacao.md#a-seleção-composta-escolhe-entre-dois-blocos).

### Exercício 6: A sala de escape

Numa sala de escape, cada pessoa paga 10 euros. Um grupo de 5 pessoas ou mais tem um desconto de 8 euros no total. Escreve um algoritmo que lê o número de pessoas e mostra quanto paga o grupo. Com 4, 5 e 6 pessoas, são 40, 42 e 52 euros.

Rever: [A seleção simples executa um bloco ou salta-o](../03-decisoes-e-validacao.md#a-seleção-simples-executa-um-bloco-ou-salta-o) e [A indentação mostra o que está dentro](../03-decisoes-e-validacao.md#a-indentação-mostra-o-que-está-dentro).

### Exercício 7: A medalha

No fim de um jogo, quem tem 500 pontos ou mais ganha a medalha de ouro. Quem tem de 100 a 499 ganha a de prata, e quem tem menos de 100 ganha a de bronze. Escreve um algoritmo que lê os pontos e escreve a medalha. Segue-o com 99, 100, 499 e 500.

Rever: [Seleção encadeada](../03-decisoes-e-validacao.md#seleção-encadeada).

## Intervalos e validação

### Exercício 8: A estufa

Numa estufa de tomates, a temperatura está boa a partir de 18 graus, incluindo os 18, e abaixo de 26 graus. Com 26 graus já está demasiado quente, e é preciso abrir as janelas. As temperaturas são números inteiros.

a) Escreve a condição que diz se a temperatura está boa.

b) Escreve a condição contrária, a que dá `true` quando a temperatura não está boa. Não uses o operador `não`.

c) Para as temperaturas 17, 18, 25, 26 e 27, diz se a temperatura está boa ou não. Confirma que as tuas duas condições dão sempre respostas contrárias.

Rever: [Intervalos](../03-decisoes-e-validacao.md#intervalos).

<details>
<summary>Pista</summary>

Para cada extremo, pergunta-te se ele ainda é uma temperatura boa.

</details>

### Exercício 9: A idade mínima

Uma rede social só deixa criar conta a quem tem 13 anos ou mais. Um algoritmo lê a idade e escreve "Conta criada" ou "Ainda não tens idade". Não o escrevas: escolhe os três casos de teste da fronteira, e diz o que deve aparecer em cada um.

Rever: [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

### Exercício 10: O nível

Os níveis de um jogo vão de 1 a 50, incluindo o 1 e o 50. Queremos um algoritmo que lê um nível e escreve "Nível aceite" ou "Nível inválido". Escolhe primeiro os casos de teste, três em cada fronteira, com o que deve aparecer em cada um. Depois escreve o algoritmo e segue-o com eles.

Rever: [Validar é verificar uma entrada antes de a usar](../03-decisoes-e-validacao.md#validar-é-verificar-uma-entrada-antes-de-a-usar), [Intervalos](../03-decisoes-e-validacao.md#intervalos) e [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

## Tudo junto

### Exercício 11: Os créditos do salão de jogos

> Num salão de jogos, as máquinas funcionam com créditos, e quem compra mais paga menos por cada um. De 1 a 10 créditos, cada crédito custa 0,50 euros. De 11 a 50, custa 0,40 euros. Com mais de 50, custa 0,30 euros. O preço aplica-se a todos os créditos do pedido: 20 créditos custam 20 vezes 0,40 euros. Um pedido com 0 créditos, ou com um número negativo, é inválido, e o algoritmo escreve "Pedido inválido" em vez de um preço.

a) Copia a reta e completa-a, com as regiões e a fronteira que faltam.

```text
   inválido  |      0,50 cada      |
  ...  -1  0 |  1  2  ...  9  10   |  11  12  ...
             ↑                     ↑
        entre 0 e 1          entre 10 e 11
```

b) Completa a tabela dos casos de teste com as outras duas fronteiras, três casos em cada uma. Calcula os preços à mão.

| Créditos | Resultado esperado | Porque é que este caso foi escolhido |
| ---: | --- | --- |
| 9 | 9 × 0,50 = 4,50 euros | Imediatamente abaixo do 10 |
| 10 | 10 × 0,50 = 5,00 euros | O valor da fronteira, o último que custa 0,50 euros cada |
| 11 | 11 × 0,40 = 4,40 euros | Imediatamente acima do 10 |

c) Escreve o algoritmo. Começa assim:

```text
const PRECO_ATE_10 = 0.50
const PRECO_ATE_50 = 0.40
const PRECO_ACIMA_50 = 0.30
const MINIMO_CREDITOS = 1
const MAXIMO_PEDIDO_PEQUENO = 10
const MAXIMO_PEDIDO_MEDIO = 50
Escreve: "Quantos créditos?"
int creditos = ler valor
```

Rever: [Exemplo guiado: validar e classificar uma nota](../03-decisoes-e-validacao.md#exemplo-guiado-validar-e-classificar-uma-nota), [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste) e [Uma variável pode nascer dentro de um ramo](../03-decisoes-e-validacao.md#uma-variável-pode-nascer-dentro-de-um-ramo).

<details>
<summary>Pista</summary>

Para encontrares a fronteira que falta, pergunta-te qual é o último número de créditos de cada região e o primeiro da região seguinte. Na alínea c), repara que, depois de cada `Senão se`, já sabes que as condições de cima foram falsas.

</details>

### Exercício 12: Encontrar o erro

Cada um destes bocados de algoritmo tem um erro. Para cada um, escreve a entrada que mostra o erro, o que devia aparecer, tirado do enunciado, e o que aparece. Depois corrige o bocado, mudando o mínimo possível.

a) Os dias da semana numeram-se de 1, a segunda-feira, a 7, o domingo. Este bocado devia escrever "Dia inválido" para um número que não seja de nenhum dia. Devia escrever "Fim de semana" ao sábado e ao domingo, e "Dia de aulas" nos outros dias:

```text
Se dia < 1 ou dia > 7
    Escreve: "Dia inválido"
Senão se dia > 5
    Escreve: "Fim de semana"
Senão se dia < 5
    Escreve: "Dia de aulas"
```

b) Num jogo, as vitórias seguidas dão um bónus de pontos. Com menos de 3 vitórias não há bónus, com 3 a 9 há 10%, e com 10 ou mais há 20%:

```text
Se vitorias >= 3
    Escreve: "Bónus de 10%"
Senão se vitorias >= 10
    Escreve: "Bónus de 20%"
Senão
    Escreve: "Sem bónus"
```

Rever: [Seleção encadeada](../03-decisoes-e-validacao.md#seleção-encadeada), [Cada valor cai num grupo, e num só](../03-decisoes-e-validacao.md#cada-valor-cai-num-grupo-e-num-só) e [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

<details>
<summary>Pista</summary>

Em cada alínea, escreve primeiro o que o enunciado manda aparecer para alguns valores, um de cada lado de cada fronteira. Só depois segue o bocado de algoritmo com esses valores, condição a condição, e compara.

</details>

## Desafios

### Desafio 1: O ano bissexto

Um ano é bissexto quando tem 29 de fevereiro. Isso acontece quando o ano é divisível por 4 e não é divisível por 100, ou quando é divisível por 400. Um número é divisível por outro quando o resto da divisão é 0. O resto escreve-se com `resto`.

a) Escreve a condição que diz se um ano é bissexto. Como mistura `e` com `ou`, usa parênteses para mostrar o que se avalia primeiro.

b) Testa-a com os anos 2024, 2023, 1900 e 2000, e diz quais são bissextos.

c) Qual destes quatro anos mostra que a regra dos 100 faz falta? E qual mostra que a regra dos 400 faz falta?

Rever: [Operadores aritméticos](../02-estado-sequencia-representacoes.md#operadores-aritméticos) e [Operadores lógicos: `e`, `ou` e `não`](../03-decisoes-e-validacao.md#operadores-lógicos-e-ou-e-não).

### Desafio 2: O trace dos créditos nas fronteiras

Continua o exercício 11. Faz o trace do teu algoritmo com dois casos de fronteira da tua tabela. O primeiro é o 11, e os passos 0 a 2 já estão feitos. O segundo escolhes tu. Se a tua variável do preço tiver outro nome, usa-o na coluna `preco`.

| Passo | Instrução executada | creditos | preco | Condição e resultado | Ecrã |
| ---: | --- | ---: | ---: | --- | --- |
| 0 | antes de começar | sem valor | sem valor | nenhuma | nada |
| 1 | `Escreve: "Quantos créditos?"` | sem valor | sem valor | nenhuma | Quantos créditos? |
| 2 | `int creditos = ler valor` | 11 | sem valor | nenhuma | a pessoa escreve 11 |

Confirma que os dois casos dão o resultado que previste na tabela.

Rever: [O trace](../03-decisoes-e-validacao.md#o-trace).

## Critérios de conclusão

- No exercício 1, avaliaste as seis condições e explicaste a diferença que o igual faz.
- No exercício 2, avaliaste as quatro condições, e inventaste uma pessoa concreta para cada uma das que se enganam.
- No exercício 3, paraste na primeira condição verdadeira, e explicaste a alínea b) com a regra da seleção encadeada.
- Os algoritmos dos exercícios 4 a 7 e do 10 dão o que o enunciado pede, em todos os casos.
- No exercício 8, cada extremo ficou do lado que o enunciado diz. As duas condições, a segunda sem `não`, dão respostas contrárias nos cinco casos.
- Nos exercícios 9 e 10, escolheste três casos em cada fronteira, com o que deve aparecer em cada um.
- No exercício 11, completaste a reta e a tabela antes do algoritmo. O algoritmo começa pela validação e tem um ramo para cada preço.
- No exercício 12, mostraste em cada alínea a entrada que revela o erro, o que devia aparecer e o que aparece, e corrigiste o bocado.
- Usaste só as regras que os enunciados deram.

![Rodapé](../../imagens/rodape.png)
