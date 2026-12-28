![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Listas

## O que vais construir

Vais construir `equipa.py`, um programa que mostra o estado de uma equipa num jogo, a partir dos pontos de vida numa lista. Um jogador com 0 pontos está fora de combate, e a poção dá 30 pontos a quem está em jogo, sem passar de 100. No fim, uma tabela guarda o dano que cada jogador causou num combate.

O ecrã fica assim:

```text
Pontos de vida: [80, 45, 0, 100, 25]
Jogadores na equipa: 5
Primeiro jogador: 80 pontos de vida
Último jogador: 25 pontos de vida
Vida total da equipa: 250
Vida média: 50.0
Jogador 1 tem 80 pontos de vida
Jogador 2 tem 45 pontos de vida
Jogador 3 tem 0 pontos de vida
Jogador 4 tem 100 pontos de vida
Jogador 5 tem 25 pontos de vida
Primeiro jogador fora de combate: jogador 3
Depois da poção: [100, 75, 0, 100, 55]
Rondas do combate: 3
Jogador 1 causou 35 pontos de dano
Jogador 2 causou 35 pontos de dano
Jogador 3 causou 0 pontos de dano
Jogador 4 causou 49 pontos de dano
Jogador 5 causou 21 pontos de dano
Dano da equipa na ronda 1: 42
```

1. [Fase 1: Uma lista guarda vários valores com um só nome](#fase-1-uma-lista-guarda-vários-valores-com-um-só-nome)
2. [Fase 2: O índice é a posição de cada elemento](#fase-2-o-índice-é-a-posição-de-cada-elemento)
3. [Fase 3: O `len` diz quantos elementos tem a lista](#fase-3-o-len-diz-quantos-elementos-tem-a-lista)
4. [Fase 4: Percorrer a lista pelo valor, com `for`](#fase-4-percorrer-a-lista-pelo-valor-com-for)
5. [Fase 5: Percorrer a lista pelo índice, com `range` e `len`](#fase-5-percorrer-a-lista-pelo-índice-com-range-e-len)
6. [Fase 6: Procurar um valor com uma bandeira](#fase-6-procurar-um-valor-com-uma-bandeira)
7. [Fase 7: Parar a pesquisa com `break`](#fase-7-parar-a-pesquisa-com-break)
8. [Fase 8: Mudar um elemento pelo índice](#fase-8-mudar-um-elemento-pelo-índice)
9. [Fase 9: Saltar uma volta com `continue`](#fase-9-saltar-uma-volta-com-continue)
10. [Fase 10: A lista vazia e os três casos de teste](#fase-10-a-lista-vazia-e-os-três-casos-de-teste)
11. [Fase 11: Listas de listas: uma tabela numa só variável](#fase-11-listas-de-listas-uma-tabela-numa-só-variável)
12. [Fase 12: Percorrer uma lista de listas: um `for` dentro de outro](#fase-12-percorrer-uma-lista-de-listas-um-for-dentro-de-outro)

## O que precisas

- A pasta `fp-python`, aberta no VS Code, e o terminal a trabalhar nela.
- O comando que corre o Python no teu computador, `python`, `py` ou `python3`. Onde o texto diz `python`, usa o teu.

## Fase 1: Uma lista guarda vários valores com um só nome

Crias o programa e guardas os pontos de vida dos cinco jogadores numa lista. Uma lista escreve-se como um array do pseudocódigo: valores entre parênteses retos, separados por vírgulas. Rever: [Uma lista guarda vários valores com um só nome](../05-listas.md#uma-lista-guarda-vários-valores-com-um-só-nome).

1. Cria o ficheiro `equipa.py`:

   ```python
   # equipa.py: o estado de uma equipa num jogo, a partir dos pontos de vida de cada jogador.

   pontos_de_vida = [80, 45, 0, 100, 25]
   print("Pontos de vida:", pontos_de_vida)
   ```

2. Corre o programa:

   ```bash
   python equipa.py
   ```

   O que deves ver: `Pontos de vida: [80, 45, 0, 100, 25]`. Isto quer dizer que a lista ficou guardada com um só nome. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

### Paragem 1

O `equipa.py` mostra a lista.

## Fase 2: O índice é a posição de cada elemento

Mostras o primeiro e o último jogador. O índice começa em 0, e por isso `pontos_de_vida[0]` é o primeiro. Rever: [O índice é a posição de cada elemento](../05-listas.md#o-índice-é-a-posição-de-cada-elemento).

1. No fim do ficheiro, acrescenta:

   ```python
   print("Primeiro jogador:", pontos_de_vida[0], "pontos de vida")
   print("Último jogador:", pontos_de_vida[4], "pontos de vida")
   ```

   Corre. O que deves ver a seguir à lista: `Primeiro jogador: 80 pontos de vida` e `Último jogador: 25 pontos de vida`. Numa lista de cinco elementos, os índices vão de 0 a 4.

2. Provoca um erro: na última linha, muda o `[4]` para `[5]` e corre. O que deves ver no fim:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\fp-python\equipa.py", line 6, in <module>
       print("Último jogador:", pontos_de_vida[5], "pontos de vida")
                                ~~~~~~~~~~~~~~^^^
   IndexError: list index out of range
   ```

   Não há índice 5, porque o último válido é o 4, o número de elementos menos 1. Com oito jogadores, era o 7. Volta a pôr `[4]`.

### Paragem 2

O `equipa.py` mostra a lista, o primeiro e o último jogador.

## Fase 3: O `len` diz quantos elementos tem a lista

O `[4]` só serve para uma equipa de cinco jogadores. O `len` devolve quantos elementos tem a lista. Rever: [O `len` diz quantos elementos tem a lista](../05-listas.md#o-len-diz-quantos-elementos-tem-a-lista).

1. A seguir à linha da lista, acrescenta:

   ```python
   numero_de_jogadores = len(pontos_de_vida)
   ```

2. A seguir ao `print` da lista, acrescenta:

   ```python
   print("Jogadores na equipa:", numero_de_jogadores)
   ```

3. Substitui a linha do último jogador por estas duas:

   ```python
   # O último índice válido é o número de elementos menos 1.
   print("Último jogador:", pontos_de_vida[numero_de_jogadores - 1], "pontos de vida")
   ```

   Corre. O que deves ver: as linhas de antes, e `Jogadores na equipa: 5`.

4. Muda a lista para `[80, 45, 0, 100, 25, 60]`. Antes de correres, prevê o que muda.

   O que deves ver: `Jogadores na equipa: 6` e `Último jogador: 60 pontos de vida`, sem mudares mais nenhuma linha. Volta a pôr a lista `[80, 45, 0, 100, 25]`.

### Paragem 3

O `equipa.py` conta os jogadores e encontra o último, seja qual for o tamanho da lista. O ficheiro completo, nesta altura:

```python
# equipa.py: o estado de uma equipa num jogo, a partir dos pontos de vida de cada jogador.

pontos_de_vida = [80, 45, 0, 100, 25]
numero_de_jogadores = len(pontos_de_vida)
print("Pontos de vida:", pontos_de_vida)
print("Jogadores na equipa:", numero_de_jogadores)
print("Primeiro jogador:", pontos_de_vida[0], "pontos de vida")
# O último índice válido é o número de elementos menos 1.
print("Último jogador:", pontos_de_vida[numero_de_jogadores - 1], "pontos de vida")
```

O número de jogadores calcula-se logo a seguir à lista, e as linhas de baixo usam-no. Quando a lista muda, não é preciso mudar mais nada.

## Fase 4: Percorrer a lista pelo valor, com `for`

Somas os pontos de todos os jogadores. O `Para cada` do pseudocódigo passa a `for`, e a variável recebe um elemento em cada volta. Rever: [Percorrer a lista pelo valor, com `for`](../05-listas.md#percorrer-a-lista-pelo-valor-com-for).

1. No fim do ficheiro, acrescenta uma linha em branco e estas linhas:

   ```python
   # A vida total soma os pontos de todos os jogadores.
   total = 0
   for vida in pontos_de_vida:
       total = total + vida
   print("Vida total da equipa:", total)
   media = total / numero_de_jogadores
   print("Vida média:", media)
   ```

2. Antes de correres, calcula de cabeça a vida total e a média. O que deves ver no fim:

   ```text
   Vida total da equipa: 250
   Vida média: 50.0
   ```

   A média aparece como `50.0`, porque a divisão com `/` dá sempre um `float`.

3. Provoca um erro: passa a linha `total = 0` para dentro do ciclo, por cima do `total = total + vida`, com quatro espaços, e corre. O que deves ver no fim: `Vida total da equipa: 25` e `Vida média: 5.0`, sem nenhuma mensagem. O total voltou a 0 em cada volta, e ficou só com o último jogador. Volta a pôr a linha por cima do `for`.

### Paragem 4

O `equipa.py` mostra a vida total e a vida média.

## Fase 5: Percorrer a lista pelo índice, com `range` e `len`

Mostras uma linha por jogador, com o seu número. É preciso a posição, que o percurso pelo valor não dá, e por isso a lista percorre-se pelo índice. Rever: [Percorrer a lista pelo índice, com `range` e `len`](../05-listas.md#percorrer-a-lista-pelo-índice-com-range-e-len).

1. No fim do ficheiro, separadas por uma linha em branco, acrescenta:

   ```python
   for i in range(0, numero_de_jogadores):
       # O i + 1 faz com que o jogador de índice 0 seja, para as pessoas, o jogador 1.
       print("Jogador", i + 1, "tem", pontos_de_vida[i], "pontos de vida")
   ```

   Corre. O que deves ver no fim: as cinco linhas, de `Jogador 1 tem 80 pontos de vida` a `Jogador 5 tem 25 pontos de vida`.

2. Provoca um erro: muda o `range(0, numero_de_jogadores)` para `range(1, numero_de_jogadores)` e corre.

   O que deves ver: falta o jogador 1, e não há nenhuma mensagem de erro. O `range` começa no índice 1, e o elemento de índice 0 nunca é usado. Volta a pôr o 0.

### Paragem 5

O `equipa.py` mostra cada jogador com o seu número.

## Fase 6: Procurar um valor com uma bandeira

Descobres se há algum jogador fora de combate. A resposta fica numa bandeira, uma variável `bool` que começa em `False` e passa a `True` quando aparece o que se procura. Rever: [Procurar um valor com uma bandeira](../05-listas.md#procurar-um-valor-com-uma-bandeira).

1. Depois de uma linha em branco, no fim do ficheiro, acrescenta:

   ```python
   # A bandeira diz, depois do ciclo, se apareceu algum jogador com 0 pontos de vida.
   alguem_fora = False
   for vida in pontos_de_vida:
       if vida == 0:
           alguem_fora = True
   if alguem_fora:
       print("Há pelo menos um jogador fora de combate.")
   else:
       print("Nenhum jogador está fora de combate.")
   ```

   Corre. O que deves ver no fim: `Há pelo menos um jogador fora de combate.`

2. Testa o outro caso: muda o 0 da lista para 10 e corre. O que deves ver no fim: `Nenhum jogador está fora de combate.` Volta a pôr a lista `[80, 45, 0, 100, 25]`.

   O `else` está fora do ciclo, porque só depois de ver a lista toda se sabe que não há nenhum. Dentro do ciclo, a frase aparecia uma vez por cada jogador em jogo.

### Paragem 6

O `equipa.py` diz se há algum jogador fora de combate.

## Fase 7: Parar a pesquisa com `break`

Descobres qual é o primeiro jogador fora de combate. O `Parar` do pseudocódigo escreve-se `break`, e termina o ciclo. Rever: [Parar a pesquisa com `break`](../05-listas.md#parar-a-pesquisa-com-break).

1. Substitui as linhas que acrescentaste na fase 6, do comentário da bandeira até ao fim, por estas:

   ```python
   # A bandeira diz, depois do ciclo, se apareceu algum jogador com 0 pontos de vida.
   alguem_fora = False
   for i in range(0, numero_de_jogadores):
       if pontos_de_vida[i] == 0:
           print("Primeiro jogador fora de combate: jogador", i + 1)
           alguem_fora = True
           # Já se sabe qual é o primeiro: o resto da lista não interessa.
           break
   if not alguem_fora:
       print("Nenhum jogador está fora de combate.")
   ```

   O `if not alguem_fora:` fica encostado à margem, fora do ciclo.

2. Antes de correres, prevê quantas voltas dá o ciclo. O que deves ver no fim: `Primeiro jogador fora de combate: jogador 3`. O ciclo deu três voltas, e os jogadores 4 e 5 nunca foram vistos.

3. Muda a lista para `[80, 0, 0, 100, 25]` e corre. O que deves ver no fim: `Primeiro jogador fora de combate: jogador 2`.

4. Provoca um erro, com a mesma lista: apaga a linha do `break` e o comentário de cima dela, e corre. O que deves ver no fim:

   ```text
   Primeiro jogador fora de combate: jogador 2
   Primeiro jogador fora de combate: jogador 3
   ```

   Sem o `break`, o ciclo continua e encontra o segundo.

5. Volta a escrever o comentário e o `break`, mas com quatro espaços, alinhados com o `if`, e corre. O que deves ver no fim: `Nenhum jogador está fora de combate.` O `break` ficou fora do `if`, e executou-se logo na primeira volta.

6. Põe o comentário e o `break` com oito espaços, alinhados com o `alguem_fora = True`, e volta a pôr a lista `[80, 45, 0, 100, 25]`. Corre e confirma: jogador 3.

### Paragem 7

O `equipa.py` diz qual é o primeiro jogador fora de combate, ou que não há nenhum. O ficheiro completo, com os blocos das fases 4, 5 e 7:

```python
# equipa.py: o estado de uma equipa num jogo, a partir dos pontos de vida de cada jogador.

pontos_de_vida = [80, 45, 0, 100, 25]
numero_de_jogadores = len(pontos_de_vida)
print("Pontos de vida:", pontos_de_vida)
print("Jogadores na equipa:", numero_de_jogadores)
print("Primeiro jogador:", pontos_de_vida[0], "pontos de vida")
# O último índice válido é o número de elementos menos 1.
print("Último jogador:", pontos_de_vida[numero_de_jogadores - 1], "pontos de vida")

# A vida total soma os pontos de todos os jogadores.
total = 0
for vida in pontos_de_vida:
    total = total + vida
print("Vida total da equipa:", total)
media = total / numero_de_jogadores
print("Vida média:", media)

for i in range(0, numero_de_jogadores):
    # O i + 1 faz com que o jogador de índice 0 seja, para as pessoas, o jogador 1.
    print("Jogador", i + 1, "tem", pontos_de_vida[i], "pontos de vida")

# A bandeira diz, depois do ciclo, se apareceu algum jogador com 0 pontos de vida.
alguem_fora = False
for i in range(0, numero_de_jogadores):
    if pontos_de_vida[i] == 0:
        print("Primeiro jogador fora de combate: jogador", i + 1)
        alguem_fora = True
        # Já se sabe qual é o primeiro: o resto da lista não interessa.
        break
if not alguem_fora:
    print("Nenhum jogador está fora de combate.")
```

Cada bloco separado por uma linha em branco responde a uma pergunta sobre a equipa. Todos usam a mesma lista, e o número de jogadores calcula-se uma vez, no início.

## Fase 8: Mudar um elemento pelo índice

A poção muda os pontos de vida, e por isso muda os elementos da lista. Primeiro experimentas o ciclo que já conheces. Rever: [Mudar um elemento pelo índice](../05-listas.md#mudar-um-elemento-pelo-índice).

1. Os 30 pontos e o máximo de 100 são regras do jogo, e por isso ficam em constantes. A seguir ao comentário do topo, acrescenta:

   ```python
   VIDA_MAXIMA = 100
   CURA_DA_POCAO = 30
   ```

2. Experimenta primeiro uma versão que parece certa. No fim do ficheiro, depois de uma linha em branco, escreve:

   ```python
   # Primeira tentativa: percorrer pelo valor.
   for vida in pontos_de_vida:
       vida = vida + CURA_DA_POCAO
   print("Depois da poção:", pontos_de_vida)
   ```

   Antes de correres, prevê a lista que aparece. O que deves ver no fim: `Depois da poção: [80, 45, 0, 100, 25]`. A lista não mudou, porque a linha do corpo dá um valor novo só à variável.

3. Substitui as quatro linhas que acabaste de acrescentar por estas:

   ```python
   # A poção da equipa cura cada jogador, sem passar do máximo de pontos de vida.
   for i in range(0, numero_de_jogadores):
       pontos_de_vida[i] = pontos_de_vida[i] + CURA_DA_POCAO
       if pontos_de_vida[i] > VIDA_MAXIMA:
           pontos_de_vida[i] = VIDA_MAXIMA
   print("Depois da poção:", pontos_de_vida)
   ```

   Corre. O que deves ver no fim: `Depois da poção: [100, 75, 30, 100, 55]`. O jogador 1 ficava com 110, e o `if` baixou-o para 100. Mas o jogador 3 estava fora de combate e ficou com 30 pontos, o que uma poção de cura não faz. Resolves isso na fase seguinte.

### Paragem 8

O `equipa.py` usa a poção e mostra a lista depois de mudada.

## Fase 9: Saltar uma volta com `continue`

A poção passa a não curar os jogadores fora de combate. O `Continuar` do pseudocódigo escreve-se `continue`, e termina só a volta atual. Rever: [Saltar uma volta com `continue`](../05-listas.md#saltar-uma-volta-com-continue).

1. No ciclo da poção, logo a seguir à linha do `for`, acrescenta:

   ```python
       if pontos_de_vida[i] == 0:
           # Quem está fora de combate não é curado: passa-se ao jogador seguinte.
           continue
   ```

2. Corre. O que deves ver no fim: `Depois da poção: [100, 75, 0, 100, 55]`. O jogador 3 continua com 0.

   Sem o `continue`, fazia-se o mesmo com as três linhas da cura dentro de um `if pontos_de_vida[i] > 0:`. As duas formas estão certas.

### Paragem 9

O `equipa.py` usa a poção só nos jogadores em jogo.

## Fase 10: A lista vazia e os três casos de teste

Testas o programa com a lista vazia, com um elemento e com vários. É assim que se encontram os erros que o caso normal esconde. Rever: [A lista vazia e os três casos de teste](../05-listas.md#a-lista-vazia-e-os-três-casos-de-teste).

1. Muda a lista para `pontos_de_vida = []`. Antes de correres, prevê o que acontece. O que deves ver no fim:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\fp-python\equipa.py", line 9, in <module>
       print("Primeiro jogador:", pontos_de_vida[0], "pontos de vida")
                                  ~~~~~~~~~~~~~~^^^
   IndexError: list index out of range
   ```

   Uma lista vazia não tem o índice 0.

2. Substitui as três linhas, do `print` do primeiro jogador ao `print` do último, por estas:

   ```python
   # Sem jogadores, não há primeiro nem último: a lista vazia não tem o índice 0.
   if numero_de_jogadores > 0:
       print("Primeiro jogador:", pontos_de_vida[0], "pontos de vida")
       # O último índice válido é o número de elementos menos 1.
       print("Último jogador:", pontos_de_vida[numero_de_jogadores - 1], "pontos de vida")
   ```

   Corre, ainda com a lista vazia. O que deves ver no fim:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\fp-python\equipa.py", line 20, in <module>
       media = total / numero_de_jogadores
               ~~~~~~^~~~~~~~~~~~~~~~~~~~~
   ZeroDivisionError: division by zero
   ```

   O primeiro erro desapareceu, e apareceu outro, porque a conta é 0 a dividir por 0.

3. Substitui as duas linhas da média por estas:

   ```python
   # Sem este if, com a equipa vazia, a conta seria 0 / 0 e o programa parava.
   if numero_de_jogadores > 0:
       media = total / numero_de_jogadores
       print("Vida média:", media)
   else:
       print("Sem jogadores, não há vida média.")
   ```

   Corre outra vez com a lista vazia. O que deves ver:

   ```text
   Pontos de vida: []
   Jogadores na equipa: 0
   Vida total da equipa: 0
   Sem jogadores, não há vida média.
   Nenhum jogador está fora de combate.
   Depois da poção: []
   ```

   Os ciclos não precisaram de nenhum `if`, porque com a lista vazia não dão nenhuma volta. Nenhuma outra lista mostrava estes dois erros.

4. Muda a linha da lista para cada uma desta tabela e corre:

   | Lista | Jogadores | Vida média | Fora de combate | Depois da poção |
   | --- | ---: | --- | --- | --- |
   | `[]` | 0 | `Sem jogadores, não há vida média.` | nenhum | `[]` |
   | `[45]` | 1 | `45.0` | nenhum | `[75]` |
   | `[0]` | 1 | `0.0` | jogador 1 | `[0]` |
   | `[80, 45, 100, 0]` | 4 | `56.25` | jogador 4 | `[100, 75, 100, 0]` |
   | `[80, 45, 0, 100, 25]` | 5 | `50.0` | jogador 3 | `[100, 75, 0, 100, 55]` |

   O que deves ver: em cada caso, o que a tabela diz.

### Paragem 10

O `equipa.py` dá o resultado certo nos três casos de teste, e com o jogador fora de combate no início, no meio e no fim.

## Fase 11: Listas de listas: uma tabela numa só variável

Guardas numa lista de listas o dano que cada jogador causou em cada ronda de um combate, e usas os dois índices. Rever: [Listas de listas: uma tabela numa só variável](../05-listas.md#listas-de-listas-uma-tabela-numa-só-variável).

1. No fim do ficheiro, depois de uma linha em branco, acrescenta:

   ```python
   # O dano que cada jogador causou ao inimigo em cada ronda do combate.
   # Uma linha por jogador e uma coluna por ronda.
   danos = [
       [12, 8, 15],
       [5, 20, 10],
       [0, 0, 0],
       [18, 22, 9],
       [7, 3, 11],
   ]
   print("Rondas do combate:", len(danos[0]))
   print("Dano do jogador 4 na ronda 2:", danos[3][1])
   ```

   Corre. O que deves ver no fim: `Rondas do combate: 3` e `Dano do jogador 4 na ronda 2: 22`. O `danos[3]` é a linha do jogador 4, e o `[1]` escolhe a ronda 2 nessa linha.

2. Provoca um erro: troca a ordem dos índices, para `danos[1][3]`, e corre. O que deves ver no fim:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\fp-python\equipa.py", line 62, in <module>
       print("Dano do jogador 4 na ronda 2:", danos[1][3])
                                              ~~~~~~~~^^^
   IndexError: list index out of range
   ```

   A linha de índice 1 só tem três rondas, e por isso não há índice 3. Volta a pôr `danos[3][1]`.

### Paragem 11

O `equipa.py` tem uma tabela com o dano do combate, e sabes chegar a um valor dela com os dois índices.

## Fase 12: Percorrer uma lista de listas: um `for` dentro de outro

Somas o dano de cada jogador, uma linha da tabela de cada vez, e depois o da equipa numa ronda, que é uma coluna. Rever: [Percorrer uma lista de listas: um `for` dentro de outro](../05-listas.md#percorrer-uma-lista-de-listas-um-for-dentro-de-outro) e [Percorrer uma coluna: o segundo índice não muda](../05-listas.md#percorrer-uma-coluna-o-segundo-índice-não-muda).

1. Substitui o último `print`, o do dano do jogador 4 na ronda 2, por estas linhas:

   ```python
   for i in range(0, len(danos)):
       # O dano total volta a 0 para cada jogador, antes de somar as rondas dele.
       dano_total = 0
       for dano_da_ronda in danos[i]:
           dano_total = dano_total + dano_da_ronda
       print("Jogador", i + 1, "causou", dano_total, "pontos de dano")
   ```

   O `print` fica com quatro espaços, alinhado com o `for` de dentro. Antes de correres, prevê quantas linhas de dano aparecem. O que deves ver no fim:

   ```text
   Rondas do combate: 3
   Jogador 1 causou 35 pontos de dano
   Jogador 2 causou 35 pontos de dano
   Jogador 3 causou 0 pontos de dano
   Jogador 4 causou 49 pontos de dano
   Jogador 5 causou 21 pontos de dano
   ```

   Aparecem cinco linhas, uma por jogador. O ciclo de fora dá uma volta por linha, e o de dentro soma as três rondas dessa linha.

2. Provoca um erro: passa a linha `dano_total = 0` para antes do `for` de fora, encostada à margem, e corre. O que deves ver: o jogador 1 com 35, e o jogador 2 com 70, o dano dele e o do jogador 1. O total nunca voltou a 0. Volta a pôr a linha dentro do ciclo de fora.

3. No fim do ficheiro, acrescenta:

   ```python
   # Uma ronda é uma coluna: muda a linha, e o segundo índice é sempre o 0.
   dano_da_equipa = 0
   for i in range(0, len(danos)):
       dano_da_equipa = dano_da_equipa + danos[i][0]
   print("Dano da equipa na ronda 1:", dano_da_equipa)
   ```

   Corre. O que deves ver no fim: `Dano da equipa na ronda 1: 42`, a soma do primeiro valor de cada linha, 12, 5, 0, 18 e 7. O ecrã é agora o de "O que vais construir".

### Paragem 12

O `equipa.py` mostra o dano total de cada jogador e o da equipa na primeira ronda. O ficheiro completo, como fica no fim:

```python
# equipa.py: o estado de uma equipa num jogo, a partir dos pontos de vida de cada jogador.
VIDA_MAXIMA = 100
CURA_DA_POCAO = 30

pontos_de_vida = [80, 45, 0, 100, 25]
numero_de_jogadores = len(pontos_de_vida)
print("Pontos de vida:", pontos_de_vida)
print("Jogadores na equipa:", numero_de_jogadores)
# Sem jogadores, não há primeiro nem último: a lista vazia não tem o índice 0.
if numero_de_jogadores > 0:
    print("Primeiro jogador:", pontos_de_vida[0], "pontos de vida")
    # O último índice válido é o número de elementos menos 1.
    print("Último jogador:", pontos_de_vida[numero_de_jogadores - 1], "pontos de vida")

# A vida total soma os pontos de todos os jogadores.
total = 0
for vida in pontos_de_vida:
    total = total + vida
print("Vida total da equipa:", total)
# Sem este if, com a equipa vazia, a conta seria 0 / 0 e o programa parava.
if numero_de_jogadores > 0:
    media = total / numero_de_jogadores
    print("Vida média:", media)
else:
    print("Sem jogadores, não há vida média.")

for i in range(0, numero_de_jogadores):
    # O i + 1 faz com que o jogador de índice 0 seja, para as pessoas, o jogador 1.
    print("Jogador", i + 1, "tem", pontos_de_vida[i], "pontos de vida")

# A bandeira diz, depois do ciclo, se apareceu algum jogador com 0 pontos de vida.
alguem_fora = False
for i in range(0, numero_de_jogadores):
    if pontos_de_vida[i] == 0:
        print("Primeiro jogador fora de combate: jogador", i + 1)
        alguem_fora = True
        # Já se sabe qual é o primeiro: o resto da lista não interessa.
        break
if not alguem_fora:
    print("Nenhum jogador está fora de combate.")

# A poção da equipa cura cada jogador, sem passar do máximo de pontos de vida.
for i in range(0, numero_de_jogadores):
    if pontos_de_vida[i] == 0:
        # Quem está fora de combate não é curado: passa-se ao jogador seguinte.
        continue
    pontos_de_vida[i] = pontos_de_vida[i] + CURA_DA_POCAO
    if pontos_de_vida[i] > VIDA_MAXIMA:
        pontos_de_vida[i] = VIDA_MAXIMA
print("Depois da poção:", pontos_de_vida)

# O dano que cada jogador causou ao inimigo em cada ronda do combate.
# Uma linha por jogador e uma coluna por ronda.
danos = [
    [12, 8, 15],
    [5, 20, 10],
    [0, 0, 0],
    [18, 22, 9],
    [7, 3, 11],
]
print("Rondas do combate:", len(danos[0]))
for i in range(0, len(danos)):
    # O dano total volta a 0 para cada jogador, antes de somar as rondas dele.
    dano_total = 0
    for dano_da_ronda in danos[i]:
        dano_total = dano_total + dano_da_ronda
    print("Jogador", i + 1, "causou", dano_total, "pontos de dano")
# Uma ronda é uma coluna: muda a linha, e o segundo índice é sempre o 0.
dano_da_equipa = 0
for i in range(0, len(danos)):
    dano_da_equipa = dano_da_equipa + danos[i][0]
print("Dano da equipa na ronda 1:", dano_da_equipa)
```

## Se alguma coisa falhar

1. Guardaste o ficheiro? O Python corre o que está no disco, e não o que vês no ecrã.
2. Estás na pasta certa? No terminal, o texto antes do cursor tem de ter `fp-python` no fim, antes do `>` ou do `%`.
3. Desfizeste o que mudaste para experimentar, o erro ou a lista? Antes de passares à fase seguinte, o programa tem de voltar a dar o resultado certo.
4. Não tens a pasta `fp-python`, ou não te lembras de como se cria um ficheiro ou se abre o terminal ou a consola? Vê [Preparar o projeto](01-do-pseudocodigo-ao-python-laboratorio.md#preparar-o-projeto) e as fases 1 e 2 do laboratório 01.

### `IndexError: list index out of range`

O programa usou um índice que não existe. O último índice válido é o número de elementos menos 1. Numa lista vazia, nem o 0 existe.

### `SyntaxError: '[' was never closed`

Falta o parêntese reto do fim da lista. Acrescenta o `]` depois do último valor.

### `SyntaxError: invalid syntax. Perhaps you forgot a comma?`

Na lista, falta uma vírgula entre dois valores, como em `[80, 45 0, 100, 25]`.

### `TypeError: list indices must be integers or slices, not tuple`

Na tabela dos danos, falta a vírgula entre duas linhas, como entre `[12, 8, 15]` e `[5, 20, 10]`. Acrescenta-a no fim da primeira das duas.

### `SyntaxError: expected ':'`

Faltam os dois pontos no fim da linha do `for` ou do `if`.

### `IndentationError: expected an indented block after ...`

A linha a seguir aos dois pontos tem de ficar quatro espaços mais para dentro do que a linha dos dois pontos.

### `NameError: name 'pontos_de_vidas' is not defined. Did you mean: 'pontos_de_vida'?`

O nome está mal escrito nessa linha, e o Python sugere o certo.

### `ZeroDivisionError: division by zero`

A divisão da média não está dentro do `if numero_de_jogadores > 0:`.

### A lista não muda depois da poção

O ciclo da poção percorre a lista pelo valor. Usa o ciclo pelo índice, com `pontos_de_vida[i]` do lado esquerdo do `=`.

### Aparecem duas linhas de "Primeiro jogador fora de combate"

Falta o `break`. Tem de estar dentro do `if`, com oito espaços.

### Aparecem 15 linhas de dano em vez de 5

O `print` do dano está dentro do ciclo de dentro, com oito espaços. Tem de ter quatro, alinhado com o `for` de dentro, para correr uma vez por jogador.

## Desafios

Faz cada desafio num ficheiro novo, como `equipa_desafio_1.py`, com o código do programa copiado para lá. Calcula os casos de cabeça antes de correres.

1. Acrescenta, antes da poção, o código para o programa escrever uma linha a dizer que jogador tem mais pontos de vida, como `Jogador com mais vida: jogador 4 com 100 pontos de vida`. Testa também com `[100, 45, 100]`, em que há um empate, e decide qual dos dois aparece. Com a lista vazia, o programa não pode parar com um erro. Pista: guarda numa variável o maior visto até agora, e noutra a posição dele.
2. Um jogador está em perigo quando ainda está em jogo, mas tem menos de 30 pontos de vida. Acrescenta, antes da poção, o código para o programa escrever quantos estão em perigo. Com a lista do início, é 1. Testa também com `[29, 30, 1]`. Pista: a condição tem duas partes, e o `and` junta-as.
3. A poção de reviver traz de volta ao jogo o primeiro jogador fora de combate, com 50 pontos de vida. Usa-a antes da poção de cura. Com a lista do início, o jogador 3 volta com 50 e, depois da cura, fica com 80. Com `[80, 0, 0, 100, 25]`, só o jogador 2 volta. Rever: [Parar a pesquisa com `break`](../05-listas.md#parar-a-pesquisa-com-break).

## Antes de terminares

- [ ] O `equipa.py` mostra o ecrã completo de "O que vais construir" com a lista `[80, 45, 0, 100, 25]`.
- [ ] O `equipa.py` dá os resultados da tabela da fase 10, sem parar com nenhum erro.

![Rodapé](../../imagens/rodape.png)
