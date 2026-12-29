![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Listas

Nesta ficha, percorres listas para somar, contar, mudar, procurar e saltar valores, e trabalhas com listas de listas. Os exercícios 1 a 15 são obrigatórios. Trabalha na pasta `fp-python`, e decide de cabeça o resultado de cada caso antes de o correres. Quando o enunciado diz "como, por exemplo", copia só a forma da linha, porque os números são inventados. Para rever: o [guia do tema](../05-listas.md) e o [laboratório](../laboratorios/05-listas-laboratorio.md).

## Percorrer uma lista

### Exercício 1: Os índices de uma lista

Num jogo de corridas, fizeste quatro tentativas numa pista. O tempo de cada tentativa, em segundos, ficou nesta lista:

```python
tempos = [42, 38, 45, 40]
```

a) Escreve a lista na consola do Python. Depois decide o que dá cada uma destas linhas, e confirma. Uma delas dá erro, de propósito.

- `tempos[0]`
- `tempos[3]`
- `len(tempos)`
- `tempos[len(tempos) - 1]`
- `tempos[1] + tempos[2]`
- `tempos[4]`

b) O melhor tempo é o mais baixo. Escreve a linha que o mostra, pelo índice.

c) Afinal, a terceira tentativa durou 39 segundos. Escreve a linha que a corrige e confirma como ficou a lista.

Rever: [O índice é a posição de cada elemento](../05-listas.md#o-índice-é-a-posição-de-cada-elemento) e [O `len` diz quantos elementos tem a lista](../05-listas.md#o-len-diz-quantos-elementos-tem-a-lista).

### Exercício 2: As horas de sono

As horas que dormiste em cada noite da semana estão na lista `sono = [8, 7, 6, 9, 5, 10, 11]`. Escreve o script `sono.py`, que mostra o total de horas e a média por noite, cada um numa linha. Com esta lista, são 56 horas e `8.0` de média.

Rever: [Percorrer a lista pelo valor, com `for`](../05-listas.md#percorrer-a-lista-pelo-valor-com-for).

### Exercício 3: As estrelas dos níveis

Num jogo de plataformas, cada nível dá de 0 a 3 estrelas. As estrelas que a Inês ganhou nos níveis que já jogou estão nesta lista:

```python
estrelas = [3, 2, 3, 0, 1, 3, 2, 3]
```

Escreve o script `estrelas_niveis.py`, que mostra três coisas. A primeira é quantos níveis têm 3 estrelas. A segunda é o total de estrelas. A terceira é quantas estrelas faltam para ter 3 em todos os níveis jogados. O script tem de funcionar para uma lista com qualquer número de níveis, por isso não escrevas o 8 em lado nenhum. Experimenta-o também com as listas `[]` e `[3]`.

Rever: [Percorrer a lista pelo valor, com `for`](../05-listas.md#percorrer-a-lista-pelo-valor-com-for), [O `len` diz quantos elementos tem a lista](../05-listas.md#o-len-diz-quantos-elementos-tem-a-lista) e [Exemplo guiado: os jogos da equipa](../05-listas.md#exemplo-guiado-os-jogos-da-equipa).

<details>
<summary>Pista</summary>

O contador e o acumulador podem estar no mesmo ciclo.

</details>

### Exercício 4: As músicas da viagem

Escreve o script `viagem.py`, que começa com uma lista de títulos de músicas, escolhidos por ti. Mostra uma linha por música, com o número dela, como `Música 1 - Bohemian Rhapsody`. Experimenta-o com listas de tamanhos diferentes, sem mudares mais nada.

Rever: [Percorrer a lista pelo índice, com `range` e `len`](../05-listas.md#percorrer-a-lista-pelo-índice-com-range-e-len).

### Exercício 5: Os dias em que o Duarte chegou à meta

O telemóvel do Duarte conta os passos de cada dia. Os passos da última semana, de segunda a domingo, estão nesta lista:

```python
passos = [6200, 8000, 10450, 3900, 7999, 12100, 7500]
```

O Duarte tem uma meta de 8000 passos por dia. Chega à meta num dia em que dá 8000 passos ou mais.

Escreve o script `passos_meta.py`, que mostra os dias em que o Duarte chegou à meta, contando a segunda-feira como dia 1. Cada dia aparece numa linha como, por exemplo, `Dia 4 com 9150 passos`. No fim, o script mostra quantos dias foram, numa linha como, por exemplo, `Dias com a meta cumprida: 2`. Experimenta-o também com as listas `[]`, `[8000]` e `[7999]`.

Rever: [Escolher entre o valor e o índice](../05-listas.md#escolher-entre-o-valor-e-o-índice).

## Mudar, procurar e saltar

### Exercício 6: Os minutos extra

Os minutos de ecrã que tens em cada dia do fim de semana prolongado estão na lista `minutos = [60, 90, 45]`. Ganhaste 15 minutos extra em cada dia. Escreve o script `minutos_extra.py`, que muda a lista e depois a mostra. Com esta lista, fica `[75, 105, 60]`.

Rever: [Mudar um elemento pelo índice](../05-listas.md#mudar-um-elemento-pelo-índice).

### Exercício 7: Os saldos da loja

Na loja de um jogo, as skins custam moedas do jogo. Os preços estão nesta lista:

```python
precos = [1500, 800, 1000, 2400, 600]
```

Começaram os saldos: as skins que custam mais de 1000 moedas passam a custar metade. As outras ficam com o preço que tinham. Os preços são sempre números inteiros de moedas.

Escreve o script `saldos.py`, que muda os preços da lista e, no fim, mostra a lista com uma linha como `Preços com os saldos: [...]`. Experimenta-o também com as listas `[]`, `[1000]` e `[1200]`.

Rever: [Mudar um elemento pelo índice](../05-listas.md#mudar-um-elemento-pelo-índice).

<details>
<summary>Pista</summary>

Compara a lista que aparece com a que esperavas, número a número, também na forma como cada número está escrito.

</details>

### Exercício 8: Saiu algum 6?

Os números que saíram num dado estão na lista `dado = [3, 6, 2, 6, 1]`. Escreve o script `dado.py`, que diz se saiu algum 6, com uma só linha: `Saiu pelo menos um 6.` ou `Não saiu nenhum 6.`. Experimenta-o também com `[3, 1]` e com `[]`.

Rever: [Procurar um valor com uma bandeira](../05-listas.md#procurar-um-valor-com-uma-bandeira).

### Exercício 9: O primeiro jogo que a equipa não ganhou

Uma equipa de um jogo online registou o resultado de cada jogo, pela ordem em que os jogou. Cada resultado é um texto de uma letra: `"V"` para vitória, `"E"` para empate e `"D"` para derrota.

```python
resultados = ["V", "V", "E", "D", "V", "D"]
```

Escreve o script `sem_vitoria.py`, que diz qual foi o primeiro jogo que a equipa não ganhou, numa linha como, por exemplo, `Primeiro jogo sem vitória: jogo 5`. Se a equipa ganhou todos os jogos, mostra `Nenhum jogo sem vitória.`. Com a lista vazia, mostra a mesma frase. O programa para de procurar logo que encontra o primeiro jogo que a equipa não ganhou.

Experimenta-o com estas cinco listas:

- `["V", "V", "E", "D", "V", "D"]`
- `["D"]`
- `["V", "V", "E"]`
- `["V", "V"]`
- `[]`

Rever: [Procurar um valor com uma bandeira](../05-listas.md#procurar-um-valor-com-uma-bandeira) e [Parar a pesquisa com `break`](../05-listas.md#parar-a-pesquisa-com-break).

<details>
<summary>Pista</summary>

Antes de escreveres o `if`, pode ajudar escrever num comentário, por palavras, que resultados fazem o programa parar.

</details>

### Exercício 10: A média sem as faltas

As notas dos testes de um aluno estão nesta lista, pela ordem dos testes. Num teste a que o aluno faltou, a nota ficou registada como -1:

```python
notas = [14, -1, 12, 16, -1]
```

Escreve o script `media_testes.py`, que mostra duas linhas, como, por exemplo, `Testes feitos: 2` e `Média dos testes feitos: 13.5`. Os testes a que faltou não contam para nada. Usa o `continue` para os saltar.

Experimenta-o com as listas `[14, -1, 12, 16, -1]`, `[15]`, `[-1, -1]` e `[]`. Em nenhum dos casos o programa pode parar com um erro. Quando não há média para mostrar, mostra, no lugar dessa linha, uma frase que o explique.

Rever: [Saltar uma volta com `continue`](../05-listas.md#saltar-uma-volta-com-continue) e [A lista vazia e os três casos de teste](../05-listas.md#a-lista-vazia-e-os-três-casos-de-teste).

<details>
<summary>Pista</summary>

Antes de dividires, pergunta-te se o número por que divides pode ser zero.

</details>

## Listas de listas

### Exercício 11: Os tempos dos três pilotos

No jogo de corridas do exercício 1, mas noutra pista, três pilotos fizeram quatro tentativas cada um. Os tempos, em segundos, ficaram numa lista de listas, com uma linha por piloto e uma coluna por tentativa:

```python
tempos = [[42, 38, 45, 40], [39, 41, 37, 44], [46, 43, 40, 41]]
```

a) Escreve a lista na consola, numa só linha. Faz como no exercício 1: decide primeiro, e confirma depois. Uma das linhas dá erro: descobre qual dos dois índices não existe.

- `tempos[1]`
- `tempos[1][2]`
- `tempos[2][0]`
- `len(tempos)`
- `len(tempos[0])`
- `tempos[0][len(tempos[0]) - 1]`
- `tempos[3][1]`

b) Escreve a linha que dá o tempo do piloto 3 na segunda tentativa, contando o primeiro piloto como piloto 1.

c) Afinal, o piloto 1 fez 36 segundos na segunda tentativa. Escreve a linha que corrige esse tempo, e confirma como ficou a tabela.

Rever: [Listas de listas: uma tabela numa só variável](../05-listas.md#listas-de-listas-uma-tabela-numa-só-variável) e [Mudar um elemento pelo índice](../05-listas.md#mudar-um-elemento-pelo-índice).

### Exercício 12: O total de cada piloto

Escreve o script `pilotos.py`, que começa com a tabela do exercício 11, já corrigida:

```python
tempos = [[42, 36, 45, 40], [39, 41, 37, 44], [46, 43, 40, 41]]
```

Mostra o tempo total de cada piloto, um por linha. O ecrã fica assim:

```text
Piloto 1 com 163 segundos
Piloto 2 com 161 segundos
Piloto 3 com 170 segundos
```

Rever: [Percorrer uma lista de listas: um `for` dentro de outro](../05-listas.md#percorrer-uma-lista-de-listas-um-for-dentro-de-outro).

### Exercício 13: A última tentativa

Escreve o script `tentativas.py`, com a tabela do exercício 12, que soma os três tempos da última tentativa e mostra `Última tentativa: 125 segundos`. Muda-o depois para somar a segunda tentativa, e mostrar `Segunda tentativa: 120 segundos`.

Rever: [Percorrer uma coluna: o segundo índice não muda](../05-listas.md#percorrer-uma-coluna-o-segundo-índice-não-muda).

### Exercício 14: As estrelas de cada mundo

No jogo de plataformas do exercício 3, os níveis estão arrumados em mundos, e cada nível dá de 0 a 3 estrelas. As estrelas que a Inês ganhou estão numa lista de listas, com uma linha por mundo e um valor por nível. Os mundos não têm todos o mesmo número de níveis.

```python
estrelas = [
    [3, 2, 3, 1],
    [0, 3, 2],
    [3, 3, 3, 3, 3],
]
```

Escreve o script `estrelas_mundos.py`. Para cada mundo, mostra as estrelas ganhas e as que faltam para ter 3 em todos os níveis desse mundo. Cada mundo fica numa linha como, por exemplo, `Mundo 4 tem 7 estrelas, faltam 2`. No fim, mostra o total de estrelas do jogo, numa linha como, por exemplo, `Total do jogo: 40 estrelas`. Não escrevas em lado nenhum quantos mundos há nem quantos níveis tem cada um. Experimenta-o também com as listas `[]`, `[[3]]` e `[[0, 3], [2]]`.

Rever: [Percorrer uma lista de listas: um `for` dentro de outro](../05-listas.md#percorrer-uma-lista-de-listas-um-for-dentro-de-outro) e [O `len` diz quantos elementos tem a lista](../05-listas.md#o-len-diz-quantos-elementos-tem-a-lista).

<details>
<summary>Pista</summary>

Começa por escrever o programa só para o primeiro mundo, `estrelas[0]`, como no exercício 3. Depois põe essas linhas dentro de um ciclo que passa pelos mundos.

</details>

## Tudo junto

### Exercício 15: Encontrar o erro

O script `inventario.py` devia dizer se algum item do inventário de um jogo acabou, isto é, se algum tem 0 unidades. Cada elemento da lista é o número de unidades de um item. O script tem dois erros, de propósito.

```python
# inventario.py: diz se algum item do inventário de um jogo acabou, isto é, tem 0 unidades.
# Este script tem dois erros, de propósito.
unidades = [3, 0, 5, 2]
for i in range(0, len(unidades) - 1):
    acabou = False
    if unidades[i] == 0:
        acabou = True
if acabou:
    print("Há itens que acabaram.")
else:
    print("Nenhum item acabou.")
```

Os resultados esperados são estes:

| Lista | Resultado esperado |
| --- | --- |
| `[3, 0, 5, 2]` | Há itens que acabaram. |
| `[3, 5, 0]` | Há itens que acabaram. |
| `[4, 1]` | Nenhum item acabou. |
| `[]` | Nenhum item acabou. |

Copia o script para o ficheiro `inventario.py` e corrige-o, mudando o mínimo possível, até dar o esperado com as quatro listas. No fim do ficheiro, escreve só sobre o erro que se vê com a lista `[3, 0, 5, 2]`, em três linhas. Se uma linha só mudou de sítio, diz onde estava e onde ficou.

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro) e [A lista vazia e os três casos de teste](../05-listas.md#a-lista-vazia-e-os-três-casos-de-teste).

<details>
<summary>Pista</summary>

Um dos erros aparece de duas maneiras, conforme a lista: com umas, o resultado sai errado sem mensagem, e com outra o programa para. Faz a tabela de iterações da lista `[3, 0, 5, 2]`, com uma coluna para `i` e outra para `acabou`.

</details>

## Desafios

### Desafio 1: Os dias com melhorias

O Duarte quer saber em que dias da semana deu mais passos do que no dia anterior. Escreve o script `melhorias.py`, que usa a lista de passos do exercício 5. Para cada um desses dias, mostra uma linha como, por exemplo, `Dia 4 com 9150 passos, mais do que no dia anterior`. No fim, mostra quantos dias foram. Testa também com `[]`, `[5000]`, `[3000, 3000]` e `[5000, 3000]`.

Rever: [Escolher entre o valor e o índice](../05-listas.md#escolher-entre-o-valor-e-o-índice).

### Desafio 2: O último jogo com golos

Os golos que uma equipa marcou em cada jogo estão na lista `golos = [2, 0, 1, 0, 0]`. Escreve o script `ultimo_golo.py`, que diz em que jogo a equipa marcou pela última vez, numa linha como, por exemplo, `Último jogo com golos: jogo 4`. Se a equipa nunca marcou, mostra `A equipa ainda não marcou.`. Testa com `[2, 0, 1, 0, 0]`, `[0, 0, 4]`, `[0, 0]` e `[]`. Explica, num comentário no início do script, se o teu programa usa o `break`, e porquê.

## Critérios de conclusão

- Nos exercícios 1 e 11, confirmaste na consola o que decidiste de cabeça.
- Os scripts dos exercícios 2 a 10 e 12 a 14 dão os resultados pedidos, em todas as listas de teste.
- O `inventario.py` dá os quatro resultados esperados e tem as três linhas sobre o erro da primeira lista.

![Rodapé](../../imagens/rodape.png)
