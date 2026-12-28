![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Tuplos, dicionários e conjuntos

## O que vais construir

Vais construir o programa da tua biblioteca de jogos. O `biblioteca_lista.py` procura um jogo pelo título, numa lista. O `biblioteca.py` faz a mesma procura num dicionário e mostra as horas que jogaste. Junta também os jogos de um género e conta quantos tens de cada género.

No fim, o ecrã do `biblioteca.py` fica assim, com o que a pessoa escreveu a seguir a cada pergunta:

```text
A tua biblioteca:
Super Mario Bros. Wonder (2023): 25 h
Celeste (2018): 12 h
Forza Horizon 5 (2021): 40 h
Rocket League (2015): 95 h
EA Sports FC 25 (2024): 60 h
Tetris (1984): 8 h
Minecraft (2011): 210 h
Total: 450 h

Que jogo procuras? celeste
Celeste, plataformas, 2018

Que género te apetece? puzzle
Jogos de puzzle: 1
- Tetris

7 jogos, 5 géneros diferentes
['aventura', 'corridas', 'desporto', 'plataformas', 'puzzle']

aventura: 1
corridas: 1
desporto: 2
plataformas: 2
puzzle: 1
```

1. [Fase 1: Um tuplo guarda valores que andam juntos](#fase-1-um-tuplo-guarda-valores-que-andam-juntos)
2. [Fase 2: Um dicionário procura por chave](#fase-2-um-dicionário-procura-por-chave)
3. [Fase 3: Percorrer um dicionário com `items` e `values`](#fase-3-percorrer-um-dicionário-com-items-e-values)
4. [Fase 4: A coleção vazia é sempre um caso de teste](#fase-4-a-coleção-vazia-é-sempre-um-caso-de-teste)
5. [Fase 5: Um conjunto guarda valores sem repetidos](#fase-5-um-conjunto-guarda-valores-sem-repetidos)
6. [Fase 6: Contar com um dicionário](#fase-6-contar-com-um-dicionário)

## O que precisas

- A pasta `fp-python`, aberta no VS Code, e o terminal a trabalhar nela.
- O comando que corre o Python no teu computador, `python`, `py` ou `python3`. Onde o texto diz `python`, usa o teu.

## Fase 1: Um tuplo guarda valores que andam juntos

Guardas a biblioteca numa lista de tuplos e procuras um jogo pelo título. Os três dados de cada jogo ficam juntos. Rever: [Um tuplo guarda valores que andam juntos](../08-tuplos-dicionarios-e-conjuntos.md#um-tuplo-guarda-valores-que-andam-juntos).

1. Na consola do Python, escreve estas linhas e confirma os resultados:

   ```text
   >>> jogo = ("Celeste", "plataformas", 2018)
   >>> jogo[0]
   'Celeste'
   >>> titulo, genero, ano = jogo
   >>> genero
   'plataformas'
   ```

2. Provoca um erro: escreve `jogo[2] = 2019`. O que deves ver no fim da mensagem: `TypeError: 'tuple' object does not support item assignment`. Sai da consola com `exit()`.

3. Cria o ficheiro `biblioteca_lista.py`, com um tuplo por jogo:

   ```python
   # biblioteca_lista.py: a tua biblioteca de jogos, numa lista de tuplos.
   jogos = [
       ("Super Mario Bros. Wonder", "plataformas", 2023),
       ("Celeste", "plataformas", 2018),
       ("Forza Horizon 5", "corridas", 2021),
       ("Rocket League", "desporto", 2015),
       ("EA Sports FC 25", "desporto", 2024),
       ("Tetris", "puzzle", 1984),
       ("Minecraft", "aventura", 2011)
   ]
   print("Jogos:", len(jogos))
   ```

   Corre-o:

   ```bash
   python biblioteca_lista.py
   ```

   O que deves ver: `Jogos: 7`. O `len` conta os tuplos, e não os valores que estão lá dentro. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

4. Acrescenta a procura no fim do ficheiro, depois de uma linha em branco:

   ```python
   procura = input("Que jogo procuras? ").strip().lower()
   encontrado = False
   # Em cada volta, o tuplo do jogo desempacota-se nas três variáveis.
   for titulo, genero, ano in jogos:
       # O título só passa a minúsculas para a comparação.
       if titulo.lower() == procura:
           print(f"{titulo}, {genero}, {ano}")
           encontrado = True
           # Depois de encontrar o jogo, o resto da lista já não interessa.
           break
   if not encontrado:
       print(f"Não tens {procura} na biblioteca.")
   ```

5. Corre três vezes, com `celeste`, ` Rocket LEAGUE`, com um espaço antes, e `fortnite`. O que deves ver depois de cada pergunta: `Celeste, plataformas, 2018`, `Rocket League, desporto, 2015` e `Não tens fortnite na biblioteca.`.

6. Provoca um erro: na linha do `for`, apaga o `, ano`. Corre com `celeste`. O que deves ver:

   ```text
   Jogos: 7
   Que jogo procuras? celeste
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\fp-python\biblioteca_lista.py", line 16, in <module>
       for titulo, genero in jogos:
           ^^^^^^^^^^^^^^
   ValueError: too many values to unpack (expected 2, got 3)
   ```

   Cada tuplo tem três valores, e só havia duas variáveis. Volta a pôr o `, ano`.

### Paragem 1

O `biblioteca_lista.py` diz quantos jogos tens e procura um pelo título, percorrendo a lista.

## Fase 2: Um dicionário procura por chave

Guardas a mesma biblioteca num dicionário, com o título em minúsculas como chave. A procura deixa de precisar de um ciclo. Rever: [Um dicionário procura por chave](../08-tuplos-dicionarios-e-conjuntos.md#um-dicionário-procura-por-chave).

1. Cria o ficheiro `biblioteca.py`:

   ```python
   # biblioteca.py: a tua biblioteca de jogos, num dicionário.
   # As chaves são os títulos em minúsculas, para baterem certo com o que se escreve.
   biblioteca = {
       "super mario bros. wonder": ("Super Mario Bros. Wonder", "plataformas", 2023),
       "celeste": ("Celeste", "plataformas", 2018),
       "forza horizon 5": ("Forza Horizon 5", "corridas", 2021),
       "rocket league": ("Rocket League", "desporto", 2015),
       "ea sports fc 25": ("EA Sports FC 25", "desporto", 2024),
       "tetris": ("Tetris", "puzzle", 1984),
       "minecraft": ("Minecraft", "aventura", 2011)
   }

   print(biblioteca["celeste"])
   ```

   Corre-o. O que deves ver: `('Celeste', 'plataformas', 2018)`. A chave dá o tuplo inteiro.

2. Substitui a última linha, o `print`, pela procura:

   ```python
   procura = input("Que jogo procuras? ").strip().lower()
   if procura in biblioteca:
       titulo, genero, ano = biblioteca[procura]
       print(f"{titulo}, {genero}, {ano}")
   else:
       print(f"Não tens {procura} na biblioteca.")
   ```

3. Corre três vezes, com `celeste`, ` Rocket LEAGUE`, com o espaço antes, e `fortnite`. O que deves ver: as mesmas três respostas da fase 1.

4. Provoca um erro: substitui as cinco linhas do `if` e do `else` por estas duas, encostadas à margem:

   ```python
   titulo, genero, ano = biblioteca[procura]
   print(f"{titulo}, {genero}, {ano}")
   ```

   Corre com `fortnite`. O que deves ver:

   ```text
   Que jogo procuras? fortnite
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\fp-python\biblioteca.py", line 14, in <module>
       titulo, genero, ano = biblioteca[procura]
                             ~~~~~~~~~~^^^^^^^^^
   KeyError: 'fortnite'
   ```

   Volta a pôr as cinco linhas do `if` e do `else`, e corre outra vez com `fortnite`.

5. Compara os dois ficheiros e conta as linhas da procura, a partir da linha do `input`. O que deves ver: contando os comentários, são doze linhas na lista, com ciclo, bandeira e `break`, e seis no dicionário, sem ciclo. Para dizer que não tens o Fortnite, a lista passa pelos 7 jogos. O dicionário não passa por nenhum.

### Paragem 2

O `biblioteca.py` procura um jogo pela chave, sem ciclo, e não para com um jogo que não tens.

## Fase 3: Percorrer um dicionário com `items` e `values`

O programa passa a mostrar a biblioteca inteira, com as horas de cada jogo e o total. O método `items` dá a chave e o valor em cada volta, e o `values` dá só os valores. Rever: [Percorrer um dicionário com `items` e `values`](../08-tuplos-dicionarios-e-conjuntos.md#percorrer-um-dicionário-com-items-e-values).

1. As horas mudam sempre que jogas, e um tuplo não muda. Por isso, ficam noutro dicionário, com as mesmas chaves. Entre a `biblioteca` e a pergunta, acrescenta:

   ```python
   # As horas que jogaste cada jogo.
   horas = {
       "super mario bros. wonder": 25,
       "celeste": 12,
       "forza horizon 5": 40,
       "rocket league": 95,
       "ea sports fc 25": 60,
       "tetris": 8,
       "minecraft": 210
   }
   ```

2. Por baixo das horas, e ainda antes da pergunta, acrescenta o ciclo que mostra os jogos:

   ```python
   print("A tua biblioteca:")
   for chave, jogo in biblioteca.items():
       titulo, genero, ano = jogo
       # A mesma chave serve nos dois dicionários.
       print(f"{titulo} ({ano}): {horas[chave]} h")
   print("Total:", sum(horas.values()), "h")
   print()
   ```

   Só com `for chave in biblioteca:`, sem o `items`, cada volta dava a chave, e ainda faltava ir buscar o tuplo.

3. Corre com `celeste`. O que deves ver:

   ```text
   A tua biblioteca:
   Super Mario Bros. Wonder (2023): 25 h
   Celeste (2018): 12 h
   Forza Horizon 5 (2021): 40 h
   Rocket League (2015): 95 h
   EA Sports FC 25 (2024): 60 h
   Tetris (1984): 8 h
   Minecraft (2011): 210 h
   Total: 450 h

   Que jogo procuras? celeste
   Celeste, plataformas, 2018
   ```

### Paragem 3

O `biblioteca.py` mostra todos os jogos, com as horas e o total, e procura um pelo título.

## Fase 4: A coleção vazia é sempre um caso de teste

O programa pergunta um género e junta os títulos numa lista, que pode ficar vazia. Rever: [A coleção vazia é sempre um caso de teste](../08-tuplos-dicionarios-e-conjuntos.md#a-coleção-vazia-é-sempre-um-caso-de-teste).

1. Um dicionário só procura pela chave, e o género não é a chave. Por isso, esta procura volta a precisar de um ciclo. No fim do ficheiro, encostado à margem, acrescenta:

   ```python
   print()

   genero_pedido = input("Que género te apetece? ").strip().lower()
   titulos = []
   for jogo in biblioteca.values():
       titulo, genero, ano = jogo
       if genero == genero_pedido:
           titulos.append(titulo)
   # Com a lista vazia, o ciclo de baixo não escrevia nenhum título.
   if len(titulos) == 0:
       print(f"Não tens jogos do género {genero_pedido}.")
   else:
       print(f"Jogos de {genero_pedido}: {len(titulos)}")
       for titulo in titulos:
           print("-", titulo)
   ```

2. Corre três vezes, com `celeste` e os géneros `puzzle`, ` Desporto`, com um espaço antes, e `luta`. O que deves ver no fim do ecrã, em cada vez:

   ```text
   Que género te apetece? puzzle
   Jogos de puzzle: 1
   - Tetris
   ```

   ```text
   Que género te apetece?  Desporto
   Jogos de desporto: 2
   - Rocket League
   - EA Sports FC 25
   ```

   ```text
   Que género te apetece? luta
   Não tens jogos do género luta.
   ```

3. Provoca um erro: apaga a linha `titulos = []`. Corre com `celeste` e `puzzle`. O que deves ver no fim da mensagem: `NameError: name 'titulos' is not defined. Did you mean: 'titulo'?`. A sugestão engana-se, porque a causa é a linha que falta. Volta a pôr a linha.

### Paragem 4

O `biblioteca.py` junta os jogos do género pedido e trata o caso de não haver nenhum.

## Fase 5: Um conjunto guarda valores sem repetidos

Os géneros repetem-se na biblioteca, e queres ver cada um uma só vez. Um conjunto fica só com um de cada. Rever: [Um conjunto guarda valores sem repetidos](../08-tuplos-dicionarios-e-conjuntos.md#um-conjunto-guarda-valores-sem-repetidos).

1. No fim do ficheiro, também encostado à margem, acrescenta:

   ```python
   print()

   generos = set()
   for jogo in biblioteca.values():
       # O conjunto ignora um género que já lá esteja: cada um fica uma só vez.
       generos.add(jogo[1])
   print(f"{len(biblioteca)} jogos, {len(generos)} géneros diferentes")
   print(generos)
   ```

2. Corre duas vezes, com `celeste` e `puzzle`. O que deves ver no fim, das duas vezes: `7 jogos, 5 géneros diferentes`. Por baixo, aparecem os cinco géneros, entre chavetas, provavelmente por ordem diferente.

3. Substitui a última linha, `print(generos)`, por esta:

   ```python
   print(sorted(generos))
   ```

   Corre duas vezes. O que deves ver: as duas vezes, `['aventura', 'corridas', 'desporto', 'plataformas', 'puzzle']`. O conjunto só diz que géneros há. Quantos jogos tens de cada um, já não sabe.

4. Provoca um erro: muda `generos = set()` para `generos = {}` e corre. O que deves ver no fim da mensagem: `AttributeError: 'dict' object has no attribute 'add'`. Volta a pôr `generos = set()`.

### Paragem 5

O `biblioteca.py` mostra os géneros que tens, cada um uma vez e por ordem.

## Fase 6: Contar com um dicionário

Agora os repetidos contam: os dois jogos de plataformas têm de dar 2. Cada género é uma chave, e o valor é o seu contador. Rever: [Contar com um dicionário](../08-tuplos-dicionarios-e-conjuntos.md#contar-com-um-dicionário).

1. Outra vez no fim do ficheiro, encostado à margem, acrescenta:

   ```python
   print()

   jogos_por_genero = {}
   for jogo in biblioteca.values():
       genero = jogo[1]
       if genero in jogos_por_genero:
           jogos_por_genero[genero] = jogos_por_genero[genero] + 1
       else:
           # Primeiro jogo deste género: o contador nasce a 1.
           jogos_por_genero[genero] = 1
   for genero in sorted(jogos_por_genero):
       print(f"{genero}: {jogos_por_genero[genero]}")
   ```

2. Conta à mão quantos jogos há de cada género. Corre com `celeste` e `puzzle`. O que deves ver: o ecrã de "O que vais construir".

### Paragem 6

O `biblioteca.py` está completo. O ficheiro inteiro, como deve estar no fim:

```python
# biblioteca.py: a tua biblioteca de jogos, num dicionário.
# As chaves são os títulos em minúsculas, para baterem certo com o que se escreve.
biblioteca = {
    "super mario bros. wonder": ("Super Mario Bros. Wonder", "plataformas", 2023),
    "celeste": ("Celeste", "plataformas", 2018),
    "forza horizon 5": ("Forza Horizon 5", "corridas", 2021),
    "rocket league": ("Rocket League", "desporto", 2015),
    "ea sports fc 25": ("EA Sports FC 25", "desporto", 2024),
    "tetris": ("Tetris", "puzzle", 1984),
    "minecraft": ("Minecraft", "aventura", 2011)
}

# As horas que jogaste cada jogo.
horas = {
    "super mario bros. wonder": 25,
    "celeste": 12,
    "forza horizon 5": 40,
    "rocket league": 95,
    "ea sports fc 25": 60,
    "tetris": 8,
    "minecraft": 210
}

print("A tua biblioteca:")
for chave, jogo in biblioteca.items():
    titulo, genero, ano = jogo
    # A mesma chave serve nos dois dicionários.
    print(f"{titulo} ({ano}): {horas[chave]} h")
print("Total:", sum(horas.values()), "h")
print()

procura = input("Que jogo procuras? ").strip().lower()
if procura in biblioteca:
    titulo, genero, ano = biblioteca[procura]
    print(f"{titulo}, {genero}, {ano}")
else:
    print(f"Não tens {procura} na biblioteca.")
print()

genero_pedido = input("Que género te apetece? ").strip().lower()
titulos = []
for jogo in biblioteca.values():
    titulo, genero, ano = jogo
    if genero == genero_pedido:
        titulos.append(titulo)
# Com a lista vazia, o ciclo de baixo não escrevia nenhum título.
if len(titulos) == 0:
    print(f"Não tens jogos do género {genero_pedido}.")
else:
    print(f"Jogos de {genero_pedido}: {len(titulos)}")
    for titulo in titulos:
        print("-", titulo)
print()

generos = set()
for jogo in biblioteca.values():
    # O conjunto ignora um género que já lá esteja: cada um fica uma só vez.
    generos.add(jogo[1])
print(f"{len(biblioteca)} jogos, {len(generos)} géneros diferentes")
print(sorted(generos))
print()

jogos_por_genero = {}
for jogo in biblioteca.values():
    genero = jogo[1]
    if genero in jogos_por_genero:
        jogos_por_genero[genero] = jogos_por_genero[genero] + 1
    else:
        # Primeiro jogo deste género: o contador nasce a 1.
        jogos_por_genero[genero] = 1
for genero in sorted(jogos_por_genero):
    print(f"{genero}: {jogos_por_genero[genero]}")
```

A tabela de decisões deste programa:

| Os dados | A coleção | Porquê |
| --- | --- | --- |
| Os dados de um jogo | tuplo | um grupo fixo de valores que descrevem um só jogo |
| A biblioteca | dicionário | procura-se pelo título, e cada jogo aparece uma só vez |
| As horas de cada jogo | dicionário | procuram-se pelo jogo, e mudam sempre que jogas |
| Os títulos do género pedido | lista | não se sabe quantos são, e a lista cresce um a um |
| Os géneros da biblioteca | conjunto | cada género conta uma só vez |
| Quantos jogos tem cada género | dicionário | procura-se o contador pelo género |

O dicionário das contagens também diz quantos géneros há, porque `len(jogos_por_genero)` dá 5. Num programa que só precisasse de saber os géneros, bastava o conjunto.

## Se alguma coisa falhar

1. Guardaste o ficheiro? O Python corre o que está no disco, e não o que vês no ecrã.
2. Estás na pasta certa? No terminal, o texto antes do cursor tem de ter `fp-python` no fim, antes do `>` ou do `%`.
3. Estás na consola do Python sem quereres? Se a linha começa por `>>>`, escreve `exit()` e carrega em Enter.
4. O programa não volta ao terminal? Pode estar à espera de um jogo ou de um género.
5. Não tens a pasta `fp-python`, ou não te lembras de como se cria um ficheiro ou se abre o terminal ou a consola? Vê [Preparar o projeto](01-do-pseudocodigo-ao-python-laboratorio.md#preparar-o-projeto) e as fases 1 e 2 do laboratório 01.

### `SyntaxError: '{' was never closed` ou `'[' was never closed`

Falta a chaveta que fecha o dicionário, ou o parêntese reto que fecha a lista.

### `SyntaxError: invalid syntax. Perhaps you forgot a comma?` numa linha do dicionário

Falta a vírgula no fim da linha que a mensagem mostra. Entre dois pares tem de haver uma vírgula.

### `TypeError: 'tuple' object is not callable` numa linha da lista

Falta uma vírgula entre dois tuplos da lista, no fim da primeira das duas linhas que a mensagem mostra.

### Um jogo que tens não é encontrado

A chave é o título inteiro, em minúsculas: `mario` não encontra `super mario bros. wonder`. Confirma também que a linha do `input` acaba em `.strip().lower()`, e que a chave está bem escrita no dicionário.

### `KeyError` com o nome de um jogo, ao mostrar a biblioteca

Uma chave está escrita de maneira diferente nos dois dicionários. A mensagem diz qual é a que falta nas `horas`.

### O programa diz que não tens jogos de um género que existe

Confirma que a linha do `input` do género acaba em `.strip().lower()`, porque os géneros da biblioteca estão em minúsculas.

### `ValueError: too many values to unpack` ou `not enough values to unpack`

O número de variáveis não é igual ao número de valores do tuplo. Cada tuplo tem três valores: o título, o género e o ano.

### Só aparece um género, com o contador a 1

A linha `jogos_por_genero = {}` ficou dentro do ciclo. Põe-na antes do `for`, encostada à margem.

## Desafios

Faz cada desafio num ficheiro novo, com a `biblioteca` copiada para lá. As horas não fazem falta.

1. No `decadas.py`, conta quantos jogos há de cada década, como `Anos 2010: 3`, e mostra as décadas por ordem. Pista: a década de um ano calcula-se com a divisão inteira e uma multiplicação.
2. Faz o programa `acrescentar_jogo.py`, que pede o título, o género e o ano de um jogo novo e o acrescenta à biblioteca. Se já o tiveres, avisa, não pede o resto e não acrescenta nada. No fim, mostra quantos jogos tem a biblioteca. Testa com Portal 2, puzzle, 2011, e depois com `CELESTE`.
3. Faz o programa `corrigir_ano.py`, que pede um jogo e o ano certo, e muda o ano desse jogo na biblioteca. Se não o tiveres, diz isso e não pede o ano. Se o tiveres, no fim mostra o jogo como ficou. Testa com `tetris` e `1985`, e depois com `fortnite`. Pista: o dicionário muda, mas o tuplo de cada jogo não.

## Antes de terminares

- [ ] O `biblioteca_lista.py` e o `biblioteca.py` dão a mesma resposta com `celeste`, ` Rocket LEAGUE` e `fortnite`.
- [ ] O `biblioteca.py` dá os resultados de `puzzle`, ` Desporto` e `luta`, e mostra o ecrã de "O que vais construir".

![Rodapé](../../imagens/rodape.png)
