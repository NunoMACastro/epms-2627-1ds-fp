![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Ciclos while e for

Nesta ficha, prevês as voltas de um ciclo e escreves os teus, com `while` e com `for`. Os exercícios 1 a 13 são obrigatórios. Trabalha na pasta `fp-python`, e decide de cabeça o resultado de cada caso antes de o correres. Para rever: o [guia do tema](../04-ciclos-while-e-for.md) e o [laboratório](../laboratorios/04-ciclos-while-e-for-laboratorio.md).

## Prever as voltas

### Exercício 1: Quantas voltas?

Para cada programa, decide, sem o correr, quantas voltas dá o ciclo e o que aparece no ecrã. Depois copia-o para um ficheiro, com o nome que está na primeira linha, e confirma.

a) Quanto vale `vidas` depois do ciclo?

```python
# contagem_vidas.py: escreve as vidas que restam, da última à primeira.
vidas = 3
while vidas > 0:
    print("Vidas:", vidas)
    vidas = vidas - 1
print("Fim do jogo")
```

b) O número 6 chega a aparecer?

```python
# niveis.py: escreve os níveis de um jogo.
for nivel in range(2, 6):
    print("Nível", nivel)
print("Acabaram os níveis")
```

c) Qual é o primeiro número que aparece?

```python
# range_quatro.py: escreve múltiplos de 5.
for i in range(4):
    print(i * 5)
```

d) Acrescenta duas linhas de observação ao programa da alínea a), uma no início do corpo e outra depois do ciclo. Confirma nelas os valores de `vidas` que tinhas previsto. Neste programa, deixa-as ficar.

Rever: [Repetir com `while`](../04-ciclos-while-e-for.md#repetir-com-while), [As duas formas do `Para` e o `range`](../04-ciclos-while-e-for.md#as-duas-formas-do-para-e-o-range) e [Ver as voltas com linhas de observação](../04-ciclos-while-e-for.md#ver-as-voltas-com-linhas-de-observação).

<details>
<summary>Pista</summary>

Faz a tabela de iterações de cabeça, uma linha por volta. No `while`, não te esqueças do teste que dá `False`.

</details>

## Repetir com `while`

### Exercício 2: A contagem decrescente

Escreve o script `contagem.py`, que pergunta por que número começa a contagem, e depois conta até ao 1, um número por linha. No fim, escreve `Partida!`. Com 3, aparecem 3, 2, 1 e `Partida!`. Experimenta-o também com 1 e com 0.

Rever: [As três peças de um ciclo](../04-ciclos-while-e-for.md#as-três-peças-de-um-ciclo).

### Exercício 3: O volume

O volume de um telemóvel vai de 0 a 100. Escreve o script `volume.py`, que pergunta o volume e volta a perguntar até ele servir. No fim, mostra uma linha como `Volume: 40`. Testa-o, numa só execução, com 150, -5 e 40, e depois com 0 e com 100.

Rever: [A validação repetida pede o valor outra vez](../04-ciclos-while-e-for.md#a-validação-repetida-pede-o-valor-outra-vez).

### Exercício 4: O vídeo viral

Um vídeo começa com 100 visualizações, e o número duplica todos os dias. Escreve o script `viral.py`, que conta quantos dias passam até o vídeo ter 5000 visualizações ou mais, e mostra `Dias: 6`. Muda depois as 5000 para 100, e confirma que mostra `Dias: 0`.

Rever: [As três peças de um ciclo](../04-ciclos-while-e-for.md#as-três-peças-de-um-ciclo) e [O contador e o acumulador](../04-ciclos-while-e-for.md#o-contador-e-o-acumulador).

### Exercício 5: O número de jogadores

Um jogo de tabuleiro joga-se com 2 a 6 jogadores, incluindo o 2 e o 6. Escreve o script `jogadores_ciclo.py`, que pergunta quantos jogadores há. Enquanto o número não der, escreve "Esse número não dá. Escreve de 2 a 6:" e pergunta outra vez. Quando o número for aceite, escreve uma linha como "Jogo para 4 jogadores". No fim, escreve também quantas respostas foram recusadas, como "Respostas recusadas: 2".

Experimenta-o com estas entradas:

| Valores escritos, por ordem |
| --- |
| 4 |
| 2 |
| 6 |
| 1, 7, 4 |

Rever: [A validação repetida pede o valor outra vez](../04-ciclos-while-e-for.md#a-validação-repetida-pede-o-valor-outra-vez) e [O contador e o acumulador](../04-ciclos-while-e-for.md#o-contador-e-o-acumulador).

<details>
<summary>Pista</summary>

Para contar as respostas recusadas, pensa em que linha do programa sabes que uma resposta foi recusada.

</details>

### Exercício 6: A pizza

Vais dividir uma pizza com os amigos, e cada um diz quantos euros põe. Escreve o script `pizza.py`, que lê o valor de cada amigo, um número inteiro, até aparecer o 0. No fim, mostra quanto se juntou. Com 3, 5, 2 e 0, mostra `Juntaram 10 euros`. Experimenta-o também com o 0 logo à primeira.

Rever: [Ler até à sentinela](../04-ciclos-while-e-for.md#ler-até-à-sentinela) e [O contador e o acumulador](../04-ciclos-while-e-for.md#o-contador-e-o-acumulador).

### Exercício 7: O carrinho da loja do jogo

Na loja de um jogo, compras itens com moedas, e tens 500 moedas. Todos os itens da loja custam pelo menos 1 moeda. Escreve o script `carrinho.py`, que pede o preço de cada item que queres comprar, até escreveres 0. No fim, mostra quantos itens tens no carrinho e o total. Depois diz se as tuas moedas chegam e quantas sobram, ou que não chegam e quantas faltam.

Experimenta-o com estes casos:

| Preços escritos, por ordem |
| --- |
| 120, 250, 80, 0 |
| 300, 250, 0 |
| 500, 0 |
| 0 |

Num comentário no início do script, explica numa frase porque é que o 0 pode ser a sentinela deste programa.

Rever: [Ler até à sentinela](../04-ciclos-while-e-for.md#ler-até-à-sentinela) e [O contador e o acumulador](../04-ciclos-while-e-for.md#o-contador-e-o-acumulador).

<details>
<summary>Pista</summary>

O que muda em relação à bilheteira do guia é o que fazes depois do ciclo.

</details>

## Repetir com `for`

### Exercício 8: As flexões

Escreve o script `flexoes.py`, que pergunta quantas flexões vais fazer e as conta, uma por linha, a partir da 1. Com 3, escreve `Flexão 1`, `Flexão 2` e `Flexão 3`. Experimenta-o também com 1 e com 0.

Rever: [Contar voltas com `for` e `range`](../04-ciclos-while-e-for.md#contar-voltas-com-for-e-range) e [Um `for` com um número lido do teclado](../04-ciclos-while-e-for.md#um-for-com-um-número-lido-do-teclado).

### Exercício 9: O mealheiro

No primeiro dia, guardas 1 euro no mealheiro. No segundo dia, guardas 2 euros, no terceiro, 3, e assim por diante. Escreve o script `mealheiro.py`, que pergunta durante quantos dias o vais fazer e mostra quanto tens no fim. Com 4 dias, são 10 euros. Experimenta-o também com 1 e com 0.

Rever: [Um `for` com um número lido do teclado](../04-ciclos-while-e-for.md#um-for-com-um-número-lido-do-teclado) e [O contador e o acumulador](../04-ciclos-while-e-for.md#o-contador-e-o-acumulador).

### Exercício 10: O quiz

Fizeste um quiz de 5 perguntas. Escreve o script `quiz_certas.py`, que pergunta, para cada uma delas, se acertaste. A pessoa responde `s` ou `n`. No fim, mostra quantas acertaste, numa linha como `Certas: 3`. Experimenta-o com s, n, s, s e n, e depois com cinco n.

Rever: [Contar voltas com `for` e `range`](../04-ciclos-while-e-for.md#contar-voltas-com-for-e-range) e [Contar só algumas voltas](../04-ciclos-while-e-for.md#contar-só-algumas-voltas).

### Exercício 11: Os cromos repetidos

Escreve o script `pacotes.py`, que pergunta quantos pacotes de cromos abriste e quantos repetidos saíram em cada um. No fim, mostra a média de repetidos por pacote. Com 3 pacotes, de 2, 0 e 4 repetidos, mostra `Média: 2.0`. Com 0 pacotes, mostra `Sem pacotes, não há média.`.

Rever: [Um `for` com um número lido do teclado](../04-ciclos-while-e-for.md#um-for-com-um-número-lido-do-teclado) e [A média, só quando há valores](../04-ciclos-while-e-for.md#a-média-só-quando-há-valores).

### Exercício 12: O treino de lançamentos

Num treino de basquetebol, fazes séries de 10 lançamentos ao cesto. Uma série é boa quando marcas 7 cestos ou mais. Escreve o script `lancamentos.py`, que pergunta quantas séries fizeste e depois quantos cestos marcaste em cada uma, como "Cestos da série 1?". Quem usa o programa escreve sempre um número de 0 a 10. No fim, o script mostra quatro coisas:

- o total de cestos;
- quantas séries foram boas;
- quantos lançamentos falhaste, ao todo;
- a média de cestos por série. Se não fizeste nenhuma série, uma frase a dizer que não há média.

Experimenta-o com 4 séries de 8, 5, 7 e 10 cestos, com 0 séries, e com 1 série de 6 cestos.

Rever: [Um `for` com um número lido do teclado](../04-ciclos-while-e-for.md#um-for-com-um-número-lido-do-teclado), [Contar só algumas voltas](../04-ciclos-while-e-for.md#contar-só-algumas-voltas) e [A média, só quando há valores](../04-ciclos-while-e-for.md#a-média-só-quando-há-valores).

<details>
<summary>Pista</summary>

Quantos lançamentos fizeste, ao todo?

</details>

## Tudo junto

### Exercício 13: Encontrar o erro

O script `recompensas.py` devia escrever a recompensa de cada dia de uma semana num jogo. Quem entra todos os dias ganha 10 moedas no dia 1, 20 no dia 2, e assim por diante, sempre mais 10. No fim, devia escrever o total da semana. Tem três erros, de propósito.

```python
# recompensas.py: escreve a recompensa de cada dia de uma semana e o total da semana.
# Este script tem três erros, de propósito.
DIAS = 7
MOEDAS_POR_DIA = 10

total = 0
for dia in Range(1, DIAS + 1):
    moedas = DIAS * MOEDAS_POR_DIA
    print("Dia", dia, "dá", moedas, "moedas")
    total = moedas
print("Total da semana:", total, "moedas")
```

O ecrã devia ser este:

```text
Dia 1 dá 10 moedas
Dia 2 dá 20 moedas
Dia 3 dá 30 moedas
Dia 4 dá 40 moedas
Dia 5 dá 50 moedas
Dia 6 dá 60 moedas
Dia 7 dá 70 moedas
Total da semana: 280 moedas
```

Copia o script para o ficheiro `recompensas.py` e corrige-o, mudando o mínimo possível, até o ecrã ser igual ao esperado. Depois muda `DIAS` para 3 e confirma que o total é 60. No fim do ficheiro, escreve só sobre o erro do total da semana, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro) e [Ver as voltas com linhas de observação](../04-ciclos-while-e-for.md#ver-as-voltas-com-linhas-de-observação).

<details>
<summary>Pista</summary>

Dois dos erros não dão mensagem nenhuma: só os encontras se comparares o ecrã com o esperado, linha a linha. Uma linha de observação pode ajudar.

</details>

## Desafios

### Desafio 1: O adivinha o número em Python

Escreve o script `adivinha.py`, que traduz para Python o teu algoritmo do [projeto 2, Adivinha o número](../../01-algoritmos/projetos-guiados/05-projeto-2-adivinha-o-numero.md), que tens no portefólio. Usa os casos da tua tabela de casos esperados do projeto, e confirma que o programa dá o mesmo que o algoritmo. Se o teu algoritmo usa `Parar`, troca-o por uma bandeira, porque o `Parar` só chega ao Python no tema seguinte.

As mensagens do enunciado do projeto têm de aparecer palavra por palavra, como "Acertaste à tentativa 3!", sem nenhum espaço antes do ponto de exclamação. Com o `print` e as vírgulas, isso não acontece. Rever: [Juntar textos com `+` e `str`](../02-dados-e-interacao.md#juntar-textos-com--e-str) e [A validação repetida pede o valor outra vez](../04-ciclos-while-e-for.md#a-validação-repetida-pede-o-valor-outra-vez).

### Desafio 2: O mesmo ciclo com `while`

Escreve o `lancamentos_while.py`, que faz o mesmo que o `lancamentos.py` do exercício 12, mas com um ciclo `while` no lugar do `for`. Nos três casos do exercício 12, os dois scripts têm de dar o mesmo. Num comentário no início do `lancamentos_while.py`, responde a duas perguntas.

a) Quais são as três peças do teu `while`: a inicialização, a condição e a atualização?

b) Qual dos dois ciclos preferes para este problema, e porquê? Responde numa ou duas frases.

## Critérios de conclusão

- Confirmaste no computador as tuas previsões do exercício 1, e o `contagem_vidas.py` tem as linhas de observação.
- Os scripts dos exercícios 2 a 12 dão o resultado certo em todos os casos de teste. O `carrinho.py` tem o comentário sobre a sentinela.
- O `recompensas.py` dá o ecrã certo, também com `DIAS` a 3, e tem as três linhas sobre o erro do total.

![Rodapé](../../imagens/rodape.png)
