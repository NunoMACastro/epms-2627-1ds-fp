![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Funções e modelo integrado

Nesta ficha, lês e chamas funções, escreves as tuas e decides que funções um problema precisa. Os exercícios 1 a 14 são obrigatórios. Trabalha em papel, e guarda as respostas, porque há exercícios que continuam outros. Para rever: o [guia do tema](../05-funcoes-e-modelo-integrado.md).

## Ler e chamar

### Exercício 1: Ler uma função

```text
Função maior(a, b)
    Se a > b
        devolver a
    Senão
        devolver b
```

a) O que devolve `maior(7, 12)`? E `maior(12, 7)`? E `maior(5, 5)`?

b) Que valor fica em `x` depois de `int x = maior(4, 9) + maior(2, 1)`?

c) Escreve o contrato desta função. Tem de dizer o que acontece quando os dois números são iguais.

Rever: [Escrever uma função](../05-funcoes-e-modelo-integrado.md#escrever-uma-função) e [`devolver`](../05-funcoes-e-modelo-integrado.md#devolver).

<details>
<summary>Pista</summary>

Substitui `a` e `b` pelos argumentos e segue o `Se`. Na alínea b), resolve cada chamada sozinha e só depois soma.

</details>

### Exercício 2: Parâmetros e argumentos

Uma escola calcula a nota final de uma disciplina com 70% da nota do teste e 30% da nota do trabalho:

```text
Função notaFinal(teste, trabalho)
    devolver teste * 0.7 + trabalho * 0.3
```

a) Quais são os parâmetros desta função? Na chamada `notaFinal(15, 10)`, quais são os argumentos?

b) Calcula o que devolvem `notaFinal(15, 10)` e `notaFinal(10, 15)`.

c) Um aluno teve 15 no teste e 10 no trabalho. Qual das duas chamadas da alínea b) dá a sua nota final? Explica porque é que a outra dá um valor diferente.

Rever: [Chamar uma função](../05-funcoes-e-modelo-integrado.md#chamar-uma-função) e [A ordem dos argumentos conta](../05-funcoes-e-modelo-integrado.md#a-ordem-dos-argumentos-conta).

<details>
<summary>Pista</summary>

Os parâmetros estão no cabeçalho, e os argumentos estão na chamada.

</details>

## Escrever funções

### Exercício 3: Os pontos da equipa

Num torneio, uma vitória vale 3 pontos e um empate vale 1. Escreve a função `pontosDaEquipa(vitorias, empates)`, que devolve os pontos de uma equipa. Com 4 vitórias e 2 empates, devolve 14. Depois escreve as duas linhas do algoritmo principal que a chamam com esses valores e mostram "Pontos: 14".

Rever: [Escrever uma função](../05-funcoes-e-modelo-integrado.md#escrever-uma-função) e [Chamar uma função](../05-funcoes-e-modelo-integrado.md#chamar-uma-função).

### Exercício 4: A montanha-russa

Numa montanha-russa, só pode andar quem tem 140 centímetros ou mais. Escreve a função `podeAndar(altura)`, que devolve `true` a quem pode andar e `false` a quem não pode. Diz o que devolve com 139, 140 e 141.

Rever: [Funções que devolvem `true` ou `false`](../05-funcoes-e-modelo-integrado.md#funções-que-devolvem-true-ou-false).

### Exercício 5: A hora válida

a) Escreve o contrato e a função `horaValida(hora, minuto)`. Devolve `true` se a hora estiver entre 0 e 23 e os minutos entre 0 e 59, incluindo os extremos. Devolve `false` em todos os outros casos.

b) Olha para estas seis horas: 23:59, 24:00, 12:60, 0:00, -1:30 e 10:-1. As duas últimas têm um número negativo, a hora -1 e os minutos -1. Antes de seguires a tua função, decide a partir do enunciado se cada uma é válida. Depois diz o que a tua função devolve para cada uma, e confirma que dá o que decidiste.

Rever: [Funções que devolvem `true` ou `false`](../05-funcoes-e-modelo-integrado.md#funções-que-devolvem-true-ou-false).

<details>
<summary>Pista</summary>

Escreve primeiro uma condição só para a hora, e outra só para os minutos. Depois pensa numa hora como 10:75, em que a hora está bem e os minutos não.

</details>

## Funções com arrays

### Exercício 6: A soma

Escreve a função `soma(valores)`, que recebe um array de números e devolve a soma deles. `soma([4, 0, 6])` devolve 10, e `soma([])` devolve 0.

Rever: [Funções que recebem arrays](../05-funcoes-e-modelo-integrado.md#funções-que-recebem-arrays).

### Exercício 7: Contar os pares

Vais escrever a função `contarPares(numeros)`, que recebe um array de números inteiros e devolve quantos deles são pares. Um número é par quando o resto da divisão por 2 é 0.

a) Antes de escreveres a função, escreve o seu contrato. Dá exemplos para `[4, 7, 10, 3]`, para `[]` e para `[5]`, com o valor devolvido contado à mão.

b) Escreve a função.

c) Faz o trace da chamada `contarPares([4, 7, 10, 3])` em tabela própria, com uma linha por volta. A tabela já tem as duas primeiras linhas. Completa as outras com a tua função. Se o teu contador ou a tua variável do ciclo tiverem outro nome, usa esse nome na coluna. No fim, escreve o valor que a função devolve.

| Volta | numero | A condição do teu `Se` dá | pares no fim da volta |
| --- | ---: | --- | ---: |
| antes do ciclo | sem valor | nenhuma | 0 |
| 1.ª | 4 | `true` | 1 |
| 2.ª | | | |
| 3.ª | | | |
| 4.ª | | | |

Rever: [Funções que recebem arrays](../05-funcoes-e-modelo-integrado.md#funções-que-recebem-arrays), [O trace de uma chamada](../05-funcoes-e-modelo-integrado.md#o-trace-de-uma-chamada) e [Operadores aritméticos](../02-estado-sequencia-representacoes.md#operadores-aritméticos).

<details>
<summary>Pista</summary>

Que operação do guia 02 te dá o resto de uma divisão? O que tem de entregar a função, no fim do ciclo?

</details>

### Exercício 8: A mesma função, duas contagens

As temperaturas máximas de seis dias seguidos ficaram neste array:

```text
temperaturas = [18, 25, 31, 22, 35, 28]
```

a) Escreve o contrato e a função `contarAcima(valores, limiar)`. Recebe um array e um número, e devolve quantos valores do array são maiores do que esse número.

b) Conta à mão, no array, quantos dias tiveram mais de 30 graus e quantos tiveram mais de 25 graus. Depois escreve as linhas do algoritmo principal que mostram as duas contagens, chamando a mesma função duas vezes.

c) Explica, numa ou duas frases, o que mudou entre as duas chamadas. Porque é que não foi preciso mudar nada dentro da função?

Rever: [Funções que recebem arrays](../05-funcoes-e-modelo-integrado.md#funções-que-recebem-arrays) e [Chamar uma função](../05-funcoes-e-modelo-integrado.md#chamar-uma-função).

<details>
<summary>Pista</summary>

A condição compara cada valor com o que chegou pelo parâmetro.

</details>

## Decompor um problema

### Exercício 9: Que funções são precisas?

> Num jogo de minigolfe, ganha quem precisar de menos tacadas. O total de cada jogador ficou num array: `tacadas = [42, -1, 38, 51, -1, 40]`. O -1 quer dizer que o jogador desistiu. Queres saber quantos jogadores acabaram o jogo, qual foi o melhor resultado e se houve alguma desistência.

Decide que funções escrevias para responder às três perguntas. Não as escrevas: faz uma tabela com uma linha por função.

| Função, com os parâmetros | Recebe | Devolve | A chamada, e o que dá com este array |
| --- | --- | --- | --- |

Diz também qual das tuas funções precisa de uma pré-condição, e porquê.

Rever: [Decompor um problema em funções](../05-funcoes-e-modelo-integrado.md#decompor-um-problema-em-funções) e [Decompor em funções](../05-funcoes-e-modelo-integrado.md#decompor-em-funções).

<details>
<summary>Pista</summary>

Cada pergunta do enunciado pede uma resposta de um tipo: um número, ou então `true` ou `false`. Para a pré-condição, imagina um jogo em que todos desistiram.

</details>

### Exercício 10: O dossiê da semana de passos

> Uma aplicação do telemóvel guardou os passos dados em cada dia de uma semana: `passos = [8200, 0, 10300, 7500, 12000, 6000, 5000]`. O objetivo diário é passar dos 8000 passos. O algoritmo mostra a média de passos por dia, a contar também os dias sem passos, e em quantos dias o objetivo foi cumprido. Se houver algum dia com 0 passos, escreve também "Houve pelo menos um dia sem passos".

Faz as três primeiras partes do dossiê deste problema. O algoritmo fica para o exercício 11, e os testes para o desafio 3. Não precisas de escrever aqui nenhuma função.

a) Análise. Escreve o contrato do problema, com as entradas, as saídas e as restrições. Calcula à mão o resultado esperado para a semana do enunciado.

b) Decomposição. O algoritmo precisa de três funções, e a primeira é a `media` do guia. Decide as outras duas. Uma já a escreveste num exercício anterior. A outra ainda não a escreveste, e tem de servir para procurar qualquer valor, e não só o 0. Completa a tabela, com o que cada uma recebe e o que devolve. Na última coluna, escreve a chamada que dá o que o algoritmo tem de saber, com os argumentos.

| Função, com os parâmetros | Recebe | Devolve | A chamada neste problema |
| --- | --- | --- | --- |
| `media(valores)` | um array de números, com pelo menos um elemento | a média desses números | `media(passos)` |
| | | | |
| | | | |

c) Contratos. Escreve o contrato da função nova, com dois exemplos. O da `media` está no guia, e o da outra já o escreveste.

Rever: [O dossiê do problema](../05-funcoes-e-modelo-integrado.md#o-dossiê-do-problema), [Decompor um problema em funções](../05-funcoes-e-modelo-integrado.md#decompor-um-problema-em-funções), [Funções que recebem arrays](../05-funcoes-e-modelo-integrado.md#funções-que-recebem-arrays) e [O contrato do problema](../05-funcoes-e-modelo-integrado.md#o-contrato-do-problema).

<details>
<summary>Pista</summary>

O algoritmo tem de saber três coisas, e cada função responde a uma. De que argumentos precisa cada uma? O array do enunciado cumpre a pré-condição de `media`?

</details>

### Exercício 11: O algoritmo do dossiê

Continua o exercício 10.

a) Escreve a função nova, com o contrato que escreveste.

b) Escreve o algoritmo principal, que chama as três funções e mostra os resultados. Usa uma constante para o objetivo. Não precisas de copiar as outras duas funções.

Rever: [O algoritmo principal](../05-funcoes-e-modelo-integrado.md#o-algoritmo-principal) e [`devolver` dentro do ciclo, no sítio errado](../05-funcoes-e-modelo-integrado.md#devolver-dentro-do-ciclo-no-sítio-errado).

## Corrigir e melhorar

### Exercício 12: Encontrar o erro

Esta função devia devolver o preço, em euros, de um bilhete de cinema. Custa 3 euros para quem tem menos de 12 anos e 4 euros para quem tem 65 anos ou mais. Para as outras idades custa 6 euros.

```text
Função precoBilhete(idade)
    Se idade < 12
        devolver 3
    Senão se idade > 12 e idade < 65
        devolver 6
    Senão se idade >= 65
        devolver 4
```

Usa as chamadas `precoBilhete(40)` e `precoBilhete(12)` como exemplos.

Depurar é encontrar a causa de um erro e corrigi-la. Esta função tem um erro. Procura-o pela ordem que o guia dá no início de "Erros frequentes", e escreve o que encontrares num registo de depuração, com quatro partes:

- o que se observou: a chamada que mostra o erro e o que acontece nessa chamada;
- o que se esperava: o que a função devia devolver nessa chamada, tirado do enunciado;
- a causa: primeiro, numa frase, o que achas que causa o erro; depois, a linha do trace da chamada que o confirma;
- a correção: a função corrigida, mudando o mínimo possível.

Depois volta a fazer as duas chamadas com a função corrigida, e confirma que as duas dão o esperado.

Rever: [Erros frequentes](../05-funcoes-e-modelo-integrado.md#erros-frequentes) e [O trace de uma chamada](../05-funcoes-e-modelo-integrado.md#o-trace-de-uma-chamada).

<details>
<summary>Pista</summary>

Escreve primeiro o que a função devia devolver em cada chamada, tirado do enunciado. Depois faz o trace, em tabela própria, com uma coluna para cada condição, da chamada que não dá o esperado.

</details>

### Exercício 13: Menos voltas

A função `maximo(valores)` percorre o array uma vez e devolve o maior valor. Este algoritmo conta em quantas rondas fizeste a tua melhor pontuação:

```text
pontos = [30, 50, 20, 50, 40]
int vezes = 0
Para cada valor em pontos
    Se valor == maximo(pontos)
        vezes = vezes + 1
Escreve: "Rondas com a melhor pontuação: ", vezes
```

a) Conta as voltas que este algoritmo dá ao todo, as do ciclo e as de dentro da função.

b) Escreve outra versão, com o mesmo resultado e menos voltas, e conta-as.

Rever: [Duas soluções certas, uma mais eficiente](../05-funcoes-e-modelo-integrado.md#duas-soluções-certas-uma-mais-eficiente).

### Exercício 14: Uma chamada dentro de outra

Volta à semana de passos do exercício 10. Compara agora cada dia com a média da semana, e não com o objetivo: quantos dias ficaram acima da média?

a) Responde com uma só linha do algoritmo principal, sem escreveres nenhum ciclo. Usa duas das funções do exercício 10, uma chamada dentro da outra.

b) Quantas voltas dão as duas funções, ao todo? Quantas seriam, ao todo, se a média se calculasse outra vez para cada dia?

c) Quantos dias são?

Rever: [Chamar uma função](../05-funcoes-e-modelo-integrado.md#chamar-uma-função) e [Duas soluções certas, uma mais eficiente](../05-funcoes-e-modelo-integrado.md#duas-soluções-certas-uma-mais-eficiente).

## Desafios

### Desafio 1: A hora no algoritmo principal

Continua o exercício 5. Escreve as linhas do algoritmo principal que leem uma hora e uns minutos. Escrevem "Hora válida" ou "Hora inválida", e usam a tua função `horaValida` num `Se`.

### Desafio 2: Outra função para depurar

Esta função devia devolver o total de golos marcados por uma equipa num torneio, com os golos de cada jogo guardados num array. Tem um erro. Escreve o registo de depuração, com as quatro partes do exercício 12. Depois volta a fazer as duas chamadas com a função corrigida.

```text
Função totalGolos(golosPorJogo)
    int total = 0
    Para cada golos em golosPorJogo
        total = golos
    devolver total
```

Usa as chamadas `totalGolos([2, 0, 3])` e `totalGolos([4])` como exemplos.

### Desafio 3: Os testes do dossiê

Continua o exercício 11. Com este desafio, o dossiê fica com as cinco partes. Começa por fazer à mão as chamadas dos exemplos dos contratos: são os testes de cada função.

a) Teste completo. Faz o teste completo, chamada a chamada, para a semana do enunciado. Confirma que dá o que previste na alínea a) do exercício 10. Escolhe tu como mostras cada chamada: em tabela própria, como no teste completo do exemplo guiado, ou só com as voltas e o valor devolvido.

b) Um segundo caso. Escolhe outro caso, com só 3 dias e nenhum dia a zero. Escolhe-o de maneira a testar mais uma coisa que a semana do enunciado não testa, e escreve qual. Calcula à mão o resultado esperado, e confirma que o algoritmo o dá.

## Critérios de conclusão

- No exercício 1, disseste os quatro valores, e o contrato diz o que acontece quando os dois números são iguais.
- No exercício 2, apontaste os parâmetros e os argumentos, e explicaste com as duas contas porque é que a ordem conta.
- As funções dos exercícios 3, 4 e 6 devolvem o que o enunciado pede, em todos os casos.
- No exercício 5, escreveste o contrato, decidiste as seis horas a partir do enunciado, e a função dá o que decidiste.
- No exercício 7, contaste à mão os três exemplos antes de escrever a função, e o trace confirma o primeiro.
- No exercício 8, escreveste o contrato, contaste à mão os dias acima de cada limiar e chamaste a mesma função duas vezes. A explicação fala do argumento.
- No exercício 9, a tabela responde às três perguntas, e disseste que função precisa de uma pré-condição.
- No exercício 10, o dossiê tem a análise, com o resultado calculado à mão. A tabela tem as duas funções que decidiste, e escreveste o contrato da função nova.
- No exercício 11, o algoritmo principal chama as três funções e mostra o que a análise previu.
- No exercício 12, o registo tem as quatro partes, e a função corrigida dá o esperado nas duas chamadas.
- No exercício 13, as duas versões dão o mesmo resultado, e contaste as voltas de cada uma.
- No exercício 14, respondeste com uma só linha, contaste as voltas das duas maneiras e disseste quantos dias são.
- As tuas funções devolvem o resultado em todos os caminhos, e só usam os seus parâmetros, variáveis e constantes.

![Rodapé](../../imagens/rodape.png)
