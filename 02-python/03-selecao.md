![Cabeçalho](../imagens/cabecalho.png)

# Seleção

Neste guia, passas para Python as decisões que já escreves em pseudocódigo. As regras são as mesmas. As palavras passam a inglês, e a linha que abre um bloco acaba em dois pontos (`:`). São novas as mensagens de erro e o `match`.

Usas as decisões da algoritmia. Rever: [Seleção encadeada](../01-algoritmos/03-decisoes-e-validacao.md#seleção-encadeada), [Operadores lógicos](../01-algoritmos/03-decisoes-e-validacao.md#operadores-lógicos-e-ou-e-não), [Intervalos](../01-algoritmos/03-decisoes-e-validacao.md#intervalos) e [Fronteiras e casos de teste](../01-algoritmos/03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste). Para praticar: [laboratório](laboratorios/03-selecao-laboratorio.md) e [ficha de exercícios](exercicios/03-selecao-exercicios.md).

## Neste guia

1. [As comparações dão `True` ou `False`](#as-comparações-dão-true-ou-false)
2. [Decidir com `if`](#decidir-com-if)
3. [Os dois pontos e a indentação marcam o bloco](#os-dois-pontos-e-a-indentação-marcam-o-bloco)
4. [Dois caminhos, com `if` e `else`](#dois-caminhos-com-if-e-else)
5. [Uma conta que só se faz num dos ramos](#uma-conta-que-só-se-faz-num-dos-ramos)
6. [Mais de dois caminhos, com a cadeia `elif`](#mais-de-dois-caminhos-com-a-cadeia-elif)
7. [A ordem das condições conta](#a-ordem-das-condições-conta)
8. [Juntar condições com `and`, `or` e `not`](#juntar-condições-com-and-or-e-not)
9. [Validar os valores antes de os usar](#validar-os-valores-antes-de-os-usar)
10. [Uma decisão dentro de outra](#uma-decisão-dentro-de-outra)
11. [Os casos de fronteira escolhem-se antes de correr](#os-casos-de-fronteira-escolhem-se-antes-de-correr)
12. [Escolher entre valores certos com `match`](#escolher-entre-valores-certos-com-match)
13. [Exemplo guiado: validar e classificar a nota de um teste](#exemplo-guiado-validar-e-classificar-a-nota-de-um-teste)

## As comparações dão `True` ou `False`

As duas respostas de uma condição escrevem-se com maiúscula, `True` e `False`. Os sinais são os do pseudocódigo: `==`, `!=`, `<`, `<=`, `>` e `>=`. Uma comparação é uma conta cujo resultado é um destes dois valores: tal como `7 + 3` dá `10`, `7 > 3` dá `True`. Rever: [Seis operadores comparam dois valores](../01-algoritmos/03-decisoes-e-validacao.md#seis-operadores-comparam-dois-valores).

Antes de leres as respostas, prevê o que dá cada linha, com `pontos` a valer 50.

```text
>>> pontos = 50
>>> pontos > 50
False
>>> pontos >= 50
True
>>> pontos != 50
False
```

O próprio 50 é o único valor em que o `>` e o `>=` dão respostas diferentes.

Os textos também se comparam. Dois textos são iguais quando têm exatamente as mesmas letras, pela mesma ordem, e uma maiúscula não é igual a uma minúscula. Um texto e um número nunca são iguais: `"50" == 50` dá `False`, sem nenhuma mensagem de erro.

```text
>>> resposta = "sim"
>>> resposta == "sim"
True
>>> resposta == "Sim"
False
```

<details>
<summary>Para ires mais longe: guardar o resultado de uma comparação</summary>

O resultado de uma comparação pode ficar numa variável, como o de uma conta. Com `idade = 15`, a linha `maior_de_idade = idade >= 18` guarda `False`.

</details>

## Decidir com `if`

O `Se` passa a `if`, e a linha acaba em dois pontos. Este programa só escreve o aviso quando a bateria do telemóvel está abaixo dos 20 por cento. Rever: [A seleção simples executa um bloco ou salta-o](../01-algoritmos/03-decisoes-e-validacao.md#a-seleção-simples-executa-um-bloco-ou-salta-o).

```python
# bateria.py: avisa quando a bateria do telemóvel está fraca.
LIMITE_BATERIA_FRACA = 20

bateria = int(input("Bateria em percentagem? "))
if bateria < LIMITE_BATERIA_FRACA:
    print("Bateria fraca. Liga o carregador.")
print("Bateria verificada.")
```

| `bateria` | `bateria < LIMITE_BATERIA_FRACA` | O que aparece |
| ---: | --- | --- |
| 15 | `15 < 20` dá `True` | O aviso e `Bateria verificada.` |
| 50 | `50 < 20` dá `False` | Só `Bateria verificada.` |

A linha de baixo do `if` só se executa quando a condição dá `True`. A última está na margem, e por isso executa-se sempre.

O erro típico é escrever `=` numa condição, em vez de `==`. Com `if bateria = 100:` na linha 5, o Python recusa o programa logo ao início:

```text
  File "C:\Users\aluno\Documents\fp-python\bateria.py", line 5
    if bateria = 100:
       ^^^^^^^^^^^^^
SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?
```

Quer dizer "escrita inválida: talvez quisesses `==`". O outro sinal que a mensagem propõe não é para aqui. Numa condição queres sempre perguntar, e por isso o igual é sempre `==`.

## Os dois pontos e a indentação marcam o bloco

Os dois pontos no fim da linha do `if` dizem que a seguir vem um bloco. Sem eles, o Python recusa o programa.

A indentação faz o mesmo que no pseudocódigo. O bloco são as linhas com quatro espaços, e acaba na primeira que volta à margem do `if`. No VS Code, quando carregas em Enter depois dos dois pontos, a linha seguinte já começa com os quatro espaços. Rever: [A indentação mostra o que está dentro](../01-algoritmos/03-decisoes-e-validacao.md#a-indentação-mostra-o-que-está-dentro).

O erro típico é deixar uma linha na margem errada. Se o `print("Bateria verificada.")` do `bateria.py` tiver quatro espaços, passa a pertencer ao bloco. Com 15, o ecrã é igual ao de antes. Com 50, não aparece nada, e não há nenhuma mensagem de erro. É por isso que se testa também um caso em que a condição é falsa.

## Dois caminhos, com `if` e `else`

O `Senão` passa a `else`. Não tem condição, escreve-se na margem do `if`, e também acaba em dois pontos. Um jogo PEGI 12 é para quem tem 12 anos ou mais. Rever: [A seleção composta escolhe entre dois blocos](../01-algoritmos/03-decisoes-e-validacao.md#a-seleção-composta-escolhe-entre-dois-blocos).

```python
# pegi.py: diz se a idade chega para um jogo com a classificação PEGI 12.
IDADE_MINIMA = 12

idade = int(input("Que idade tens? "))
if idade >= IDADE_MINIMA:
    print("Podes jogar este jogo.")
else:
    print("Este jogo é para quem tem", IDADE_MINIMA, "anos ou mais.")
```

Com 11, aparece `Este jogo é para quem tem 12 anos ou mais.`. Com 12, aparece `Podes jogar este jogo.`. Executa-se sempre um dos dois blocos, e só um.

O erro típico é deixar o `else` com quatro espaços, dentro do bloco do `if`. O Python recusa o programa com `SyntaxError: invalid syntax`, e o `^` aponta para o `else`, que tem de ficar na margem do seu `if`.

## Uma conta que só se faz num dos ramos

No guia 02, o `cartas.py` parava com `ZeroDivisionError` quando havia 0 jogadores. Agora já podes evitá-lo: as contas vão para dentro do bloco de um `if`, e só se fazem quando há jogadores.

```python
# cartas.py: reparte as cartas de um baralho pelos jogadores, sem partir nenhuma.
CARTAS_DO_BARALHO = 52

jogadores = int(input("Quantos jogadores? "))
# Sem este if, com 0 jogadores, o // dividia por zero e o programa parava.
if jogadores > 0:
    cartas_por_jogador = CARTAS_DO_BARALHO // jogadores
    cartas_que_sobram = CARTAS_DO_BARALHO % jogadores
    print("Cada jogador recebe", cartas_por_jogador, "cartas")
    print("Sobram", cartas_que_sobram, "cartas")
else:
    print("Sem jogadores, não há cartas para repartir.")
```

Com 5 jogadores, aparecem as duas linhas das cartas. Com 0, `0 > 0` dá `False`, o bloco é saltado inteiro, e a divisão nunca se faz. Sempre que uma conta divide por um valor lido, pergunta-te: e se esse valor for zero?

## Mais de dois caminhos, com a cadeia `elif`

O `Senão se` passa a `elif`, o `else` encurtado e colado ao `if`. Este é o ecrã das vidas da algoritmia. Rever: [Seleção encadeada](../01-algoritmos/03-decisoes-e-validacao.md#seleção-encadeada).

```python
# vidas.py: a mensagem do ecrã de um jogo, conforme as vidas que restam.
vidas = int(input("Quantas vidas tens? "))
if vidas == 0:
    print("Fim do jogo")
elif vidas < 3:
    print("Cuidado, estás quase a perder")
else:
    print("O jogo continua")
```

Com 0, aparece `Fim do jogo`. Com 1 ou 2, aparece o aviso, e com 3 ou mais, `O jogo continua`. As condições avaliam-se de cima para baixo, e a primeira verdadeira ganha. Pode haver tantos `elif` quantos forem precisos, todos na margem do `if`.

O erro típico é escrever outro `if` no lugar do `elif`. Começa uma decisão nova, e o programa pode escrever duas mensagens. Com 0 vidas, apareciam `Fim do jogo` e o aviso. Rever: [Dois `Se` separados em vez de uma cadeia](../01-algoritmos/03-decisoes-e-validacao.md#dois-se-separados-em-vez-de-uma-cadeia).

## A ordem das condições conta

Esta é a mesma cadeia, com o aviso primeiro. Antes de leres a resposta, prevê o que escreve com 0 vidas.

```python
if vidas < 3:
    print("Cuidado, estás quase a perder")
elif vidas == 0:
    print("Fim do jogo")
else:
    print("O jogo continua")
```

Escreve "Cuidado, estás quase a perder", porque 0 é menor do que 3 e a primeira condição verdadeira ganha. A mensagem "Fim do jogo" nunca aparece, e não há nenhuma mensagem de erro. Só o caso 0 mostra este erro de lógica.

Quando uma condição está contida noutra, como "ter 0 vidas" está contida em "ter menos de 3", a que apanha menos valores vem primeiro.

## Juntar condições com `and`, `or` e `not`

O `e`, o `ou` e o `não` passam para inglês, em minúsculas. Rever: [Operadores lógicos](../01-algoritmos/03-decisoes-e-validacao.md#operadores-lógicos-e-ou-e-não).

| Pseudocódigo | Python | Quando dá `True` |
| --- | --- | --- |
| `e` | `and` | só quando as duas condições são verdadeiras |
| `ou` | `or` | quando pelo menos uma das duas é verdadeira |
| `não` | `not` | quando a condição é falsa: troca o valor |

O torneio de jogos da escola é para alunos dos 12 aos 17 anos, incluindo os 12 e os 17. Chega um aluno com 19:

```text
>>> idade = 19
>>> idade >= 12 and idade <= 17
False
>>> idade < 12 or idade > 17
True
>>> not (idade >= 12)
False
```

A primeira pergunta se está dentro do intervalo, e a segunda se está fora. O `not` troca o `True` de `19 >= 12`. Nas aulas, em vez de `not (idade >= 12)`, escreve-se `idade < 12`, que é mais fácil de ler.

Quando misturas `and` com `or`, usa parênteses, como na algoritmia: `(paga and touca) or idade < 6`.

O erro típico é não repetir a variável. Com `idade >= 12 and <= 17`, o Python recusa o programa com `SyntaxError: invalid syntax`, porque cada comparação precisa dos seus dois lados. Com textos, pode não haver mensagem nenhuma. O Python aceita `jogada == "pedra" or "papel"`, mas o bloco executa-se sempre. Escreve-se `jogada == "pedra" or jogada == "papel"`.

## Validar os valores antes de os usar

Validar é confirmar que um valor serve antes de o usar, como na algoritmia. Um jogo de tabuleiro joga-se com 2 a 6 jogadores, incluindo os extremos. Para um número estar fora, basta falhar um dos lados, e por isso a condição leva `or`. Rever: [Validar é verificar uma entrada antes de a usar](../01-algoritmos/03-decisoes-e-validacao.md#validar-é-verificar-uma-entrada-antes-de-a-usar) e [Intervalos](../01-algoritmos/03-decisoes-e-validacao.md#intervalos).

```python
# jogadores.py: confirma o número de jogadores de um jogo de tabuleiro, de 2 a 6.
MINIMO_JOGADORES = 2
MAXIMO_JOGADORES = 6

jogadores = int(input("Quantos jogadores (2 a 6)? "))
if jogadores < MINIMO_JOGADORES or jogadores > MAXIMO_JOGADORES:
    print("Esse número não dá. O jogo é para 2 a 6 jogadores.")
else:
    print("Jogo para", jogadores, "jogadores. Boa sorte!")
```

Com 1 e com 7, aparece o aviso. Com 2, com 6 e com os do meio, aparece `Jogo para 2 jogadores. Boa sorte!`, com o número certo.

O erro típico é ligar com `and` as duas comparações que dizem "fora". Nenhum número é ao mesmo tempo menor do que 2 e maior do que 6, e a condição dá sempre `False`. Com 7, o programa diz `Jogo para 7 jogadores. Boa sorte!`. Quem só testa valores do meio, como o 4, não dá por isso.

A validação só funciona depois de o `int` ter convertido o texto. Se a pessoa escrever `dois`, o programa para antes de chegar ao `if`, com o `ValueError` do guia 02. Por agora, quem usa o programa tem de escrever um número inteiro.

## Uma decisão dentro de outra

Com 6 jogadores, o jogo quer dizer que a mesa ficou cheia. Essa mensagem só faz sentido para um número válido, e por isso a decisão nova vai para dentro do bloco do `else`. As linhas de cima do `jogadores.py` ficam iguais, e a decisão passa a ser esta:

```python
if jogadores < MINIMO_JOGADORES or jogadores > MAXIMO_JOGADORES:
    print("Esse número não dá. O jogo é para 2 a 6 jogadores.")
else:
    print("Jogo para", jogadores, "jogadores. Boa sorte!")
    # Este if está dentro do else: só se avalia com um número válido.
    if jogadores == MAXIMO_JOGADORES:
        print("Mesa cheia: já não entra mais ninguém.")
```

Com 6, aparecem as duas mensagens. Com 4, só a primeira. Com 7, só o aviso, porque o programa salta o `else` inteiro, com o `if` que está lá dentro. O `print` da mesa cheia tem oito espaços, porque está dentro de dois blocos.

O erro típico é pôr a decisão de dentro na margem, depois do `else`. Aqui, corria na mesma. Mas se ela usar uma variável que só nasce dentro do bloco, o programa para com `NameError` quando o bloco é saltado.

## Os casos de fronteira escolhem-se antes de correr

A regra é a da algoritmia: para cada fronteira, o valor de baixo, o próprio e o de cima. No `bateria.py`, a resposta muda entre 19 e 20. Os casos são o 19, com o aviso, e o 20 e o 21, sem ele. O resultado esperado sai do enunciado e calcula-se antes de correr. Se o copiasses do ecrã, o teste concordava sempre com o programa. Rever: [Fronteiras e casos de teste](../01-algoritmos/03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

## Escolher entre valores certos com `match`

O menu de um jogo oferece 1 para jogar, 2 para ver as instruções e 3 para sair. Com uma cadeia de `if`, cada condição repete `opcao ==`. Para comparar um só valor com vários valores fixos, o Python tem uma forma que não repete o nome, o **`match`**.

```python
# menu.py: o menu de um jogo, com uma mensagem para cada opção.
opcao = int(input("1 Jogar, 2 Instruções, 3 Sair. Escolhe: "))
match opcao:
    case 1:
        print("A começar o jogo.")
    case 2:
        print("Adivinha o número secreto em 10 tentativas ou menos.")
    case 3:
        print("Até à próxima!")
    case _:
        print("Essa opção não existe.")
```

O Python compara a `opcao` com cada `case`, de cima para baixo, e executa o bloco do primeiro que for igual. O `case _`, com o traço baixo, apanha qualquer outro valor, como o `else` de uma cadeia, e fica sempre no fim.

| `opcao` | `case` que a apanha | O que aparece |
| ---: | --- | --- |
| 1 | `case 1` | `A começar o jogo.` |
| 2 | `case 2` | as instruções |
| 7 | `case _` | `Essa opção não existe.` |

Os valores de um `case` também podem ser textos, entre aspas. Sem as aspas, `s` seria o nome de uma variável, e o Python recusa o programa.

```python
# outra_vez.py: no fim de um jogo, pergunta se a pessoa quer jogar outra vez.
resposta = input("Queres jogar outra vez (s/n)? ")
match resposta:
    case "s":
        print("Nova partida a começar.")
    case "n":
        print("Obrigado por jogares.")
    case _:
        print("Responde só s ou n.")
```

O `input` não tem `int` à volta, porque a resposta é um texto. Com `sim`, ou com `S` maiúsculo, o programa cai no `case _`, porque o texto não é igual a nenhum dos dois.

O erro típico é pôr o `case _` antes dos outros. O Python recusa o programa, porque os `case` de baixo nunca eram alcançados.

Nas aulas, o `match` usa-se só para comparar um valor com valores fixos. Para uma condição como `nota >= 10`, ou para juntar condições, usa-se o `if`. Quando não tens a certeza, a cadeia de `if` serve sempre.

O `match` precisa do Python 3.10 ou mais recente. Confirma a tua versão no terminal, com `python --version` (no macOS, `python3 --version`).

## Exemplo guiado: validar e classificar a nota de um teste

### O problema e os casos de teste

É o problema do [exemplo guiado do guia 03 da algoritmia](../01-algoritmos/03-decisoes-e-validacao.md#exemplo-guiado-validar-e-classificar-uma-nota). O programa lê a nota de um teste, um número inteiro de 0 a 20. Escreve "Positiva" a partir de 10 e "Negativa" abaixo disso. Se a nota não pertencer à escala, escreve "Nota inválida" e não a classifica.

Os nove casos também são os de lá, três por cada fronteira:

| Nota | Esperado | Nota | Esperado | Nota | Esperado |
| ---: | --- | ---: | --- | ---: | --- |
| -1 | Nota inválida | 9 | Negativa | 19 | Positiva |
| 0 | Negativa | 10 | Positiva | 20 | Positiva |
| 1 | Negativa | 11 | Positiva | 21 | Nota inválida |

### O programa, parte a parte

Começa-se pela validação, que é o que vem primeiro:

```python
# classificar_nota.py: valida a nota de um teste e classifica-a como positiva ou negativa.
NOTA_MINIMA = 0
NOTA_MAXIMA = 20

nota = int(input("Nota do teste (inteiro de 0 a 20)? "))
# A validação vem primeiro: uma nota fora da escala não se classifica.
if nota < NOTA_MINIMA or nota > NOTA_MAXIMA:
    print("Nota inválida")
```

Com 21, escreve `Nota inválida`, e com 15 não escreve nada. Acrescenta-se depois a classificação, com a constante do limiar. O programa completo fica assim:

```python
# classificar_nota.py: valida a nota de um teste e classifica-a como positiva ou negativa.
NOTA_MINIMA = 0
NOTA_MAXIMA = 20
LIMIAR_POSITIVA = 10

nota = int(input("Nota do teste (inteiro de 0 a 20)? "))
# A validação vem primeiro: uma nota fora da escala não se classifica.
if nota < NOTA_MINIMA or nota > NOTA_MAXIMA:
    print("Nota inválida")
elif nota >= LIMIAR_POSITIVA:
    print("Positiva")
else:
    print("Negativa")
```

### Correr os casos

Corre-se o programa nove vezes, uma por caso, e os resultados coincidem com a tabela em todos.

### A fronteira trocada

Se tivesses escrito `elif nota > LIMIAR_POSITIVA:`, sem o igual, oito dos nove casos batiam certo, e só o 10 mostrava `Negativa`. Seguias a rotina de cinco passos do tema 01:

1. Observar e reproduzir. Com 10, esperava-se "Positiva", apareceu "Negativa", e o programa acabou sem mensagem: é um erro de lógica.
2. Formular uma hipótese. "A condição de positiva deixa o 10 de fora."
3. Verificar a hipótese. Na consola, `10 > 10` dá `False`, e `10 >= 10` dá `True`.
4. Corrigir a causa. Muda-se o `>` para `>=`, porque o enunciado diz "a partir de 10".
5. Voltar a testar tudo. Correm-se outra vez os nove casos.

## Erros frequentes

### A indentação em falta

Com a linha do aviso do `bateria.py` encostada à margem, aparece:

```text
  File "C:\Users\aluno\Documents\fp-python\bateria.py", line 6
    print("Bateria fraca. Liga o carregador.")
    ^^^^^
IndentationError: expected an indented block after 'if' statement on line 5
```

Quer dizer "erro de indentação: esperava-se um bloco indentado depois do `if` da linha 5". Depois de uma linha que acaba em dois pontos, o Python exige pelo menos uma linha indentada. O programa nem arranca. Corrige-se com quatro espaços antes da linha, com a tecla Tab.

### Os dois pontos esquecidos

Com `if nota >= 10`, sem os dois pontos, aparece `SyntaxError: expected ':'`, e o `^` aponta para o fim da linha. Acontece a quem traduz o pseudocódigo à letra. Corrige-se acrescentando os dois pontos: todas as linhas que abrem um bloco acabam neles.

### Palavras do pseudocódigo no meio do Python

Com `if idade >= 12 e idade <= 17:`, aparece `SyntaxError: invalid syntax`, e o `^` aponta para o `e`. O Python não conhece o `e`, o `ou`, o `não`, o `Se` nem o `Senão`. Corrige-se com a palavra do Python: aqui, `and`.

## Palavras novas deste guia

- `match`, `case` e `case _`: a forma de comparar um valor com vários valores fixos, com um `case _` no fim para os outros.
- `IndentationError`: o erro de um bloco sem linhas indentadas.

## O que vem a seguir

No tema seguinte, [Ciclos while e for](04-ciclos-while-e-for.md), o programa passa a repetir instruções, e já pode voltar a pedir um valor até ele ser válido.

![Rodapé](../imagens/rodape.png)
