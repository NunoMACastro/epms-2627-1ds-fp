![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Textos e listas que mudam

Praticas os textos, com os índices, as fatias e os métodos, e as listas que crescem e encolhem. Os exercícios 1 a 15 são obrigatórios. Trabalha na pasta `fp-python`, e escreve as respostas por palavras em comentários, no próprio script. Para rever: o [guia do tema](../07-textos-e-listas-que-mudam.md) e o [laboratório](../laboratorios/07-textos-e-listas-que-mudam-laboratorio.md).

## Os textos

### Exercício 1: Partir uma data

Escreve o script `aniversario.py`, que começa com `data = "25/01/2011"`. Com três fatias, mostra o dia, o mês e o ano, cada um numa linha, como `Dia: 25`.

Rever: [Uma fatia é um pedaço do texto](../07-textos-e-listas-que-mudam.md#uma-fatia-é-um-pedaço-do-texto).

### Exercício 2: A mensagem aos gritos

Escreve o script `gritos.py`, que lê uma mensagem e a mostra sem os espaços das pontas, primeiro toda em maiúsculas e depois toda em minúsculas. No fim, mostra quantas palavras tem. Com `  Hoje HÁ jogo `, o ecrã fica assim:

```text
Mensagem?   Hoje HÁ jogo 
HOJE HÁ JOGO
hoje há jogo
Palavras: 3
```

Rever: [Os métodos arrumam um texto](../07-textos-e-listas-que-mudam.md#os-métodos-arrumam-um-texto).

### Exercício 3: As vogais

Escreve o script `vogais.py`, que lê uma palavra e diz quantas vogais tem, numa linha como `Vogais: 3`. As maiúsculas contam como as minúsculas, e as vogais com acento não contam. Testa com `Minecraft`, que tem 3, `RITMO`, que tem 2, e `pst`, que não tem nenhuma.

Rever: [Um texto percorre-se com `for`](../07-textos-e-listas-que-mudam.md#um-texto-percorre-se-com-for) e [O `in` pergunta se um texto contém outro](../07-textos-e-listas-que-mudam.md#o-in-pergunta-se-um-texto-contém-outro).

### Exercício 4: O filtro de spoilers

No teu grupo de conversa, ninguém quer saber o fim da série antes de a ver. No script `spoiler.py`, escreve a função `tem_spoiler(mensagem)`. Devolve `True` se a mensagem tiver `spoiler` em algum sítio, sem ligar às maiúsculas, e `False` se não tiver. Leva documentação e linhas de teste, com estes casos:

| Mensagem | Devolve |
| --- | --- |
| `Atenção, SPOILER: ele não morre` | `True` |
| `Já viste o episódio de ontem?` | `False` |
| um texto vazio | `False` |

A parte principal lê uma mensagem. Mostra-a, ou escreve `Mensagem escondida.`, se tiver um spoiler.

Rever: [O `in` pergunta se um texto contém outro](../07-textos-e-listas-que-mudam.md#o-in-pergunta-se-um-texto-contém-outro).

### Exercício 5: O despertador

Um despertador mostra as horas num texto com cinco caracteres, como `"07:45"`: dois algarismos das horas, os dois pontos e dois algarismos dos minutos.

a) No script `despertador.py`, escreve uma função que recebe uma hora nesta forma e devolve quantos minutos passaram desde a meia-noite. Leva documentação e linhas de teste, com estes casos: `00:00` dá 0, `07:45` dá 465, `12:00` dá 720 e `23:59` dá 1439.

b) A parte principal pergunta a hora e escreve o resultado. O ecrã fica assim:

```text
Hora do despertador (hh:mm)? 07:45
07:45 são 465 minutos depois da meia-noite.
```

Rever: [Uma fatia é um pedaço do texto](../07-textos-e-listas-que-mudam.md#uma-fatia-é-um-pedaço-do-texto) e [Testar cada função sozinha](../06-funcoes.md#testar-cada-função-sozinha).

<details>
<summary>Pista</summary>

Conta os índices de `"07:45"`, carácter a carácter, antes de escolheres as fatias.

</details>

### Exercício 6: O marcador

Escreve o script `marcador.py`, que começa com estas quatro variáveis. Com uma f-string, mostra `Portugal 3-1 Espanha`, numa só linha. Muda depois os golos para 0 e 2, e confirma que aparece `Portugal 0-2 Espanha`.

```python
casa = "Portugal"
golos_casa = 3
visitante = "Espanha"
golos_visitante = 1
```

Rever: [As f-strings juntam textos e valores](../07-textos-e-listas-que-mudam.md#as-f-strings-juntam-textos-e-valores).

### Exercício 7: O número da camisola

Escreve o script `camisola.py`, que pergunta o número da camisola até a pessoa escrever só algarismos, e depois mostra `Camisola número 10.`, com o número certo. Testa-o, numa só execução, com `dez`, `-3` e `10`.

Rever: [O `isdigit` confirma que um texto só tem algarismos](../07-textos-e-listas-que-mudam.md#o-isdigit-confirma-que-um-texto-só-tem-algarismos) e [As f-strings juntam textos e valores](../07-textos-e-listas-que-mudam.md#as-f-strings-juntam-textos-e-valores).

### Exercício 8: O PIN do telemóvel

Um PIN de telemóvel tem exatamente quatro algarismos. Escreve o script `pin.py`, que lê um PIN e volta a pedi-lo até ser aceite. Em cada recusa, escreve `O PIN tem de ter 4 algarismos.`, e no fim `PIN aceite.`. Experimenta-o, numa só execução, com `12a4`, `123`, `12345` e `0121`: só o último é aceite.

Rever: [O `isdigit` confirma que um texto só tem algarismos](../07-textos-e-listas-que-mudam.md#o-isdigit-confirma-que-um-texto-só-tem-algarismos).

## As listas que mudam

### Exercício 9: O baralho

Num jogo, a carta de cima do baralho é a última da lista. Escreve o script `baralho.py`, que começa com estas duas listas. Tira duas cartas do baralho, uma de cada vez, e junta-as à mão. No fim, mostra a mão e quantas cartas ficam no baralho.

```python
baralho = ["ás", "rei", "sete", "dama"]
mao = []
```

O ecrã fica assim:

```text
Mão: ['dama', 'sete']
No baralho: 2
```

Rever: [O `pop` tira um elemento pela posição](../07-textos-e-listas-que-mudam.md#o-pop-tira-um-elemento-pela-posição) e [O `append` faz uma lista crescer](../07-textos-e-listas-que-mudam.md#o-append-faz-uma-lista-crescer).

### Exercício 10: A lista de tarefas

A lista de tarefas do teu telemóvel começa assim:

```python
tarefas = ["estudar Python", "arrumar o quarto", "treino"]
```

Escreve o script `tarefas.py`, que começa com esta lista e faz, por ordem, o que os pedidos dizem. Cada pedido de a) a d) faz-se com uma ou duas linhas de código. Usa neles quatro métodos diferentes das listas, um em cada.

a) Chegou uma tarefa urgente, `"entregar a ficha"`, que passa para o primeiro lugar da lista.

b) O treino foi cancelado, e sai da lista.

c) Lembraste-te de `"ligar à avó"`, que fica para o fim.

d) Fizeste a primeira tarefa da lista: sai da lista, e o programa escreve `Feita:` e o nome dela.

e) O programa mostra quantas tarefas faltam e a lista, numerada a partir do 1, uma por linha. A primeira dessas linhas diz `Faltam` e o número de tarefas, como, por exemplo, `Faltam 5 tarefas:`. Cada tarefa vem numa linha, como, por exemplo, `1. fazer a mochila`.

Rever: [O `remove` e o `insert` também mudam a lista](../07-textos-e-listas-que-mudam.md#o-remove-e-o-insert-também-mudam-a-lista), [Os textos não mudam, as listas mudam](../07-textos-e-listas-que-mudam.md#os-textos-não-mudam-as-listas-mudam) e [As f-strings juntam textos e valores](../07-textos-e-listas-que-mudam.md#as-f-strings-juntam-textos-e-valores).

### Exercício 11: O jogo dos animais

Cada jogador diz um animal, e o jogo acaba quando alguém repetir um. Escreve o script `animais.py`, que lê os animais, um de cada vez, e os guarda numa lista. Para o programa, `gato`, `GATO` e ` gato ` são o mesmo animal. O ecrã fica assim:

```text
Animal? gato
Animal? Leão
Animal? GATO
Repetido: gato
Animais diferentes: 2
```

Rever: [O `in` procura um elemento numa lista](../07-textos-e-listas-que-mudam.md#o-in-procura-um-elemento-numa-lista).

### Exercício 12: Os golos do torneio

Escreve o script `golos.py`, que começa com os golos de uma equipa em cinco jogos, `golos = [2, 0, 3, 1, 4]`. Mostra o total, o número mais alto, o mais baixo e a lista por ordem, cada um numa linha.

Rever: [O `sum`, o `max`, o `min` e o `sorted` trabalham com listas](../07-textos-e-listas-que-mudam.md#o-sum-o-max-o-min-e-o-sorted-trabalham-com-listas).

### Exercício 13: Os lançamentos de dardos

Num jogo de dardos, cada lançamento vale de 0 a 60 pontos. Escreve o script `dardos.py`, que lê as pontuações dos lançamentos, uma de cada vez, até a pessoa carregar em Enter sem escrever nada. No fim, mostra quantos lançamentos houve, o total de pontos, o melhor lançamento, o pior e as pontuações por ordem. Se não houver nenhum lançamento, escreve só `Não houve lançamentos.`. Não precisas de validar as pontuações: quem usa o programa escreve sempre um número de 0 a 60. Com 20 e 5, o ecrã fica assim:

```text
Pontuação do lançamento (Enter para acabar): 20
Pontuação do lançamento (Enter para acabar): 5
Pontuação do lançamento (Enter para acabar): 
Lançamentos: 2
Total: 25
Melhor: 20
Pior: 5
Por ordem: [5, 20]
```

Experimenta-o com as pontuações 20, 5, 60 e 0, por esta ordem, e com uma só pontuação, 25. Experimenta-o também sem nenhuma pontuação, carregando logo em Enter.

Rever: [O `append` faz uma lista crescer](../07-textos-e-listas-que-mudam.md#o-append-faz-uma-lista-crescer) e [O `sum`, o `max`, o `min` e o `sorted` trabalham com listas](../07-textos-e-listas-que-mudam.md#o-sum-o-max-o-min-e-o-sorted-trabalham-com-listas).

<details>
<summary>Pista</summary>

Faz primeiro a versão que funciona com pontuações, e só depois trata o caso sem nenhuma.

</details>

## Tudo junto

### Exercício 14: Prever na consola

Na consola do Python, escreve as linhas abaixo, por esta ordem. Em cada linha com uma letra, decide primeiro o que vai aparecer, e só depois a escreves. As outras linhas não mostram nada, mas criam ou mudam os valores.

```text
nome = "Ana Sofia"
a) nome[0]
b) nome[-1]
c) nome[4:]
d) nome[:3].upper()
e) nome
f) nome.split()
g) "sofia" in nome
mochila = ["corda", "lanterna"]
mochila.append("mapa")
h) mochila
mochila.insert(1, "bússola")
i) mochila
j) mochila.pop()
k) mochila
mochila.remove("corda")
l) len(mochila)
```

A letra e o parêntese não se escrevem: a linha `a)` é só `nome[0]`. Se te enganares, procura no guia a explicação.

Rever: [Uma fatia é um pedaço do texto](../07-textos-e-listas-que-mudam.md#uma-fatia-é-um-pedaço-do-texto), [Os métodos arrumam um texto](../07-textos-e-listas-que-mudam.md#os-métodos-arrumam-um-texto) e [Os textos não mudam, as listas mudam](../07-textos-e-listas-que-mudam.md#os-textos-não-mudam-as-listas-mudam).

### Exercício 15: Encontrar o erro

O script `palavra_do_dia.py` devia ler uma frase e contar quantas vezes aparece a palavra do dia, sem ligar às maiúsculas. Tem três erros, de propósito.

```python
# palavra_do_dia.py: lê uma frase e conta quantas vezes aparece a palavra do dia,
# sem ligar às maiúsculas. Este script tem três erros, de propósito.
PALAVRA_DO_DIA = "jogo"

frase = input("Escreve uma frase: ").strip()
palavras = frase.split().lower()
vezes = 0
for palavra in palavras:
    if palavra == PALAVRA_DO_DIA:
        vezes = vezes + 1
print(f"A frase tem {len(palavras)} palavras.")
print(f"A palavra {PALAVRA_DO_DIA.upper} aparece {vezes} vezes.")
print(f"Última palavra: {palavras[-1]")
```

Com a frase `O jogo de hoje é um bom jogo`, o script devia mostrar:

```text
A frase tem 8 palavras.
A palavra JOGO aparece 2 vezes.
Última palavra: jogo
```

Com `Hoje há JOGO e amanhã há jogo`, são 7 palavras, e a palavra do dia aparece 2 vezes. Com `Não há aulas amanhã`, são 4, e aparece 0 vezes.

Copia o script para o ficheiro `palavra_do_dia.py` e corrige-o, mudando o mínimo possível, até dar o esperado com as três frases. No fim do ficheiro, escreve só sobre o erro que não dá mensagem, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro).

<details>
<summary>Pista</summary>

Depois de corrigires um erro, volta a correr e compara o ecrã com o esperado.

</details>

## Desafios

### Desafio 1: A frase vazia

Corre o teu `palavra_do_dia.py` corrigido e carrega logo em Enter, sem escrever nenhuma frase. Muda depois o script para que, com uma frase vazia, escreva só `Não escreveste nenhuma frase.`, e confirma que os três casos do exercício 15 continuam certos.

### Desafio 2: As iniciais

Escreve o script `iniciais.py`, que lê um nome completo e mostra as iniciais, em maiúsculas, como `Iniciais: ASM` para `ana sofia martins`. Testa também com um nome de uma só palavra.

### Desafio 3: O PIN fraco

Um PIN com os quatro algarismos iguais, como `1111`, é fácil de adivinhar. Copia o teu `pin.py` para `pin_forte.py`, e faz com que também recuse esses, com a mensagem `O PIN não pode ter os quatro algarismos iguais.`. Cada recusa tem a sua mensagem. Testa, numa só execução, com `12a4`, `111`, `1111`, `0000` e `1121`: só o último é aceite.

<details>
<summary>Pista</summary>

Faz primeiro o programa que lê um só PIN e escolhe a mensagem certa. Só depois o pões a repetir, com uma bandeira que diz se já foi aceite.

</details>

### Desafio 4: A palavra mais comprida

Escreve o script `palavra_comprida.py`, que lê uma frase e diz qual é a palavra mais comprida e quantas letras tem. Se houver duas com o mesmo tamanho, mostra a primeira. Se a frase não tiver palavras, avisa. Testa com `O campeonato de matraquilhos começa amanhã`, com `Ana viu Rui` e com uma frase só de espaços.

<details>
<summary>Pista</summary>

Guarda numa variável a palavra mais comprida vista até agora.

</details>

### Desafio 5: O nome de utilizador

Um jogo online sugere um nome de utilizador a cada jogador novo. O nome junta três partes, por esta ordem:

- as três primeiras letras do primeiro nome;
- as três primeiras letras do último nome;
- um número à escolha.

As letras ficam todas em minúsculas, e os acentos ficam como estão. Um nome com menos de três letras entra inteiro. Com um só nome, o primeiro e o último nome são o mesmo. Escreve o script `utilizador.py`, que lê o nome completo e o número, e mostra o nome de utilizador. O ecrã fica assim:

```text
Nome completo? Ana Sofia Martins
Número à escolha? 77
O teu nome de utilizador é anamar77.
```

Experimenta-o com estes casos:

| Nome completo | Número |
| --- | --- |
| `Ana Sofia Martins` | `77` |
| `rui costa` | `10` |
| `Eva Sá` | `5` |
| `Tomás` | `100` |

O script tem de servir para nomes com qualquer número de palavras.

<details>
<summary>Pista</summary>

Experimenta na consola o método que parte um texto, com os nomes da tabela, para veres a lista que ele dá.

</details>

### Desafio 6: O palíndromo

Uma palavra é um palíndromo quando se lê da mesma maneira nos dois sentidos, como "radar" e "ana". Escreve o script `palindromo.py`, que lê uma palavra e diz se é um palíndromo, sem ligar às maiúsculas. Testa com `Radar`, `ana`, `Tetris`, `abba` e `a`.

<details>
<summary>Pista</summary>

Compara o primeiro carácter com o último, o segundo com o penúltimo, e assim por diante. Escreve na consola os dois índices de cada par.

</details>

## Critérios de conclusão

- Os scripts dos exercícios 1, 2, 3, 6, 7, 9, 11 e 12 mostram o que o enunciado pede.
- O `spoiler.py` e o `despertador.py` dão o resultado certo em todos os casos. Cada um tem a sua função, com documentação e linhas de teste.
- O `pin.py` volta a pedir o PIN até ser aceite, e aceita o `0121`.
- O `tarefas.py` usa um método diferente em cada pedido de a) a d), e mostra as tarefas que faltam, numeradas.
- O `dardos.py` dá o resultado certo com quatro pontuações, com uma e sem nenhuma.
- Confirmaste na consola as previsões do exercício 14.
- O `palavra_do_dia.py` dá os resultados certos com as três frases e tem no fim as três linhas sobre o erro que não dá mensagem.

![Rodapé](../../imagens/rodape.png)
