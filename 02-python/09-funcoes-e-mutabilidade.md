![Cabeçalho](../imagens/cabecalho.png)

# Funções, mutabilidade e transformações legíveis

Neste guia, vês o que acontece quando dois nomes ficam com a mesma lista e quando uma função muda a lista que recebe. Escreves funções que devolvem listas novas, também na forma curta das listas em compreensão. Testas cada função com o `assert`, que só fala quando alguma coisa está errada.

Usa as funções do tema 06 e as coleções dos temas 07 e 08. Rever: [Testar cada função sozinha](06-funcoes.md#testar-cada-função-sozinha), [As variáveis de uma função são locais](06-funcoes.md#as-variáveis-de-uma-função-são-locais), [Os textos não mudam, as listas mudam](07-textos-e-listas-que-mudam.md#os-textos-não-mudam-as-listas-mudam) e [Um dicionário procura por chave](08-tuplos-dicionarios-e-conjuntos.md#um-dicionário-procura-por-chave). Para praticar: [laboratório](laboratorios/09-funcoes-e-mutabilidade-laboratorio.md) e [ficha de exercícios](exercicios/09-funcoes-e-mutabilidade-exercicios.md).

## Neste guia

1. [Dois nomes para a mesma lista](#dois-nomes-para-a-mesma-lista)
2. [Copiar uma lista com `copy`](#copiar-uma-lista-com-copy)
3. [Uma função recebe a lista, e não uma cópia](#uma-função-recebe-a-lista-e-não-uma-cópia)
4. [Dar um valor a um nome dentro da função cria uma variável local](#dar-um-valor-a-um-nome-dentro-da-função-cria-uma-variável-local)
5. [As funções que alteram e as funções que devolvem](#as-funções-que-alteram-e-as-funções-que-devolvem)
6. [O `assert` confirma um teste sem escrever nada](#o-assert-confirma-um-teste-sem-escrever-nada)
7. [Não se muda uma lista enquanto se percorre](#não-se-muda-uma-lista-enquanto-se-percorre)
8. [Uma lista em compreensão transforma cada elemento](#uma-lista-em-compreensão-transforma-cada-elemento)
9. [O `if` da lista em compreensão escolhe os elementos](#o-if-da-lista-em-compreensão-escolhe-os-elementos)
10. [O contrato diz o que a função recebe, devolve e altera](#o-contrato-diz-o-que-a-função-recebe-devolve-e-altera)
11. [Partir um problema em funções que se encadeiam](#partir-um-problema-em-funções-que-se-encadeiam)
12. [Exemplo guiado: o resumo das sessões, com funções](#exemplo-guiado-o-resumo-das-sessões-com-funções)

## Dois nomes para a mesma lista

O clube de videojogos guarda numa lista os jogos da noite de sexta. Para experimentar uma mudança sem estragar a lista, alguém escreve `rascunho = jogos` e muda o rascunho. Antes de leres a última linha, diz de cabeça o que ela mostra.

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

Com números, textos e tuplos, isto nunca se nota, porque eles não mudam. Em `a = 5`, `b = a` e `b = b + 1`, a conta faz um número novo, o 6, e só o nome `b` passa a apontar para ele. O `a` continua com o 5. Uma lista muda, e por isso dois nomes para a mesma lista fazem diferença.

<details>
<summary>Para ires mais longe: o <code>is</code></summary>

Para saber se dois nomes apontam para a mesma lista, há o `is`. Depois de `rascunho = jogos`, `rascunho is jogos` dá `True`. Com uma cópia, como a da secção seguinte, dá `False`, mesmo que as duas listas tenham os mesmos elementos.

</details>

## Copiar uma lista com `copy`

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

## Uma função recebe a lista, e não uma cópia

Num jogo online, a média de um jogador conta sem a pior partida. Esta função calcula-a, mas faz mais do que isso. Antes de leres o resultado, diz o que mostra o último `print`.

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

## Dar um valor a um nome dentro da função cria uma variável local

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

O que muda a lista de fora é um método ou uma atribuição por índice, como na secção anterior.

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

## As funções que alteram e as funções que devolvem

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

O `sorted` mostrou uma lista nova e não mexeu no `pontos`. O `sort` não mostrou nada, porque devolveu `None`, e a lista ficou ordenada.

As funções que escreves também podem ser de um tipo ou do outro. Os títulos que os sócios escrevem chegam muitas vezes com espaços a mais nas pontas, e estas duas funções tiram-nos:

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

A `arrumados` devolveu uma lista nova, e a `escritos` ficou com os espaços. A `arrumar` não devolveu nada, mas mudou a `escritos`.

Nas aulas, uma função que recebe uma lista não a altera. Quando o resultado é uma lista, devolve uma lista nova. Assim, quem a chama não perde os dados que tinha. Quando alterar a lista é o trabalho da função, a documentação diz "Altera a lista que recebe", e a função não devolve nada.

O erro típico é guardar o resultado de uma função que altera. Com `escritos = arrumar(escritos)`, a lista fica arrumada, mas o nome `escritos` passa a guardar o `None` que a função devolveu, e a lista perde-se. É o que acontecia com o `append`, no tema 07.

## O `assert` confirma um teste sem escrever nada

As linhas de teste do tema 06 escrevem o devolvido e o esperado, e és tu que comparas cada linha. Com muitos testes, uma linha errada passa despercebida. O **`assert`**, do inglês *assert*, afirmar, faz a comparação sozinho.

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

O programa não escreve nada: os quatro testes passaram. O último confirma que a função não mexeu na lista que recebeu.

Com o esperado mal calculado, como `assert arrumados([" Tetris "]) == ["Tetris "]`, o programa para:

```text
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\fp-python\arrumados_testes.py", line 19, in <module>
    assert arrumados([" Tetris "]) == ["Tetris "]
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError
```

A linha apontada é a do teste que falhou. Os testes que vêm depois já não correm, e por isso corrige-se e corre-se outra vez. Como no tema 06, ou a função está errada, ou o esperado foi mal calculado.

Os testes com `assert` ficam onde estavam as linhas de teste, depois das funções e antes da parte principal. Ao contrário das linhas com `print`, ficam ligados. Quando passam, não se dá por eles, e quando mudares uma função, avisam-te se ela deixou de funcionar.

O `assert` serve para testares as tuas funções com valores que escolheste. O que a pessoa escreve no teclado confirma-se com um `if` ou com um `while`, como nos temas 03 e 04. Assim, a pessoa recebe uma mensagem para ela. Um `assert` que falha para o programa com uma mensagem para quem programa, e não para quem usa o programa.

## Não se muda uma lista enquanto se percorre

O clube registou os minutos de cada sessão, e algumas linhas ficaram com 0 ou com um número negativo, por engano. Para as tirar, parece natural percorrer a lista e remover as erradas. Antes de leres o resultado, diz que lista esperas.

```python
# limpar_minutos.py: tenta tirar da lista os minutos que não são válidos.
minutos = [30, -5, -10, 45, 0, 20]
for valor in minutos:
    if valor <= 0:
        minutos.remove(valor)
print(minutos)
```

Aparece `[30, -10, 45, 20]`. O -10 ficou na lista, e não há mensagem de erro. Por dentro, mesmo quando percorre pelo valor, o `for` avança de posição em posição. Na primeira volta usa o elemento de índice 0, na segunda o de índice 1, e assim por diante. Quando o `remove` tira um elemento, os que estão depois dele passam uma posição para a frente, e o `for` salta o seguinte.

| Volta | Índice | `valor` | A lista no fim da volta |
| ---: | ---: | ---: | --- |
| 1 | 0 | 30 | `[30, -5, -10, 45, 0, 20]` |
| 2 | 1 | -5 | `[30, -10, 45, 0, 20]` |
| 3 | 2 | 45 | `[30, -10, 45, 0, 20]` |
| 4 | 3 | 0 | `[30, -10, 45, 20]` |

Na volta 2, o -5 sai, e o -10 passa para o índice 1, que já foi visitado. Na volta 3, o índice 2 já é o 45. Depois da volta 4, a lista tem quatro elementos, não há índice 4, e o ciclo acaba.

Não se tiram nem se acrescentam elementos a uma lista enquanto um `for` a percorre. Faz-se uma lista nova, e junta-se-lhe só o que fica:

```python
# limpar_minutos.py: junta numa lista nova só os minutos válidos.
minutos = [30, -5, -10, 45, 0, 20]
validos = []
for valor in minutos:
    if valor > 0:
        validos.append(valor)
print(validos)
print(minutos)
```

Aparecem `[30, 45, 20]` e a lista original, inteira. A condição passou a dizer o que fica, e não o que sai.

## Uma lista em compreensão transforma cada elemento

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

## O `if` da lista em compreensão escolhe os elementos

A lista em compreensão também pode escolher os elementos, com um `if` no fim. É o ciclo com o `if` da secção dos minutos, numa linha:

```python
validos = [valor for valor in minutos if valor > 0]
```

Para cada `valor` em `minutos`, se `valor > 0`, junta `valor`. Com `[30, -5, -10, 45, 0, 20]`, dá `[30, 45, 20]`. O `if` vem sempre depois do `for`.

Pode também transformar e escolher ao mesmo tempo. Em `[valor * 2 for valor in minutos if valor > 0]`, cada minuto válido entra na lista a dobrar, e dá `[60, 90, 40]`.

A lista em compreensão serve para uma transformação ou uma escolha simples, que se lê numa linha. Quando o trabalho precisa de um `break`, de um contador ou de um dicionário, fica o ciclo, como na contagem dos votos do tema 08. Antes de escolheres a forma curta, pergunta-te se um colega percebe a linha à primeira leitura. Se a resposta for não, fica o ciclo.

## O contrato diz o que a função recebe, devolve e altera

Na algoritmia, cada função tinha um contrato: o que recebe, o que devolve e exemplos calculados à mão. Rever: [Escrever uma função](../01-algoritmos/05-funcoes-e-modelo-integrado.md#escrever-uma-função). Em Python, o contrato escreve-se na documentação, e os exemplos passam a ser os testes com `assert`. Com as listas, o contrato diz também o que a função altera. Como num contrato a sério, há duas partes, e cada uma cumpre a sua. Quem chama a função dá-lhe o que ela pede. A função entrega o que promete, e não muda o que diz que não muda.

| Parte do contrato | Na documentação da `media_sem_a_pior` |
| --- | --- |
| O que recebe | a lista dos pontos de cada partida, ints, com pelo menos duas |
| O que devolve | a média das outras partidas, um float |
| O que altera | nada: "Não altera a lista que recebe" |

Com uma lista de uma só partida, a função tira essa partida e divide por zero. Por isso, o contrato diz "com pelo menos duas". É uma pré-condição, como na algoritmia: uma condição que tem de ser verdadeira antes de a função ser chamada. Cumpri-la é a parte de quem chama, e por isso a lista de uma partida não se testa. Os testes com `assert` confirmam a parte da função, uma promessa de cada vez. Há um teste para cada caso do que ela devolve, e um que confirma que a lista ficou como estava.

Quem usa a função só precisa do contrato, como usavas o `abs` sem saber como ele faz a conta. É a abstração do tema 08, aplicada às funções: o contrato guarda só o que quem chama precisa de saber. Rever: [Escolher a representação](08-tuplos-dicionarios-e-conjuntos.md#escolher-a-representação).

## Partir um problema em funções que se encadeiam

Na algoritmia, decompor era partir um problema grande em partes mais pequenas, cada uma com um objetivo que se diz numa frase. Rever: [Decompor um problema em funções](../01-algoritmos/05-funcoes-e-modelo-integrado.md#decompor-um-problema-em-funções). Em Python, cada parte é uma função, com o seu contrato e os seus testes. Se o objetivo de uma parte precisa de um "e", como "escolhe as sessões válidas e soma-as", provavelmente são duas funções.

As funções que devolvem uma lista nova encadeiam-se: o que uma devolve é o argumento da seguinte. Para a média das sessões válidas, a `minutos_validos` escolhe os minutos e a `media`, do tema 06, faz a conta. Os contratos têm de encaixar. A `media` pede uma lista com pelo menos um número, e a `minutos_validos` devolve `[]` quando nenhuma sessão é válida. Por isso, a parte principal confirma que há minutos válidos antes de chamar a `media`.

```python
# media_das_sessoes.py: a média dos minutos das sessões válidas.


def minutos_validos(minutos):
    """Escolhe os minutos válidos de uma lista de sessões.

    Recebe a lista dos minutos de cada sessão, ints. Devolve uma lista nova,
    só com os que são mais do que 0. Não altera a lista que recebe.
    """
    return [valor for valor in minutos if valor > 0]


def media(valores):
    """Devolve a média de uma lista de números.

    Recebe uma lista de números, com pelo menos um. Devolve a média, um float.
    Não altera a lista que recebe.
    """
    return sum(valores) / len(valores)


# Testes das funções: não escrevem nada quando passam.
assert minutos_validos([]) == []
assert minutos_validos([30, -5, 0]) == [30]
assert media([30, 45, 15]) == 30.0


minutos = [30, -5, 45, 0, 15]
validos = minutos_validos(minutos)
if len(validos) == 0:
    print("Não há sessões válidas.")
else:
    print("Média das sessões válidas:", media(validos))
```

Aparece `Média das sessões válidas: 30.0`. Com `minutos = [-5, 0]`, aparece `Não há sessões válidas.`, e a `media` nem chega a ser chamada.

```mermaid
graph LR
    A["[30, -5, 45, 0, 15]"] -- "minutos_validos" --> B["[30, 45, 15]"]
    B -- "media" --> C["30.0"]
```

Cada seta é uma função: recebe o valor da esquerda e devolve o da direita, que é o argumento da seguinte.

Cada função testa-se sozinha, com os seus `assert`, antes de se juntarem. Quando o resultado final está errado, os testes dizem em que parte procurar.

## Exemplo guiado: o resumo das sessões, com funções

### O problema

> De cada vez que alguém joga no clube, regista-se o código do jogo e os minutos da sessão, num tuplo. Algumas linhas têm erros: um código que não está no catálogo, ou 0 minutos. O clube quer saber quantas sessões se registaram, quantas são válidas, o total de minutos das válidas e os minutos de cada jogo, pelo título. A lista das sessões é o registo do clube, e o programa não a pode mudar.

Cada pergunta do clube dá uma parte, com um objetivo que se diz numa frase. São quatro: saber se uma sessão é válida, escolher as válidas, somar os minutos e somar os minutos de cada jogo. Mostrar fica na parte principal. Nenhuma função altera a lista que recebe, e os testes confirmam-no.

### Confirmar uma sessão

Começa-se pelo catálogo e pela função mais pequena, com os testes logo a seguir:

```python
# sessoes_funcoes.py: o resumo das sessões de jogo do clube, com funções testadas.
CATALOGO = {
    "PLA-02": ("Celeste", "plataformas", 2018),
    "DES-01": ("Rocket League", "desporto", 2015),
    "PUZ-01": ("Tetris", "puzzle", 1984),
    "AVE-01": ("Minecraft", "aventura", 2011)
}


def sessao_valida(sessao, catalogo):
    """Diz se uma sessão está bem registada.

    Recebe a sessão, um tuplo com o código do jogo e os minutos, e o catálogo,
    um dicionário com os jogos por código. Devolve True se o código estiver
    no catálogo e os minutos forem mais do que 0, e False se não.
    """
    codigo, minutos = sessao
    return codigo in catalogo and minutos > 0


# Testes das funções: não escrevem nada quando passam.
assert sessao_valida(("AVE-01", 45), CATALOGO)
assert sessao_valida(("AVE-01", 1), CATALOGO)
assert not sessao_valida(("AVE-01", 0), CATALOGO)
assert not sessao_valida(("PUZ-09", 20), CATALOGO)
```

Os testes passam. A função já devolve `True` ou `False`, e por isso cada teste usa a chamada como condição, com o `not` quando o esperado é `False`. O tuplo da sessão vai dentro dos parênteses da chamada, e por isso aparecem dois pares. O 1 e o 0 são os dois lados da fronteira dos minutos.

### Escolher as válidas e somar os minutos

A seguir à `sessao_valida`, antes dos testes, escrevem-se as duas funções que trabalham com a lista toda:

```python
def sessoes_validas(sessoes, catalogo):
    """Escolhe as sessões bem registadas.

    Recebe a lista das sessões, tuplos com o código e os minutos, e o catálogo,
    um dicionário com os jogos por código. Devolve uma lista nova, só com as
    sessões válidas, pela mesma ordem. Não altera a lista que recebe.
    """
    return [sessao for sessao in sessoes if sessao_valida(sessao, catalogo)]


def total_de_minutos(sessoes):
    """Soma os minutos de uma lista de sessões.

    Recebe a lista das sessões, tuplos com o código e os minutos. Devolve o
    total, um int, ou 0 com a lista vazia. Não altera a lista que recebe.
    """
    return sum([minutos for codigo, minutos in sessoes])
```

A `sessoes_validas` escolhe com uma função no `if` da lista em compreensão. Na `total_de_minutos`, o `for` desempacota cada tuplo, como no tema 08, e a lista nova guarda só os minutos. Por baixo dos testes da `sessao_valida`, juntam-se os destas duas:

```python
assert sessoes_validas([], CATALOGO) == []
assert sessoes_validas([("PUZ-09", 20), ("AVE-01", 45)], CATALOGO) == [("AVE-01", 45)]
assert total_de_minutos([]) == 0
assert total_de_minutos([("AVE-01", 45), ("DES-01", 30)]) == 75
registo_de_teste = [("PUZ-09", 20), ("AVE-01", 45)]
sessoes_validas(registo_de_teste, CATALOGO)
assert registo_de_teste == [("PUZ-09", 20), ("AVE-01", 45)]
```

Os testes continuam a passar.

### Somar os minutos de cada jogo

Os minutos de cada jogo contam-se num dicionário, como os votos do tema 08. Cada volta muda o dicionário, e por isso fica o ciclo. A função escreve-se a seguir à `total_de_minutos`, antes dos testes:

```python
def minutos_por_jogo(sessoes, catalogo):
    """Soma os minutos de cada jogo, pelo título.

    Recebe a lista das sessões, tuplos com o código e os minutos, e o catálogo,
    um dicionário com os jogos por código. Todos os códigos das sessões têm de
    estar no catálogo. Devolve um dicionário novo, com o título de cada jogo e
    os seus minutos. Não altera a lista que recebe.
    """
    minutos_de_cada = {}
    for codigo, minutos in sessoes:
        titulo = catalogo[codigo][0]
        if titulo in minutos_de_cada:
            minutos_de_cada[titulo] = minutos_de_cada[titulo] + minutos
        else:
            minutos_de_cada[titulo] = minutos
    return minutos_de_cada
```

A frase "Todos os códigos das sessões têm de estar no catálogo" é a parte de quem chama. Com um código desconhecido, a linha do `titulo` parava o programa com `KeyError`. Os testes, por baixo dos outros:

```python
assert minutos_por_jogo([], CATALOGO) == {}
assert minutos_por_jogo([("AVE-01", 45), ("AVE-01", 60), ("DES-01", 30)], CATALOGO) == {"Minecraft": 105, "Rocket League": 30}
```

Dois dicionários são iguais com `==` quando têm os mesmos pares, seja qual for a ordem.

### A parte principal

Com as quatro funções testadas, a parte principal só as encadeia e mostra os resultados:

```python
sessoes = [("AVE-01", 45), ("DES-01", 30), ("PUZ-09", 20), ("AVE-01", 60), ("PLA-02", 0), ("DES-01", 25)]
validas = sessoes_validas(sessoes, CATALOGO)
print("Sessões registadas:", len(sessoes))
print("Sessões válidas:", len(validas))
print("Total de minutos:", total_de_minutos(validas))
for titulo, minutos in minutos_por_jogo(validas, CATALOGO).items():
    print(f"{titulo}: {minutos}")
```

O resultado é este:

```text
Sessões registadas: 6
Sessões válidas: 4
Total de minutos: 160
Minecraft: 105
Rocket League: 55
```

A `minutos_por_jogo` recebe a lista `validas`, e não a `sessoes`, porque o contrato dela só aceita códigos do catálogo. O resultado de uma função é o argumento da seguinte.

### Os casos de teste

Cada caso corre-se mudando a linha `sessoes = [...]` da parte principal.

| `sessoes` | O que testa | O que deve aparecer |
| --- | --- | --- |
| `[]` | a lista vazia | `Sessões registadas: 0`, `Sessões válidas: 0` e `Total de minutos: 0` |
| `[("PUZ-09", 20)]` | só um código desconhecido | `Sessões registadas: 1`, `Sessões válidas: 0` e `Total de minutos: 0` |
| `[("PLA-02", 1)]` | a fronteira dos minutos | `Sessões registadas: 1`, `Sessões válidas: 1`, `Total de minutos: 1` e `Celeste: 1` |

Se um destes casos falhasse, a procura começava pela parte principal, porque cada função já passou os seus testes.

## Erros frequentes

### O `if` antes do `for`

Com `[valor if valor > 0 for valor in minutos]`, o programa nem começa: `SyntaxError: expected 'else' after 'if' expression`. Um `if` antes do `for` é outra construção do Python, que pede um `else`. Para escolher elementos, o `if` vai no fim: `[valor for valor in minutos if valor > 0]`.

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
