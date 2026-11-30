![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Funções no mini projeto do jogo do galo

Neste mini projeto, juntas num só programa o que treinaste na [ficha principal do tema](06-funcoes-exercicios.md). Primeiro planeias o programa, e só depois o escreves. Os dois exercícios são obrigatórios. O plano fica no ficheiro `galo_plano.md` e o programa no script `galo.py`, os dois na pasta `fp-python`. Para rever: o [guia do tema](../06-funcoes.md) e o [laboratório](../laboratorios/06-funcoes-laboratorio.md).

## O jogo

Queremos um programa para dois jogadores jogarem ao jogo do galo no mesmo computador. O tabuleiro tem 3 linhas e 3 colunas e começa vazio. O X joga primeiro, e depois jogam à vez. Ganha quem fizer primeiro três em linha, numa linha, numa coluna ou numa diagonal. Se as nove casas ficarem ocupadas sem três em linha, é empate.

Antes de cada jogada, o programa mostra o tabuleiro, com um traço nas casas vazias. Depois, diz de quem é a vez e pede a linha e a coluna, de 1 a 3. A linha 1 é a de cima, e a coluna 1 é a da esquerda.

```text
- - -
- X -
- - -
Vez do O. Linha: 2
Coluna: 2
Essa casa não existe ou já está ocupada. Escolhe outra.
- - -
- X -
- - -
Vez do O. Linha: 1
Coluna: 1
O - -
- X -
- - -
```

No fim, o programa mostra o tabuleiro e o resultado:

```text
O O X
X X X
O - -
Ganhou o X!
```

Deves poder:

- jogar à vez, até alguém ganhar ou haver empate;
- ver o tabuleiro antes de cada jogada e no fim;
- saber quem ganhou, ou que foi empate.

O programa recusa:

- uma linha ou uma coluna fora de 1 a 3;
- uma casa que já está ocupada.

Quando recusa, avisa, o tabuleiro fica igual e o mesmo jogador volta a escolher.

## Exercício 1: O plano

Antes de escreveres código, planeia o programa no ficheiro `galo_plano.md`. O plano tem duas partes:

- as funções que o programa vai ter, uma por linha, com o nome, o que recebe e o que devolve;
- a parte principal, em pseudocódigo.

Para a função `media` do guia, a linha seria esta: `media(valores)`: recebe uma lista de números, com pelo menos um, e devolve a média.

Rever: [Escrever uma função](../../01-algoritmos/05-funcoes-e-modelo-integrado.md#escrever-uma-função), [Uma função pode chamar outra](../06-funcoes.md#uma-função-pode-chamar-outra) e [A documentação diz o que a função recebe e devolve](../06-funcoes.md#a-documentação-diz-o-que-a-função-recebe-e-devolve).

## Exercício 2: O programa

Escreve o jogo no script `galo.py`, a partir do teu plano. Se, pelo caminho, precisares de outra função ou mudares uma, muda também o plano.

Rever: [Listas de listas: uma tabela numa só variável](../05-listas.md#listas-de-listas-uma-tabela-numa-só-variável), [Mudar um elemento pelo índice](../05-listas.md#mudar-um-elemento-pelo-índice) e [As funções que calculam devolvem, e a parte principal escreve](../06-funcoes.md#as-funções-que-calculam-devolvem-e-a-parte-principal-escreve).

## Critérios de conclusão

- O `galo_plano.md` tem as funções, com o que cada uma recebe e devolve, e a parte principal em pseudocódigo.
- O plano e o programa têm as mesmas funções.
- O programa joga um jogo inteiro e acaba com o vencedor ou com o empate.
- As casas fora do tabuleiro e as casas ocupadas são recusadas, e o tabuleiro fica igual.
- Cada função tem documentação, e as que devolvem um valor têm linhas de teste, desligadas com `#`.

![Rodapé](../../imagens/rodape.png)
