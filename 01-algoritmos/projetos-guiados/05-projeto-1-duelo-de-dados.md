![Cabeçalho](../../imagens/cabecalho.png)

# Projeto 1: Duelo de dados

Dois jogadores escolhem números entre 1 e 6, durante um máximo de cinco rondas. O algoritmo diz quem ganhou cada ronda e quem ganhou o duelo. Este projeto leva um problema do enunciado até um algoritmo testado, com o processo que a avaliação vai pedir. Faz-se com o professor ao quadro, e o fim pode passar para a aula seguinte. Só precisas do caderno e de um lápis. Para rever: os guias [01](../01-do-enunciado-ao-problema.md), [02](../02-estado-sequencia-representacoes.md), [03](../03-decisoes-e-validacao.md) e [04](../04-repeticao-e-arrays.md).

## O jogo

> Dois jogadores disputam um duelo com um máximo de cinco rondas. Em cada ronda, o jogador 1 escolhe um número inteiro entre 1 e 6 e escreve-o. Depois, o jogador 2 faz o mesmo. Quem escolher o número maior ganha a ronda, e o algoritmo escreve "Ronda para o jogador 1" ou "Ronda para o jogador 2". Se os dois escolherem o mesmo número, escreve "Ronda empatada". O duelo termina logo que um jogador ganhe três rondas, ou depois da quinta ronda. No fim, ganha o duelo quem tiver ganho mais rondas. O algoritmo escreve então "Ganhou o jogador 1" ou "Ganhou o jogador 2".

Por exemplo, numa ronda em que o jogador 1 escolhe 4 e o jogador 2 escolhe 2, o algoritmo escreve "Ronda para o jogador 1".

Lê o enunciado duas vezes. Na segunda, sublinha os números e as mensagens. Sublinha também as palavras que dizem quando acontece cada coisa, como "em cada ronda".

Antes do passo 1, inventa um duelo com o colega do lado. Preparem valores para cinco rondas, em duas colunas. Decidam, só com o enunciado, o que o algoritmo devia escrever em cada ronda e no fim. Guardem esse duelo.

## Passo 1: o contrato

O contrato diz o que o algoritmo tem de fazer, antes de se pensar em como. É dele que vão sair os resultados esperados do passo 2. Num projeto, o contrato ganha duas partes, as condições e as decisões, e os exemplos concretos ficam para o passo 2. Rever: [O contrato diz o que entra, o que sai e que regras há](../01-do-enunciado-ao-problema.md#o-contrato-diz-o-que-entra-o-que-sai-e-que-regras-há).

| Parte do contrato | O que tem de responder |
| --- | --- |
| Entradas | Que valores o algoritmo recebe, quantos são, por que ordem chegam, de que tipo são e entre que limites ficam |
| Saídas | O que o algoritmo escreve e em que momento |
| Restrições | As regras fixas, incluindo os valores que vão ser constantes |
| Condições | As situações diferentes que podem acontecer numa ronda e no fim do duelo |
| Decisões | O que o enunciado não diz, cada coisa numa frase que começa por "Decisão:" |

Responde a estas perguntas antes de o professor avançar:

1. Que valores pode ter cada entrada? Pode aparecer um 0, um 7 ou um 2,5? Que palavras do enunciado te deixam responder a isto?
2. Que números do enunciado nunca mudam de um duelo para outro? Como é que se escreve um valor destes no pseudocódigo?

### O que o enunciado não diz

Pensa em todos os finais possíveis, contando as rondas ganhas de cada jogador. Para um deles, a última frase do enunciado não diz o que escrever. Quando falta informação, não se inventa em silêncio. Pergunta-se a quem escreveu o enunciado, ou toma-se uma decisão e escreve-se. Rever: [Um dado relevante muda a resposta](../01-do-enunciado-ao-problema.md#um-dado-relevante-muda-a-resposta).

3. Que final é esse, e o que decides que o algoritmo escreve? A decisão tem de ser justa para os dois jogadores, e não pode mudar o que o enunciado fixou, como o máximo de cinco rondas.

### A suposição que dispensa a validação

Este projeto não valida os números que os jogadores escrevem, porque a validação entra no projeto 2. O contrato tem de o dizer. Uma **suposição** é uma coisa que o contrato dá como certa e que o algoritmo não verifica. Escreve-se nas entradas. Aqui, o contrato assume que os jogadores cumprem o combinado, e as entradas fora disso não estão cobertas.

A decisão escolhe o que o algoritmo faz numa situação que pode acontecer. A suposição diz que uma situação não vai acontecer, e porquê.

Antes de passares ao passo seguinte: o contrato tem as cinco partes, a decisão começa por "Decisão:" e a suposição está nas entradas.

## Passo 2: a tabela de casos esperados, antes do algoritmo

Testar é comparar o que o algoritmo escreve, o **resultado obtido**, com o que devia escrever, o **resultado esperado**. O esperado calcula-se agora, a partir do enunciado e do contrato. Calculado depois, seria o algoritmo a concordar consigo próprio. Rever: [Escolher os casos de teste](../03-decisoes-e-validacao.md#escolher-os-casos-de-teste).

Cada caso é um duelo inteiro. Escreve cada ronda como um par, com o valor do jogador 1 primeiro, como (4, 2). Prepara cinco pares. Se alguém chegar às três vitórias antes, os pares seguintes ficam por ler.

O resultado esperado é a mensagem de cada ronda jogada e a mensagem do fim. As perguntas antes de cada leitura não entram. Para caber na tabela, as rondas abreviam-se: J1, J2 e E, para "Ronda empatada". Para o calcular, decide cada ronda pelo enunciado e faz um risco ao lado de quem a ganhou. Antes do par seguinte, vê se o duelo já acabou. O duelo que inventaste pode ser um dos casos.

| N.º | Tipo | Entradas preparadas, ronda a ronda | Rondas lidas | Resultado esperado | Porque foi escolhido |
| ---: | --- | --- | ---: | --- | --- |

Cada caso diz de que tipo é:

- um caso normal é um caso típico, dos que se imaginam ao ler o enunciado;
- um caso de fronteira está no sítio onde a resposta muda, ou imediatamente ao lado;
- um caso inválido tem uma entrada que não cumpre o contrato.

Nesta tabela não há casos inválidos, porque o contrato diz que essas entradas não estão cobertas. Este jogo tem fronteiras em três sítios: dentro de cada ronda, nas três vitórias e no fim do duelo. Rever: [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

Responde antes de escreveres os casos:

1. Numa ronda, que par fica exatamente em cima da fronteira entre "Ronda para o jogador 1" e "Ronda para o jogador 2"? E que pares ficam mesmo ao lado, um de cada lado?
2. No fim do duelo, onde é que a resposta muda de um vencedor para o outro? Que duelo fica exatamente em cima dessa fronteira?
3. Que caso escolhes para mostrar que o resultado depende da contagem, e não só da última ronda jogada?

Antes de passares ao passo seguinte: a tabela tem paragens à terceira e à quarta ronda, para os dois jogadores. Tem também casos que chegam à quinta ronda.

## Passo 3: o algoritmo

A tabela do passo 2 é o alvo. Antes da primeira linha, decompõe o problema em três partes: o que vem antes do ciclo, o que se repete e o que vem depois. As palavras que sublinhaste dizem o que vai para cada parte. O professor escreve o algoritmo em pseudocódigo, e tu copias. Se preferires, escreve ao lado o mesmo algoritmo em frases claras. Rever: [As três peças de um ciclo](../04-repeticao-e-arrays.md#as-três-peças-de-um-ciclo).

Responde antes de o professor continuar:

1. `Enquanto` ou `Para`? O enunciado diz quando o duelo termina: em que situações deve o ciclo continuar?
2. O que é que o algoritmo tem de ir guardando ao longo das rondas, para decidir no fim quem ganhou o duelo? Em quantas variáveis, e nascem antes do ciclo ou dentro dele?
3. Dentro do ciclo, a ronda tem três resultados possíveis. Por que ordem fazes as perguntas, e qual dos três fica no `Senão`?

Antes de passares ao passo seguinte: confirma se há algum ramo de um `Se` por onde nenhum caso da tabela passa. Se houver, acrescenta um caso que passe por ele, com o esperado calculado pelo enunciado.

## Passo 4: a tabela de iterações

O professor faz no quadro a tabela de um dos casos, com a turma a dizer cada valor. As colunas são a ronda, cada valor lido, cada contador, a condição e o que acontece durante a volta. Um valor lido durante uma volta só aparece na sua coluna na linha seguinte. Rever: [A tabela de iterações](../04-repeticao-e-arrays.md#a-tabela-de-iterações).

Responde antes da primeira linha:

1. Se só pudesses fazer a tabela de um dos casos, qual escolhias? Porquê?
2. Quantas linhas vai ter a tabela? Porquê esse número, e não o número de rondas?

Antes de passares ao passo seguinte: a tabela tem a linha do último teste, o que dá falso e faz sair do ciclo. Compara a mensagem do fim com o resultado esperado do passo 2.

## Passo 5: executar os outros casos e comparar o obtido com o esperado

A tabela de iterações mostra um caso. Agora executam-se os outros, sem uma tabela inteira para cada um. Segue cada ronda pela cadeia de decisões, anota a mensagem e faz um risco no contador que muda. Executa o que está escrito, e não o que achas que o algoritmo devia fazer. Na aula, cada dois colegas executam um caso, e o professor regista o resultado. Acrescentam-se à tabela as colunas "Resultado obtido" e "Passou?".

Quando um caso falha, o erro pode estar no algoritmo ou no resultado esperado. Nunca copies o obtido para a coluna do esperado.

Responde antes de o professor avançar:

1. Se um dos casos falhar, o que confirmas antes de mexer no algoritmo, e a partir de onde?
2. Todos os casos passarem prova que o algoritmo está certo? Qual dos teus casos apanharia mais erros, se o algoritmo os tivesse?

Antes de passares ao passo seguinte: todos os casos têm o resultado obtido e a coluna "Passou?" preenchida.

## Passo 6: depurar o erro

Depurar é encontrar a causa de um erro e corrigi-la. Este passo faz-se sempre. Se nenhum caso falhou, o professor mostra uma versão do algoritmo com um erro. Guarda as duas versões, a com erro e a corrigida. O registo e o último passo da rotina podem acabar-se no início da aula seguinte. Rever: [Reproduzir a falha com um exemplo mínimo](../01-do-enunciado-ao-problema.md#reproduzir-a-falha-com-um-exemplo-mínimo).

Quem começa costuma mudar uma linha à sorte, até o caso passar. Com método, seguem-se sempre os mesmos cinco passos:

1. Observar e reproduzir o erro. Escreve o caso que falhou, o esperado e o obtido, e executa-o outra vez, devagar.
2. Formular uma hipótese. Uma **hipótese** é uma frase com o que achas que causa o erro, que os valores do trace podem confirmar ou desmentir.
3. Verificar a hipótese. Segue os valores no exemplo mínimo, até à primeira linha da tabela onde uma variável fica diferente do que devia.
4. Corrigir a causa, mudando o mínimo possível. A causa é a instrução que produz o valor errado, ou a que falta.
5. Voltar a testar tudo. Executa outra vez todos os casos da tabela, também os que já passavam. A isto chama-se **teste de regressão**.

Volta-se a testar tudo porque uma correção pode acertar o caso que falhava e estragar outros que estavam certos.

Cada depuração escreve-se num registo de depuração:

| Parte do registo | O que se escreve |
| --- | --- |
| O que se observou | O caso que falhou, o resultado obtido e a mensagem errada; e o exemplo mínimo, com o que ele dá |
| O que se esperava | O resultado esperado desse caso e o do exemplo mínimo, calculado pelo enunciado |
| A causa | A hipótese, e a primeira linha da tabela onde uma variável fica com um valor diferente do que devia |
| A correção | A instrução que mudou, e onde |

Por baixo do registo, numa linha, escreve quantos casos da tabela passam depois da correção.

Responde antes da correção:

1. Como podes simplificar os valores sem mudar a situação que revela o erro? Com o erro, o duelo ainda acaba às três vitórias?
2. A correção que vais escrever explica porque é que o valor ficou errado, ou só acerta o resultado do caso que falhou?

## Antes de terminares

Os projetos 1 e 2 ficam no teu portefólio: uma pasta no computador, ou as páginas do caderno, como o professor indicar. Não contam para a avaliação prática, mas podes consultá-los nela. Se guardares em ficheiros, usa um por peça:

| Peça | Nome do ficheiro |
| --- | --- |
| O enunciado e o contrato, com a suposição e a decisão | `duelo-de-dados-contrato` |
| A tabela de casos, com os resultados obtidos, e a tabela de iterações | `duelo-de-dados-testes` |
| O algoritmo corrigido | `duelo-de-dados-algoritmo` |
| A versão com o erro | `duelo-de-dados-algoritmo-com-erro` |
| O registo de depuração, com a linha do teste de regressão | `duelo-de-dados-registo-depuracao` |

- [ ] O contrato tem as cinco partes, com a suposição e a decisão.
- [ ] A tabela de casos foi escrita antes do algoritmo, e cada caso tem o tipo e a razão da escolha.
- [ ] Cada mensagem do enunciado, e a da decisão, aparece no resultado esperado de pelo menos um caso.
- [ ] Há paragens à terceira e à quarta ronda para os dois jogadores, e casos que chegam à quinta.
- [ ] Nenhum ramo de um `Se` ficou sem caso.
- [ ] A tabela de iterações tem a linha do último teste.
- [ ] Todos os casos têm o resultado obtido e a coluna "Passou?".
- [ ] O registo tem as quatro partes, as duas versões do algoritmo e a linha do teste de regressão.

A seguir vem o [projeto 2, Adivinha o número](05-projeto-2-adivinha-o-numero.md), em pares.

![Rodapé](../../imagens/rodape.png)
