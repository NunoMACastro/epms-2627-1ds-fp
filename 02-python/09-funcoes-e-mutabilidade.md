![Cabeçalho](../imagens/cabecalho.png)

# Funções, mutabilidade e transformações legíveis

Na primeira parte, vês o que acontece quando dois nomes ficam com a mesma lista e quando uma função muda a lista que recebe. Testas cada função com o `assert`, que só fala quando alguma coisa está errada. Na segunda parte, escreves funções que devolvem listas novas, também na forma curta das listas em compreensão, e juntas várias num programa.

Usas as funções do tema 06 e as coleções dos temas 07 e 08. Rever: [Testar cada função sozinha](06-funcoes.md#testar-cada-função-sozinha), [As variáveis de uma função são locais](06-funcoes.md#as-variáveis-de-uma-função-são-locais), [Os textos não mudam, as listas mudam](07-textos-e-listas-que-mudam.md#os-textos-não-mudam-as-listas-mudam) e [Um dicionário procura por chave](08-tuplos-dicionarios-e-conjuntos.md#um-dicionário-procura-por-chave). Para praticar: [laboratório](laboratorios/09-funcoes-e-mutabilidade-laboratorio.md) e [ficha de exercícios](exercicios/09-funcoes-e-mutabilidade-exercicios.md).

## Neste guia

1. [Parte 1: Quem muda a lista](#parte-1-quem-muda-a-lista)
2. [Parte 2: Listas novas a partir de outras](#parte-2-listas-novas-a-partir-de-outras)
3. [Exemplo guiado: a tua semana de jogo, com funções](#exemplo-guiado-a-tua-semana-de-jogo-com-funções)

## Parte 1: Quem muda a lista

### Dois nomes para a mesma lista

Fizeste uma lista com os jogos para sábado à noite. Para experimentares uma mudança sem a estragar, escreves `rascunho = jogos` e mudas o rascunho. Antes de leres a última linha, diz de cabeça o que ela mostra.

```text
>>> jogos = ["Tetris", "Celeste", "Minecraft"]
>>> rascunho = jogos
>>> rascunho.append("Portal 2")
>>> rascunho
['Tetris', 'Celeste', 'Minecraft', 'Portal 2']
>>> jogos
['Tetris', 'Celeste', 'Minecraft', 'Portal 2']
```

A lista `jogos` também ganhou o Portal 2. A linha `rascunho = jogos` não fez uma lista nova: deu um segundo nome à mesma lista. O `append` mudou essa lista, e a mudança vê-se pelos dois nomes.

```mermaid
graph LR
    J["jogos"] --> L["['Tetris', 'Celeste', 'Minecraft', 'Portal 2']"]
    R["rascunho"] --> L
```

Os dois nomes apontam para a mesma lista. Uma mudança feita por um deles, com um método ou com um índice, como `rascunho[0] = "Tetris 99"`, vê-se também pelo outro.

Com números, textos e tuplos, isto nunca se nota, porque são imutáveis. Em `a = 5`, `b = a` e `b = b + 1`, a conta faz um número novo, o 6, e só o nome `b` passa a apontar para ele. O `a` continua com o 5. Uma lista é mutável, e por isso dois nomes para a mesma lista fazem diferença.

<details>
<summary>Para ires mais longe: o <code>is</code></summary>

Para saber se dois nomes apontam para a mesma lista, há o `is`. Depois de `rascunho = jogos`, `rascunho is jogos` dá `True`. Com uma cópia, como a da secção seguinte, dá `False`, mesmo que as duas listas tenham os mesmos elementos.

</details>

### Copiar uma lista com `copy`

Para mexer num rascunho sem tocar na lista original, é preciso outra lista, com os mesmos elementos. O método `copy` faz essa cópia e devolve-a.

```text
>>> jogos = ["Tetris", "Celeste", "Minecraft"]
>>> rascunho = jogos.copy()
>>> rascunho == jogos
True
>>> rascunho.append("Portal 2")
>>> rascunho
['Tetris', 'Celeste', 'Minecraft', 'Portal 2']
>>> jogos
['Tetris', 'Celeste', 'Minecraft']
>>> rascunho == jogos
False
```

O `==` também compara listas: dá `True` quando as duas têm os mesmos elementos, pela mesma ordem. Logo a seguir à cópia, são iguais, mas já são duas listas. O `append` mudou só a do `rascunho`.

```mermaid
graph LR
    J["jogos"] --> L1["['Tetris', 'Celeste', 'Minecraft']"]
    R["rascunho"] --> L2["['Tetris', 'Celeste', 'Minecraft', 'Portal 2']"]
```

Cada nome tem agora a sua lista. Já conhecias uma função que devolve uma lista nova: o `sorted`, do tema 07, deixa a lista original como estava.

<details>
<summary>Para ires mais longe: a cópia de uma lista de listas</summary>

O `copy` copia só a lista de fora. Numa lista de listas, como a tabela das moedas do tema 05, as linhas da cópia são as mesmas listas do original. Depois de `copia = tabela.copy()`, a linha `copia[0][1] = 0` muda também `tabela[0][1]`.

</details>

### Uma função recebe a lista, e não uma cópia

Num jogo online, a média de um jogador calcula-se sem a pior partida. Esta função calcula-a, mas faz mais do que isso. Antes de leres o resultado, diz o que mostra o último `print`.

```python
# media_sem_a_pior.py: a média das partidas de um jogador, sem a pior.


def media_sem_a_pior(pontos):
    """Devia devolver a média dos pontos sem a pior partida."""
    pontos.remove(min(pontos))
    return sum(pontos) / len(pontos)


partidas = [1200, 400, 2000, 1000]
print("Média sem a pior:", media_sem_a_pior(partidas))
print("Partidas:", partidas)
```

O resultado é este:

```text
Média sem a pior: 1400.0
Partidas: [1200, 2000, 1000]
```

A média está certa, mas a partida de 400 pontos desapareceu da lista da parte principal. Na primeira fase de uma chamada, os argumentos passam para os parâmetros. Com uma lista, o parâmetro passa a ser mais um nome para a mesma lista, como se a chamada fizesse `pontos = partidas`. O `remove` muda essa lista, e a mudança vê-se fora da função.

```mermaid
graph LR
    P["partidas, na parte principal"] --> L["[1200, 400, 2000, 1000]"]
    Q["pontos, dentro da função"] --> L
```

Durante a chamada, o nome da parte principal e o parâmetro apontam para a mesma lista.

Uma função pode mudar a lista que recebe com um método, como o `append`, o `remove` e o `pop`, ou com uma atribuição por índice. Essa mudança fica feita na lista de quem a chamou. Para trabalhar sem mexer nela, a função faz uma cópia e muda só a cópia:

```python
def media_sem_a_pior(pontos):
    """Devolve a média dos pontos sem a pior partida.

    Recebe a lista dos pontos de cada partida, ints, com pelo menos duas.
    Devolve a média das outras partidas, um float.
    Não altera a lista que recebe.
    """
    restantes = pontos.copy()
    restantes.remove(min(restantes))
    return sum(restantes) / len(restantes)
```

Com esta versão, o programa escreve `Média sem a pior: 1400.0` e `Partidas: [1200, 400, 2000, 1000]`. A lista da parte principal fica com as quatro partidas.

### Dar um valor a um nome dentro da função cria uma variável local

Um programa guarda o total de minutos de jogo numa variável da parte principal, e uma função tenta somar-lhe mais uma sessão:

```python
# total_minutos.py: tenta somar os minutos de uma sessão a uma variável da parte principal.
total_minutos = 0


def registar(minutos):
    """Devia somar os minutos de uma sessão ao total."""
    total_minutos = total_minutos + minutos


registar(30)
print(total_minutos)
```

O programa para logo na chamada:

```text
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\fp-python\total_minutos.py", line 10, in <module>
    registar(30)
    ~~~~~~~~^^^^
  File "C:\Users\aluno\Documents\fp-python\total_minutos.py", line 7, in registar
    total_minutos = total_minutos + minutos
                    ^^^^^^^^^^^^^
UnboundLocalError: cannot access local variable 'total_minutos' where it is not associated with a value
```

A mensagem diz *cannot access local variable*, não é possível usar a variável local. E diz porquê: *where it is not associated with a value*, onde ela ainda não tem valor. Quando uma função dá um valor a um nome, com o `=`, esse nome passa a ser uma variável local, na função toda. A linha 7 tenta ler o `total_minutos` local antes de ele ter valor, e o da parte principal nem é visto.

Com um parâmetro, o `=` também só mexe no nome local, e aqui não há erro nenhum:

```python
# esvaziar.py: uma função que tenta esvaziar a lista que recebe com o =.


def esvaziar(pontos):
    """Devia esvaziar a lista, mas só dá outro valor ao nome local."""
    pontos = []


ronda = [900, 400]
esvaziar(ronda)
print(ronda)
```

Aparece `[900, 400]`. Na chamada, `pontos` aponta para a lista `ronda`. A linha `pontos = []` faz o nome local apontar para uma lista vazia nova, e a lista `ronda` fica como estava.

```mermaid
graph LR
    R["ronda"] --> L1["[900, 400]"]
    P["pontos, dentro da função"] --> L2["[]"]
```

O que muda a lista de fora é um método ou uma atribuição por índice, como na secção anterior. Quando `pontos` é o parâmetro, estas três linhas parecem fazer o mesmo, mas a última é diferente:

| Dentro da função | O que faz | Vê-se fora da função? |
| --- | --- | --- |
| `pontos.append(100)` | muda a lista | sim |
| `pontos[0] = 100` | muda a lista | sim |
| `pontos = [100]` | dá outra lista ao nome local | não |

A forma das aulas é a do tema 06: a função recebe o que precisa pelos parâmetros e entrega o resultado com o `return`. É a parte principal que guarda o valor.

```python
# total_minutos.py: soma os minutos de cada sessão ao total, com uma função.


def somar_minutos(total, minutos):
    """Devolve o total de minutos depois de mais uma sessão.

    Recebe o total até agora e os minutos da sessão, dois ints.
    Devolve a soma, um int.
    """
    return total + minutos


total_minutos = 0
total_minutos = somar_minutos(total_minutos, 30)
total_minutos = somar_minutos(total_minutos, 45)
print(total_minutos)
```

Aparece 75. Cada chamada recebe o total, devolve o total novo, e a parte principal guarda-o.

<details>
<summary>Para ires mais longe: o <code>global</code></summary>

O Python tem a palavra `global`, que deixa uma função dar valores a uma variável da parte principal: escreve-se `global total_minutos` na primeira linha do corpo. Nas aulas não se usa. Uma função assim depende do que está fora dela, e deixa de se poder testar sozinha.

</details>

### As funções que alteram e as funções que devolvem

Uma função que trabalha com uma lista pode fazer o seu trabalho de duas maneiras. Pode alterar a lista que recebe e não devolver nada, como o `append`. Ou pode deixar a lista como está e devolver uma lista nova, como o `sorted`. As listas têm um método que mostra bem a diferença, o `sort`, que ordena a própria lista e devolve `None`.

```text
>>> pontos = [1200, 400, 2000]
>>> sorted(pontos)
[400, 1200, 2000]
>>> pontos
[1200, 400, 2000]
>>> pontos.sort()
>>> pontos
[400, 1200, 2000]
```

O `sorted` mostrou uma lista nova e não mexeu na lista `pontos`. O `sort` não mostrou nada, porque devolveu `None`, e a lista ficou ordenada. Quase tudo o que já usas com listas é de um dos dois tipos:

| Alteram a lista, e devolvem `None` | Deixam a lista como está, e devolvem um valor |
| --- | --- |
| `append`, `insert`, `remove`, `sort` | `copy`, `sorted`, `sum`, `max`, `min`, `len` |

O `pop` faz as duas coisas: tira um elemento da lista e devolve-o.

As funções que escreves também podem ser de um tipo ou do outro. Copiaste títulos de jogos de uma página da internet, e vieram com espaços a mais nas pontas. Estas duas funções tiram-nos:

```python
# arrumar_titulos.py: duas maneiras de tirar os espaços das pontas dos títulos.


def arrumar(titulos):
    """Tira os espaços das pontas de cada título.

    Recebe a lista dos títulos, textos. Não devolve nada.
    Altera a lista que recebe: cada título fica sem os espaços das pontas.
    """
    for i in range(0, len(titulos)):
        titulos[i] = titulos[i].strip()


def arrumados(titulos):
    """Devolve os títulos sem os espaços das pontas.

    Recebe a lista dos títulos, textos. Devolve uma lista nova, do mesmo
    tamanho, com cada título sem os espaços das pontas.
    Não altera a lista que recebe.
    """
    novos = []
    for titulo in titulos:
        novos.append(titulo.strip())
    return novos


escritos = ["  Tetris", "Celeste ", " Minecraft "]
print(arrumados(escritos))
print(escritos)
arrumar(escritos)
print(escritos)
```

O resultado é este:

```text
['Tetris', 'Celeste', 'Minecraft']
['  Tetris', 'Celeste ', ' Minecraft ']
['Tetris', 'Celeste', 'Minecraft']
```

A função `arrumados` devolveu uma lista nova, e a lista `escritos` ficou com os espaços. A função `arrumar` não devolveu nada, mas mudou a lista `escritos`.

Nas aulas, uma função que recebe uma lista não a altera. Quando o resultado é uma lista, devolve uma lista nova. Assim, quem a chama não perde os dados que tinha. Quando alterar a lista é o trabalho da função, a documentação avisa: "Altera a lista que recebe". Nesse caso, a função não devolve nada.

O erro típico é guardar o resultado de uma função que altera. Com `escritos = arrumar(escritos)`, a lista fica arrumada, mas o nome `escritos` passa a guardar o `None` que a função devolveu, e a lista perde-se. É o que acontecia com o `append`, no tema 07.

### O contrato diz o que a função recebe, devolve e altera

Queres usar a `media_sem_a_pior` sem ler o corpo dela. Precisas de saber o que lhe dás, o que ela entrega e se mexe na tua lista. É o contrato da função, e está na documentação:

| Parte do contrato | Na documentação da `media_sem_a_pior` |
| --- | --- |
| O que recebe | a lista dos pontos de cada partida, ints, com pelo menos duas |
| O que devolve | a média das outras partidas, um float |
| O que altera | nada: "Não altera a lista que recebe" |

As duas primeiras partes já as escreves desde o tema 06. A terceira é nova, porque só com valores que mudam, como as listas, é que uma função pode mudar o que recebe. Rever: [Escrever uma função](../01-algoritmos/05-funcoes-e-modelo-integrado.md#escrever-uma-função).

Num contrato, cada lado cumpre a sua parte. Quem chama a função dá-lhe o que ela pede. A função entrega o que promete, e não muda o que diz que não muda. O "com pelo menos duas" é a parte de quem chama, a que na algoritmia se chamou pré-condição. Com uma lista de uma só partida, a função tirava essa partida e dividia por zero.

Quem usa a função só precisa do contrato, como usavas o `abs` sem saber como ele faz a conta. É a abstração do tema 08, aplicada às funções: o contrato guarda só o que quem chama precisa de saber. Rever: [Escolher a representação](08-tuplos-dicionarios-e-conjuntos.md#escolher-a-representação).

### O `assert` confirma um teste sem escrever nada

As linhas de teste do tema 06 escrevem o devolvido e o esperado, e és tu que comparas cada linha. Com muitos testes, uma linha errada passa despercebida. O **`assert`**, que em inglês quer dizer afirmar, faz a comparação sozinho.

Escreve-se `assert` e uma condição. Se a condição der `True`, o programa continua sem escrever nada. Se der `False`, o programa para com **`AssertionError`** e mostra a linha do teste que falhou.

```python
# arrumados_testes.py: a função arrumados, testada com assert.


def arrumados(titulos):
    """Devolve os títulos sem os espaços das pontas.

    Recebe a lista dos títulos, textos. Devolve uma lista nova, do mesmo
    tamanho, com cada título sem os espaços das pontas.
    Não altera a lista que recebe.
    """
    novos = []
    for titulo in titulos:
        novos.append(titulo.strip())
    return novos


# Testes das funções: não escrevem nada quando passam.
assert arrumados([]) == []
assert arrumados([" Tetris "]) == ["Tetris"]
assert arrumados(["Celeste", "  Minecraft"]) == ["Celeste", "Minecraft"]
# A lista dada à função tem de ficar como estava.
lista_de_teste = ["  Tetris"]
arrumados(lista_de_teste)
assert lista_de_teste == ["  Tetris"]
```

O programa não escreve nada: os quatro testes passaram. Cada um confirma uma promessa do contrato. Os três primeiros confirmam o que a função devolve. O último confirma que ela não mexeu na lista que recebeu. Aí, a função chama-se sem guardar o que devolve, porque só interessa como ficou a lista. Um caso que o contrato não aceita, como a lista de uma só partida na `media_sem_a_pior`, não se testa.

Com o esperado mal calculado, como `assert arrumados([" Tetris "]) == ["Tetris "]`, o programa para:

```text
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\fp-python\arrumados_testes.py", line 19, in <module>
    assert arrumados([" Tetris "]) == ["Tetris "]
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError
```

A linha apontada é a do teste que falhou. Os testes que vêm depois já não correm, e por isso corrige-se e corre-se outra vez. Como no tema 06, ou a função está errada, ou o esperado foi mal calculado.

Quando a função já devolve `True` ou `False`, a chamada é a própria condição. Com a `pode_jogar`, do tema 06, escreve-se `assert pode_jogar(12)`. Quando o esperado é `False`, põe-se um `not`: `assert not pode_jogar(11)`.

Os testes com `assert` ficam onde estavam as linhas de teste, depois das funções e antes da parte principal. Ao contrário das linhas com `print`, ficam ligados. Quando passam, não se dá por eles, e quando mudares uma função, avisam-te se ela deixou de funcionar.

O `assert` serve para testares as tuas funções com valores que escolheste. O que a pessoa escreve no teclado confirma-se com um `if` ou com um `while`, como nos temas 03 e 04. Assim, a pessoa recebe uma mensagem para ela. Um `assert` que falha para o programa com uma mensagem para quem programa, e não para quem usa o programa.

## Parte 2: Listas novas a partir de outras

### Não se muda uma lista enquanto se percorre

Apontaste a duração de cada sessão de jogo, em minutos, e enganaste-te em algumas: ficaram com 0 ou com um número negativo. Para as tirar, parece natural percorrer a lista e remover as erradas. Antes de leres o resultado, diz que lista esperas.

```python
# limpar_duracoes.py: tenta tirar da lista as durações que não são válidas.
duracoes = [30, -5, -10, 45, 0, 20]
for minutos in duracoes:
    if minutos <= 0:
        duracoes.remove(minutos)
print(duracoes)
```

Aparece `[30, -10, 45, 20]`. O -10 ficou na lista, e não há mensagem de erro. Por dentro, mesmo quando percorre pelo valor, o `for` avança de posição em posição. Na primeira volta usa o elemento de índice 0, na segunda o de índice 1, e assim por diante. Quando o `remove` tira um elemento, os que estão depois dele passam uma posição para a frente, e o `for` salta o seguinte.

| Volta | Índice | `minutos` | `duracoes` no fim da volta |
| ---: | ---: | ---: | --- |
| 1 | 0 | 30 | `[30, -5, -10, 45, 0, 20]` |
| 2 | 1 | -5 | `[30, -10, 45, 0, 20]` |
| 3 | 2 | 45 | `[30, -10, 45, 0, 20]` |
| 4 | 3 | 0 | `[30, -10, 45, 20]` |

Na volta 2, o -5 sai, e o -10 passa para o índice 1, que já foi visitado. Na volta 3, o índice 2 já é o 45. Depois da volta 4, a lista tem quatro elementos, não há índice 4, e o ciclo acaba.

Não se tiram nem se acrescentam elementos a uma lista enquanto um `for` a percorre. Faz-se uma lista nova, e junta-se-lhe só o que fica:

```python
# limpar_duracoes.py: junta numa lista nova só as durações válidas.
duracoes = [30, -5, -10, 45, 0, 20]
validas = []
for minutos in duracoes:
    if minutos > 0:
        validas.append(minutos)
print(validas)
print(duracoes)
```

Aparecem `[30, 45, 20]` e a lista original, inteira. A condição passou a dizer o que fica, e não o que sai.

### Uma lista em compreensão transforma cada elemento

Muitas funções deste guia fazem uma lista nova da mesma maneira. Começam com `[]`, percorrem outra lista e juntam um valor por cada elemento. O Python tem uma forma curta para isto, a **lista em compreensão**, do inglês *list comprehension*. Estas duas versões fazem a mesma lista:

```python
novos = []
for titulo in titulos:
    novos.append(titulo.strip())
```

```python
novos = [titulo.strip() for titulo in titulos]
```

Lê-se a partir do `for`: para cada `titulo` em `titulos`, junta `titulo.strip()`. O que está antes do `for` é o valor que entra na lista nova, um por volta. Os parênteses retos dizem que o resultado é uma lista, e a lista original não muda.

Com `titulos = ["  Tetris", "Celeste ", " Minecraft "]`, a lista nova faz-se assim:

| Volta | `titulo` | O que entra | A lista nova no fim da volta |
| ---: | --- | --- | --- |
| 1 | `'  Tetris'` | `'Tetris'` | `['Tetris']` |
| 2 | `'Celeste '` | `'Celeste'` | `['Tetris', 'Celeste']` |
| 3 | `' Minecraft '` | `'Minecraft'` | `['Tetris', 'Celeste', 'Minecraft']` |

```text
>>> titulos = ["Tetris", "Celeste", "Minecraft"]
>>> [titulo.upper() for titulo in titulos]
['TETRIS', 'CELESTE', 'MINECRAFT']
>>> [len(titulo) for titulo in titulos]
[6, 7, 9]
>>> titulos
['Tetris', 'Celeste', 'Minecraft']
```

Com a lista em compreensão, o corpo da `arrumados` fica numa só linha:

```python
def arrumados(titulos):
    """Devolve os títulos sem os espaços das pontas.

    Recebe a lista dos títulos, textos. Devolve uma lista nova, do mesmo
    tamanho, com cada título sem os espaços das pontas.
    Não altera a lista que recebe.
    """
    return [titulo.strip() for titulo in titulos]
```

Os quatro testes da secção do `assert` continuam a passar. É assim que se confirma que a versão nova faz o mesmo que a do ciclo.

### O `if` da lista em compreensão escolhe os elementos

A lista em compreensão também pode escolher os elementos, com um `if` no fim. É o ciclo que escolhia as durações válidas, numa linha:

```python
validas = [minutos for minutos in duracoes if minutos > 0]
```

Para cada `minutos` em `duracoes`, se `minutos > 0`, junta `minutos`. Com `[30, -5, -10, 45, 0, 20]`, dá `[30, 45, 20]`. O `if` vem sempre depois do `for`.

| `minutos` | `minutos > 0` | O que entra | `validas` no fim da volta |
| ---: | --- | --- | --- |
| 30 | `True` | 30 | `[30]` |
| -5 | `False` | nada | `[30]` |
| -10 | `False` | nada | `[30]` |
| 45 | `True` | 45 | `[30, 45]` |
| 0 | `False` | nada | `[30, 45]` |
| 20 | `True` | 20 | `[30, 45, 20]` |

O -10, que o `remove` deixava ficar, sai como os outros, porque ninguém mexe na lista `duracoes`.

Pode também transformar e escolher ao mesmo tempo. Em `[minutos * 60 for minutos in duracoes if minutos > 0]`, cada sessão válida passa a segundos, e dá `[1800, 2700, 1200]`.

A lista em compreensão serve para uma transformação ou uma escolha simples, que se lê numa linha. Quando o trabalho precisa de um `break`, de um contador ou de um dicionário, fica o ciclo, como na contagem dos votos do tema 08. Antes de escolheres a forma curta, pergunta-te se um colega percebe a linha à primeira leitura. Se a resposta for não, fica o ciclo.

### Partir um problema em funções que se encadeiam

Queres a duração média das tuas sessões, mas a lista tem enganos. São dois trabalhos: escolher as durações válidas e fazer a média. Na algoritmia, decompor era partir um problema grande em partes mais pequenas, cada uma com um objetivo que se diz numa frase. Rever: [Decompor um problema em funções](../01-algoritmos/05-funcoes-e-modelo-integrado.md#decompor-um-problema-em-funções). Em Python, cada parte é uma função, com o seu contrato e os seus testes. Se o objetivo de uma parte precisa de um "e", como "escolhe as sessões válidas e soma-as", provavelmente são duas funções.

As funções que devolvem uma lista nova encadeiam-se: o que uma devolve é o argumento da seguinte. Aqui, a `duracoes_validas` escolhe as durações e a `media`, do tema 06, faz a conta. Os contratos têm de encaixar. A `media` pede uma lista com pelo menos um número, e a `duracoes_validas` devolve `[]` quando nenhuma é válida. Por isso, a parte principal confirma que há durações válidas antes de chamar a `media`.

```python
# media_das_sessoes.py: a duração média das sessões válidas.


def duracoes_validas(duracoes):
    """Escolhe as durações válidas de uma lista de sessões.

    Recebe a lista das durações, em minutos, ints. Devolve uma lista nova,
    só com as que são mais do que 0. Não altera a lista que recebe.
    """
    return [minutos for minutos in duracoes if minutos > 0]


def media(valores):
    """Devolve a média de uma lista de números.

    Recebe uma lista de números, com pelo menos um. Devolve a média, um float.
    Não altera a lista que recebe.
    """
    return sum(valores) / len(valores)


# Testes das funções: não escrevem nada quando passam.
assert duracoes_validas([]) == []
assert duracoes_validas([30, -5, 0]) == [30]
assert media([30, 45, 15]) == 30.0


duracoes = [30, -5, 45, 0, 15]
validas = duracoes_validas(duracoes)
if len(validas) == 0:
    print("Não há sessões válidas.")
else:
    print("Duração média, em minutos:", media(validas))
```

Aparece `Duração média, em minutos: 30.0`. Com `duracoes = [-5, 0]`, aparece `Não há sessões válidas.`, e a `media` nem chega a ser chamada.

```mermaid
graph LR
    A["[30, -5, 45, 0, 15]"] -- "duracoes_validas" --> B["[30, 45, 15]"]
    B -- "media" --> C["30.0"]
```

Cada seta é uma função: recebe o valor da esquerda e devolve o da direita, que é o argumento da seguinte.

Cada função testa-se sozinha, com os seus `assert`, antes de se juntarem. Quando o resultado final está errado, os testes dizem em que parte procurar.

## Exemplo guiado: a tua semana de jogo, com funções

### O problema

> Em cada sessão de jogo, escreves num tuplo o nome do jogo, em minúsculas, e os minutos que jogaste. Uma sessão só é válida se o jogo estiver na tua biblioteca e se tiver mais do que 0 minutos. No fim da semana, queres saber quantas sessões escreveste e quantas são válidas. Das válidas, queres saber o total de minutos e os minutos de cada jogo, pelo título. A lista das sessões não pode mudar, porque a vais continuar na semana seguinte.

Para responder, são precisas quatro partes, cada uma com um objetivo que se diz numa frase. São saber se uma sessão é válida, escolher as válidas, somar os minutos e somar os minutos de cada jogo. Contar as sessões é só um `len`, e mostrar fica na parte principal. Nenhuma função altera a lista que recebe, e os testes confirmam-no.

### Confirmar uma sessão

Começa-se pela biblioteca e pela função mais pequena, com os testes logo a seguir:

```python
# semana_funcoes.py: o resumo de uma semana de jogo, com funções testadas.
# As chaves da biblioteca são os títulos em minúsculas.
BIBLIOTECA = {
    "celeste": ("Celeste", "plataformas", 2018),
    "rocket league": ("Rocket League", "desporto", 2015),
    "tetris": ("Tetris", "puzzle", 1984),
    "minecraft": ("Minecraft", "aventura", 2011)
}


def sessao_valida(sessao, biblioteca):
    """Diz se uma sessão conta para o resumo.

    Recebe a sessão, um tuplo com a chave do jogo e os minutos, e a biblioteca,
    um dicionário com os jogos pela chave. Devolve True se o jogo estiver na
    biblioteca e os minutos forem mais do que 0, e False se não.
    """
    chave, minutos = sessao
    return chave in biblioteca and minutos > 0


# Testes das funções: não escrevem nada quando passam.
assert sessao_valida(("minecraft", 45), BIBLIOTECA)
assert sessao_valida(("minecraft", 1), BIBLIOTECA)
assert not sessao_valida(("minecraft", 0), BIBLIOTECA)
assert not sessao_valida(("fortnite", 20), BIBLIOTECA)
```

Os testes passam. O tuplo da sessão vai dentro dos parênteses da chamada, e por isso aparecem dois pares. O 1 e o 0 são os dois lados da fronteira dos minutos.

### Escolher as válidas e somar os minutos

A seguir à `sessao_valida`, antes dos testes, escrevem-se as duas funções que trabalham com a lista toda:

```python
def sessoes_validas(sessoes, biblioteca):
    """Escolhe as sessões que contam para o resumo.

    Recebe a lista das sessões, tuplos com a chave do jogo e os minutos, e a
    biblioteca, um dicionário com os jogos pela chave. Devolve uma lista nova,
    só com as sessões válidas, pela mesma ordem. Não altera a lista que recebe.
    """
    return [sessao for sessao in sessoes if sessao_valida(sessao, biblioteca)]


def total_de_minutos(sessoes):
    """Soma os minutos de uma lista de sessões.

    Recebe a lista das sessões, tuplos com a chave do jogo e os minutos.
    Devolve o total, um int, ou 0 com a lista vazia.
    Não altera a lista que recebe.
    """
    return sum([minutos for chave, minutos in sessoes])
```

A `sessoes_validas` escolhe com uma função no `if` da lista em compreensão. Na `total_de_minutos`, o `for` desempacota cada tuplo, como no tema 08, e a lista nova guarda só os minutos. Por baixo dos testes da `sessao_valida`, juntam-se os destas duas:

```python
assert sessoes_validas([], BIBLIOTECA) == []
assert sessoes_validas([("fortnite", 20), ("minecraft", 45)], BIBLIOTECA) == [("minecraft", 45)]
assert total_de_minutos([]) == 0
assert total_de_minutos([("minecraft", 45), ("tetris", 30)]) == 75
lista_de_teste = [("fortnite", 20), ("minecraft", 45)]
sessoes_validas(lista_de_teste, BIBLIOTECA)
assert lista_de_teste == [("fortnite", 20), ("minecraft", 45)]
```

Os testes continuam a passar.

### Somar os minutos de cada jogo

Os minutos de cada jogo somam-se num dicionário, com o padrão que contava os votos no tema 08. Cada volta muda o dicionário, e por isso fica o ciclo. A função escreve-se a seguir à `total_de_minutos`, antes dos testes:

```python
def minutos_por_jogo(sessoes, biblioteca):
    """Soma os minutos de cada jogo, pelo título.

    Recebe a lista das sessões, tuplos com a chave do jogo e os minutos, e a
    biblioteca, um dicionário com os jogos pela chave. Todos os jogos das
    sessões têm de estar na biblioteca. Devolve um dicionário novo, com o
    título de cada jogo e os seus minutos. Não altera a lista que recebe.
    """
    minutos_de_cada = {}
    for chave, minutos in sessoes:
        titulo = biblioteca[chave][0]
        if titulo in minutos_de_cada:
            minutos_de_cada[titulo] = minutos_de_cada[titulo] + minutos
        else:
            minutos_de_cada[titulo] = minutos
    return minutos_de_cada
```

A frase "Todos os jogos das sessões têm de estar na biblioteca" é a parte de quem chama. Com um jogo desconhecido, a linha do `titulo` parava o programa com `KeyError`. Os testes, por baixo dos outros:

```python
assert minutos_por_jogo([], BIBLIOTECA) == {}
sessoes_de_teste = [("minecraft", 45), ("minecraft", 60), ("tetris", 30)]
assert minutos_por_jogo(sessoes_de_teste, BIBLIOTECA) == {"Minecraft": 105, "Tetris": 30}
```

Dois dicionários são iguais com `==` quando têm os mesmos pares, seja qual for a ordem.

### A parte principal

Com as quatro funções testadas, a parte principal só as encadeia e mostra os resultados:

```python
sessoes = [("minecraft", 45), ("rocket league", 30), ("fortnite", 20),
           ("minecraft", 60), ("celeste", 0), ("rocket league", 25)]
validas = sessoes_validas(sessoes, BIBLIOTECA)
print("Sessões escritas:", len(sessoes))
print("Sessões válidas:", len(validas))
print("Total de minutos:", total_de_minutos(validas))
for titulo, minutos in minutos_por_jogo(validas, BIBLIOTECA).items():
    print(f"{titulo}: {minutos}")
```

O resultado é este:

```text
Sessões escritas: 6
Sessões válidas: 4
Total de minutos: 160
Minecraft: 105
Rocket League: 55
```

A `minutos_por_jogo` recebe a lista `validas`, e não a `sessoes`, porque o contrato dela só aceita jogos da biblioteca. O resultado de uma função é o argumento da seguinte.

### Os casos de teste

Para cada caso, muda-se a lista `sessoes` da parte principal.

| `sessoes` | O que testa | O que deve aparecer |
| --- | --- | --- |
| `[]` | a lista vazia | `Sessões escritas: 0`, `Sessões válidas: 0` e `Total de minutos: 0` |
| `[("fortnite", 20)]` | só um jogo que não tens | `Sessões escritas: 1`, `Sessões válidas: 0` e `Total de minutos: 0` |
| `[("celeste", 1)]` | a fronteira dos minutos | `Sessões escritas: 1`, `Sessões válidas: 1`, `Total de minutos: 1` e `Celeste: 1` |

Se um destes casos falhasse, a procura começava pela parte principal, porque cada função já passou os seus testes.

## Erros frequentes

### O `if` antes do `for`

Com `[minutos if minutos > 0 for minutos in duracoes]`, o programa nem começa: `SyntaxError: expected 'else' after 'if' expression`. Um `if` antes do `for` é outra construção do Python, que pede um `else`. Para escolher elementos, o `if` vai no fim: `[minutos for minutos in duracoes if minutos > 0]`.

### Um `assert` com um só sinal de igual

Com `assert arrumados([" Tetris "]) = ["Tetris"]`, aparece `SyntaxError: invalid syntax`, com a seta debaixo do `=`. O `=` dá um valor a um nome, e não compara. Num teste, compara-se com `==`.

## Palavras novas deste guia

- `UnboundLocalError`: o erro de usar uma variável local antes de ela ter valor.
- `assert`: a instrução que confirma uma condição num teste; não escreve nada quando a condição dá `True`, e para o programa quando dá `False`.
- `AssertionError`: o erro de um `assert` cuja condição deu `False`.
- Lista em compreensão: a forma curta de fazer uma lista nova a partir de outra, como `[titulo.strip() for titulo in titulos]`.

## O que vem a seguir

No tema seguinte, Módulos, ambiente e exceções, guardas as funções num ficheiro próprio e usa-las noutro. Também tratas os erros previsíveis, como um texto que não é número.

![Rodapé](../imagens/rodape.png)
