![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Seleção

Nesta ficha, prevês o resultado de comparações e escreves programas que decidem, com `if`, `elif`, `else` e `match`. Os exercícios 1 a 12 são obrigatórios. Trabalha na pasta `fp-python`, e calcula de cabeça o resultado de cada caso antes de o correres. Para rever: o [guia do tema](../03-selecao.md) e o [laboratório](../laboratorios/03-selecao-laboratorio.md).

## Uma decisão

### Exercício 1: Prever na consola

Na consola do Python, escreve estas três linhas, que guardam três valores:

```text
>>> vidas = 2
>>> moedas = 150
>>> nome = "Rita"
```

Para cada linha da tabela, prevê o resultado, `True` ou `False`, e só depois a escreves para confirmar.

| Linha |
| --- |
| `vidas > 0` |
| `vidas == 3` |
| `vidas != 3` |
| `moedas >= 150` |
| `moedas > 150` |
| `vidas > 0 and moedas >= 200` |
| `vidas == 0 or moedas >= 100` |
| `not (moedas >= 150)` |
| `nome == "rita"` |

Em cada linha em que te enganaste, descobre o que o Python fez e porquê.

Rever: [As comparações dão `True` ou `False`](../03-selecao.md#as-comparações-dão-true-ou-false) e [Juntar condições com `and`, `or` e `not`](../03-selecao.md#juntar-condições-com-and-or-e-not).

<details>
<summary>Pista</summary>

Com 150 moedas, pensa em qual dos dois sinais, o `>=` ou o `>`, inclui o próprio 150. No `and`, basta uma parte falsa para o resultado ser `False`; no `or`, basta uma verdadeira para ser `True`.

</details>

### Exercício 2: A vida extra

Num jogo, quem chega ao fim do nível com 1000 pontos ou mais ganha uma vida extra. Escreve o script `vida_extra.py`, que pergunta os pontos. Se chegarem, escreve "Ganhaste uma vida extra!". No fim, escreve sempre "Boa sorte no próximo nível.". Experimenta-o com 999, 1000 e 1001.

Rever: [Decidir com `if`](../03-selecao.md#decidir-com-if).

### Exercício 3: A montanha-russa

Para andar numa montanha-russa, é preciso ter pelo menos 140 centímetros de altura. Escreve o script `montanha_russa.py`, que pergunta a altura, em centímetros, e escreve "Podes andar." ou "Ainda não tens altura para andar.". Experimenta-o com 139, 140 e 141.

Rever: [Dois caminhos, com `if` e `else`](../03-selecao.md#dois-caminhos-com-if-e-else).

### Exercício 4: O tempo de ecrã

O telemóvel deixa marcar um limite diário para uma aplicação. O limite desta é de 120 minutos. Escreve o script `tempo_ecra.py`, que pergunta quantos minutos passaste hoje na aplicação, um número inteiro. Se chegaste ao limite, ou já o passaste, escreve "Chegaste ao limite de hoje. Faz uma pausa.". Se não, escreve quantos minutos ainda podes usar, numa linha como "Minutos que ainda podes usar hoje: 45". Guarda o limite numa constante.

Experimenta-o com 0, 119, 120 e 150 minutos. Estes casos ainda não chegam para a fronteira, que se testa com o valor de baixo, o da fronteira e o de cima. Acrescenta o que falta e experimenta-o também.

Rever: [Dois caminhos, com `if` e `else`](../03-selecao.md#dois-caminhos-com-if-e-else) e [Os casos de fronteira escolhem-se antes de correr](../03-selecao.md#os-casos-de-fronteira-escolhem-se-antes-de-correr).

## Mais de dois caminhos

### Exercício 5: O som

Escreve o script `som.py`, que pergunta o volume de um telemóvel, de 0 a 100. Com 0, escreve "Sem som". Abaixo de 50, escreve "Som baixo". Com 50 ou mais, escreve "Som alto". Podes supor que o volume está sempre entre 0 e 100. Experimenta-o com 0, 1, 49, 50 e 51.

Rever: [Mais de dois caminhos, com a cadeia `elif`](../03-selecao.md#mais-de-dois-caminhos-com-a-cadeia-elif).

### Exercício 6: O escalão do jogador

Num jogo online, o escalão de um jogador depende dos pontos de experiência que tem, um número inteiro. Com menos de 1000 pontos, o escalão é Bronze. De 1000 a 2499 pontos, é Prata. Com 2500 pontos ou mais, é Ouro. Um número negativo de pontos é inválido, e o programa escreve "Pontos inválidos" em vez de um escalão. Escreve o script `escalao.py`, que lê os pontos e escreve só o nome do escalão, como "Prata".

Experimenta-o com -1, 0, 999, 1000, 2499 e 2500 pontos. Estes casos ainda não chegam para as fronteiras. Acrescenta os que faltam e experimenta-os também. Junto de cada ramo da cadeia, escreve num comentário que casos de teste passam por ele.

Rever: [Mais de dois caminhos, com a cadeia `elif`](../03-selecao.md#mais-de-dois-caminhos-com-a-cadeia-elif) e [Validar os valores antes de os usar](../03-selecao.md#validar-os-valores-antes-de-os-usar).

<details>
<summary>Pista</summary>

Desenha primeiro a reta dos pontos, com as regiões e as fronteiras, como no [guia 03 da algoritmia](../../01-algoritmos/03-decisoes-e-validacao.md#desenhar-a-reta-e-marcar-as-regiões). A ordem das condições na cadeia conta.

</details>

### Exercício 7: O robô aspirador

Um robô aspirador recebe um comando de uma letra. O `f` manda andar para a frente, e o `t` para trás. O `e` manda virar à esquerda, e o `d` à direita. Escreve o script `robo.py`, que lê o comando e escreve o que o robô vai fazer, como "A andar para a frente.". Para qualquer outra letra, escreve "Comando desconhecido.". Usa o `match`.

Os casos de teste escolhes tu: cada ramo do `match` tem de se executar pelo menos uma vez, também o do `case _`. Experimenta o script com eles.

Este exercício precisa do Python 3.10 ou mais recente, por causa do `match`.

Rever: [Escolher entre valores certos com `match`](../03-selecao.md#escolher-entre-valores-certos-com-match).

<details>
<summary>Pista</summary>

Se todos os comandos caírem no `case _`, ou se o Python recusar um `case`, compara o teu com os do `outra_vez.py` do guia.

</details>

## Juntar condições

### Exercício 8: A sala de jogos

A sala de jogos da escola está aberta às horas que vão das 14 às 17, incluindo as 14 e as 17. Escreve o script `sala_jogos.py`, que pergunta que horas são, só com o número da hora, e escreve "Aberta" ou "Fechada". Usa uma só condição. Experimenta-o com 13, 14, 15, 16, 17 e 18.

Rever: [Juntar condições com `and`, `or` e `not`](../03-selecao.md#juntar-condições-com-and-or-e-not).

### Exercício 9: O modo difícil

Num jogo, o modo difícil fica desbloqueado quando já acabaste a história, ou quando tens 30 estrelas ou mais. Escreve o script `modo_dificil.py`. Primeiro, pergunta se já acabaste a história, e a pessoa responde `s` ou `n`, em minúsculas. Depois, pergunta quantas estrelas tens, um número inteiro. No fim, escreve "Modo difícil desbloqueado!" ou "O modo difícil ainda está bloqueado.".

Experimenta-o com estes casos:

| Acabaste a história? | Estrelas |
| --- | ---: |
| s | 0 |
| n | 30 |
| n | 29 |
| s | 40 |

A fronteira das estrelas ainda não tem todos os casos. Acrescenta o caso que falta e experimenta-o também.

Rever: [As comparações dão `True` ou `False`](../03-selecao.md#as-comparações-dão-true-ou-false) e [Juntar condições com `and`, `or` e `not`](../03-selecao.md#juntar-condições-com-and-or-e-not).

<details>
<summary>Pista</summary>

Pensa no tipo de valor de cada resposta e em qual das leituras precisa de conversão. Depois, lê outra vez a frase do enunciado que diz quando o modo fica desbloqueado.

</details>

### Exercício 10: As estrelas de um filme

Escreve o script `estrelas_filme.py`, que pergunta quantas estrelas dás a um filme, de 1 a 5, incluindo o 1 e o 5. Se o número não servir, escreve só "Avaliação inválida.". Se servir, escreve quantas estrelas faltam para o máximo, numa linha como "Faltam 2 para o máximo". Experimenta-o com 0, 1, 2, 4, 5 e 6.

Rever: [Validar os valores antes de os usar](../03-selecao.md#validar-os-valores-antes-de-os-usar).

### Exercício 11: A média de golos

Escreve o script `media_golos.py`, que pergunta quantos jogos fez a tua equipa e quantos golos marcou ao todo. Se houve jogos, mostra a média de golos por jogo. Se a média passar de 2, escreve também "Grande ataque!". Se não houve jogos, escreve só "Ainda não houve jogos.". Experimenta-o com estes casos:

| Jogos | Golos | O que deve aparecer |
| ---: | ---: | --- |
| 4 | 10 | a média de 2.5 e "Grande ataque!" |
| 4 | 8 | a média de 2.0 |
| 0 | 0 | "Ainda não houve jogos." |

Rever: [Uma conta que só se faz num dos ramos](../03-selecao.md#uma-conta-que-só-se-faz-num-dos-ramos) e [Uma decisão dentro de outra](../03-selecao.md#uma-decisão-dentro-de-outra).

## Tudo junto

### Exercício 12: Encontrar o erro

O script `pocao.py` devia dizer se o jogador pode comprar uma poção na loja de um jogo. A loja só vende a quem está no nível 5 ou acima, e a poção custa 50 moedas. Se o jogador comprar, o script diz com quantas moedas fica. O script tem três erros, de propósito.

```python
# pocao.py: diz se o jogador pode comprar uma poção na loja do jogo e com quantas moedas fica.
# A loja só vende a quem está no nível 5 ou acima.
# Este script tem três erros, de propósito.
PRECO_POCAO = 50
NIVEL_MINIMO = 5

nivel = int(input("Em que nível estás? "))
moedas = input("Quantas moedas tens? ")
if nivel < NIVEL_MINIMO:
    print("A loja só abre no nível 5.")
else if PRECO_POCAO >= moedas:
    print("Compraste a poção. Ficas com", moedas - PRECO_POCAO, "moedas.")
else:
    print("Não tens moedas que cheguem.")
```

Com estes quatro casos, o script certo mostra isto:

| Nível | Moedas | O que deve aparecer |
| ---: | ---: | --- |
| 3 | 100 | A loja só abre no nível 5. |
| 5 | 80 | Compraste a poção. Ficas com 30 moedas. |
| 7 | 50 | Compraste a poção. Ficas com 0 moedas. |
| 6 | 20 | Não tens moedas que cheguem. |

Copia o script para o ficheiro `pocao.py` e corrige-o, mudando o mínimo possível, até dar estes resultados nos quatro casos. O Python para no primeiro erro que encontra. No fim do ficheiro, escreve só sobre o erro que não dá mensagem, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro), [Converter o texto lido num número](../02-dados-e-interacao.md#converter-o-texto-lido-num-número) e [A fronteira trocada](../03-selecao.md#a-fronteira-trocada), um exemplo da rotina escrita.

<details>
<summary>Pista</summary>

A mensagem de um erro aponta para onde o Python deu pelo problema, e a causa pode estar noutra linha. Uma mensagem pode pedir os dois pontos numa linha que já os tem: nesse caso, olha para onde aponta o `^`. Um dos erros não dá mensagem nenhuma: só o encontras se comparares o resultado com a tabela.

</details>

## Desafios

### Desafio 1: As maiúsculas

Experimenta o `modo_dificil.py` com `S`, em maiúscula, e 10 estrelas, e o `robo.py` com `F`, em maiúscula. Descobre porque é que nenhum deles fez o que querias. Depois muda o `modo_dificil.py`, para aceitar a resposta em maiúscula e em minúscula. Experimenta-o com `s`, `S`, `n` e `N`, sempre com 10 estrelas: com `n` e com `N`, o modo continua bloqueado.

Rever: [As comparações dão `True` ou `False`](../03-selecao.md#as-comparações-dão-true-ou-false) e [Juntar condições com `and`, `or` e `not`](../03-selecao.md#juntar-condições-com-and-or-e-not).

### Desafio 2: O ano bissexto

O calendário tem um dia 29 de fevereiro nos anos bissextos. Um ano é bissexto quando é divisível por 4 e não é divisível por 100. Há uma exceção: os anos divisíveis por 400 também são bissextos. Por isso, o ano 2000 foi bissexto, e o 1900 não foi.

Escreve o script `bissexto.py`, que lê um ano e diz se é bissexto. Escreve uma linha como "2024 é bissexto: fevereiro tem 29 dias." ou "2023 não é bissexto: fevereiro tem 28 dias.". Experimenta-o com os anos 2024, 2023, 1900 e 2000.

Rever: [Juntar condições com `and`, `or` e `not`](../03-selecao.md#juntar-condições-com-and-or-e-not).

<details>
<summary>Pista</summary>

"Divisível por 4" quer dizer que o resto da divisão por 4 é 0. Rever: [A divisão inteira e o resto](../02-dados-e-interacao.md#a-divisão-inteira-e-o-resto).

</details>

### Desafio 3: Pedra, papel, tesoura

Dois jogadores escrevem, um de cada vez, `pedra`, `papel` ou `tesoura`, em minúsculas. A pedra ganha à tesoura, a tesoura ganha ao papel, e o papel ganha à pedra. Duas jogadas iguais dão empate. Escreve o script `pedra_papel_tesoura.py`, que lê as duas jogadas e escreve "Empate", "Ganha o jogador 1" ou "Ganha o jogador 2".

Experimenta-o com as nove combinações possíveis de jogadas. Podes supor que os jogadores escrevem sempre uma das três palavras, sem erros.

## Critérios de conclusão

- No exercício 1, experimentaste as nove linhas na consola.
- Os scripts dos exercícios 2 a 11 correm e dão o resultado certo em todos os casos de teste, também nos que acrescentaste ou escolheste.
- O `escalao.py` tem, junto de cada ramo, os casos que passam por ele.
- O `pocao.py` dá os resultados certos nos quatro casos e tem as três linhas sobre o erro que não dá mensagem.

![Rodapé](../../imagens/rodape.png)
