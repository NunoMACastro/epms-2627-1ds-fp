![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Funções, mutabilidade e transformações legíveis

## O que vais construir

Vais construir `torneio.py`, o programa do torneio do clube de videojogos. Cada jogador ganha 100 pontos de bónus por participar, e passam à final os que ficam com 1100 pontos ou mais. A lista dos pontos da ronda é o registo oficial do torneio, e nenhuma função a pode mudar.

No fim, o ecrã fica assim:

```text
Pontos da ronda: [900, 1250, 400, 2000, 1000, 1550]
Total da ronda: 7100
Com o bónus de 100: [1000, 1350, 500, 2100, 1100, 1650]
Finalistas, com 1100 ou mais: [1350, 2100, 1100, 1650]
Quantos passam à final: 4
Pontos da ronda, sem mudanças: [900, 1250, 400, 2000, 1000, 1550]
```

1. [Fase 1: Dois nomes para a mesma lista](#fase-1-dois-nomes-para-a-mesma-lista)
2. [Fase 2: Copiar uma lista com `copy`](#fase-2-copiar-uma-lista-com-copy)
3. [Fase 3: Uma função recebe a lista, e não uma cópia](#fase-3-uma-função-recebe-a-lista-e-não-uma-cópia)
4. [Fase 4: Dar um valor a um nome dentro da função cria uma variável local](#fase-4-dar-um-valor-a-um-nome-dentro-da-função-cria-uma-variável-local)
5. [Fase 5: As funções que alteram e as funções que devolvem](#fase-5-as-funções-que-alteram-e-as-funções-que-devolvem)
6. [Fase 6: O `assert` confirma um teste sem escrever nada](#fase-6-o-assert-confirma-um-teste-sem-escrever-nada)
7. [Fase 7: Não se muda uma lista enquanto se percorre](#fase-7-não-se-muda-uma-lista-enquanto-se-percorre)
8. [Fase 8: Uma lista em compreensão transforma cada elemento](#fase-8-uma-lista-em-compreensão-transforma-cada-elemento)
9. [Fase 9: O `if` da lista em compreensão escolhe os elementos](#fase-9-o-if-da-lista-em-compreensão-escolhe-os-elementos)
10. [Fase 10: Partir um problema em funções que se encadeiam](#fase-10-partir-um-problema-em-funções-que-se-encadeiam)

## O que precisas

- A pasta `fp-python`, aberta no VS Code, e um terminal, que se abre no menu Terminal, com a opção New Terminal. Se não a tiveres, faz primeiro [Preparar o projeto](01-do-pseudocodigo-ao-python-laboratorio.md#preparar-o-projeto), no laboratório do tema 01.
- O comando que corre o Python no teu computador, `python`, `py` ou `python3`. Onde o texto diz `python`, usa o teu.

## Fase 1: Dois nomes para a mesma lista

Experimentas na consola o que acontece quando dois nomes ficam com a mesma lista. Uma mudança feita por um nome vê-se pelo outro. Rever: [Dois nomes para a mesma lista](../09-funcoes-e-mutabilidade.md#dois-nomes-para-a-mesma-lista).

1. Abre a consola do Python: no terminal, escreve só o teu comando, como `python`, e carrega em Enter. Escreve estas três linhas, uma de cada vez, carregando em Enter no fim de cada uma:

   ```text
   >>> pontos = [900, 1250, 400]
   >>> rascunho = pontos
   >>> rascunho.append(2000)
   ```

2. Antes de escreveres `pontos`, prevê o que vai aparecer. Depois escreve-o e carrega em Enter. O que deves ver:

   ```text
   >>> pontos
   [900, 1250, 400, 2000]
   ```

   A lista `pontos` também ganhou o 2000. A linha `rascunho = pontos` deu um segundo nome à mesma lista, e o `append` mudou essa lista.

3. Muda um elemento pelo índice, através do outro nome:

   ```text
   >>> rascunho[0] = 0
   >>> pontos
   [0, 1250, 400, 2000]
   ```

   A mudança feita com `rascunho` vê-se em `pontos`, porque é a mesma lista.

4. Experimenta agora com um número:

   ```text
   >>> a = 900
   >>> b = a
   >>> b = b + 100
   >>> a
   900
   ```

   O `a` continua com o 900. A conta fez um número novo, e só o `b` passou a apontar para ele.

### Paragem 1

Viste que dois nomes podem apontar para a mesma lista, e que com números isso não se nota.

Pensa antes de continuares: depois do passo 3, o que mostra `rascunho`? A resposta: `[0, 1250, 400, 2000]`, o mesmo que `pontos`, porque os dois nomes mostram a mesma lista.

## Fase 2: Copiar uma lista com `copy`

Fazes uma cópia da lista, para mudares uma sem tocar na outra. O método `copy` devolve uma lista nova, com os mesmos elementos. Rever: [Copiar uma lista com `copy`](../09-funcoes-e-mutabilidade.md#copiar-uma-lista-com-copy).

1. Na mesma consola, recomeça com a lista e faz uma cópia:

   ```text
   >>> pontos = [900, 1250, 400]
   >>> rascunho = pontos.copy()
   >>> rascunho == pontos
   True
   ```

   O `==` compara as duas listas elemento a elemento. Logo a seguir à cópia, têm os mesmos elementos.

2. Muda a cópia e vê as duas:

   ```text
   >>> rascunho.append(2000)
   >>> rascunho
   [900, 1250, 400, 2000]
   >>> pontos
   [900, 1250, 400]
   >>> rascunho == pontos
   False
   ```

   Agora são duas listas, e o `append` mudou só a do `rascunho`.

3. Sai da consola com `exit()` e Enter.

### Paragem 2

Sabes fazer uma cópia de uma lista e comparar duas listas com o `==`.

Pensa antes de continuares: se, a seguir ao passo 1, escrevesses `pontos[0] = 0`, o que mostraria `rascunho`? A resposta: `[900, 1250, 400]`. O `rascunho` é outra lista, e a mudança feita em `pontos` não chega lá.

## Fase 3: Uma função recebe a lista, e não uma cópia

Crias o programa, com uma função que dá o bónus a cada jogador. A função recebe a lista dos pontos da parte principal. Rever: [Uma função recebe a lista, e não uma cópia](../09-funcoes-e-mutabilidade.md#uma-função-recebe-a-lista-e-não-uma-cópia).

1. No painel Explorer, cria um ficheiro novo, com o nome `torneio.py`, e escreve nele:

   ```python
   # torneio.py: os pontos do torneio do clube de videojogos, com o bónus e os finalistas.
   BONUS = 100


   def dar_bonus(pontos, bonus):
       """Soma o bónus aos pontos de cada jogador.

       Recebe a lista dos pontos, ints, e o bónus, um int. Não devolve nada.
       Altera a lista que recebe: cada pontuação fica com o bónus somado.
       """
       for i in range(0, len(pontos)):
           pontos[i] = pontos[i] + bonus


   # A parte principal: os pontos de cada jogador, pela ordem de inscrição.
   ronda = [900, 1250, 400, 2000, 1000, 1550]
   print("Pontos da ronda:", ronda)
   dar_bonus(ronda, BONUS)
   print(f"Com o bónus de {BONUS}: {ronda}")
   print("Pontos da ronda, sem mudanças:", ronda)
   ```

2. Guarda. Antes de correres, prevê o que mostra a última linha do ecrã. Depois corre o programa:

   ```bash
   python torneio.py
   ```

   O que deves ver:

   ```text
   Pontos da ronda: [900, 1250, 400, 2000, 1000, 1550]
   Com o bónus de 100: [1000, 1350, 500, 2100, 1100, 1650]
   Pontos da ronda, sem mudanças: [1000, 1350, 500, 2100, 1100, 1650]
   ```

   A última linha devia mostrar os pontos da ronda, mas mostra os pontos com o bónus. A função mudou o registo oficial do torneio. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

### Paragem 3

O `torneio.py` corre, mas a lista da ronda já não guarda os pontos que os jogadores fizeram.

Pensa antes de continuares: a `dar_bonus` não tem `return`. Como chegou a mudança à parte principal? A resposta: na chamada, o parâmetro `pontos` passou a ser mais um nome para a lista `ronda`. A atribuição por índice mudou essa lista, e não uma cópia.

## Fase 4: Dar um valor a um nome dentro da função cria uma variável local

Acrescentas uma função que soma os pontos da ronda, primeiro com o total no sítio errado. Uma atribuição dentro de uma função cria uma variável local. Rever: [Dar um valor a um nome dentro da função cria uma variável local](../09-funcoes-e-mutabilidade.md#dar-um-valor-a-um-nome-dentro-da-função-cria-uma-variável-local).

1. Provoca um erro de propósito: o total vai ficar fora da função. Em `torneio.py`, a seguir à linha `BONUS = 100`, acrescenta esta linha:

   ```python
   total = 0
   ```

2. A seguir à função `dar_bonus`, antes do comentário `# A parte principal`, acrescenta esta função, com duas linhas em branco antes e depois dela:

   ```python
   def total_de_pontos(pontos):
       """Devolve a soma dos pontos de todos os jogadores.

       Recebe a lista dos pontos, ints. Devolve o total, um int, ou 0 com a
       lista vazia. Não altera a lista que recebe.
       """
       for valor in pontos:
           total = total + valor
       return total
   ```

3. Na parte principal, a seguir à linha `print("Pontos da ronda:", ronda)`, acrescenta:

   ```python
   print("Total da ronda:", total_de_pontos(ronda))
   ```

4. Guarda e corre. O programa para, e no fim da mensagem aparece:

   ```text
     File "C:\Users\aluno\Documents\fp-python\torneio.py", line 23, in total_de_pontos
       total = total + valor
               ^^^^^
   UnboundLocalError: cannot access local variable 'total' where it is not associated with a value
   ```

   A função dá um valor ao `total`, e por isso, dentro dela, `total` é uma variável local. Na primeira volta, a linha lê esse `total` antes de ele ter valor, e o `total` de fora nem é visto.

5. Corrige a causa. Apaga a linha `total = 0` que está a seguir ao `BONUS = 100`. Na função `total_de_pontos`, a seguir à documentação, antes do `for`, acrescenta a mesma linha, com quatro espaços:

   ```python
       total = 0
   ```

6. Guarda e corre. O que deves ver:

   ```text
   Pontos da ronda: [900, 1250, 400, 2000, 1000, 1550]
   Total da ronda: 7100
   Com o bónus de 100: [1000, 1350, 500, 2100, 1100, 1650]
   Pontos da ronda, sem mudanças: [1000, 1350, 500, 2100, 1100, 1650]
   ```

   O total aparece, e o registo continua a ser mudado pela `dar_bonus`. Isso fica para a fase seguinte.

### Paragem 4

A função `total_de_pontos` funciona, com o `total` como variável local dela.

Pensa antes de continuares: se a `dar_bonus` tivesse a linha `pontos = []` no início do corpo, a lista da parte principal ficava vazia? A resposta: não. A atribuição só faz o nome local `pontos` apontar para uma lista vazia nova. A lista `ronda` fica como estava, e o `for` da função não dá nenhuma volta.

## Fase 5: As funções que alteram e as funções que devolvem

Trocas a `dar_bonus` por uma função que devolve uma lista nova e deixa o registo como está. É a forma das aulas para uma função que recebe uma lista. Rever: [As funções que alteram e as funções que devolvem](../09-funcoes-e-mutabilidade.md#as-funções-que-alteram-e-as-funções-que-devolvem).

1. A seguir à função `total_de_pontos`, antes do comentário `# A parte principal`, acrescenta esta função, com duas linhas em branco antes e depois dela:

   ```python
   def com_bonus(pontos, bonus):
       """Devolve os pontos com o bónus somado a cada jogador.

       Recebe a lista dos pontos, ints, e o bónus, um int. Devolve uma lista
       nova, do mesmo tamanho. Não altera a lista que recebe.
       """
       novos = []
       for valor in pontos:
           novos.append(valor + bonus)
       return novos
   ```

2. Na parte principal, substitui estas duas linhas:

   ```python
   dar_bonus(ronda, BONUS)
   print(f"Com o bónus de {BONUS}: {ronda}")
   ```

   por estas duas:

   ```python
   pontos_com_bonus = com_bonus(ronda, BONUS)
   print(f"Com o bónus de {BONUS}: {pontos_com_bonus}")
   ```

   A lista nova fica com um nome próprio, e a `ronda` continua a ser o registo.

3. Guarda e corre. O que deves ver:

   ```text
   Pontos da ronda: [900, 1250, 400, 2000, 1000, 1550]
   Total da ronda: 7100
   Com o bónus de 100: [1000, 1350, 500, 2100, 1100, 1650]
   Pontos da ronda, sem mudanças: [900, 1250, 400, 2000, 1000, 1550]
   ```

   A última linha diz agora a verdade: a lista da ronda ficou como estava.

4. A `dar_bonus` já não é chamada em lado nenhum. Apaga-a, com a documentação e as duas linhas em branco que estavam por baixo dela. Guarda e corre, e confirma que o ecrã fica igual ao do passo 3.

### Paragem 5

O programa dá o bónus sem mudar o registo da ronda. O ficheiro `torneio.py` completo, como deve estar agora:

```python
# torneio.py: os pontos do torneio do clube de videojogos, com o bónus e os finalistas.
BONUS = 100


def total_de_pontos(pontos):
    """Devolve a soma dos pontos de todos os jogadores.

    Recebe a lista dos pontos, ints. Devolve o total, um int, ou 0 com a
    lista vazia. Não altera a lista que recebe.
    """
    total = 0
    for valor in pontos:
        total = total + valor
    return total


def com_bonus(pontos, bonus):
    """Devolve os pontos com o bónus somado a cada jogador.

    Recebe a lista dos pontos, ints, e o bónus, um int. Devolve uma lista
    nova, do mesmo tamanho. Não altera a lista que recebe.
    """
    novos = []
    for valor in pontos:
        novos.append(valor + bonus)
    return novos


# A parte principal: os pontos de cada jogador, pela ordem de inscrição.
ronda = [900, 1250, 400, 2000, 1000, 1550]
print("Pontos da ronda:", ronda)
print("Total da ronda:", total_de_pontos(ronda))
pontos_com_bonus = com_bonus(ronda, BONUS)
print(f"Com o bónus de {BONUS}: {pontos_com_bonus}")
print("Pontos da ronda, sem mudanças:", ronda)
```

As duas funções recebem a lista e não lhe mexem. A parte principal guarda o que elas devolvem e escreve os resultados.

Pensa antes de continuares: se escrevesses `ronda = dar_bonus(ronda, BONUS)` com a função antiga, o que mostraria a linha seguinte com `ronda`? A resposta: `None`. A função mudava a lista, mas devolvia `None`, e a atribuição fazia o nome `ronda` guardar esse `None`.

## Fase 6: O `assert` confirma um teste sem escrever nada

Juntas os testes das duas funções, com o `assert`. Quando passam, não escrevem nada. Rever: [O `assert` confirma um teste sem escrever nada](../09-funcoes-e-mutabilidade.md#o-assert-confirma-um-teste-sem-escrever-nada).

1. Os testes ficam entre as funções e a parte principal. Põe o cursor no fim da linha em branco que está logo acima do comentário `# A parte principal` e carrega em Enter. Na linha nova, escreve:

   ```python
   # Testes das funções: não escrevem nada quando passam.
   assert total_de_pontos([]) == 0
   assert total_de_pontos([500]) == 500
   assert total_de_pontos([900, 1250, 400]) == 2550
   assert com_bonus([], 100) == []
   assert com_bonus([500], 100) == [600]
   assert com_bonus([900, 400], 100) == [1000, 500]
   # A lista dada à função tem de ficar como estava.
   lista_de_teste = [900, 400]
   com_bonus(lista_de_teste, 100)
   assert lista_de_teste == [900, 400]
   ```

   No fim, carrega em Enter mais duas vezes. Entre os testes e a parte principal ficam duas linhas em branco, como entre as funções.

2. Guarda e corre. O que deves ver: o mesmo ecrã da paragem 5, sem mais nenhuma linha. Os sete testes passaram.

3. Provoca um erro: no teste `assert com_bonus([500], 100) == [600]`, troca o `[600]` por `[601]`. Guarda e corre. O que deves ver:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\fp-python\torneio.py", line 34, in <module>
       assert com_bonus([500], 100) == [601]
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   AssertionError
   ```

   O programa parou no teste que falhou, antes da parte principal. Desta vez, a função está certa, e o esperado é que estava mal calculado.

4. Volta a pôr o `[600]`. Guarda e corre, e confirma que o ecrã volta a ser o da paragem 5.

### Paragem 6

As duas funções têm testes com `assert`, ligados, e o programa corre como antes.

Pensa antes de continuares: se a `com_bonus` mudasse a lista que recebe, como a `dar_bonus`, que teste falhava? A resposta: o último, `assert lista_de_teste == [900, 400]`. Os outros podiam passar, porque comparam só o que a função devolve.

## Fase 7: Não se muda uma lista enquanto se percorre

Acrescentas a função que escolhe os apurados, primeiro com um erro que os pontos da ronda não mostram. Os testes vão encontrá-lo. Rever: [Não se muda uma lista enquanto se percorre](../09-funcoes-e-mutabilidade.md#não-se-muda-uma-lista-enquanto-se-percorre).

1. A seguir à linha `BONUS = 100`, acrescenta a constante do mínimo para passar à final:

   ```python
   MINIMO = 1100
   ```

2. A seguir à função `com_bonus`, antes do comentário `# Testes das funções`, acrescenta esta função, com duas linhas em branco antes e depois dela. Esta versão tem um erro, de propósito:

   ```python
   def apurados(pontos, minimo):
       """Escolhe as pontuações que chegam ao mínimo.

       Recebe a lista dos pontos, ints, e o mínimo, um int. Devolve uma lista
       nova, só com as pontuações iguais ou maiores do que o mínimo, pela
       mesma ordem. Não altera a lista que recebe.
       """
       # Esta versão tem um erro, de propósito: muda uma lista enquanto a percorre.
       escolhidos = pontos.copy()
       for valor in escolhidos:
           if valor < minimo:
               escolhidos.remove(valor)
       return escolhidos
   ```

3. Na parte principal, a seguir à linha do `print` com o bónus, acrescenta:

   ```python
   print(f"Apurados para a final, com {MINIMO} ou mais: {apurados(pontos_com_bonus, MINIMO)}")
   ```

4. Guarda e corre. O que deves ver, a seguir à linha do bónus:

   ```text
   Apurados para a final, com 1100 ou mais: [1350, 2100, 1100, 1650]
   ```

   O resultado está certo. Com estes pontos com o bónus, o erro não se vê.

5. Junta os testes da função. Por baixo do último teste, acrescenta:

   ```python
   assert apurados([], 1100) == []
   assert apurados([1100], 1100) == [1100]
   assert apurados([500, 400, 1200], 1100) == [1200]
   ```

6. Guarda e corre. Desta vez, o programa para nos testes, e as últimas linhas da mensagem são estas:

   ```text
       assert apurados([500, 400, 1200], 1100) == [1200]
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   AssertionError
   ```

   Com duas pontuações seguidas abaixo do mínimo, a função devolve `[400, 1200]`. O `remove` tirou o 500, o 400 passou para a posição que o `for` já tinha visitado, e ficou na lista.

7. Corrige a causa: em vez de tirar o que não chega, junta numa lista nova o que chega. Na função `apurados`, substitui o comentário e as cinco linhas do corpo, do `escolhidos = pontos.copy()` ao `return`, por estas:

   ```python
       escolhidos = []
       for valor in pontos:
           if valor >= minimo:
               escolhidos.append(valor)
       return escolhidos
   ```

8. Guarda e corre. Nenhum teste falha, e o que deves ver é este ecrã:

   ```text
   Pontos da ronda: [900, 1250, 400, 2000, 1000, 1550]
   Total da ronda: 7100
   Com o bónus de 100: [1000, 1350, 500, 2100, 1100, 1650]
   Apurados para a final, com 1100 ou mais: [1350, 2100, 1100, 1650]
   Pontos da ronda, sem mudanças: [900, 1250, 400, 2000, 1000, 1550]
   ```

### Paragem 7

A função `apurados` escolhe as pontuações sem mudar nenhuma lista enquanto a percorre, e os três testes passam. Confere o teu `torneio.py` com o ficheiro completo, como fica no fim desta fase:

```python
# torneio.py: os pontos do torneio do clube de videojogos, com o bónus e os finalistas.
BONUS = 100
MINIMO = 1100


def total_de_pontos(pontos):
    """Devolve a soma dos pontos de todos os jogadores.

    Recebe a lista dos pontos, ints. Devolve o total, um int, ou 0 com a
    lista vazia. Não altera a lista que recebe.
    """
    total = 0
    for valor in pontos:
        total = total + valor
    return total


def com_bonus(pontos, bonus):
    """Devolve os pontos com o bónus somado a cada jogador.

    Recebe a lista dos pontos, ints, e o bónus, um int. Devolve uma lista
    nova, do mesmo tamanho. Não altera a lista que recebe.
    """
    novos = []
    for valor in pontos:
        novos.append(valor + bonus)
    return novos


def apurados(pontos, minimo):
    """Escolhe as pontuações que chegam ao mínimo.

    Recebe a lista dos pontos, ints, e o mínimo, um int. Devolve uma lista
    nova, só com as pontuações iguais ou maiores do que o mínimo, pela
    mesma ordem. Não altera a lista que recebe.
    """
    escolhidos = []
    for valor in pontos:
        if valor >= minimo:
            escolhidos.append(valor)
    return escolhidos


# Testes das funções: não escrevem nada quando passam.
assert total_de_pontos([]) == 0
assert total_de_pontos([500]) == 500
assert total_de_pontos([900, 1250, 400]) == 2550
assert com_bonus([], 100) == []
assert com_bonus([500], 100) == [600]
assert com_bonus([900, 400], 100) == [1000, 500]
# A lista dada à função tem de ficar como estava.
lista_de_teste = [900, 400]
com_bonus(lista_de_teste, 100)
assert lista_de_teste == [900, 400]
assert apurados([], 1100) == []
assert apurados([1100], 1100) == [1100]
assert apurados([500, 400, 1200], 1100) == [1200]


# A parte principal: os pontos de cada jogador, pela ordem de inscrição.
ronda = [900, 1250, 400, 2000, 1000, 1550]
print("Pontos da ronda:", ronda)
print("Total da ronda:", total_de_pontos(ronda))
pontos_com_bonus = com_bonus(ronda, BONUS)
print(f"Com o bónus de {BONUS}: {pontos_com_bonus}")
print(f"Apurados para a final, com {MINIMO} ou mais: {apurados(pontos_com_bonus, MINIMO)}")
print("Pontos da ronda, sem mudanças:", ronda)
```

As três funções estão por cima dos testes, e os testes por cima da parte principal. A `apurados` recebe a lista com o bónus e devolve outra lista, mais curta.

Pensa antes de continuares: com a versão errada da fase 7, o que devolvia `apurados([500, 400, 300, 1200], 1100)`? A resposta: `[400, 1200]`. O 500 sai, o 400 passa para a posição 0, que já foi visitada, e fica. O 300 sai, e o 1200 passa para a posição 1, que também já foi visitada.

## Fase 8: Uma lista em compreensão transforma cada elemento

Reescreves a `com_bonus` com uma lista em compreensão. Os testes confirmam que a versão nova faz o mesmo. Rever: [Uma lista em compreensão transforma cada elemento](../09-funcoes-e-mutabilidade.md#uma-lista-em-compreensão-transforma-cada-elemento).

1. Na função `com_bonus`, substitui as quatro linhas do corpo, do `novos = []` ao `return novos`, por esta, com quatro espaços antes do `return`:

   ```python
       return [valor + bonus for valor in pontos]
   ```

2. Guarda e corre. O que deves ver: o mesmo ecrã da fase anterior. Os testes da `com_bonus` passam com a versão nova, e o programa mostra o mesmo.

### Paragem 8

A `com_bonus` tem o corpo numa só linha, e os testes continuam a passar.

Pensa antes de continuares: a lista em compreensão muda a lista `pontos` que a função recebe? A resposta: não. Faz uma lista nova, e o teste `assert lista_de_teste == [900, 400]` confirma-o.

## Fase 9: O `if` da lista em compreensão escolhe os elementos

Reescreves a `apurados` com uma lista em compreensão com `if`. É o ciclo da fase 7, numa linha. Rever: [O `if` da lista em compreensão escolhe os elementos](../09-funcoes-e-mutabilidade.md#o-if-da-lista-em-compreensão-escolhe-os-elementos).

1. Provoca um erro de propósito, com o `if` no sítio errado. Na função `apurados`, substitui as cinco linhas do corpo, do `escolhidos = []` ao `return escolhidos`, por esta, com quatro espaços antes do `return`:

   ```python
       return [valor if valor >= minimo for valor in pontos]
   ```

2. Guarda e corre. O que deves ver no fim da mensagem:

   ```text
   SyntaxError: expected 'else' after 'if' expression
   ```

   O programa nem começou. Escrito antes do `for`, o `if` é lido como outra construção, que precisa de um `else`.

3. Põe o `if` no fim, onde escolhe os elementos, e mantém os quatro espaços:

   ```python
       return [valor for valor in pontos if valor >= minimo]
   ```

4. Guarda e corre. O que deves ver: o mesmo ecrã da fase anterior, sem nenhum teste a falhar.

### Paragem 9

As duas funções que fazem listas novas têm agora uma linha cada, e nenhum teste falha.

Pensa antes de continuares: o `>=` da `apurados` está certo, e que teste o confirma? A resposta: o `assert apurados([1100], 1100) == [1100]`. Com `>`, o 1100 ficava de fora, a função devolvia `[]`, e esse teste falhava.

## Fase 10: Partir um problema em funções que se encadeiam

Juntas as duas funções numa terceira, que escolhe os finalistas a partir dos pontos da ronda. O que a `com_bonus` devolve é o argumento da `apurados`. Rever: [Partir um problema em funções que se encadeiam](../09-funcoes-e-mutabilidade.md#partir-um-problema-em-funções-que-se-encadeiam).

1. A seguir à função `apurados`, antes do comentário `# Testes das funções`, acrescenta esta função, com duas linhas em branco antes e depois dela:

   ```python
   def finalistas(pontos, bonus, minimo):
       """Escolhe os finalistas do torneio, depois do bónus.

       Recebe a lista dos pontos da ronda, ints, o bónus e o mínimo para
       passar à final, dois ints. Devolve uma lista nova, com as pontuações,
       já com o bónus, que chegam ao mínimo. Não altera a lista que recebe.
       """
       return apurados(com_bonus(pontos, bonus), minimo)
   ```

2. Por baixo do último teste, acrescenta os testes da função nova. No segundo, com o bónus, o 1000 chega ao mínimo e o 999 fica um abaixo:

   ```python
   assert finalistas([], 100, 1100) == []
   assert finalistas([1000, 999], 100, 1100) == [1100]
   lista_de_teste = [1000, 999]
   finalistas(lista_de_teste, 100, 1100)
   assert lista_de_teste == [1000, 999]
   ```

3. Assim, a regra da final, primeiro o bónus e depois o mínimo, tem nome e testes próprios, e a parte principal só a chama. Na parte principal, substitui a linha do `print` dos apurados por estas três:

   ```python
   finalistas_da_ronda = finalistas(ronda, BONUS, MINIMO)
   print(f"Finalistas, com {MINIMO} ou mais: {finalistas_da_ronda}")
   print("Quantos passam à final:", len(finalistas_da_ronda))
   ```

4. Guarda e corre. O que deves ver é o ecrã de [O que vais construir](#o-que-vais-construir):

   ```text
   Pontos da ronda: [900, 1250, 400, 2000, 1000, 1550]
   Total da ronda: 7100
   Com o bónus de 100: [1000, 1350, 500, 2100, 1100, 1650]
   Finalistas, com 1100 ou mais: [1350, 2100, 1100, 1650]
   Quantos passam à final: 4
   Pontos da ronda, sem mudanças: [900, 1250, 400, 2000, 1000, 1550]
   ```

### Paragem 10

O programa está completo. O ficheiro `torneio.py`, como deve estar agora:

```python
# torneio.py: os pontos do torneio do clube de videojogos, com o bónus e os finalistas.
BONUS = 100
MINIMO = 1100


def total_de_pontos(pontos):
    """Devolve a soma dos pontos de todos os jogadores.

    Recebe a lista dos pontos, ints. Devolve o total, um int, ou 0 com a
    lista vazia. Não altera a lista que recebe.
    """
    total = 0
    for valor in pontos:
        total = total + valor
    return total


def com_bonus(pontos, bonus):
    """Devolve os pontos com o bónus somado a cada jogador.

    Recebe a lista dos pontos, ints, e o bónus, um int. Devolve uma lista
    nova, do mesmo tamanho. Não altera a lista que recebe.
    """
    return [valor + bonus for valor in pontos]


def apurados(pontos, minimo):
    """Escolhe as pontuações que chegam ao mínimo.

    Recebe a lista dos pontos, ints, e o mínimo, um int. Devolve uma lista
    nova, só com as pontuações iguais ou maiores do que o mínimo, pela
    mesma ordem. Não altera a lista que recebe.
    """
    return [valor for valor in pontos if valor >= minimo]


def finalistas(pontos, bonus, minimo):
    """Escolhe os finalistas do torneio, depois do bónus.

    Recebe a lista dos pontos da ronda, ints, o bónus e o mínimo para
    passar à final, dois ints. Devolve uma lista nova, com as pontuações,
    já com o bónus, que chegam ao mínimo. Não altera a lista que recebe.
    """
    return apurados(com_bonus(pontos, bonus), minimo)


# Testes das funções: não escrevem nada quando passam.
assert total_de_pontos([]) == 0
assert total_de_pontos([500]) == 500
assert total_de_pontos([900, 1250, 400]) == 2550
assert com_bonus([], 100) == []
assert com_bonus([500], 100) == [600]
assert com_bonus([900, 400], 100) == [1000, 500]
# A lista dada à função tem de ficar como estava.
lista_de_teste = [900, 400]
com_bonus(lista_de_teste, 100)
assert lista_de_teste == [900, 400]
assert apurados([], 1100) == []
assert apurados([1100], 1100) == [1100]
assert apurados([500, 400, 1200], 1100) == [1200]
assert finalistas([], 100, 1100) == []
assert finalistas([1000, 999], 100, 1100) == [1100]
lista_de_teste = [1000, 999]
finalistas(lista_de_teste, 100, 1100)
assert lista_de_teste == [1000, 999]


# A parte principal: os pontos de cada jogador, pela ordem de inscrição.
ronda = [900, 1250, 400, 2000, 1000, 1550]
print("Pontos da ronda:", ronda)
print("Total da ronda:", total_de_pontos(ronda))
pontos_com_bonus = com_bonus(ronda, BONUS)
print(f"Com o bónus de {BONUS}: {pontos_com_bonus}")
finalistas_da_ronda = finalistas(ronda, BONUS, MINIMO)
print(f"Finalistas, com {MINIMO} ou mais: {finalistas_da_ronda}")
print("Quantos passam à final:", len(finalistas_da_ronda))
print("Pontos da ronda, sem mudanças:", ronda)
```

As quatro funções recebem listas e devolvem resultados novos, e a `finalistas` é feita das outras duas. Os contratos encaixam: a `com_bonus` devolve uma lista de pontos, que é o que a `apurados` pede. Os testes confirmam cada função sozinha antes de a parte principal correr.

Pensa antes de continuares: se o mínimo passasse a 1000, quantos jogadores iam à final? Calcula de cabeça e experimenta, mudando a constante `MINIMO`. A resposta: 5. Com o bónus, só o 500 fica abaixo de 1000. Volta a pôr o 1100.

## Se alguma coisa falhar

1. Guardaste o ficheiro? O Python corre o que está no disco, e não o que vês no ecrã.
2. Estás na pasta certa? No terminal, o texto antes do cursor tem de ter `fp-python` no fim, antes do `>` ou do `%`.
3. Estás na consola do Python sem quereres? Se a linha começa por `>>>`, escreve `exit()` e carrega em Enter.
4. Desfizeste o que mudaste para experimentar, como o `[601]` da fase 6 ou o `MINIMO = 1000` da paragem 10?

### `UnboundLocalError: cannot access local variable 'total'`

A função lê o `total` antes de lhe dar valor, e dentro dela o `total` é local. Confirma que o `total = 0` está dentro da função, com quatro espaços, antes do `for`.

### `AssertionError`, com a linha de um teste

A função não devolveu o que o teste espera. Refaz a conta à mão. Se o esperado estiver certo, o erro está na função. Numa linha logo acima desse teste, escreve um `print` com a chamada e os valores do teste, e vê o que a função devolve.

### A partir da fase 5, a última linha mostra os pontos com o bónus

Uma função mudou a lista da ronda. Confirma que a parte principal chama a `com_bonus`, e não a `dar_bonus`. Confirma também que nenhuma função usa `pontos.append`, `pontos.remove` ou `pontos[i] = ...` na lista que recebe.

### `NameError: name '...' is not defined`

Com o nome `MINIMO`, falta a constante `MINIMO = 1100` no início do ficheiro, a seguir ao `BONUS = 100`, ou está escrita de outra maneira. Com o nome de uma função, como `apurados`, o `def` dela ficou por baixo dos testes: as funções escrevem-se antes do comentário `# Testes das funções`.

### `SyntaxError: expected 'else' after 'if' expression`

Numa lista em compreensão, o `if` está antes do `for`. Para escolher elementos, o `if` vai no fim.

### `IndentationError: unexpected indent` ou `SyntaxError: 'return' outside function`

Ao substituir o corpo de uma função, a linha nova ficou com espaços a mais, ou sem os quatro espaços do corpo. O `return` da lista em compreensão fica alinhado com a documentação da função, quatro espaços para dentro.

## Desafios

Faz cada desafio num ficheiro novo, como `torneio_desafio_1.py`, com o código do programa copiado para lá. Cada função nova leva documentação, com o contrato, e testes com `assert`.

1. Os jogadores passam a ter nome. A lista da ronda fica `[("Rui", 900), ("Ana", 1250), ("Bia", 400), ("Leo", 2000), ("Eva", 1000), ("Tó", 1550)]`. Muda as funções para trabalharem com estes tuplos. A parte principal escreve o total da ronda e os finalistas, um por linha, como `Ana: 1350`. Pista: numa lista em compreensão, o `for` também desempacota cada tuplo.
2. Escreve a função `eliminar_abaixo(pontos, minimo)`, que altera de propósito a lista que recebe: tira dela as pontuações abaixo do mínimo e não devolve nada. Não podes fazer uma lista nova. Os testes chamam a função e confirmam, com o `assert`, como ficou a lista. Pista: pensa no que acontece aos índices dos elementos seguintes quando tiras um.
3. Escreve a função `media_dos_finalistas(pontos, bonus, minimo)`, que devolve a média das pontuações dos finalistas, já com o bónus. Pensa no que acontece quando ninguém passa à final, e escreve-o no contrato. A parte principal escreve a média, ou uma frase a dizer que não há finalistas. Com os pontos da ronda, a média é 1550.0. Pista: a função pode usar a `finalistas`.

## Antes de terminares

- [ ] O `torneio.py` mostra o ecrã completo de "O que vais construir".
- [ ] As quatro funções têm documentação, e cada uma diz que não altera a lista que recebe.
- [ ] Os testes com `assert` estão ligados, e o programa corre sem nenhum `AssertionError`.
- [ ] A última linha do ecrã mostra os pontos da ronda como estavam no início.

![Rodapé](../../imagens/rodape.png)
