![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Do pseudocódigo ao Python

Nesta ficha, escreves no ecrã com o `print`, escolhes a ferramenta certa para cada tarefa e encontras erros. Os exercícios 1 a 7 são obrigatórios. Trabalha na pasta `fp-python`, e começa cada script por um comentário com o nome do ficheiro e o que ele faz. As respostas do exercício 5 ficam no `respostas-01.md`. Para rever: o [guia do tema](../01-do-pseudocodigo-ao-python.md) e o [laboratório](../laboratorios/01-do-pseudocodigo-ao-python-laboratorio.md).

## Escrever no ecrã

### Exercício 1: Prever o ecrã

Este script escreve o ecrã de um nível de um jogo:

```python
# previsao.py: o ecrã de um nível de um jogo.
print("Nível", 1)
print("Pontos: ", 250)
print()
print("Vidas:", 3, "de", 5)
# print("Fim do nível")
print("Bom jogo!")  # A última linha do ecrã.
```

Sem o correres, prevê o ecrã, linha a linha, com as linhas em branco e com os espaços exatos, e quantas linhas tem. Depois cria `previsao.py` com este conteúdo e confirma. Se te enganares numa linha, procura no guia a explicação antes de passares ao exercício seguinte.

Rever: [Escrever no ecrã com `print`](../01-do-pseudocodigo-ao-python.md#escrever-no-ecrã-com-print) e [Os comentários são notas para quem lê o código](../01-do-pseudocodigo-ao-python.md#os-comentários-são-notas-para-quem-lê-o-código).

### Exercício 2: O cartão de jogador

Traduz este pseudocódigo para Python, no script `cartao.py`:

```text
Escreve: "CARTÃO DE JOGADOR"
Escreve: "Nome: Tiago"
Escreve: "Idade: ", 15
```

O ecrã tem de ficar assim:

```text
CARTÃO DE JOGADOR
Nome: Tiago
Idade: 15
```

Depois desliga a linha da idade com um `#`, sem a apagares, e confirma que ela deixa de aparecer.

Rever: [Escrever no ecrã com `print`](../01-do-pseudocodigo-ao-python.md#escrever-no-ecrã-com-print) e [Os comentários são notas para quem lê o código](../01-do-pseudocodigo-ao-python.md#os-comentários-são-notas-para-quem-lê-o-código).

### Exercício 3: O resultado do jogo

Escreve o script `resultado.py`, que mostra o resultado de um jogo de futsal. Os golos são números, e por isso escrevem-se sem aspas. O ecrã tem de ficar assim:

```text
RESULTADO FINAL

10.º DS 3 - 2 10.º IG
```

Rever: [Escrever no ecrã com `print`](../01-do-pseudocodigo-ao-python.md#escrever-no-ecrã-com-print).

<details>
<summary>Pista</summary>

O traço não é uma conta: é para aparecer no ecrã, tal e qual. Vê no guia como se escreve o que aparece tal e qual.

</details>

### Exercício 4: O menu do quiz

O quiz do 10.º ano começa com um menu. O algoritmo, em pseudocódigo, é este:

```text
Escreve: "QUIZ DO 10.º ANO"
Escreve: "Perguntas: ", 10
Escreve: "Pontos por resposta certa: ", 5
Escreve: "1. Jogar"
Escreve: "2. Ver as regras"
Escreve: "3. Sair"
```

O ecrã que o programa tem de escrever, exatamente, é este:

```text
QUIZ DO 10.º ANO

Perguntas: 10
Pontos por resposta certa: 5

  1. Jogar
  2. Ver as regras
  3. Sair
```

Traduz o algoritmo para Python, num script `quiz_menu.py`.

Rever: [Escrever no ecrã com `print`](../01-do-pseudocodigo-ao-python.md#escrever-no-ecrã-com-print) e [Exemplo guiado: o ecrã das regras do duelo de dados](../01-do-pseudocodigo-ao-python.md#exemplo-guiado-o-ecrã-das-regras-do-duelo-de-dados).

<details>
<summary>Pista</summary>

Compara o ecrã esperado com o pseudocódigo, linha a linha.

</details>

## As ferramentas

### Exercício 5: A ferramenta certa

Para cada uma destas tarefas, diz se usas a consola do Python, o terminal, um editor de texto simples ou o IDE. Justifica numa frase. Há tarefas em que mais do que uma ferramenta serve: nesse caso, diz qual escolhes e porquê. Cria o ficheiro `respostas-01.md`, de texto simples, e escreve lá as respostas, uma linha por tarefa.

1. Descobrir se um `print()` sem nada lá dentro escreve alguma coisa.
2. Mostrar a um colega, num computador da biblioteca que tem o Python mas não tem o VS Code, que o teu `ola.py` corre.
3. No mesmo computador, mudar uma letra no `ola.py` antes de o mostrar.
4. Começar um jogo novo, com vários ficheiros, que vais corrigir muitas vezes ao longo das próximas semanas.

Rever: [Quando é preciso um IDE, e quando não](../01-do-pseudocodigo-ao-python.md#quando-é-preciso-um-ide-e-quando-não).

<details>
<summary>Pista</summary>

Pergunta-te se a tarefa precisa de um ficheiro, de várias tentativas e de procurar erros, ou só de uma resposta rápida.

</details>

## Os erros

### Exercício 6: Que tipo de erro é?

Para cada script, diz, só a ler o código, que tipo de erro tem: de sintaxe, de execução ou de lógica. Diz também o que aparece no ecrã, além da mensagem de erro, se houver alguma. Depois copia cada script para um ficheiro com o nome que está na primeira linha. Escreve a resposta nesse comentário, a seguir ao nome, e corre o script para a confirmares.

1. Este script devia escrever duas linhas:

   ```python
   # erro_a.py
   print("Ronda", 1))
   print("Ronda", 2)
   ```

2. Este script devia escrever três linhas:

   ```python
   # erro_b.py
   print("Jogador 1 pronto")
   Print("Jogador 2 pronto")
   print("Começar!")
   ```

3. Este script devia escrever `Ronda 1` e, por baixo, `Ronda 2`:

   ```python
   # erro_c.py
   print("Ronda", 2)
   print("Ronda", 1)
   ```

Rever: [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro).

### Exercício 7: Encontrar os erros da corrida

O script `corrida.py` devia escrever o ecrã de partida de uma corrida de karts, num jogo:

```text
CORRIDA DE KARTS
Voltas: 5
Pilotos: 8

Preparar...
Partida
```

Tem três erros, de propósito:

```python
# corrida.py: o ecrã de partida de uma corrida de karts num jogo.
# Este script tem três erros, de propósito.
print("CORRIDA DE KARTS")
print("Voltas:", 3)
print("Pilotos:" 8)
print()
print("Preparar...")
print(Partida)
```

Copia o script para o ficheiro `corrida.py` e corrige-o, mudando o mínimo possível, até o ecrã ficar igual ao esperado. O Python mostra um erro de cada vez: depois de corrigires um, corre outra vez. No fim do ficheiro, escreve só sobre o erro que não dá mensagem, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro).

<details>
<summary>Pista</summary>

Lê cada mensagem de baixo para cima. Quando já não houver nenhuma, compara o ecrã com o esperado, linha a linha.

</details>

## Desafios

### Desafio 1: O troféu

Escreve um script `trofeu.py` que desenhe no ecrã este troféu, feito só com sinais do teclado, e por baixo a frase `Parabéns, campeão!`. Os espaços do início de cada linha também contam.

```text
  ___
 |   |
 | 1 |
 |___|
   |
  _|_
```

### Desafio 2: Um script do Python 2

Encontraste numa página da internet este script, escrito para o Python 2. No Python 2, um `print` sozinho escrevia uma linha em branco. Prevê o que acontece se o correres no Python 3, e qual é a primeira linha de que o Python se queixa. Depois passa-o para o Python 3, num script `pontos.py`. O ecrã tem de ficar com quatro linhas, a terceira em branco.

```python
print "TABELA DE PONTOS"
print "Primeiro lugar:", 100
print
print "Boa sorte!"
```

Rever: [O Python 3 e o código antigo](../01-do-pseudocodigo-ao-python.md#o-python-3-e-o-código-antigo).

## Critérios de conclusão

- O `previsao.py` corre, e comparaste o ecrã com a tua previsão.
- O `cartao.py` escreveu as três linhas do enunciado e ficou, no fim, com a linha da idade desligada.
- O `resultado.py` e o `quiz_menu.py` escrevem o ecrã do enunciado, igual, com as linhas em branco.
- O `respostas-01.md` tem, para cada uma das quatro tarefas do exercício 5, a ferramenta e a justificação.
- Os três scripts do exercício 6 têm, no comentário da primeira linha, o tipo de erro e o que aparece no ecrã.
- O `corrida.py` escreve o ecrã esperado e tem no fim as três linhas sobre o erro que não dá mensagem.

![Rodapé](../../imagens/rodape.png)
