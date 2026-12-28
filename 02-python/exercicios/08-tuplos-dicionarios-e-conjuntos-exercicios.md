![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Tuplos, dicionários e conjuntos

Praticas os tuplos, os dicionários e os conjuntos, e a escolha da coleção que serve cada problema. Os exercícios 1 a 13 são obrigatórios. Trabalha na pasta `fp-python`, e escreve as respostas do exercício 12 num ficheiro `respostas-08.md`. Para rever: o [guia do tema](../08-tuplos-dicionarios-e-conjuntos.md) e o [laboratório](../laboratorios/08-tuplos-dicionarios-e-conjuntos-laboratorio.md).

## Exercício 1: Os filmes

Escreve o script `filmes.py`, que começa com esta lista de tuplos e mostra uma linha por filme, como `Shrek saiu em 2001.`. Em cada volta, dá um nome a cada valor do tuplo.

```python
filmes = [("Shrek", 2001), ("Toy Story", 1995), ("Frozen", 2013)]
```

Rever: [Um tuplo guarda valores que andam juntos](../08-tuplos-dicionarios-e-conjuntos.md#um-tuplo-guarda-valores-que-andam-juntos).

## Exercício 2: O caminho até ao tesouro

Num jogo, o mapa é uma quadrícula, e cada posição é um par de números, o x e o y. O jogador só anda na horizontal e na vertical, uma casa de cada vez. O número de passos entre duas posições é a distância entre os dois x mais a distância entre os dois y, sem sinal.

Escreve o script `tesouro.py`, com estas duas linhas:

```python
jogador = (2, 3)
tesouro = (7, 1)
```

a) O script mostra quantos passos separam o jogador do tesouro, numa linha como `Do (2, 3) ao (7, 1): 7 passos`. Dá um nome a cada um dos quatro números, numa linha por tuplo. Experimenta-o também com estes casos, mudando as duas linhas do início:

| `jogador` | `tesouro` |
| --- | --- |
| `(7, 1)` | `(2, 3)` |
| `(4, 4)` | `(4, 4)` |
| `(0, 0)` | `(0, 5)` |

b) O jogador anda uma casa para cima: o y aumenta 1, e o x fica igual. Acrescenta ao fim do script a linha que muda `jogador`, sem escreveres os números à mão, e mostra o `jogador` novo com um `print`.

c) Num comentário no início do script, explica numa frase porque é que cada posição está num tuplo, e não numa lista.

Rever: [Um tuplo guarda valores que andam juntos](../08-tuplos-dicionarios-e-conjuntos.md#um-tuplo-guarda-valores-que-andam-juntos).

<details>
<summary>Pista</summary>

Há uma função predefinida que dá a distância de um número a zero.

</details>

## Exercício 3: Os troféus

Escreve o script `trofeus.py`, que começa com o dicionário `trofeus = {"Minecraft": 31, "Celeste": 12, "Rocket League": 40}`. O script pergunta o nome de um jogo e mostra quantos troféus tens nele, como `Celeste: 12 troféus`. Se o jogo não estiver no dicionário, mostra `Ainda não tens troféus em Fortnite.`, com o nome que a pessoa escreveu.

Rever: [Um dicionário procura por chave](../08-tuplos-dicionarios-e-conjuntos.md#um-dicionário-procura-por-chave).

## Exercício 4: Os pontos das palavras

Num jogo de palavras, cada letra vale pontos. As vogais sem acento valem 1, e as letras raras valem mais. As letras que não estão na tabela valem 2, também as que têm acento ou cedilha, como o `ã` e o `ç`. Uma palavra vale a soma dos pontos das suas letras, e as maiúsculas valem o mesmo que as minúsculas. Os pontos estão neste dicionário:

```python
PONTOS = {
    "a": 1,
    "e": 1,
    "i": 1,
    "o": 1,
    "u": 1,
    "k": 5,
    "w": 5,
    "y": 5,
    "j": 8,
    "q": 8,
    "x": 8,
    "z": 10
}
```

a) No script `palavras.py`, escreve uma função que recebe uma palavra e devolve quantos pontos ela vale. Leva documentação e linhas de teste, com estes casos: `casa` vale 6, `Xadrez` vale 24, `QUIZ` vale 20 e `k` vale 5.

b) A parte principal pergunta uma palavra e mostra os pontos, numa linha como `Xadrez vale 24 pontos`. A palavra aparece no ecrã tal como a pessoa a escreveu.

Rever: [Um dicionário procura por chave](../08-tuplos-dicionarios-e-conjuntos.md#um-dicionário-procura-por-chave) e [Testar cada função sozinha](../06-funcoes.md#testar-cada-função-sozinha).

<details>
<summary>Pista</summary>

Precisas da palavra de duas formas: uma para fazer as contas, e outra para mostrar.

</details>

## Exercício 5: O tempo no telemóvel

O telemóvel diz-te quantos minutos passaste hoje em cada aplicação. Escreve o script `aplicacoes.py`, que começa com o dicionário `minutos = {"TikTok": 95, "WhatsApp": 40, "YouTube": 60, "Spotify": 25}`. O script mostra uma linha por aplicação e, no fim, o total:

```text
TikTok: 95 min
WhatsApp: 40 min
YouTube: 60 min
Spotify: 25 min
Total: 220 min
```

Junta depois `"Duolingo": 5` ao dicionário. Sem mudares mais nada, aparece uma linha nova, e o total passa a 225.

Rever: [Percorrer um dicionário com `items` e `values`](../08-tuplos-dicionarios-e-conjuntos.md#percorrer-um-dicionário-com-items-e-values).

## Exercício 6: Encontrar o erro

O script `playlist.py` devia somar a duração das músicas de uma playlist. Cada duração é um texto com os minutos e os segundos, separados por dois pontos, como `"3:45"`. Tem três erros, de propósito.

```python
# playlist.py: soma a duração das músicas de uma playlist.
# Cada duração é um texto com os minutos e os segundos, como "3:45".
# Este script tem três erros, de propósito.
SEGUNDOS_POR_MINUTO = 60

playlist = {
    "Luzes da cidade": "3:45",
    "Corrida noturna" = "4:10",
    "Último nível": "2:05"
}

total = 0
for musica in playlist:
    partes = musica.split(":")
    minutos = int(partes[0])
    segundos = int(partes[0])
    total = total + minutos * SEGUNDOS_POR_MINUTO + segundos
print(f"Músicas: {len(playlist)}")
print(f"Duração total: {total // SEGUNDOS_POR_MINUTO} min {total % SEGUNDOS_POR_MINUTO} s")
```

Com estas três músicas, o script devia mostrar `Músicas: 3` e `Duração total: 10 min 0 s`. Com uma playlist de uma só música, `{"Só uma": "0:59"}`, a duração é `0 min 59 s`. Com a playlist vazia, `{}`, é `0 min 0 s`.

Copia o script para o ficheiro `playlist.py` e corrige-o, mudando o mínimo possível, até dar o esperado nas três playlists. No fim do ficheiro, escreve só sobre o erro que não dá mensagem, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro) e [Percorrer um dicionário com `items` e `values`](../08-tuplos-dicionarios-e-conjuntos.md#percorrer-um-dicionário-com-items-e-values).

<details>
<summary>Pista</summary>

Corrige um erro de cada vez, e volta a correr antes de passares ao seguinte. Um `print(partes)` provisório ajuda nos dois últimos.

</details>

## Exercício 7: As reações

Uma mensagem no grupo da turma recebeu várias reações. Escreve o script `reacoes.py`, que começa com esta lista e conta, com um dicionário, quantas vezes aparece cada reação. Mostra uma linha por reação, como `riso: 3`.

```python
reacoes = ["coração", "riso", "riso", "fogo", "coração", "riso"]
```

Rever: [Contar com um dicionário](../08-tuplos-dicionarios-e-conjuntos.md#contar-com-um-dicionário).

## Exercício 8: O cubo mágico

Num torneio de cubo mágico, cada pessoa resolve o cubo três vezes, e só vale o melhor tempo, o mais baixo. Escreve o script `cubo.py`, que começa com esta lista, com os tempos em segundos. Mostra o melhor tempo de cada pessoa, uma por linha, como `Eva: 61 s`.

```python
participantes = [
    {"nome": "Eva", "tempos": [64, 61, 66]},
    {"nome": "Tomás", "tempos": [59, 63, 60]},
    {"nome": "Inês", "tempos": [62, 62, 58]}
]
```

Rever: [Uma lista de dicionários: cada valor tem um nome](../08-tuplos-dicionarios-e-conjuntos.md#uma-lista-de-dicionários-cada-valor-tem-um-nome).

## Exercício 9: As missões do dia

Num jogo, cada dia tem missões. Cada missão tem um título, um prémio em moedas e a indicação de já estar feita ou não:

```python
missoes = [
    {"titulo": "Apanhar 10 flores", "premio": 50, "feita": True},
    {"titulo": "Vencer 3 duelos", "premio": 120, "feita": False},
    {"titulo": "Abrir um cofre", "premio": 80, "feita": True},
    {"titulo": "Nadar 200 metros", "premio": 30, "feita": False}
]
```

a) Escreve o script `missoes.py`, que mostra os títulos das missões por fazer e as moedas já ganhas, que são os prémios das missões feitas. As moedas ganhas calculam-se numa função, com documentação e linhas de teste. Com esta lista, o ecrã fica assim:

```text
Por fazer: Vencer 3 duelos
Por fazer: Nadar 200 metros
Moedas ganhas: 130
```

Quando não há nenhuma missão por fazer, aparece `Não há missões por fazer.` no lugar dessas linhas. A linha das moedas aparece sempre. Experimenta-o também com as quatro missões feitas e com `missoes = []`.

b) Volta a pôr no script a lista do início. O jogador acabou de vencer os três duelos. Logo a seguir à lista, acrescenta a linha que marca essa missão como feita, sem mexeres na lista que está escrita. Confirma que o ecrã muda.

Rever: [Uma lista de dicionários: cada valor tem um nome](../08-tuplos-dicionarios-e-conjuntos.md#uma-lista-de-dicionários-cada-valor-tem-um-nome), [Um dicionário procura por chave](../08-tuplos-dicionarios-e-conjuntos.md#um-dicionário-procura-por-chave) e [O contador e o acumulador](../04-ciclos-while-e-for.md#o-contador-e-o-acumulador).

<details>
<summary>Pista</summary>

Na alínea b), mostra com um `print` provisório só essa missão, e depois só o valor que queres mudar.

</details>

## Exercício 10: As séries

Cada vez que vês um episódio, a aplicação guarda o nome da série. Escreve o script `series.py`, que começa com esta lista. Mostra quantos episódios viste, quantas séries diferentes e os nomes delas, por ordem alfabética.

```python
episodios = ["One Piece", "Wednesday", "One Piece", "Naruto", "One Piece", "Naruto"]
```

O ecrã fica assim:

```text
Episódios: 6
Séries diferentes: 3
Naruto
One Piece
Wednesday
```

Rever: [Um conjunto guarda valores sem repetidos](../08-tuplos-dicionarios-e-conjuntos.md#um-conjunto-guarda-valores-sem-repetidos).

## Exercício 11: Prever o estado das coleções

Na consola do Python, escreve as linhas abaixo, por esta ordem. Em cada linha com uma letra, decide primeiro o que vai aparecer, e só depois a escreves. As outras linhas não mostram nada, mas criam ou mudam as coleções.

```text
jogo = ("Tetris", "puzzle", 1984)
a) jogo[1]
b) len(jogo)
titulo, genero, ano = jogo
c) ano
idades = {"Rui": 15, "Bia": 16}
idades["Rui"] = 16
idades["Eva"] = 14
d) idades
e) len(idades)
f) "Ana" in idades
g) 16 in idades
cores = {"azul", "verde", "azul"}
h) len(cores)
cores.add("verde")
i) len(cores)
j) sorted(cores)
k) type({})
```

A letra e o parêntese não se escrevem: a linha `a)` é só `jogo[1]`. Se te enganares, procura no guia a explicação.

Rever: [Um tuplo guarda valores que andam juntos](../08-tuplos-dicionarios-e-conjuntos.md#um-tuplo-guarda-valores-que-andam-juntos), [Um dicionário procura por chave](../08-tuplos-dicionarios-e-conjuntos.md#um-dicionário-procura-por-chave), [Um conjunto guarda valores sem repetidos](../08-tuplos-dicionarios-e-conjuntos.md#um-conjunto-guarda-valores-sem-repetidos) e [As chavetas têm três papéis](../08-tuplos-dicionarios-e-conjuntos.md#as-chavetas-têm-três-papéis).

## Exercício 12: Escolher as coleções

Para cada situação, escolhe a coleção que usavas: lista, tuplo, dicionário ou conjunto. No `respostas-08.md`, escreve uma linha por situação, com a coleção e a razão que a decide. As quatro perguntas do guia ajudam: a ordem, os repetidos, a forma de procurar e se os valores mudam.

a) Os números que já saíram num bingo, para saber se um número já saiu.

b) As notas de um aluno num período, para a média.

c) As vidas que restam a cada personagem de um jogo, para as procurar pelo nome.

d) O dia, o mês e o ano de uma data de nascimento.

e) As músicas que tocaram numa festa, por ordem, com as que se repetiram.

Rever: [Escolher a representação](../08-tuplos-dicionarios-e-conjuntos.md#escolher-a-representação).

## Exercício 13: As inscrições nos clubes

A escola registou as inscrições nos clubes. Cada inscrição é um tuplo com o nome do aluno e o clube, e um aluno pode estar em mais do que um clube:

```python
inscricoes = [("Ana", "xadrez"), ("Rui", "teatro"), ("Ana", "teatro"),
              ("Bia", "xadrez"), ("Tomás", "robótica")]
```

a) Escreve o script `inscricoes.py`, que mostra:

- quantos alunos diferentes se inscreveram;
- quantos inscritos tem cada clube, com os clubes por ordem alfabética.

Experimenta-o também com a lista vazia, `inscricoes = []`, que não pode parar o programa.

b) Num comentário no início do script, diz porque escolheste cada coleção. Escreve uma linha para cada uma que usaste, com os dados, a coleção e a razão. A primeira pode ser esta:

```python
# as inscrições | lista de tuplos | têm ordem, e um aluno pode aparecer em várias
```

Rever: [Contar com um dicionário](../08-tuplos-dicionarios-e-conjuntos.md#contar-com-um-dicionário) e [Escolher a representação](../08-tuplos-dicionarios-e-conjuntos.md#escolher-a-representação).

## Desafios

### Desafio 1: As estrelas de um jogo novo

Quem joga pode dar de 1 a 5 estrelas a um jogo. Um jogo novo recebeu estas avaliações:

```python
avaliacoes = [5, 4, 5, 3, 5, 4, 1]
```

Escreve o script `avaliacoes.py`, com esta lista, que conta, com um dicionário, quantas vezes foi dada cada classificação. Depois mostra as classificações de 1 a 5, uma por linha. As cinco aparecem sempre, também as que ninguém deu. O ecrã começa assim:

```text
Estrelas: vezes
1: 1
```

Experimenta-o também com `avaliacoes = []` e com `avaliacoes = [3, 3, 3]`.

<details>
<summary>Pista</summary>

Mostra com um `print` provisório o dicionário que a contagem dá, e compara-o com o ecrã pedido.

</details>

### Desafio 2: A caderneta de cromos

Uma caderneta tem 12 cromos, numerados de 1 a 12. A Joana abriu umas saquetas, e saíram-lhe estes cromos, por esta ordem:

```python
saidos = [3, 7, 3, 12, 1, 7, 7, 5]
```

Escreve o script `cromos.py`, que mostra quatro coisas:

- quantos cromos saíram;
- quantos cromos diferentes a Joana tem;
- quantas cópias a mais tem para trocar: um cromo que saiu três vezes dá duas cópias para trocar;
- que números lhe faltam para completar a caderneta.

O script tem de funcionar com qualquer lista de cromos saídos. Experimenta-o também com `saidos = []` e com uma lista com os 12 números, cada um uma vez.

### Desafio 3: Os anagramas

Duas palavras são anagramas quando têm as mesmas letras, o mesmo número de vezes, por outra ordem, como "roma" e "amor". Um colega escreveu um programa que diz que duas palavras são anagramas quando `set(primeira) == set(segunda)`. O `set` de um texto dá o conjunto dos seus caracteres, e dois conjuntos são iguais quando têm os mesmos valores.

Escreve o script `anagramas.py`, que lê duas palavras e diz se são anagramas, sem ligar às maiúsculas. Conta as letras de cada palavra num dicionário. Dois dicionários são iguais, com o `==`, quando têm exatamente os mesmos pares. Testa com `Roma` e `amor`, `pedra` e `perda`, `ola` e `olaa`, e `mar` e `sol`. Num comentário no início, diz o que o programa do colega responde com `ola` e `olaa`, e porquê.

### Desafio 4: A inscrição repetida

Uma das inscrições do exercício 13 foi registada duas vezes, por engano. Copia o teu `inscricoes.py` para `inscricoes_repetidas.py`, e muda lá a lista para esta. Muda também o script, para que a inscrição repetida não conte duas vezes: o teatro tem de continuar com 2 inscritos.

```python
inscricoes = [("Ana", "xadrez"), ("Rui", "teatro"), ("Ana", "teatro"),
              ("Bia", "xadrez"), ("Rui", "teatro"), ("Tomás", "robótica")]
```

### Desafio 5: O clube que se pergunta

Copia o teu `inscricoes.py` para `inscricoes_clube.py`, e acrescenta-lhe no fim uma pergunta: o nome de um clube. O script diz quantos inscritos tem esse clube, sem ligar às maiúsculas. Um clube sem inscritos, como `música`, não pode parar o programa. Testa com `Teatro`, com `música` e com a lista vazia.

### Desafio 6: Os jogos em comum

Para jogarem juntos, o Rui e a Ana precisam de um jogo que os dois tenham. Escreve o script `em_comum.py`, que mostra, por ordem alfabética, os jogos que os dois têm. Se não houver nenhum, avisa. Testa também com a Ana a ter só o `"EA Sports FC 25"`, e com a Ana sem nenhum jogo.

```python
jogos_do_rui = {"Minecraft", "Tetris", "Celeste", "Rocket League"}
jogos_da_ana = {"Celeste", "Forza Horizon 5", "Minecraft"}
```

## Critérios de conclusão

- Os scripts dos exercícios 1, 3, 5, 7, 8 e 10 mostram o que o enunciado pede.
- O `tesouro.py` dá o resultado certo nos quatro casos, muda o jogador no fim e tem, no início, a explicação da escolha do tuplo.
- O `palavras.py` e o `missoes.py` dão o resultado certo em todos os casos. Cada um tem a sua função, com documentação e linhas de teste.
- O `playlist.py` dá os resultados certos nas três playlists e tem no fim as três linhas sobre o erro que não dá mensagem.
- Confirmaste na consola as previsões do exercício 11.
- O `respostas-08.md` tem as cinco escolhas do exercício 12, cada uma com a razão.
- O `inscricoes.py` funciona nos dois casos do exercício 13 e tem no início o comentário com as decisões.

![Rodapé](../../imagens/rodape.png)
