![Cabeçalho](../imagens/cabecalho.png)

# Tuplos, dicionários e conjuntos

Neste guia, guardas os dados de um jogo juntos, num tuplo, e encontras um jogo pelo título, num dicionário. Contas valores repetidos, guardas vários jogadores numa lista de dicionários e tiras os repetidos com um conjunto. No fim, escolhes a coleção que serve cada problema.

Usas as listas e os textos do tema 07. Rever: [O `append` faz uma lista crescer](07-textos-e-listas-que-mudam.md#o-append-faz-uma-lista-crescer), [O `in` procura um elemento numa lista](07-textos-e-listas-que-mudam.md#o-in-procura-um-elemento-numa-lista) e [O contador e o acumulador](04-ciclos-while-e-for.md#o-contador-e-o-acumulador). Para praticar: [laboratório](laboratorios/08-tuplos-dicionarios-e-conjuntos-laboratorio.md) e [ficha de exercícios](exercicios/08-tuplos-dicionarios-e-conjuntos-exercicios.md).

## Neste guia

1. [Um tuplo guarda valores que andam juntos](#um-tuplo-guarda-valores-que-andam-juntos)
2. [Um dicionário procura por chave](#um-dicionário-procura-por-chave)
3. [Percorrer um dicionário com `items` e `values`](#percorrer-um-dicionário-com-items-e-values)
4. [Contar com um dicionário](#contar-com-um-dicionário)
5. [Uma lista de dicionários: cada valor tem um nome](#uma-lista-de-dicionários-cada-valor-tem-um-nome)
6. [Um conjunto guarda valores sem repetidos](#um-conjunto-guarda-valores-sem-repetidos)
7. [As chavetas têm três papéis](#as-chavetas-têm-três-papéis)
8. [A coleção vazia é sempre um caso de teste](#a-coleção-vazia-é-sempre-um-caso-de-teste)
9. [Escolher a representação](#escolher-a-representação)
10. [Exemplo guiado: a tua semana de jogo](#exemplo-guiado-a-tua-semana-de-jogo)

## Um tuplo guarda valores que andam juntos

A tua biblioteca de jogos são os jogos que tens. Estão em duas listas, uma com os títulos e outra com os anos. O mesmo índice tem de dar os dados do mesmo jogo. Um dia, tiras o Tetris de uma lista e esqueces-te da outra:

```text
>>> titulos = ["Celeste", "Tetris", "Minecraft"]
>>> anos = [2018, 1984, 2011]
>>> titulos.remove("Tetris")
>>> print(titulos[1], anos[1])
Minecraft 1984
```

O Minecraft ficou com o ano do Tetris, e o Python não avisa. Um **tuplo** guarda um grupo de valores que andam juntos, entre parênteses curvos. Como numa lista, cada valor tem um índice, e o `len` diz quantos são. A diferença é que um tuplo é imutável, como um texto.

```text
>>> jogo = ("Celeste", "plataformas", 2018)
>>> jogo[0]
'Celeste'
>>> jogo[-1]
2018
>>> len(jogo)
3
```

Com `jogo[2] = 2019`, o programa para com `TypeError: 'tuple' object does not support item assignment`. Para outro ano, constrói-se um tuplo novo: `jogo = (jogo[0], jogo[1], 2019)`.

Para dar um nome a cada valor de uma vez, escreve-se `titulo, genero, ano = jogo`. A isto chama-se **desempacotar**: o primeiro valor vai para a primeira variável, e assim por diante. O número de variáveis tem de ser igual ao de valores. Com `titulo, genero = jogo`, o programa para com `ValueError: too many values to unpack (expected 2, got 3)`. As versões mais antigas do Python não escrevem o `got 3`.

Para guardar vários jogos, junta-se um tuplo por jogo numa lista, e o `for` desempacota cada um.

```python
# jogos_antigos.py: escreve os jogos da tua biblioteca que saíram antes de 2016.
ANO_LIMITE = 2016

jogos = [("Celeste", 2018), ("Rocket League", 2015), ("Tetris", 1984)]
for titulo, ano in jogos:
    if ano < ANO_LIMITE:
        print(f"{titulo} ({ano})")
```

| Volta | `titulo` | `ano` | `ano < 2016` | O que aparece |
| ---: | --- | ---: | --- | --- |
| 1 | `"Celeste"` | 2018 | `False` | nada |
| 2 | `"Rocket League"` | 2015 | `True` | `Rocket League (2015)` |
| 3 | `"Tetris"` | 1984 | `True` | `Tetris (1984)` |

O título e o ano de cada jogo nunca se desalinham, porque viajam no mesmo tuplo.

Uma lista guarda muitos valores do mesmo tipo, e pode ganhar e perder elementos. Um tuplo guarda um grupo fixo de valores com significados diferentes. Se faz sentido acrescentar mais um elemento, é uma lista.

Uma [lista de listas](05-listas.md#listas-de-listas-uma-tabela-numa-só-variável) também junta os dados de cada jogo numa linha. Mas cada linha é uma lista, e uma atribuição por engano muda-a. Um tuplo não deixa.

## Um dicionário procura por chave

Tens uma lista de tuplos com as horas que jogaste cada jogo, e queres as do Celeste. A lista só se procura do princípio para o fim, um jogo de cada vez. Num dicionário de português, pelo contrário, vais direto à palavra e lês o significado.

Em Python, um **dicionário** guarda pares: a **chave**, que é o que se procura, e o valor, que é o que se encontra. Escreve-se entre chavetas, com cada par na forma `chave: valor`. Lê-se um valor com a chave entre parênteses retos, sem ciclo nenhum.

```mermaid
graph LR
    subgraph lista["Lista de tuplos: passa por todos até encontrar"]
        A["Minecraft, 210"] --> B["Tetris, 8"] --> C["Celeste, 12"]
    end
    subgraph dicionario["Dicionário: vai direto à chave"]
        K["chave: Celeste"] --> V["valor: 12"]
    end
```

Na lista, só à terceira volta aparece o Celeste. No dicionário, a chave `"Celeste"` dá logo o 12.

```python
# horas_de_jogo.py: as horas que jogaste cada jogo, num dicionário.
horas = {"Minecraft": 210, "Tetris": 8, "Celeste": 12, "Rocket League": 95}
print(horas["Celeste"])
horas["Tetris"] = horas["Tetris"] + 1
horas["Portal 2"] = 3
print(horas)
print(len(horas))
```

O resultado é este:

```text
12
{'Minecraft': 210, 'Tetris': 9, 'Celeste': 12, 'Rocket League': 95, 'Portal 2': 3}
5
```

Dar um valor a uma chave faz uma de duas coisas:

| Linha | A chave já existia? | O que acontece |
| --- | --- | --- |
| `horas["Tetris"] = horas["Tetris"] + 1` | sim | o valor passa de 8 a 9 |
| `horas["Portal 2"] = 3` | não | o par entra no fim do dicionário |

Cada chave aparece uma só vez, e os valores podem repetir-se. O `len` conta os pares. Uma chave escrita de outra maneira é outra chave: `horas["tetris"] = 9` não muda o Tetris, acrescenta um sexto par, e o Python não avisa.

Ler uma chave que o dicionário não tem faz o programa parar com `KeyError: 'Fortnite'`, o erro parecido com o `IndexError` das listas. Por isso, pergunta-se primeiro com o `in`, que num dicionário só pergunta pelas chaves.

```python
# procurar_horas.py: diz quantas horas jogaste um jogo, se ele existir.
horas = {"Minecraft": 210, "Tetris": 8, "Celeste": 12, "Rocket League": 95}

titulo = input("Que jogo procuras? ").strip()
if titulo in horas:
    print(f"Horas de {titulo}: {horas[titulo]}")
else:
    print(f"Não tens {titulo}.")
```

Com `Celeste`, aparece `Horas de Celeste: 12`. Com `celeste`, aparece `Não tens celeste.`, porque a chave tem maiúscula.

Para encontrar o jogo com maiúsculas ou com minúsculas, guardam-se todas as chaves em minúsculas. O que vem do teclado arruma-se com `.strip().lower()`, para ficar igual à chave. O título, como deve aparecer no ecrã, vai para o valor, que pode ser de qualquer tipo, também um tuplo:

```python
# biblioteca_curta.py: dois jogos da tua biblioteca, num dicionário.
# As chaves são os títulos em minúsculas.
biblioteca = {
    "celeste": ("Celeste", "plataformas", 2018),
    "tetris": ("Tetris", "puzzle", 1984)
}
titulo, genero, ano = biblioteca["celeste"]
print(titulo, ano)
print(biblioteca["tetris"][0])
```

Aparecem `Celeste 2018` e `Tetris`. O `biblioteca["celeste"]` dá o tuplo do jogo, que se desempacota como na secção anterior. Na última linha, a chave dá o tuplo, e o índice 0 dá o primeiro valor dele.

## Percorrer um dicionário com `items` e `values`

Para mostrar as horas de todos os jogos, tens de passar pelos pares todos. Um `for` sobre um dicionário dá só as chaves, uma por volta, pela ordem em que os pares entraram. O método `items` dá a chave e o valor, e o `values` dá só os valores.

```python
# listar_horas.py: escreve as horas de cada jogo e o total.
horas = {"Minecraft": 210, "Tetris": 8, "Celeste": 12, "Rocket League": 95}

for titulo, quantas in horas.items():
    print(f"{titulo}: {quantas}")
print("Total de horas:", sum(horas.values()))
```

O resultado é este:

```text
Minecraft: 210
Tetris: 8
Celeste: 12
Rocket League: 95
Total de horas: 325
```

| Forma | O que a variável recebe em cada volta | Na primeira volta, com `horas` |
| --- | --- | --- |
| `for chave in dicionario:` | a chave | `"Minecraft"` |
| `for chave, valor in dicionario.items():` | a chave e o valor | `"Minecraft"` e `210` |
| `for valor in dicionario.values():` | só o valor | `210` |
| `for chave in sorted(dicionario):` | a chave, por ordem | `"Celeste"` |

Num dicionário, procura-se pela chave, e não pela posição. O `horas[0]` não é o primeiro par: dá `KeyError: 0`.

## Contar com um dicionário

Os teus amigos votaram no jogo para sábado à noite, e queres saber quantos votos teve cada um. Com uma variável a contar cada jogo, tinhas de saber que jogos havia antes de começar. Com um dicionário, cada jogo votado é uma chave, e o valor é o seu contador. O dicionário começa vazio, com `{}`.

```python
# votos.py: conta os votos de cada jogo.
votos = ["Tetris", "Minecraft", "Celeste", "Minecraft", "Tetris", "Minecraft"]

votos_por_jogo = {}
for titulo in votos:
    if titulo in votos_por_jogo:
        votos_por_jogo[titulo] = votos_por_jogo[titulo] + 1
    else:
        # Primeira vez que o jogo aparece: ainda não há chave para somar.
        votos_por_jogo[titulo] = 1
for titulo, quantos in votos_por_jogo.items():
    print(f"{titulo}: {quantos}")
```

A tabela segue o ciclo que conta. Antes de a leres, diz quantas chaves ficam no fim.

| Volta | `titulo` | Já é chave? | `votos_por_jogo` no fim da volta |
| ---: | --- | --- | --- |
| 1 | `"Tetris"` | não | `{"Tetris": 1}` |
| 2 | `"Minecraft"` | não | `{"Tetris": 1, "Minecraft": 1}` |
| 3 | `"Celeste"` | não | `{"Tetris": 1, "Minecraft": 1, "Celeste": 1}` |
| 4 | `"Minecraft"` | sim | `{"Tetris": 1, "Minecraft": 2, "Celeste": 1}` |
| 5 | `"Tetris"` | sim | `{"Tetris": 2, "Minecraft": 2, "Celeste": 1}` |
| 6 | `"Minecraft"` | sim | `{"Tetris": 2, "Minecraft": 3, "Celeste": 1}` |

Ficam três chaves, uma por cada jogo diferente. Quando o jogo ainda não é chave, o par nasce com 1. Quando já é, soma-se 1 ao que lá está.

O dicionário nasce antes do ciclo, como um contador nasce a 0. Um jogo em que ninguém votou não aparece com 0: simplesmente não é uma chave. E sem votos nenhuns, com `votos = []`, o dicionário acaba como começou, vazio.

O `if` faz falta. Só com a linha que soma, a primeira volta lê uma chave que ainda não existe, e o programa para com `KeyError: 'Tetris'`.

## Uma lista de dicionários: cada valor tem um nome

Três amigos fizeram um torneio de Tetris com três rondas, e queres guardar o nome e os pontos de cada um. Com o tuplo `("Ana", [300, 450, 420])`, os pontos eram o `jogador[1]`, e o 1 não diz o que lá está. Num dicionário, cada valor tem um nome, que é a chave. O valor pode ser também uma lista.

```text
>>> jogador = {"nome": "Ana", "pontos": [300, 450, 420]}
>>> jogador["pontos"]
[300, 450, 420]
>>> jogador["pontos"][0]
300
```

O `jogador["pontos"]` dá a lista, e o índice 0 dá os pontos da primeira ronda.

Para guardar todos os jogadores, junta-se um dicionário por jogador numa lista. As chaves são iguais em todos, e o `for` dá um dicionário inteiro em cada volta.

```python
# torneio_tetris.py: a média e a melhor ronda de cada jogador do torneio de Tetris.
jogadores = [
    {"nome": "Ana", "pontos": [300, 450, 420]},
    {"nome": "Rui", "pontos": [500, 350, 380]},
    {"nome": "Bia", "pontos": [410, 400, 480]}
]

for jogador in jogadores:
    nome = jogador["nome"]
    pontos = jogador["pontos"]
    media = sum(pontos) / len(pontos)
    print(f"{nome}: média {media}, melhor ronda {max(pontos)}")
```

| Volta | `jogador` | `nome` | `pontos` | O que aparece |
| ---: | --- | --- | --- | --- |
| 1 | o dicionário da Ana | `"Ana"` | `[300, 450, 420]` | `Ana: média 390.0, melhor ronda 450` |
| 2 | o dicionário do Rui | `"Rui"` | `[500, 350, 380]` | `Rui: média 410.0, melhor ronda 500` |
| 3 | o dicionário da Bia | `"Bia"` | `[410, 400, 480]` | `Bia: média 430.0, melhor ronda 480` |

O nome passa primeiro para uma variável por causa das aspas. Até ao Python 3.11, em `f"{jogador["nome"]}"`, as aspas da chave fechavam o texto, e dava um erro de sintaxe.

Para ler um só valor, lê-se de fora para dentro, como no diagrama:

```mermaid
graph LR
    L["jogadores<br>a lista"] -- "índice 0" --> D0["dicionário da Ana"]
    L -- "índice 1" --> D1["dicionário do Rui"]
    L -- "índice 2" --> D2["dicionário da Bia"]
    D2 -- "chave nome" --> N["Bia"]
    D2 -- "chave pontos" --> P["a lista 410, 400, 480"]
```

Primeiro vem o índice, que escolhe um dicionário da lista, e depois a chave, que escolhe um valor dele. O `jogadores[2]["nome"]` é `'Bia'`. Sem o índice, o `jogadores["nome"]` para o programa com `TypeError: list indices must be integers or slices, not str`. Quer dizer que uma lista se lê com um número, e não com um texto.

Um tuplo chega para poucos valores que não mudam. Com mais valores, ou com valores que mudam, serve melhor um dicionário.

Uma lista de dicionários serve para percorrer todos os jogadores. Para encontrar um só, sem percorrer a lista, serve melhor um dicionário em que a chave é o jogador, como `{"Ana": [300, 450, 420]}`. É a forma da biblioteca, em que a chave é o título do jogo.

## Um conjunto guarda valores sem repetidos

Em cada partida da semana, jogaste com um amigo e guardaste o nome dele numa lista. Queres saber com quantos amigos diferentes jogaste. O Rui aparece três vezes, mas só conta uma. Um **conjunto** é uma coleção sem repetidos e sem ordem. A função `set` recebe uma lista e devolve o conjunto dos seus valores. Também se pode escrever entre chavetas, sem os dois pontos: `{"puzzle", "aventura"}`.

```python
# parceiros.py: os amigos com quem jogaste esta semana, sem repetidos.
parceiros = ["Rui", "Ana", "Rui", "Bia", "Ana", "Rui"]

amigos = set(parceiros)
print("Partidas:", len(parceiros))
print("Amigos diferentes:", len(amigos))
print(sorted(amigos))
```

O resultado é este:

```text
Partidas: 6
Amigos diferentes: 3
['Ana', 'Bia', 'Rui']
```

Um conjunto pode mostrar os valores por outra ordem de cada vez. O `sorted` dá uma lista por ordem alfabética, sempre igual. Por não ter ordem, um conjunto não tem índices: `amigos[0]` para com `TypeError: 'set' object is not subscriptable`. O `in` funciona como nas listas: `"Rui" in amigos` dá `True`.

O método `add` acrescenta um valor, e um conjunto vazio pode encher-se num ciclo. A tabela mostra o que acontece a cada `add`:

| Linha | O conjunto fica com | O que aconteceu |
| --- | --- | --- |
| `amigos = set()` | nada | nasce vazio |
| `amigos.add("Rui")` | Rui | entra o Rui |
| `amigos.add("Ana")` | Rui e Ana | entra a Ana |
| `amigos.add("Rui")` | Rui e Ana | o Rui já lá estava, e nada muda |

O conjunto vazio escreve-se `set()`. Com `amigos = {}`, o `add` para o programa com `AttributeError: 'dict' object has no attribute 'add'`, porque as chavetas vazias são um dicionário.

Um conjunto não substitui sempre uma lista, porque perde informação. Com a lista dos parceiros, sabes que jogaste três vezes com o Rui. Com o conjunto, só sabes que jogaste.

## As chavetas têm três papéis

| Onde aparecem | Exemplo | O que são |
| --- | --- | --- |
| Dentro de um texto com um `f` antes das aspas | `f"Jogo: {titulo}"` | o sítio onde entra um valor |
| Fora de um texto, com pares separados por dois pontos | `{"Tetris": 1, "Celeste": 3}` | um dicionário |
| Fora de um texto, com valores soltos | `{"puzzle", "aventura"}` | um conjunto |
| Fora de um texto, sem nada lá dentro | `{}` | um dicionário vazio |

Para saberes qual é, procura primeiro o `f` antes das aspas. Se não houver `f`, procura os dois pontos lá dentro.

## A coleção vazia é sempre um caso de teste

Cada coleção tem a sua forma vazia: `""`, `[]`, `()`, `{}` e `set()`. Há operações que funcionam com uma coleção vazia, e outras que param o programa:

| Operação | Com a coleção vazia |
| --- | --- |
| o `for` | não dá nenhuma volta |
| o `len` e o `sum` | dão 0 |
| o `in` | dá `False` |
| o `sorted` | dá `[]` |
| o `max` e o `min` | param o programa com `ValueError` |
| a média, com o `sum` a dividir pelo `len` | para o programa com `ZeroDivisionError` |
| ler a posição 0 de uma lista | para o programa com `IndexError` |
| ler uma chave de um dicionário | para o programa com `KeyError` |

Para as que param, pergunta-se antes, com `len(colecao) == 0`, ou com o `in`, num dicionário.

## Escolher a representação

Antes de escrever o código, escolhe-se a forma de guardar os dados, a **representação**. A escolha começa no que se guarda. Um jogo verdadeiro tem capa, preço e estúdio, mas a tua biblioteca guarda só o que lhe vais perguntar. A isto chama-se **abstração**: guardar só o que o problema precisa, na forma que lhe serve. Um mapa do metro não mostra as ruas, só as linhas e as estações.

Depois, fazem-se quatro perguntas aos dados. A ordem interessa? Os repetidos contam? Procura-se pela posição ou por um nome? Os valores mudam depois de guardados?

| Coleção | Guarda a ordem? | Aceita repetidos? | Procura-se por | Muda? | Serve para |
| --- | --- | --- | --- | --- | --- |
| Texto | sim | sim | posição | não | uma sequência de caracteres |
| Lista | sim | sim | posição | sim | muitos valores do mesmo tipo, numa coleção que cresce e diminui |
| Tuplo | sim | sim | posição | não | um grupo fixo de valores que descrevem uma só coisa |
| Dicionário | a ordem de entrada | chaves não; valores sim | chave | sim | encontrar um valor por um nome, ou dar um nome a cada valor |
| Conjunto | não | não | só "está ou não está" | sim | valores sem repetidos |

Uma escolha justifica-se com estas perguntas. "Escolhi um dicionário porque é mais fácil" não justifica nada. "Escolhi um dicionário porque procuro cada jogo pelo título" justifica.

## Exemplo guiado: a tua semana de jogo

### O problema

> Uma sessão é uma vez que te sentas a jogar. Em cada sessão, escreves o nome do jogo numa lista, em minúsculas. No fim da semana, queres saber quantas sessões houve ao todo. Dos jogos da tua biblioteca, queres saber quantas teve cada um e qual foi o número mais alto. Os jogos que jogaste sem os teres, por exemplo em casa de um amigo, só se mostram pelo nome, cada um uma vez.

### As coleções

As sessões ficam numa lista, porque têm ordem e os repetidos contam. A biblioteca é um dicionário, porque se procura pelo título. As sessões de cada jogo são outro dicionário, porque se procura o contador pelo título. Os jogos que não tens são um conjunto, porque cada um se mostra uma só vez.

### O ciclo que conta

```python
# semana.py: o resumo das sessões de jogo de uma semana.
# As chaves da biblioteca são os títulos em minúsculas.
biblioteca = {
    "super mario bros. wonder": ("Super Mario Bros. Wonder", "plataformas", 2023),
    "celeste": ("Celeste", "plataformas", 2018),
    "forza horizon 5": ("Forza Horizon 5", "corridas", 2021),
    "rocket league": ("Rocket League", "desporto", 2015),
    "ea sports fc 25": ("EA Sports FC 25", "desporto", 2024),
    "tetris": ("Tetris", "puzzle", 1984),
    "minecraft": ("Minecraft", "aventura", 2011)
}

sessoes = ["minecraft", "rocket league", "fortnite", "minecraft",
           "celeste", "rocket league", "minecraft", "fortnite"]

sessoes_por_jogo = {}
fora_da_biblioteca = set()
for chave in sessoes:
    if chave not in biblioteca:
        # Um jogo que não tens não se conta: guarda-se o nome uma vez.
        fora_da_biblioteca.add(chave)
    elif chave in sessoes_por_jogo:
        sessoes_por_jogo[chave] = sessoes_por_jogo[chave] + 1
    else:
        sessoes_por_jogo[chave] = 1
```

Cada sessão cai num de três casos: o jogo não está na biblioteca, já tem contador, ou é a primeira sessão dele. Esta parte ainda não escreve nada.

### Os resultados

Por baixo do ciclo, encostado à margem:

```python
print("Sessões da semana:", len(sessoes))
for nome in sorted(fora_da_biblioteca):
    print("Não está na biblioteca:", nome)
for chave, quantas in sessoes_por_jogo.items():
    print(f"{biblioteca[chave][0]}: {quantas}")

if len(sessoes_por_jogo) == 0:
    print("Não jogaste nenhum jogo da tua biblioteca.")
else:
    # Sem nenhum valor, o max parava o programa.
    print("Mais sessões de um jogo da biblioteca:", max(sessoes_por_jogo.values()))
```

O `biblioteca[chave][0]` vai buscar ao tuplo o título com as maiúsculas. O resultado é este:

```text
Sessões da semana: 8
Não está na biblioteca: fortnite
Minecraft: 3
Rocket League: 2
Celeste: 1
Mais sessões de um jogo da biblioteca: 3
```

### Os casos de teste

Para cada caso, muda-se a lista `sessoes`.

| `sessoes` | O que testa | O que deve aparecer |
| --- | --- | --- |
| `[]` | a coleção vazia | `Sessões da semana: 0` e `Não jogaste nenhum jogo da tua biblioteca.` |
| `["fortnite"]` | só uma chave que não existe | `Sessões da semana: 1`, `Não está na biblioteca: fortnite` e `Não jogaste nenhum jogo da tua biblioteca.` |
| `["minecraft", "minecraft"]` | um só jogo, repetido | `Sessões da semana: 2`, `Minecraft: 2` e `Mais sessões de um jogo da biblioteca: 2` |

## Erros frequentes

### Mudar o ano de um jogo da biblioteca

Com `biblioteca["celeste"][2] = 2019`, o programa para com o `TypeError` dos tuplos. O dicionário é mutável, mas o tuplo guardado lá dentro não muda. Um dos desafios do laboratório trata disto.

## Palavras novas deste guia

- Tuplo: um grupo fixo de valores entre parênteses curvos, que não se altera.
- Desempacotar: dar a cada valor de uma coleção uma variável própria, numa só linha.
- Dicionário: uma coleção de pares chave e valor, em que se procura o valor pela chave.
- Chave: num dicionário, o que se procura; cada chave aparece uma só vez.
- `KeyError`: o erro de procurar num dicionário uma chave que não existe.
- Conjunto: uma coleção sem repetidos e sem ordem.
- Representação: a forma escolhida para guardar os dados de um problema.
- Abstração: guardar só o que o problema precisa, na forma que lhe serve.

## O que vem a seguir

No tema seguinte, [Funções, mutabilidade e transformações legíveis](09-funcoes-e-mutabilidade.md), escreves funções que recebem coleções e vês quando uma função muda a coleção que recebeu.

![Rodapé](../imagens/rodape.png)
