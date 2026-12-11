![Cabeçalho](../imagens/cabecalho.png)

# Rubrica: mini projeto do jogo do galo

## Para que serve

Esta é a grelha do mini projeto do jogo do galo, a [ficha](../02-python/exercicios/06-funcoes-exercicios-galo.md) que fizeste nas aulas do tema 06 de Python. É uma das duas peças da avaliação prática do módulo UC00618, Criar aplicações em linguagem de programação Python. A outra é a mini-aplicação, no fim do módulo.

A grelha diz o que vai ser observado no teu plano, no teu programa e numa conversa com o professor. Diz também o que distingue cada nível. Não diz como se resolve o jogo, e por isso não tem respostas nem código. Recebes esta grelha antes da conversa, para saberes o que vais mostrar.

Observam-se o plano e o programa que levares à conversa, no teu computador. Podes melhorá-los até lá, mas tens de saber explicar tudo o que mudaste.

A avaliação prática é um dos quatro critérios da classificação do módulo, com 40%. A classificação sai do conjunto dos níveis desta grelha e da grelha da mini-aplicação, pelo juízo do professor, sem fórmula.

A ficha deixou-te escolher como se joga e que funções escreves. Podes pedir a casa com a linha e a coluna, ou com um número de 1 a 9. Podes ter uma função para cada verificação ou uma só para todas. Nenhuma escolha vale mais do que outra. Observa-se se o programa faz o que o teu plano diz.

## Os níveis

Cada critério é descrito em quatro níveis. Os critérios não têm pesos entre si, e os níveis não se convertem automaticamente numa nota.

| Nível | Quer dizer |
| --- | --- |
| Não demonstrado | O plano, o programa e a conversa ainda não mostram esta competência, ou mostram um erro que a impede |
| Com apoio | A competência aparece só em parte, ou, na conversa, só apareceu depois de uma pista do professor que foi além de esclarecer a pergunta |
| Funcional | A competência aparece completa, e na conversa explicas o teu trabalho sem ajuda |
| Autónomo | A competência aparece completa, sem ajuda. Além disso, justificas as tuas escolhas, ou aplicas o que fizeste a uma situação nova, sem sair da matéria dada |

Os níveis descrevem o que o trabalho mostra, e não são notas. "Não demonstrado" quer dizer que o trabalho não o mostrou desta vez, e não que não sejas capaz.

O galo fez-se nas aulas, com a ajuda normal do professor e dos colegas. Essa ajuda não conta contra ti, porque a ficha só passou a contar depois. O "sem ajuda" do nível funcional vê-se na conversa.

Na conversa, trabalhas sozinho. Podes consultar os guias, os laboratórios e as fichas da disciplina e os teus apontamentos. Podes também abrir o código que escreveste nas aulas e a documentação oficial do Python. Não podes usar assistentes de inteligência artificial, nem as sugestões automáticas do editor, nem falar com colegas ou trocar ficheiros.

Esclarecer uma pergunta não é ajuda. Se precisares de uma pista sobre onde procurar ou o que mudar, esse critério fica, no máximo, em "com apoio".

Um nível aplica-se assim.

- O nível de um critério sai de tudo o que o professor viu, e não de uma média.
- Um erro pequeno de escrita, como um parêntese em falta, pode fazer o programa parar. Não esconde o raciocínio que se vê no resto do código. Corriges esse erro na conversa, e o programa é observado a seguir.
- Uma letra escrita no lugar de um número pode fazer o programa parar. Isso não conta contra ti, porque a ficha não o pedia.
- Um critério sem evidência nenhuma, mesmo depois das perguntas da conversa, fica em "não demonstrado", com a nota de que não houve evidência.
- Se, na conversa, não conseguires explicar o programa que levaste, o professor marca uma nova verificação, individual. Se a nova verificação também não mostrar que percebes o teu programa, o professor decide, com o que viu, o nível de cada critério.

## Os critérios

| Critério | Não demonstrado | Com apoio | Funcional | Autónomo |
| --- | --- | --- | --- | --- |
| 1. O plano | O `galo_plano.md` falta, ou não diz como se joga. Ou nenhuma função diz o que recebe e o que devolve | Falta uma das três partes. Ou falta uma coisa de que o jogo precisa. Pode ser o que o jogador vê antes de escolher, o que acontece depois de uma recusa ou os valores aceites em cada pergunta. Ou algumas funções não dizem o que recebem ou o que devolvem. Ou o programa joga de outra forma, ou tem outras funções, do que o plano diz | Tem as três partes completas. Diz como se joga, do início ao fim, com o que o jogador vê antes de escolher, a recusa e o fim. Diz os valores que o programa aceita em cada pergunta. Cada função tem o nome, o que recebe e o que devolve. O programa tem a mesma forma de jogar e as mesmas funções | Além disso, explicas, no plano ou na conversa, uma escolha que fizeste, como a forma de pedir a casa ou a divisão em funções. Dizes o que mudaria no programa com a outra escolha |
| 2. O jogo do início ao fim | O programa não acaba nenhum jogo, ou não reconhece três em linha em lado nenhum | Pelo menos um jogo acaba bem, mas o programa falha alguma das maneiras de acabar: as linhas, as colunas, as diagonais ou o empate. Ou falha a vitória na última jogada. Ou anuncia o jogador errado | Os jogadores jogam à vez, a começar pelo X. O programa reconhece os três em linha nas três linhas, nas três colunas e nas duas diagonais, para os dois jogadores, e o empate. Na última jogada, vê primeiro se houve três em linha. No fim, diz quem ganhou ou que foi empate | Além disso, explicas a ordem pela qual o programa vê a vitória, o empate e a troca de jogador. Mostras, com um jogo, o que correria mal com outra ordem |
| 3. As recusas | O programa não recusa as casas que não existem nem as casas ocupadas | Recusa só um dos dois tipos de casa. Ou falha um dos lados das casas que não existem: um número abaixo do primeiro que o teu plano aceita, ou acima do último. Ou a vez passa ao outro jogador depois de uma recusa. Ou não aparece o aviso | Recusa os números abaixo do primeiro e acima do último que o teu plano aceita, e as casas ocupadas. Avisa, o tabuleiro fica igual e o mesmo jogador volta a escolher | Além disso, explicas porque é que os limites se confirmam antes de olhar para a casa. Dás o exemplo de uma casa que, sem isso, faria o programa parar ou mudaria outra casa |
| 4. As funções | Não há funções, ou há uma só que faz o jogo todo. Ou nenhuma das que verificam devolve o resultado | Há funções, mas alguma das que verificam escreve no ecrã em vez de devolver o resultado. Ou faltam a documentação ou as linhas de teste, em algumas funções ou em todas | Cada função faz uma parte do jogo que se diz numa frase. As que verificam (a casa, a vitória, o empate) devolvem o resultado e não escrevem no ecrã. Cada função tem documentação com o que recebe e o que devolve. As que devolvem um valor, exceto a que pede a jogada, têm linhas de teste desligadas com `#`, com o resultado esperado | Além disso, as tuas linhas de teste têm um caso escolhido para apanhar um erro, e dizes que erro é. Ou não repetes código, porque o que se repetia passou para uma função |
| 5. Explicar e alterar o programa | Nem na conversa nem na nova verificação consegues explicar uma função do teu programa ou prever uma jogada | Explicas o programa em geral, mas precisas de uma pista para explicar a função escolhida, para prever a jogada ou para fazer a alteração | Explicas, sem ajuda, uma função escolhida pelo professor: o que recebe, o que devolve e como chega ao resultado. Prevês o que o programa faz numa jogada que o professor indica, antes de a jogar. Fazes uma alteração pequena que ele pede | Além disso, depois da alteração, escolhes tu um jogo para confirmar que o resto continua a funcionar, e dizes porquê esse |

## O que se observa

Na conversa, o professor vê contigo o teu plano e o teu código. Joga os seus jogos, com as regras do enunciado e a forma de jogar do teu plano. Depois, explicas uma função, prevês uma jogada e fazes uma alteração pequena. Num critério que já esteja funcional, o professor faz-te uma ou duas perguntas da coluna "autónomo".

A tabela diz onde se observa cada critério e o que se procura lá.

| Critério | Onde se observa | O que se procura |
| --- | --- | --- |
| 1. O plano | O `galo_plano.md`, ao lado do `galo.py`, e a conversa, para o autónomo | As três partes do plano, e se o programa joga como o plano diz |
| 2. O jogo do início ao fim | O `galo.py`, a correr, e a conversa, para o autónomo | Jogos ganhos numa linha, numa coluna e nas duas diagonais, pelos dois jogadores, um empate e uma vitória na última jogada |
| 3. As recusas | O `galo.py`, a correr, e a conversa, para o autónomo | Números abaixo do primeiro e acima do último que o plano aceita, casas ocupadas, e quem joga a seguir |
| 4. As funções | O código do `galo.py`, e a conversa, para o autónomo | O trabalho de cada função, o que devolve, a documentação e as linhas de teste |
| 5. Explicar e alterar o programa | A conversa | A explicação de uma função, a previsão de uma jogada e a alteração |

O mesmo erro não conta duas vezes:

- um programa que joga de outra forma, ou tem outras funções, do que o plano diz, é descrito no critério 1. Um erro nas regras do jogo é descrito no critério 2 ou 3, mesmo com o plano certo;
- uma função que verifica e escreve no ecrã, em vez de devolver, é descrita no critério 4. No critério 2, o professor vê se as condições dela estão certas;
- a vez que passa ao outro jogador depois de uma recusa é descrita no critério 3.

A data da conversa diz-ta o professor. A duração divide-se quando se marcar a hora, conforme o número de alunos.

As atitudes do módulo não são descritas em níveis nesta grelha. O professor regista episódios concretos que observou nas aulas do projeto e na conversa, sem juízos sobre a personalidade. Por exemplo, voltar a testar depois de corrigir, ou dizer que ajuda se recebeu.

## Relação com o módulo

O referencial é o documento oficial que diz o que se aprende em cada módulo. Cada critério observa competências do módulo, tal como o referencial as define:

- o critério 1 observa a de planear e estruturar os programas, seguindo as etapas de criação de um programa antes de o escrever;
- os critérios 2 e 3 observam a de criar scripts em Python, com os elementos e a sintaxe da linguagem. São as variáveis, as listas e o controlo do programa, com o `if`, o `for` e o `while`. Observam também a de criar algoritmos;
- o critério 4 observa a de estruturar os programas, dividindo-os em funções, e uma parte da de testar, com as linhas de teste;
- o critério 5 observa a de testar programas, com a previsão de uma jogada, e a de executar a programação, com a alteração na hora.

Há competências do módulo que esta grelha não observa. São, por exemplo, os tuplos, os dicionários, os ficheiros, as bibliotecas, as classes, os testes unitários e o manual de utilizador.

## Nova oportunidade

Para cada critério, o professor regista a evidência observada, o nível descrito e o próximo passo concreto. Esse registo fica no sistema da escola.

Se não demonstrares um critério, o professor decide, caso a caso, como o podes recuperar, conforme a tua situação.

![Rodapé](../imagens/rodape.png)
