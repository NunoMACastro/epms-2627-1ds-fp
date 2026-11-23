![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Funções, mutabilidade e transformações legíveis

Praticas a previsão do que acontece às listas, as funções que não alteram o que recebem, as listas em compreensão e os testes com `assert`. Os exercícios 1 a 5 são obrigatórios. Os scripts ficam na pasta `fp-python`, e cada função que escreves leva documentação, com o contrato, e testes com `assert`, ligados. Para rever: o [guia do tema](../09-funcoes-e-mutabilidade.md) e o [laboratório](../laboratorios/09-funcoes-e-mutabilidade-laboratorio.md).

## Exercício 1: Prever o que acontece à mochila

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
maior = com_item(copia, "escudo")
vazia = guardar(copia, "corda")
```

Sem correres, prevê o que guardam, no fim, as cinco variáveis: `mochila`, `reserva`, `copia`, `maior` e `vazia`. Escreve as previsões num comentário no início do script `mochila.py`.

Confirma-as nesse script, com as duas funções, a parte principal e um `print` para cada variável. Em cada variável em que te enganaste, explica num comentário, junto do `print` dela, o que aconteceu.

Rever: [Dois nomes para a mesma lista](../09-funcoes-e-mutabilidade.md#dois-nomes-para-a-mesma-lista) e [As funções que alteram e as funções que devolvem](../09-funcoes-e-mutabilidade.md#as-funções-que-alteram-e-as-funções-que-devolvem).

<details>
<summary>Pista</summary>

Para cada linha, pergunta-te se ela faz uma lista nova ou muda uma que já existia. Depois, pergunta-te por que nomes se vê essa lista.

</details>

## Exercício 2: A nota do skate

No campeonato de skate da escola, cada volta tem as notas dos juízes, de 0 a 100. Normalmente são cinco, mas num dia com menos juízes podem ser menos. A nota da volta é a média das notas, sem a mais alta e sem a mais baixa. As notas dos juízes ficam guardadas para quem as quiser conferir, e por isso não podem mudar.

No script `skate.py`, escreve a função `nota_da_volta(notas)`, que recebe as notas dos juízes e devolve a nota da volta. A documentação diz o contrato, incluindo quantas notas, no mínimo, a função aceita. Testa a função com `assert`, com estes casos e com um que confirme que as notas ficam como estavam:

| Notas dos juízes | Nota da volta |
| --- | ---: |
| `[70, 80, 90, 60, 100]` | 80.0 |
| `[40, 80, 80, 60, 40]` | 60.0 |
| `[85, 85, 85]` | 85.0 |

A parte principal tem as notas `[70, 80, 90, 60, 100]`, escreve a nota da volta e, a seguir, as notas dos juízes, para se ver que não mudaram.

Rever: [Uma função recebe a lista, e não uma cópia](../09-funcoes-e-mutabilidade.md#uma-função-recebe-a-lista-e-não-uma-cópia) e [O contrato diz o que a função recebe, devolve e altera](../09-funcoes-e-mutabilidade.md#o-contrato-diz-o-que-a-função-recebe-devolve-e-altera).

<details>
<summary>Pista</summary>

Pensa no que sobra depois de tirares a nota mais alta e a mais baixa.

</details>

## Exercício 3: Do ciclo à lista em compreensão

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

## Exercício 4: Encontrar o erro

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

Com a lista `[30, 80, 50, 120]`, o script devia mostrar `XP a dobrar: [60, 160, 100, 240]`, `Missões que contam: [80, 50, 120]` e `Com o bónus de equipa: [40, 90, 60, 130]`. Copia-o para o ficheiro `missoes_erros.py`, corre-o e corrige-o, mudando o mínimo possível. Os testes não se mudam: estão certos. Quando um `assert` falha, o programa para, mas o erro é de lógica: a função corre e devolve o resultado errado, e o teste apanha-o.

No fim do script, regista cada erro num comentário, com a rotina da depuração. Escreve o teste que falhou, o tipo de erro e a tua hipótese. Depois, como a confirmaste, a linha que mudaste e o que viste ao correr outra vez. No fim, muda a linha da lista e experimenta também com `[50]` e com a lista vazia. Com `[50]`, deve aparecer `[100]`, `[50]` e `[60]`, e com a lista vazia, três listas vazias.

Rever: [O `assert` confirma um teste sem escrever nada](../09-funcoes-e-mutabilidade.md#o-assert-confirma-um-teste-sem-escrever-nada) e [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro).

<details>
<summary>Pista</summary>

Cada `AssertionError` aponta o primeiro teste que falhou. Chama essa função num `print`, com os valores do teste, e compara o que ela devolve com o esperado.

</details>

## Exercício 5: Os nomes do placar

Queremos um programa para o placar das melhores pontuações de uma máquina de jogos. Cada nome do placar aparece em maiúsculas, sem espaços nas pontas, e tem de 3 a 10 caracteres. Os nomes chegam como os jogadores os escreveram:

```python
inscritos = ["  ana", "Rui ", "  leonor  ", "bo", "  Al ", "maximiliano"]
```

O placar mostra os nomes aceites, um por linha, pela ordem em que chegaram:

```text
ANA
RUI
LEONOR
```

Deves poder arrumar os nomes, escolher os que têm o tamanho certo e escrevê-los. O programa recusa os nomes com menos de 3 ou mais de 10 caracteres, depois de arrumados, e a lista `inscritos` fica como estava.

No script `placar.py`, parte o problema em funções, cada uma com o seu contrato e os seus testes com `assert`. Os testes incluem nomes com 2, 3, 10 e 11 caracteres. Um deles confirma que a lista recebida fica como estava, como no exercício 2. A parte principal encadeia as funções. Num comentário junto da chamada, explica se a ordem das funções conta, e porquê.

Rever: [Partir um problema em funções que se encadeiam](../09-funcoes-e-mutabilidade.md#partir-um-problema-em-funções-que-se-encadeiam) e [Os métodos arrumam um texto](../07-textos-e-listas-que-mudam.md#os-métodos-arrumam-um-texto).

<details>
<summary>Pista</summary>

Experimenta as duas ordens das funções na parte principal e compara o que aparece com o placar esperado.

</details>

## Desafios

### Desafio 1: O mapa do nível

O mapa de um nível de um jogo é uma lista de listas, com `#` para as paredes e `.` para o chão:

```python
mapa = [
    ["#", ".", "#"],
    [".", ".", "."],
    ["#", ".", "#"],
]
```

No script `mapa.py`, escreve a função `com_tesouro(mapa, numero_linha, numero_coluna)`, que devolve um mapa novo, com um `T` na posição dada, e não altera o mapa que recebe. Testa-a com `assert`: o mapa devolvido tem o `T`, e o original continua sem ele. Experimenta primeiro com o `mapa.copy()` e vê qual dos testes falha.

### Desafio 2: Sem repetidos, pela ordem

No script `sem_repetidos.py`, escreve a função `sem_repetidos(itens)`, que devolve uma lista nova, sem repetidos e pela ordem em que cada item apareceu pela primeira vez. Não altera a lista que recebe. Com `["poção", "mapa", "poção", "espada", "corda", "mapa", "escudo", "tocha"]`, devolve `["poção", "mapa", "espada", "corda", "escudo", "tocha"]`. Testa-a com `assert`, também com a lista vazia. Num comentário, explica porque é que o `set` do tema 08 não chega aqui.

## Critérios de conclusão

- O `mochila.py` tem as previsões das cinco variáveis e um `print` para cada uma.
- A função do `skate.py` passa os quatro testes, e a documentação diz quantas notas aceita.
- O `duracoes.py` tem três funções com listas em compreensão, um comentário a explicar a quarta, e os oito testes passam.
- O `missoes_erros.py` dá os resultados certos com as três listas, os testes passam, e o comentário do fim explica cada erro.
- O `placar.py` mostra os três nomes aceites, com os testes das funções a passar, e o comentário explica se a ordem das funções conta.

![Rodapé](../../imagens/rodape.png)
