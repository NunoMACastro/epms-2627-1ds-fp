![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Funções, mutabilidade e transformações legíveis

Praticas a previsão do que acontece às listas, as funções que não alteram o que recebem, os testes com `assert` e as listas em compreensão. Os exercícios 1 a 10 são obrigatórios. Trabalha na pasta `fp-python`, e escreve as respostas por palavras em comentários, no próprio script. Cada função que escreveres leva documentação, com o contrato, e testes com `assert`, ligados. Para rever: o [guia do tema](../09-funcoes-e-mutabilidade.md) e o [laboratório](../laboratorios/09-funcoes-e-mutabilidade-laboratorio.md).

## Parte 1: Quem muda a lista

### Exercício 1: Prever o que acontece à mochila

Num jogo de aventura, a mochila da personagem é uma lista de itens. Estas duas funções guardam um item, cada uma à sua maneira:

```python
def guardar(mochila, item):
    """Guarda um item na mochila.

    Recebe a mochila, uma lista de textos, e o item, um texto. Não devolve
    nada. Altera a lista que recebe: o item fica no fim.
    """
    mochila.append(item)


def com_item(mochila, item):
    """Devolve uma mochila nova, com mais um item.

    Recebe a mochila, uma lista de textos, e o item, um texto. Devolve uma
    lista nova, com o item no fim. Não altera a lista que recebe.
    """
    nova = mochila.copy()
    nova.append(item)
    return nova
```

A parte principal faz isto:

```python
mochila = ["espada", "mapa"]
reserva = mochila
copia = mochila.copy()
guardar(mochila, "poção")
com_escudo = com_item(copia, "escudo")
guardar(copia, "corda")
```

Sem correres, decide o que guardam, no fim, as quatro variáveis: `mochila`, `reserva`, `copia` e `com_escudo`. Confirma no script `mochila.py`, com as duas funções, a parte principal e um `print` para cada variável. Se te enganaste numa, explica num comentário, junto do `print` dela, o que aconteceu à lista.

Rever: [Dois nomes para a mesma lista](../09-funcoes-e-mutabilidade.md#dois-nomes-para-a-mesma-lista) e [As funções que alteram e as funções que devolvem](../09-funcoes-e-mutabilidade.md#as-funções-que-alteram-e-as-funções-que-devolvem).

<details>
<summary>Pista</summary>

Para cada linha, pergunta-te se ela faz uma lista nova ou muda uma que já existia. Depois, pergunta-te por que nomes se vê essa lista.

</details>

### Exercício 2: Dois enganos

Este script tem dois enganos, de propósito. O segundo para o programa.

```python
# enganos.py: a pontuação ordenada e as vidas de um jogador.
# Este script tem dois enganos, de propósito.
pontos = [300, 100, 200]
vidas = 3


def perder_vida():
    """Devia tirar uma vida ao jogador."""
    vidas = vidas - 1


ordenados = pontos.sort()
print("Por ordem:", ordenados)
print("Pontos:", pontos)
perder_vida()
print("Vidas:", vidas)
```

Copia-o para o ficheiro `enganos.py` e decide, antes de o correres, o que mostra cada `print` e em que linha o programa para. Depois corrige-o, até dar isto:

```text
Por ordem: [100, 200, 300]
Pontos: [300, 100, 200]
Vidas: 2
```

A `perder_vida` passa a receber as vidas e a devolver as que ficam.

Rever: [As funções que alteram e as funções que devolvem](../09-funcoes-e-mutabilidade.md#as-funções-que-alteram-e-as-funções-que-devolvem) e [Dar um valor a um nome dentro da função cria uma variável local](../09-funcoes-e-mutabilidade.md#dar-um-valor-a-um-nome-dentro-da-função-cria-uma-variável-local).

### Exercício 3: Testar uma função

Esta função já está feita, mas ninguém a testou:

```python
# nivel_seguinte.py: diz se um jogador passa ao nível seguinte.
PONTOS_PARA_PASSAR = 100


def passa_de_nivel(pontos):
    """Diz se um jogador passa ao nível seguinte.

    Recebe os pontos do jogador, um int. Devolve True se forem 100 ou mais,
    e False se não.
    """
    return pontos >= PONTOS_PARA_PASSAR
```

Copia-a para o ficheiro `nivel_seguinte.py` e escreve três testes com `assert`, com 99, 100 e 101 pontos. Quando passarem todos, troca o `>=` por `>` e corre outra vez. Num comentário no fim, diz que teste falhou e porquê, e volta a pôr o `>=`.

Rever: [O `assert` confirma um teste sem escrever nada](../09-funcoes-e-mutabilidade.md#o-assert-confirma-um-teste-sem-escrever-nada).

### Exercício 4: A fila para jogar

Há um só comando e uma fila para jogar, e quem está em primeiro vai jogar. No script `fila_nova.py`, escreve a função `sem_primeiro(nomes)`. Recebe a fila, uma lista com pelo menos um nome, e devolve uma fila nova, sem a primeira pessoa. A fila recebida fica como estava. Testa-a com estes dois casos, e com um teste que confirme que a fila recebida não mudou:

| Fila recebida | Fila devolvida |
| --- | --- |
| `["Ana", "Rui", "Bia"]` | `["Rui", "Bia"]` |
| `["Ana"]` | `[]` |

Rever: [Uma função recebe a lista, e não uma cópia](../09-funcoes-e-mutabilidade.md#uma-função-recebe-a-lista-e-não-uma-cópia) e [O contrato diz o que a função recebe, devolve e altera](../09-funcoes-e-mutabilidade.md#o-contrato-diz-o-que-a-função-recebe-devolve-e-altera).

## Parte 2: Listas novas a partir de outras

### Exercício 5: Os frascos vazios

Cada `"vazio"` nesta mochila é um frasco de poção já gasto. O script devia tirar todos os frascos vazios:

```python
# frascos.py: devia tirar da mochila todos os frascos vazios.
mochila = ["mapa", "vazio", "vazio", "espada"]
for item in mochila:
    if item == "vazio":
        mochila.remove(item)
print(mochila)
```

Decide o que ele mostra, copia-o para o ficheiro `frascos.py` e corre-o. Depois corrige-o. Experimenta-o também com uma mochila só com três frascos vazios, que tem de dar `[]`.

Rever: [Não se muda uma lista enquanto se percorre](../09-funcoes-e-mutabilidade.md#não-se-muda-uma-lista-enquanto-se-percorre).

### Exercício 6: As fotos

Escreve o script `fotos.py`, que começa com estas duas listas:

```python
temas = ["praia", "skate", "gato", "concerto"]
gostos = [45, 230, 100, 312]
```

a) Com uma lista em compreensão, faz a lista `['#praia', '#skate', '#gato', '#concerto']` a partir da `temas`, e mostra-a.

b) Com outra, faz uma lista só com os números de gostos acima de 100, e mostra-a: `[230, 312]`.

Rever: [Uma lista em compreensão transforma cada elemento](../09-funcoes-e-mutabilidade.md#uma-lista-em-compreensão-transforma-cada-elemento) e [O `if` da lista em compreensão escolhe os elementos](../09-funcoes-e-mutabilidade.md#o-if-da-lista-em-compreensão-escolhe-os-elementos).

### Exercício 7: Do ciclo à lista em compreensão

O script `duracoes.py` trabalha com as músicas de uma playlist, com a duração de cada uma em segundos. Copia-o para a pasta `fp-python` e corre-o. Os testes passam, e por isso não aparece nada.

```python
# duracoes.py: as músicas de uma playlist, com a duração de cada uma em segundos.


def em_minutos(duracoes):
    """Devolve a duração de cada música em minutos completos.

    Recebe a lista das durações, em segundos, ints. Devolve uma lista nova,
    do mesmo tamanho, com os minutos completos de cada uma.
    Não altera a lista que recebe.
    """
    minutos = []
    for segundos in duracoes:
        minutos.append(segundos // 60)
    return minutos


def longas(duracoes, limite):
    """Escolhe as músicas que duram mais do que o limite.

    Recebe a lista das durações, em segundos, ints, e o limite, em segundos,
    um int. Devolve uma lista nova, só com as durações maiores do que o
    limite, pela mesma ordem. Não altera a lista que recebe.
    """
    escolhidas = []
    for segundos in duracoes:
        if segundos > limite:
            escolhidas.append(segundos)
    return escolhidas


def minutos_das_longas(duracoes, limite):
    """Devolve, em minutos completos, a duração das músicas longas.

    Recebe a lista das durações, em segundos, ints, e o limite, em segundos,
    um int. Devolve uma lista nova, com os minutos completos de cada música
    que dura mais do que o limite, pela mesma ordem.
    Não altera a lista que recebe.
    """
    minutos = []
    for segundos in duracoes:
        if segundos > limite:
            minutos.append(segundos // 60)
    return minutos


def primeira_longa(duracoes, limite):
    """Diz a posição da primeira música que dura mais do que o limite.

    Recebe a lista das durações, em segundos, ints, e o limite, em segundos,
    um int. Devolve o índice dessa música, um int, ou -1 se nenhuma durar
    mais do que o limite. Não altera a lista que recebe.
    """
    posicao = -1
    for i in range(0, len(duracoes)):
        if duracoes[i] > limite:
            posicao = i
            break
    return posicao


# Testes das funções: não escrevem nada quando passam.
assert em_minutos([]) == []
assert em_minutos([59, 60, 215]) == [0, 1, 3]
assert longas([], 240) == []
assert longas([240, 241, 180], 240) == [241]
assert minutos_das_longas([], 240) == []
assert minutos_das_longas([240, 241, 300, 59], 240) == [4, 5]
assert primeira_longa([200, 300, 400], 240) == 1
assert primeira_longa([200, 240], 240) == -1
```

Reescreve com uma lista em compreensão o corpo das funções em que ela fica mais clara do que o ciclo. Numa das quatro, o ciclo deve ficar. Explica, num comentário junto dessa função, porque não a mudaste. No fim, os oito testes têm de continuar a passar.

Rever: [Uma lista em compreensão transforma cada elemento](../09-funcoes-e-mutabilidade.md#uma-lista-em-compreensão-transforma-cada-elemento) e [O `if` da lista em compreensão escolhe os elementos](../09-funcoes-e-mutabilidade.md#o-if-da-lista-em-compreensão-escolhe-os-elementos).

### Exercício 8: Encontrar o erro

O script `missoes_erros.py` trabalha com os pontos de experiência, o XP, das missões de um jogo. Tem três erros, de propósito.

```python
# missoes_erros.py: os pontos de experiência (XP) das missões de um jogo.
# Este script tem três erros, de propósito.
XP_MINIMO = 50

dobradas = []


def xp_a_dobrar(xps):
    """Devolve o XP de cada missão a dobrar, para um fim de semana de evento.

    Recebe a lista do XP de cada missão, ints. Devolve uma lista nova, do
    mesmo tamanho. Não altera a lista que recebe.
    """
    for xp in xps:
        dobradas.append(xp * 2)
    return dobradas


def missoes_que_contam(xps):
    """Escolhe as missões com XP igual ou maior do que o mínimo.

    Recebe a lista do XP de cada missão, ints. Devolve uma lista nova, pela
    mesma ordem. Não altera a lista que recebe.
    """
    return [xp for xp in xps if xps >= XP_MINIMO]


def com_bonus_de_equipa(xps, bonus):
    """Devolve o XP de cada missão com o bónus de equipa somado.

    Recebe a lista do XP de cada missão, ints, e o bónus, um int. Devolve uma
    lista nova, do mesmo tamanho. Não altera a lista que recebe.
    """
    [xp + bonus for xp in xps]
    return xps


# Testes das funções: não escrevem nada quando passam.
assert xp_a_dobrar([]) == []
assert xp_a_dobrar([10]) == [20]
assert xp_a_dobrar([10, 25]) == [20, 50]
assert missoes_que_contam([49, 50, 51]) == [50, 51]
assert com_bonus_de_equipa([10, 25], 5) == [15, 30]
lista_de_teste = [10, 25]
com_bonus_de_equipa(lista_de_teste, 5)
assert lista_de_teste == [10, 25]


xps = [30, 80, 50, 120]
print("XP a dobrar:", xp_a_dobrar(xps))
print("Missões que contam:", missoes_que_contam(xps))
print("Com o bónus de equipa:", com_bonus_de_equipa(xps, 10))
```

Com a lista `[30, 80, 50, 120]`, o script devia mostrar `XP a dobrar: [60, 160, 100, 240]`, `Missões que contam: [80, 50, 120]` e `Com o bónus de equipa: [40, 90, 60, 130]`. Com `[50]`, devia mostrar `[100]`, `[50]` e `[60]`, e com a lista vazia, três listas vazias.

Copia-o para o ficheiro `missoes_erros.py` e corrige-o, mudando o mínimo possível, até dar o esperado nas três listas. Os testes estão certos e não se mudam. Quando um `assert` falha, o erro é de lógica: a função corre e devolve o resultado errado, e o teste apanha-o. No fim do ficheiro, escreve só sobre o primeiro erro que o programa mostra, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [O `assert` confirma um teste sem escrever nada](../09-funcoes-e-mutabilidade.md#o-assert-confirma-um-teste-sem-escrever-nada) e [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro).

<details>
<summary>Pista</summary>

Cada `AssertionError` aponta o primeiro teste que falhou. Numa linha logo acima desse teste, escreve um `print` com a mesma chamada, e compara o que ela devolve com o esperado.

</details>

### Exercício 9: O preço mais baixo

Procuraste o mesmo jogo em cinco lojas, e escreveste 0 nas que não o têm. Esta função dá o preço mais baixo, mas não sabe lidar com os zeros:

```python
def preco_mais_baixo(precos):
    """Devolve o preço mais baixo.

    Recebe a lista dos preços, em euros, ints, com pelo menos um.
    Devolve um int. Não altera a lista que recebe.
    """
    return min(precos)
```

No script `precos.py`, junta-lhe a função `precos_validos(precos)`, que devolve uma lista nova, sem os zeros. A parte principal encadeia as duas e mostra o preço mais baixo. Com `[62, 0, 58, 0, 61]`, aparece `Preço mais baixo: 58 euros`. Com `[0, 0]`, aparece `Nenhuma loja tem o jogo.`.

Rever: [Partir um problema em funções que se encadeiam](../09-funcoes-e-mutabilidade.md#partir-um-problema-em-funções-que-se-encadeiam).

### Exercício 10: Os nomes do placar

Queremos um programa para o placar de uma máquina de arcada, onde ficam os nomes de quem fez as melhores pontuações. Cada nome aparece em maiúsculas, sem espaços nas pontas, e tem de 3 a 10 caracteres. Os nomes chegam como os jogadores os escreveram:

```python
inscritos = ["  ana", "Rui ", "  leonor  ", "bo", "  Al ", "maximiliano"]
```

O placar mostra os nomes aceites, um por linha, pela ordem em que chegaram:

```text
ANA
RUI
LEONOR
```

O programa arruma os nomes, escolhe os que têm o tamanho certo e escreve-os. Recusa os que têm menos de 3 ou mais de 10 caracteres, e a lista `inscritos` fica como estava.

No script `placar.py`, parte o problema em funções, cada uma com o seu contrato e os seus testes com `assert`. Os testes incluem nomes com 2, 3, 10 e 11 caracteres. Um deles confirma que a lista recebida fica como estava, como no exercício 4. A parte principal encadeia as funções. Num comentário junto da chamada, explica se a ordem das funções conta, e porquê.

Rever: [Partir um problema em funções que se encadeiam](../09-funcoes-e-mutabilidade.md#partir-um-problema-em-funções-que-se-encadeiam) e [Os métodos arrumam um texto](../07-textos-e-listas-que-mudam.md#os-métodos-arrumam-um-texto).

<details>
<summary>Pista</summary>

Experimenta as duas ordens das funções na parte principal e compara o que aparece com o placar esperado.

</details>

## Desafios

### Desafio 1: Sem repetidos, pela ordem

No script `sem_repetidos.py`, escreve a função `sem_repetidos(itens)`, que devolve uma lista nova, sem repetidos e pela ordem em que cada item apareceu pela primeira vez. Não altera a lista que recebe. Com `["poção", "mapa", "poção", "espada", "corda", "mapa", "escudo", "tocha"]`, devolve `["poção", "mapa", "espada", "corda", "escudo", "tocha"]`. Testa-a com `assert`, também com a lista vazia. Num comentário, explica porque é que o `set` do tema 08 não chega aqui.

### Desafio 2: A nota do skate

No campeonato de skate da escola, cada volta tem as notas dos juízes, de 0 a 100. Normalmente são cinco, mas num dia com menos juízes podem ser menos. A nota da volta é a média das notas, sem a mais alta e sem a mais baixa. As notas dos juízes ficam guardadas para quem as quiser conferir, e por isso não podem mudar.

No script `skate.py`, escreve a função `nota_da_volta(notas)`, que recebe as notas dos juízes e devolve a nota da volta. A documentação diz o contrato, incluindo quantas notas, no mínimo, a função aceita. Testa a função com `assert`, com estes casos e com um que confirme que as notas ficam como estavam:

| Notas dos juízes | Nota da volta |
| --- | ---: |
| `[70, 80, 90, 60, 100]` | 80.0 |
| `[40, 80, 80, 60, 40]` | 60.0 |
| `[85, 85, 85]` | 85.0 |

A parte principal tem as notas `[70, 80, 90, 60, 100]`, escreve a nota da volta e, a seguir, as notas dos juízes, para se ver que não mudaram.

<details>
<summary>Pista</summary>

Pensa no que sobra depois de tirares a nota mais alta e a mais baixa.

</details>

### Desafio 3: O mapa do nível

O mapa de um nível de um jogo é uma lista de listas, com `#` para as paredes e `.` para o chão:

```python
mapa = [
    ["#", ".", "#"],
    [".", ".", "."],
    ["#", ".", "#"],
]
```

No script `mapa.py`, escreve a função `com_tesouro(mapa, numero_linha, numero_coluna)`, que devolve um mapa novo, com um `T` na posição dada, e não altera o mapa que recebe. As linhas e as colunas contam-se a partir do 0: com `com_tesouro(mapa, 1, 1)`, o `T` fica no meio. Testa-a com `assert`: o mapa devolvido tem o `T`, e o original continua sem ele. Experimenta primeiro com o `mapa.copy()` e vê qual dos testes falha. Rever: [Copiar uma lista com `copy`](../09-funcoes-e-mutabilidade.md#copiar-uma-lista-com-copy).

## Critérios de conclusão

- O `mochila.py` tem um `print` para cada uma das quatro variáveis, com um comentário onde te enganaste.
- O `enganos.py` mostra as três linhas certas, e a `perder_vida` recebe e devolve as vidas.
- O `nivel_seguinte.py` tem os três testes a passar, e o comentário do fim diz qual falhava com o `>`.
- O `fila_nova.py`, o `precos.py` e o `placar.py` dão o que o enunciado pede. As funções têm o contrato na documentação, e os testes passam.
- O `frascos.py` e o `fotos.py` mostram as listas certas.
- O `duracoes.py` tem três funções com listas em compreensão, um comentário a explicar a quarta, e os oito testes passam.
- O `missoes_erros.py` dá os resultados certos com as três listas e tem no fim as três linhas sobre o primeiro erro.
- O comentário do `placar.py` explica se a ordem das funções conta.

![Rodapé](../../imagens/rodape.png)
