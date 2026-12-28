![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Ciclos while e for

## O que vais construir

Vais fazer as contas de uma noite de jogo com os amigos. O `noite.py` lê os pontos que fizeste em cada partida até aparecer o -1. O `noite_equipa.py` pede os pontos dos 6 jogadores da equipa.

No fim, com 12, 0, 9 e -1, o `noite.py` mostra:

```text
Pontos da partida (-1 para terminar)? 12
Pontos da partida (-1 para terminar)? 0
Pontos da partida (-1 para terminar)? 9
Pontos da partida (-1 para terminar)? -1
Partidas jogadas: 3
Total: 21 pontos
Média por partida: 7.0 pontos
```

1. [Fase 1: Ler até à sentinela](#fase-1-ler-até-à-sentinela)
2. [Fase 2: O ciclo que nunca acaba, e o Ctrl+C](#fase-2-o-ciclo-que-nunca-acaba-e-o-ctrlc)
3. [Fase 3: O contador e o acumulador](#fase-3-o-contador-e-o-acumulador)
4. [Fase 4: Ver as voltas com linhas de observação](#fase-4-ver-as-voltas-com-linhas-de-observação)
5. [Fase 5: A média, só quando há valores](#fase-5-a-média-só-quando-há-valores)
6. [Fase 6: Contar voltas com `for` e `range`](#fase-6-contar-voltas-com-for-e-range)
7. [Fase 7: As duas formas do `Para` e o `range`](#fase-7-as-duas-formas-do-para-e-o-range)
8. [Fase 8: Contar só algumas voltas](#fase-8-contar-só-algumas-voltas)
9. [Fase 9, opcional: A validação repetida pede o valor outra vez](#fase-9-opcional-a-validação-repetida-pede-o-valor-outra-vez)

## O que precisas

- A pasta `fp-python`, aberta no VS Code, e o terminal a trabalhar nela.
- O comando que corre o Python no teu computador, `python`, `py` ou `python3`. Onde o texto diz `python`, usa o teu.

## Fase 1: Ler até à sentinela

O programa lê os pontos de cada partida com um `while`, o `Enquanto` do pseudocódigo, até aparecer o -1, a sentinela. Por agora, só conta as partidas. Rever: [Repetir com `while`](../04-ciclos-while-e-for.md#repetir-com-while) e [Ler até à sentinela](../04-ciclos-while-e-for.md#ler-até-à-sentinela).

1. Cria o ficheiro `noite.py`:

   ```python
   # noite.py: os pontos das partidas de uma noite de jogo.
   SENTINELA = -1

   partidas = 0
   pontos = int(input("Pontos da partida (-1 para terminar)? "))
   while pontos != SENTINELA:
       partidas = partidas + 1
       # Ler o valor seguinte é a atualização: sem esta linha, o ciclo nunca acabava.
       pontos = int(input("Pontos da partida (-1 para terminar)? "))
   print("Partidas jogadas:", partidas)
   ```

2. Vais testar zero voltas, uma volta e várias voltas. Antes de correres, prevê quantas voltas dá o ciclo em cada caso. Corre o programa uma vez por caso:

   ```bash
   python noite.py
   ```

   | Valores escritos, por ordem | Voltas | O que aparece no fim |
   | --- | ---: | --- |
   | -1 | 0 | `Partidas jogadas: 0` |
   | 15, -1 | 1 | `Partidas jogadas: 1` |
   | 12, 0, 9, -1 | 3 | `Partidas jogadas: 3` |

   O programa escreve a pergunta e fica à espera. Clica no terminal, escreve cada valor e carrega em Enter. O que deves ver: em cada caso, o que está na última coluna da tabela. O -1 nunca é contado, e o 0 conta como partida. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

3. Experimenta outra sentinela: muda a constante para `SENTINELA = 0`, corre e escreve 12 e 0. O que deves ver: o programa acaba logo, com `Partidas jogadas: 1`. O 0 é um dado verdadeiro, o de uma partida sem pontos, e por isso não serve para dizer "acabou". Volta a pôr o -1.

### Paragem 1

O `noite.py` lê partidas até ao -1 e conta-as.

## Fase 2: O ciclo que nunca acaba, e o Ctrl+C

Tiras de propósito a atualização, para veres um ciclo infinito e aprenderes a pará-lo. Sem atualização, a condição nunca chega a dar `False`. Rever: [O ciclo que nunca acaba, e o Ctrl+C](../04-ciclos-while-e-for.md#o-ciclo-que-nunca-acaba-e-o-ctrlc).

1. Na linha 9, a do `input` no fim do corpo, põe um `#` antes do `pontos`, para ela passar a comentário. Corre e escreve `12`.

   O que deves ver: depois do 12, não aparece mais nada, e o terminal não fica pronto para outro comando. Está a dar voltas sem fim, muito depressa, porque `pontos` vale sempre 12 e a condição dá sempre `True`. Se escrevesses logo -1, o ciclo dava zero voltas, e não se notava o erro.

2. Clica no terminal e carrega em Ctrl+C: segura a tecla Ctrl (no macOS, a Control, e não a Cmd) e carrega na tecla C. O que deves ver no fim do ecrã:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\fp-python\noite.py", line 7, in <module>
       partidas = partidas + 1
       ^^^^^^^^
   KeyboardInterrupt
   ```

   A mensagem diz em que linha ia o programa quando o paraste, e não aponta um erro. O erro é a linha que falta.

3. Tira o `#` que puseste e corre com 15 e -1, para confirmares que o programa volta a terminar. O que deves ver: `Partidas jogadas: 1`.

### Paragem 2

Sabes reconhecer um ciclo infinito e pará-lo.

## Fase 3: O contador e o acumulador

O programa passa a somar os pontos. A variável `partidas` conta, e um acumulador soma o valor de cada volta. Rever: [O contador e o acumulador](../04-ciclos-while-e-for.md#o-contador-e-o-acumulador).

1. O acumulador nasce antes do ciclo, com 0. A seguir à linha `partidas = 0`, acrescenta:

   ```python
   total_pontos = 0
   ```

2. Cada volta soma os pontos da partida antes de ler os da seguinte. Depois da leitura, já somava os da próxima. A seguir à linha `partidas = partidas + 1`, acrescenta, com quatro espaços:

   ```python
       total_pontos = total_pontos + pontos
   ```

3. No fim do ficheiro, acrescenta:

   ```python
   print("Total:", total_pontos, "pontos")
   ```

   Corre com 12, 0, 9 e -1. O que deves ver no fim: `Partidas jogadas: 3` e `Total: 21 pontos`.

### Paragem 3

O `noite.py` conta as partidas e soma os pontos.

## Fase 4: Ver as voltas com linhas de observação

Prevês a tabela de iterações e confirma-la no computador. As linhas de observação são `print` provisórios, que mostram as variáveis. Rever: [Ver as voltas com linhas de observação](../04-ciclos-while-e-for.md#ver-as-voltas-com-linhas-de-observação).

1. Antes de correres, prevê a tabela de iterações para 12, 0, 9 e -1. Tem uma linha por cada teste da condição, com o valor das variáveis nesse momento. A resposta:

   | Teste | `pontos` | `partidas` | `total_pontos` | Condição |
   | --- | ---: | ---: | ---: | --- |
   | 1.º | 12 | 0 | 0 | `12 != -1` dá `True` |
   | 2.º | 0 | 1 | 12 | `0 != -1` dá `True` |
   | 3.º | 9 | 2 | 12 | `9 != -1` dá `True` |
   | 4.º | -1 | 3 | 21 | `-1 != -1` dá `False` |

2. Logo a seguir à linha do `while`, acrescenta, com quatro espaços:

   ```python
       # Linha de observação: tira-a quando acabares de ver as voltas.
       print("(observação) pontos =", pontos, "partidas =", partidas, "total =", total_pontos)
   ```

3. Logo a seguir ao ciclo, antes do primeiro `print` do resultado, encostado à margem, acrescenta:

   ```python
   # Linha de observação: o estado no teste que deu False.
   print("(observação) pontos =", pontos, "partidas =", partidas, "total =", total_pontos)
   ```

4. Corre e escreve 12, 0, 9 e -1. O que deves ver:

   ```text
   Pontos da partida (-1 para terminar)? 12
   (observação) pontos = 12 partidas = 0 total = 0
   Pontos da partida (-1 para terminar)? 0
   (observação) pontos = 0 partidas = 1 total = 12
   Pontos da partida (-1 para terminar)? 9
   (observação) pontos = 9 partidas = 2 total = 12
   Pontos da partida (-1 para terminar)? -1
   (observação) pontos = -1 partidas = 3 total = 21
   Partidas jogadas: 3
   Total: 21 pontos
   ```

   As quatro linhas de observação são a tabela observada. Compara-as com as da tabela prevista.

5. Provoca um erro: passa a linha `total_pontos = 0` para dentro do ciclo, logo a seguir à linha do `while`, com quatro espaços. Corre e escreve os mesmos valores.

   O que deves ver: `Total: 9 pontos`, e não 21, sem nenhuma mensagem de erro. As linhas de observação mostram o total a voltar a 0 no início de cada volta. Dentro do ciclo, a linha apaga a soma das voltas anteriores. Com 15 e -1, o total dava certo por acaso, porque com uma só volta o último valor é também a soma. É por isso que se testam várias voltas.

   Volta a pôr a linha a seguir a `partidas = 0`, encostada à margem.

6. Apaga as duas linhas de observação e os seus comentários. Corre com 12, 0, 9 e -1, e confirma `Total: 21 pontos`.

### Paragem 4

As linhas de observação já saíram, e a tabela observada coincidiu com a prevista.

## Fase 5: A média, só quando há valores

O programa passa a mostrar a média, só quando há partidas. Com zero partidas, a conta seria 0 a dividir por 0. Rever: [A média, só quando há valores](../04-ciclos-while-e-for.md#a-média-só-quando-há-valores).

1. No fim do ficheiro, acrescenta estas linhas, com a indentação que mostram:

   ```python
   # Sem este if, com zero partidas, a conta seria 0 / 0 e o programa parava.
   if partidas > 0:
       media = total_pontos / partidas
       print("Média por partida:", media, "pontos")
   else:
       print("Não houve partidas, por isso não há média.")
   ```

   O `if` fica fora do ciclo. Dentro dele, escrevia uma média em cada volta, com a contagem a meio.

2. Antes de correres, prevê como aparece a média de 21 pontos por 3 partidas. Corre com cada linha desta tabela:

   | Valores escritos | A última linha do ecrã |
   | --- | --- |
   | 12, 0, 9, -1 | `Média por partida: 7.0 pontos` |
   | 15, -1 | `Média por partida: 15.0 pontos` |
   | -1 | `Não houve partidas, por isso não há média.` |

   O que deves ver: em cada caso, a linha da tabela. A média é `7.0`, porque a divisão com `/` dá sempre um `float`.

### Paragem 5

O `noite.py` está completo:

```python
# noite.py: os pontos das partidas de uma noite de jogo.
SENTINELA = -1

partidas = 0
total_pontos = 0
pontos = int(input("Pontos da partida (-1 para terminar)? "))
while pontos != SENTINELA:
    partidas = partidas + 1
    total_pontos = total_pontos + pontos
    # Ler o valor seguinte é a atualização: sem esta linha, o ciclo nunca acabava.
    pontos = int(input("Pontos da partida (-1 para terminar)? "))
print("Partidas jogadas:", partidas)
print("Total:", total_pontos, "pontos")
# Sem este if, com zero partidas, a conta seria 0 / 0 e o programa parava.
if partidas > 0:
    media = total_pontos / partidas
    print("Média por partida:", media, "pontos")
else:
    print("Não houve partidas, por isso não há média.")
```

## Fase 6: Contar voltas com `for` e `range`

A equipa tem 6 jogadores, e já se sabe que o ciclo vai dar 6 voltas. É o `Para` do pseudocódigo, o `for` do Python, e `range(1, 7)` dá de 1 a 6, porque o fim não entra. Rever: [Contar voltas com `for` e `range`](../04-ciclos-while-e-for.md#contar-voltas-com-for-e-range).

1. Cria o ficheiro `noite_equipa.py`, com esta primeira versão:

   ```python
   # noite_equipa.py: os pontos dos 6 jogadores da equipa, numa noite de jogo.
   NUMERO_DE_JOGADORES = 6

   total_pontos = 0
   # O fim do range não entra: para ir do jogador 1 ao jogador 6, o fim tem de ser 7.
   for jogador in range(1, NUMERO_DE_JOGADORES + 1):
       pontos = int(input("Pontos do jogador " + str(jogador) + "? "))
       total_pontos = total_pontos + pontos
   print("Total da equipa:", total_pontos, "pontos")
   # A média por jogador divide o total pelos 6 jogadores.
   media = total_pontos / NUMERO_DE_JOGADORES
   print("Média por jogador:", media, "pontos")
   ```

   O `input` só aceita um texto, e por isso o número do jogador junta-se com `+` e `str`. Rever: [Um `for` com um número lido do teclado](../04-ciclos-while-e-for.md#um-for-com-um-número-lido-do-teclado).

2. Corre com `python noite_equipa.py` e escreve 12, 0, 9, 15, 6 e 18. O que deves ver:

   ```text
   Pontos do jogador 1? 12
   Pontos do jogador 2? 0
   Pontos do jogador 3? 9
   Pontos do jogador 4? 15
   Pontos do jogador 5? 6
   Pontos do jogador 6? 18
   Total da equipa: 60 pontos
   Média por jogador: 10.0 pontos
   ```

   Aqui, a média não precisa de um `if`: o número de jogadores é sempre 6, e nunca se divide por zero.

3. Provoca um erro: na linha do `for`, tira o `+ 1`. Corre e escreve 12, 0, 9, 15 e 6.

   O que deves ver: só 5 perguntas, `Total da equipa: 42 pontos` e `Média por jogador: 7.0 pontos`, sem nenhuma mensagem de erro. O `range(1, 6)` para antes do 6, e o jogador 6 ficou de fora. Volta a pôr o `+ 1`.

### Paragem 6

O `noite_equipa.py` pede os pontos dos 6 jogadores e mostra o total e a média.

## Fase 7: As duas formas do `Para` e o `range`

Experimentas a forma do `Para` que começa em 0 e vês porque é que aqui não serve. O `range(6)` é o mesmo que `range(0, 6)`. Rever: [As duas formas do `Para` e o `range`](../04-ciclos-while-e-for.md#as-duas-formas-do-para-e-o-range).

1. Muda a linha do `for` para `for jogador in range(NUMERO_DE_JOGADORES):`. Antes de correres, prevê o número da primeira e da última pergunta. Corre e responde com 12, 0, 9, 15, 6 e 18.

   O que deves ver: de `Pontos do jogador 0?` até `Pontos do jogador 5?`. Dá 6 voltas, mas na equipa não há jogador 0.

2. Volta a pôr a linha `for jogador in range(1, NUMERO_DE_JOGADORES + 1):`, corre com os mesmos valores e confirma que as perguntas vão de 1 a 6.

### Paragem 7

O programa voltou a perguntar os jogadores de 1 a 6.

## Fase 8: Contar só algumas voltas

O programa passa a contar os jogadores que chegaram à meta de 10 pontos. Este contador só aumenta nas voltas em que a condição do `if` dá `True`. Rever: [Contar só algumas voltas](../04-ciclos-while-e-for.md#contar-só-algumas-voltas).

1. A seguir à linha `NUMERO_DE_JOGADORES = 6`, acrescenta:

   ```python
   META = 10
   ```

2. O contador nasce antes do ciclo. A seguir à linha `total_pontos = 0`, acrescenta:

   ```python
   na_meta = 0
   ```

3. No corpo do `for`, a seguir à soma, acrescenta estas linhas, com a indentação que mostram:

   ```python
       # Dentro do if, o contador só aumenta nas voltas em que o jogador chegou à meta.
       if pontos >= META:
           na_meta = na_meta + 1
   ```

   A linha do aumento tem oito espaços. Com quatro, o `if` ficava sem nenhuma linha dentro, e o Python recusava o programa com `IndentationError`.

4. No fim do ficheiro, acrescenta:

   ```python
   print("Jogadores que chegaram à meta:", na_meta)
   ```

   Corre e escreve 12, 0, 9, 15, 6 e 18. O que deves ver no fim: `Jogadores que chegaram à meta: 3`, os jogadores 1, 4 e 6.

5. Antes de correres, prevê o resultado com 10, 9, 10, 11, 0 e 20: um jogador com 10 pontos exatos chegou à meta? Corre.

   O que deves ver: `Jogadores que chegaram à meta: 4`. Os dois jogadores com 10 pontos contam, porque a condição usa `>=`.

6. Provoca um erro: muda a condição para `pontos > META`. Corre com 12, 0, 9, 15, 6 e 18, e depois com 10, 9, 10, 11, 0 e 20.

   O que deves ver: no primeiro caso, 3, igual ao de antes. No segundo, 2, quando deviam ser 4. Só o caso com o 10 apanhou o erro. Volta a pôr o `>=`.

### Paragem 8

O `noite_equipa.py` conta os jogadores que chegaram à meta. O ficheiro completo, se ficares por aqui:

```python
# noite_equipa.py: os pontos dos 6 jogadores da equipa, numa noite de jogo.
NUMERO_DE_JOGADORES = 6
META = 10

total_pontos = 0
na_meta = 0
# O fim do range não entra: para ir do jogador 1 ao jogador 6, o fim tem de ser 7.
for jogador in range(1, NUMERO_DE_JOGADORES + 1):
    pontos = int(input("Pontos do jogador " + str(jogador) + "? "))
    total_pontos = total_pontos + pontos
    # Dentro do if, o contador só aumenta nas voltas em que o jogador chegou à meta.
    if pontos >= META:
        na_meta = na_meta + 1
print("Total da equipa:", total_pontos, "pontos")
# A média por jogador divide o total pelos 6 jogadores.
media = total_pontos / NUMERO_DE_JOGADORES
print("Média por jogador:", media, "pontos")
print("Jogadores que chegaram à meta:", na_meta)
```

## Fase 9, opcional: A validação repetida pede o valor outra vez

O programa passa a recusar pontos negativos, com um `while` dentro do `for`. Em cada volta do `for`, o `while` pergunta outra vez até o valor ser válido. Rever: [A validação repetida pede o valor outra vez](../04-ciclos-while-e-for.md#a-validação-repetida-pede-o-valor-outra-vez).

1. Logo a seguir à linha do `input` que está dentro do `for`, acrescenta estas linhas, com a indentação que mostram:

   ```python
       # Validação repetida: um número negativo é um engano, e a pergunta repete-se.
       while pontos < 0:
           pontos = int(input("Não pode ser negativo. Pontos do jogador " + str(jogador) + "? "))
   ```

2. Corre e escreve 12, -5, 0, 9, 15, 6 e 18. O que deves ver:

   ```text
   Pontos do jogador 1? 12
   Pontos do jogador 2? -5
   Não pode ser negativo. Pontos do jogador 2? 0
   Pontos do jogador 3? 9
   Pontos do jogador 4? 15
   Pontos do jogador 5? 6
   Pontos do jogador 6? 18
   Total da equipa: 60 pontos
   Média por jogador: 10.0 pontos
   Jogadores que chegaram à meta: 3
   ```

   O -5 foi recusado, e a pergunta repetida não conta como jogador novo. Neste programa, o -1 também seria recusado: não é sentinela.

   O `while` fica antes da soma, e por isso só um valor válido chega às contas. Depois dela, o -5 já tinha entrado, e o total dava 55.

### Paragem 9

O `noite_equipa.py` recusa os negativos. O ficheiro completo, com a validação:

```python
# noite_equipa.py: os pontos dos 6 jogadores da equipa, numa noite de jogo.
NUMERO_DE_JOGADORES = 6
META = 10

total_pontos = 0
na_meta = 0
# O fim do range não entra: para ir do jogador 1 ao jogador 6, o fim tem de ser 7.
for jogador in range(1, NUMERO_DE_JOGADORES + 1):
    pontos = int(input("Pontos do jogador " + str(jogador) + "? "))
    # Validação repetida: um número negativo é um engano, e a pergunta repete-se.
    while pontos < 0:
        pontos = int(input("Não pode ser negativo. Pontos do jogador " + str(jogador) + "? "))
    total_pontos = total_pontos + pontos
    # Dentro do if, o contador só aumenta nas voltas em que o jogador chegou à meta.
    if pontos >= META:
        na_meta = na_meta + 1
print("Total da equipa:", total_pontos, "pontos")
# A média por jogador divide o total pelos 6 jogadores.
media = total_pontos / NUMERO_DE_JOGADORES
print("Média por jogador:", media, "pontos")
print("Jogadores que chegaram à meta:", na_meta)
```

## Se alguma coisa falhar

1. Guardaste o ficheiro? O Python corre o que está no disco, e não o que vês no ecrã.
2. Estás na pasta certa? No terminal, o texto antes do cursor tem de ter `fp-python` no fim, antes do `>` ou do `%`.
3. Estás na consola do Python sem quereres? Se a linha começa por `>>>`, escreve `exit()` e carrega em Enter.
4. Não tens a pasta `fp-python`, ou não te lembras de como se cria um ficheiro ou se abre o terminal ou a consola? Vê [Preparar o projeto](01-do-pseudocodigo-ao-python-laboratorio.md#preparar-o-projeto) e as fases 1 e 2 do laboratório 01.

### O programa não termina

Olha para o cursor. À frente de uma pergunta, o programa está à espera da tua resposta. Numa linha vazia, ou com o ecrã a encher-se com a mesma linha, é um ciclo infinito. Clica no terminal, carrega em Ctrl+C e procura a atualização que falta.

### `SyntaxError: expected ':'`

Faltam os dois pontos no fim da linha do `while`, do `for`, do `if` ou do `else`.

### `IndentationError: expected an indented block after ...`

A linha a seguir aos dois pontos tem de ficar quatro espaços mais para dentro do que a linha dos dois pontos.

### `IndentationError: unexpected indent`

Esta linha tem espaços a mais, ou uma linha acima dela ficou encostada à margem sem dever. Compara as margens com as do ficheiro completo: na paragem 5, o `noite.py`; na paragem 8, o `noite_equipa.py`.

### `ValueError: invalid literal for int() with base 10`

Carregaste em Enter sem escrever nada, escreveste uma letra ou um número com casas decimais. Corre outra vez e escreve só números inteiros.

### Escrevo -1 e o programa continua a perguntar

Falta o `int` numa das duas leituras. Se acontece com o -1 logo à primeira, é na de antes do ciclo. Se acontece depois de outro valor, é na do fim do corpo. O -1 fica guardado como texto, e um texto nunca é igual a um número.

### `TypeError: unsupported operand type(s) for +: 'int' and 'str'`

Numa das leituras, falta o `int`. A mensagem aponta a linha da soma, mas a causa está na leitura.

### `ZeroDivisionError: division by zero`

A divisão da média não está dentro do `if partidas > 0:`.

### O resultado está errado e não aparece nenhuma mensagem

Acrescenta linhas de observação e compara a tabela observada com a prevista, linha a linha.

## Desafios

Faz cada desafio num ficheiro novo, como `noite_desafio_1.py`, com o código do programa copiado para lá. Calcula os casos à mão antes de correres.

1. No `noite.py`, conta também as partidas em que não fizeste pontos, e escreve o número delas depois de `Partidas jogadas`. Testa com 12, 0, 9, -1, que deve dar 1, e com um caso só de partidas sem pontos. Rever: [Contar só algumas voltas](../04-ciclos-while-e-for.md#contar-só-algumas-voltas).
2. No `noite_equipa.py`, pergunta primeiro quantos jogadores tem a equipa, e aceita só um número de 1 a 10. Depois pede os pontos de cada um. Testa com 0, 11 e 1 jogador, que fez 7 pontos. Testa também com 6 jogadores, com 12, 0, 9, 15, 6 e 18 pontos: dá os mesmos 60 pontos e a média de 10.0. Pista: o número lido vai para o `range` e para a divisão da média. A média precisa do `if`? Rever: [A validação repetida pede o valor outra vez](../04-ciclos-while-e-for.md#a-validação-repetida-pede-o-valor-outra-vez).
3. No `noite.py`, não aceites pontos negativos, exceto o -1, que continua a ser a sentinela. Com 12, -5, 0, 9 e -1, o programa recusa o -5, pergunta outra vez, e no fim mostra 3 partidas e 21 pontos. Pista: há duas leituras, e as duas têm de ser validadas. Que condição é verdadeira para o -5 e falsa para o -1? Rever: [A validação repetida pede o valor outra vez](../04-ciclos-while-e-for.md#a-validação-repetida-pede-o-valor-outra-vez).

## Antes de terminares

- [ ] O `noite.py` dá o resultado certo nos três casos: -1; 15 e -1; 12, 0, 9 e -1.
- [ ] O `noite_equipa.py` pergunta os jogadores de 1 a 6. Com 12, 0, 9, 15, 6 e 18, dá 60 pontos, 10.0 pontos e 3 jogadores na meta.
- [ ] As linhas de observação já saíram do `noite.py`.

![Rodapé](../../imagens/rodape.png)
