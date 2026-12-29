![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Funções

Nesta ficha, escreves funções com números, funções com listas e funções que perguntam, e prevês o que uma chamada devolve. Os exercícios 1 a 12 são obrigatórios. Trabalha na pasta `fp-python`. Cada função que escreveres leva documentação. As que calculam ou verificam levam também linhas de teste, com o esperado calculado antes de correres. Quando os testes baterem certo, desliga-os com `#`. Para rever: o [guia do tema](../06-funcoes.md) e o [laboratório](../laboratorios/06-funcoes-laboratorio.md).

## Funções com números

### Exercício 1: A maratona de séries

Cada episódio de uma série dura 45 minutos. No script `maratona.py`, escreve a função `minutos_de_serie(episodios)`, que recebe quantos episódios vês e devolve quantos minutos são. Testa-a com 1 episódio, que dá 45, e com 8, que dão 360.

Rever: [Escrever uma função com `def` e `return`](../06-funcoes.md#escrever-uma-função-com-def-e-return) e [Testar cada função sozinha](../06-funcoes.md#testar-cada-função-sozinha).

### Exercício 2: Os pontos de experiência

Num jogo, cada vitória dá 100 pontos de experiência (XP), e cada derrota dá 20. No script `experiencia.py`, escreve a função `xp_ganho(vitorias, derrotas)`, que devolve os pontos ganhos. Testa-a com estas chamadas: `xp_ganho(3, 1)` dá 320, `xp_ganho(1, 3)` dá 160 e `xp_ganho(0, 0)` dá 0.

Rever: [Os argumentos passam pela ordem dos parâmetros](../06-funcoes.md#os-argumentos-passam-pela-ordem-dos-parâmetros).

### Exercício 3: Prever o que as chamadas devolvem

Num jogo de combate por turnos, o dano de um ataque é o ataque de quem ataca menos a defesa de quem é atacado. Se a defesa for igual ou maior do que o ataque, o dano é 0. Estas duas funções fazem as contas do combate:

```python
def dano(ataque, defesa):
    """Devolve o dano de um ataque.

    Recebe o ataque de quem ataca e a defesa de quem é atacado, dois ints.
    Devolve o ataque menos a defesa, ou 0 se a defesa for igual ou maior.
    """
    if ataque > defesa:
        return ataque - defesa
    return 0


def vida_restante(vida, dano_sofrido):
    """Devolve a vida que fica depois de um ataque.

    Recebe a vida antes do ataque e o dano sofrido, dois ints.
    Devolve a vida que fica, um int. Se o dano for maior do que a vida,
    o resultado é negativo.
    """
    return vida - dano_sofrido
```

Sem correres, decide o que devolve cada uma destas chamadas:

- `dano(30, 10)`
- `dano(10, 30)`
- `dano(25, 25)`
- `vida_restante(100, dano(30, 10))`
- `vida_restante(vida_restante(100, 20), 35)`
- `vida_restante(100, dano(20, 35))`

Confirma no script `combate.py`, com as duas funções e um `print` para cada chamada. Se te enganares numa, segue-a passo a passo, como na tabela do guia.

Rever: [Uma função pode chamar outra](../06-funcoes.md#uma-função-pode-chamar-outra) e [O `return` entrega o valor e termina a função](../06-funcoes.md#o-return-entrega-o-valor-e-termina-a-função).

<details>
<summary>Pista</summary>

Numa chamada dentro de outra, calcula primeiro a de dentro e reescreve a linha com o valor dela.

</details>

### Exercício 4: A barra de vida

Num jogo, a vida de uma personagem vai de 0 a 100. A barra de vida pisca a vermelho quando a personagem tem, no máximo, 25 pontos de vida.

No script `vida.py`, escreve a função `vida_critica(vida)`. Recebe a vida e devolve `True` quando a barra deve piscar, e `False` quando não deve. Usa uma constante para o 25. Testa a função sozinha com valores à volta da fronteira, escolhidos por ti.

A parte principal pergunta a vida da personagem e escreve "A barra de vida pisca a vermelho" ou "A barra de vida está normal". Experimenta o programa com dois valores à tua escolha, um de cada lado da fronteira.

Rever: [A documentação diz o que a função recebe e devolve](../06-funcoes.md#a-documentação-diz-o-que-a-função-recebe-e-devolve) e [Testar cada função sozinha](../06-funcoes.md#testar-cada-função-sozinha).

### Exercício 5: O preço do bilhete de cinema

O cinema da tua cidade tem quatro preços, conforme a idade. Até aos 11 anos, o bilhete custa 4 euros. Dos 12 aos 17 anos, custa 6 euros. Dos 18 aos 64 anos, custa 8 euros. A partir dos 65 anos, custa 5 euros.

No script `cinema.py`, escreve a função `preco_do_bilhete(idade)`, que recebe a idade e devolve o preço, em euros. Usa constantes para as idades que separam os preços. Testa-a sozinha com três idades à volta de cada fronteira.

A parte principal pergunta a idade e escreve uma linha como "O bilhete custa 6 euros.". A função não pergunta nada nem escreve nada.

Rever: [O `return` entrega o valor e termina a função](../06-funcoes.md#o-return-entrega-o-valor-e-termina-a-função) e [As funções que calculam devolvem, e a parte principal escreve](../06-funcoes.md#as-funções-que-calculam-devolvem-e-a-parte-principal-escreve).

<details>
<summary>Pista</summary>

Desenha primeiro a reta das idades, com as regiões e as fronteiras.

</details>

## Funções com listas e funções que perguntam

### Exercício 6: Os dias sem treino

Uma lista guarda os minutos que treinaste em cada dia da semana, com 0 nos dias em que não treinaste.

a) No script `treinos.py`, escreve a função `dias_sem_treino(minutos)`, que recebe a lista e devolve em quantos dias não houve treino. Testa-a com `[]`, que dá 0, com `[45]`, que dá 0, e com `[0, 30, 0, 60]`, que dá 2.

b) No mesmo script, escreve a função `houve_dia_sem_treino(minutos)`. Devolve `True` logo que encontra um dia com 0, e `False` se não houver nenhum. Testa-a com `[]`, que dá `False`, com `[45]`, que dá `False`, e com `[30, 0, 60]`, que dá `True`.

Rever: [O `return` entrega o valor e termina a função](../06-funcoes.md#o-return-entrega-o-valor-e-termina-a-função) e [O `return` dentro do ciclo](../06-funcoes.md#o-return-dentro-do-ciclo).

### Exercício 7: O bilhete do grupo

Um grupo de amigos vai ao cinema. No teu `cinema.py`, do exercício 5, escreve a função `preco_do_grupo(idades)`. Recebe a lista das idades e devolve quanto pagam todos juntos. Quem sabe o preço de cada idade é a `preco_do_bilhete`. Testa a função nova com `[]`, que dá 0, com `[10]`, que dá 4, e com `[10, 15, 40]`, que dá 18.

Rever: [Uma função pode chamar outra](../06-funcoes.md#uma-função-pode-chamar-outra).

### Exercício 8: Os teus jogos preferidos

No script `preferidos.py`, escreve a função `mostrar_preferidos(jogos)`. Recebe uma lista de títulos, do preferido para o último, e mostra-os numerados a partir do 1. Usa-a duas vezes na parte principal, para a tua lista e para a de um amigo. O ecrã fica assim, com os jogos que escolheres:

```text
Os meus:
1 Minecraft
2 Tetris
3 Celeste
Os do Rui:
1 Rocket League
2 Minecraft
```

Rever: [Uma função também pode só mostrar, ou só perguntar](../06-funcoes.md#uma-função-também-pode-só-mostrar-ou-só-perguntar) e [Percorrer a lista pelo índice, com `range` e `len`](../05-listas.md#percorrer-a-lista-pelo-índice-com-range-e-len).

### Exercício 9: O mês dos teus anos

No script `mes_aniversario.py`, escreve a função `pedir_mes()`, que não recebe nada. Pergunta em que mês fazes anos, de 1 a 12, volta a perguntar enquanto o número não servir, e devolve o mês. Não leva linhas de teste, porque lê do teclado. A parte principal usa-a e escreve uma linha como "Fazes anos no mês 5". Testa o programa, numa só execução, com 0, 13 e 5.

Rever: [Uma função também pode só mostrar, ou só perguntar](../06-funcoes.md#uma-função-também-pode-só-mostrar-ou-só-perguntar) e [A validação repetida pede o valor outra vez](../04-ciclos-while-e-for.md#a-validação-repetida-pede-o-valor-outra-vez).

### Exercício 10: Os lugares da sala

Queremos um programa para marcar lugares numa sala de cinema. Um lugar livre é `"."`, e um lugar ocupado é `"X"`. Cada linha da lista é uma fila:

```python
sala = [
    [".", "X", ".", ".", "."],
    ["X", "X", "X", "X", "X"],
    [".", ".", ".", ".", "."],
    [".", ".", "X", ".", "."],
]
```

a) Escreve o script `sala.py`, que mostra cada fila, com o número de lugares livres. No fim, mostra quantas filas têm livre o primeiro lugar, o do corredor. As contas ficam em duas funções: uma recebe uma fila, e a outra recebe a sala e o índice de uma coluna. O que se mostra fica noutra função. Com esta sala, o ecrã fica assim:

```text
Fila 1 ['.', 'X', '.', '.', '.'] livres: 4
Fila 2 ['X', 'X', 'X', 'X', 'X'] livres: 0
Fila 3 ['.', '.', '.', '.', '.'] livres: 5
Fila 4 ['.', '.', 'X', '.', '.'] livres: 4
Livres junto ao corredor: 3
```

b) O programa passa a marcar lugares. Pede a fila e o lugar, a contar do 1, até a pessoa escrever 0 na fila. Com o 0, acaba sem perguntar o lugar, e volta a mostrar o mesmo que na alínea a).

- Quem faz as perguntas é a função `pedir_numero(pergunta, minimo, maximo)`. Se o número não estiver entre os dois valores, avisa e volta a perguntar. Só devolve um número que sirva.
- Se o lugar estiver ocupado, o programa avisa, e a sala fica igual.
- A linha que marca o lugar fica na parte principal.

Testa, numa só execução, com o lugar 1 da fila 1, que está livre, e com o lugar 3 da fila 4, que está ocupado. Pelo meio, experimenta a fila 7, o lugar 0 e o lugar 6, que não existem. No fim, a fila 1 tem 3 lugares livres, e há 2 junto ao corredor.

Rever: [Listas de listas: uma tabela numa só variável](../05-listas.md#listas-de-listas-uma-tabela-numa-só-variável), [Uma função também pode só mostrar, ou só perguntar](../06-funcoes.md#uma-função-também-pode-só-mostrar-ou-só-perguntar) e [Ler até à sentinela](../04-ciclos-while-e-for.md#ler-até-à-sentinela).

<details>
<summary>Pista</summary>

Numa coluna, muda a fila e o índice do lugar é sempre o mesmo.

</details>

## Tudo junto

### Exercício 11: Encontrar o erro

O script `moedas_erros.py` trabalha com as moedas que um jogador apanhou em cada nível de um jogo de plataformas. Num nível com 50 moedas ou mais, o jogador ganha uma estrela. O script devia mostrar o total de moedas e em quantos níveis se ganhou a estrela. Tem três erros, de propósito.

```python
# moedas_erros.py: as moedas apanhadas em cada nível de um jogo de plataformas.
# Este script tem três erros, de propósito.

MOEDAS_PARA_ESTRELA = 50


def total_de_moedas(moedas_por_nivel):
    """Devolve a soma das moedas de todos os níveis.

    Recebe a lista com as moedas de cada nível, ints. Com a lista vazia,
    devolve 0.
    """
    total = 0
    for moedas in moedas_por_nivel:
        total = total + moedas
    return moedas


def ganhou_estrela(moedas):
    """Diz se as moedas de um nível chegam para ganhar a estrela.

    Recebe as moedas de um nível, um int. Devolve True com 50 moedas
    ou mais, e False com menos.
    """
    return moedas >= MOEDAS_PARA_ESTRELA


def niveis_com_estrela(moedas_por_nivel):
    """Conta os níveis em que se ganhou a estrela.

    Recebe a lista com as moedas de cada nível, ints. Devolve quantos
    níveis deram estrela, um int. Com a lista vazia, devolve 0.
    """
    quantos = 0
    for moedas in moedas_por_nivel:
        if ganhou_estrela(moedas_por_nivel):
            quantos = quantos + 1
return quantos


moedas_por_nivel = [35, 50, 80, 12, 64]
print("Total de moedas:", total_de_moedas(moedas_por_nivel))
print("Níveis com estrela:", niveis_com_estrela(moedas_por_nivel))
```

Com a lista `[35, 50, 80, 12, 64]`, o script devia mostrar `Total de moedas: 241` e `Níveis com estrela: 3`. Com `[50]`, são 50 moedas e 1 nível. Com a lista vazia, são 0 e 0.

Copia o script para o ficheiro `moedas_erros.py` e corrige-o com a lista que lá está, mudando o mínimo possível. Só depois experimenta as outras duas. No fim do ficheiro, escreve sobre o erro que não deu mensagem nenhuma, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-pseudocodigo-ao-python.md#os-três-tipos-de-erro) e [Testar cada função sozinha](../06-funcoes.md#testar-cada-função-sozinha).

<details>
<summary>Pista</summary>

Depois de cada correção, corre outra vez e compara o resultado com o esperado.

</details>

### Exercício 12: A função mistério

Esta função foi escrita por outra pessoa. Falta-lhe a documentação, e o nome não diz o que ela faz:

```python
def misterio(pontos, limite):
    quantos = 0
    for valor in pontos:
        if valor > limite:
            quantos = quantos + 1
        else:
            break
    return quantos
```

a) Sem a correres, que valor devolve cada uma destas chamadas?

- `misterio([15, 12, 8, 20], 10)`
- `misterio([5, 30], 10)`
- `misterio([], 10)`

b) No início do script `misterio.py`, escreve num comentário a função em pseudocódigo, na forma das aulas.

c) No mesmo script, copia a função com a documentação que lhe falta e com um nome que diga o que ela faz. Junta uma linha de teste para cada chamada da alínea a), com o valor que previste.

Rever: [Parar a pesquisa com `break`](../05-listas.md#parar-a-pesquisa-com-break) e [A documentação diz o que a função recebe e devolve](../06-funcoes.md#a-documentação-diz-o-que-a-função-recebe-e-devolve).

<details>
<summary>Pista</summary>

Faz a tabela de iterações da primeira chamada.

</details>

## Desafios

### Desafio 1: O apuramento do corta-mato

No corta-mato da escola, fica apurado para a final quem fizer o percurso em 300 segundos ou menos. Estes são os tempos, em segundos, dos atletas de uma turma:

```python
tempos = [312, 298, 300, 345, 301, 287]
```

No script `corta_mato.py`, escreve a função `contar_apurados(tempos, limite)`, que devolve quantos atletas ficaram apurados. O limite é um parâmetro, para a mesma função servir noutra prova. Testa-a sozinha com estas chamadas:

- `contar_apurados([], 300)`
- `contar_apurados([301], 300)`
- `contar_apurados([300], 300)`
- `contar_apurados([250, 280, 310], 270)`

A parte principal tem a lista dos tempos e uma constante para o limite de 300 segundos. Escreve uma linha como "Ficaram apurados X dos Y atletas", com os dois números calculados pelo programa.

### Desafio 2: O duelo de dados em Python

Traduz para Python o teu algoritmo do [projeto 1, Duelo de dados](../../01-algoritmos/projetos-guiados/05-projeto-1-duelo-de-dados.md), que está no teu portefólio, no script `duelo.py`. Escreve uma função que recebe os números escolhidos pelos dois jogadores numa ronda e devolve quem ganhou essa ronda. Escreve outra que recebe as rondas ganhas de cada jogador e devolve quem ganhou o duelo. Testa as duas sozinhas antes de escreveres a parte principal.

A parte principal lê os números e escreve as mensagens das rondas e do fim. Para o caso em que ninguém ganha o duelo, usa a decisão que a turma tomou. Confirma, com os casos da tua tabela do projeto, que o programa dá o mesmo que o algoritmo.

## Critérios de conclusão

- Os scripts dos exercícios 1, 2, 4, 5, 6 e 7 dão o resultado certo em todos os casos. As funções deles têm documentação e linhas de teste desligadas com `#`.
- O `combate.py` tem um `print` para cada uma das seis chamadas.
- Nenhuma das funções que calculam tem um `print` ou um `input`.
- O `preferidos.py` usa a mesma função para as duas listas.
- O `mes_aniversario.py` só aceita um mês de 1 a 12. A função pergunta e devolve, e é a parte principal que escreve o mês.
- O `sala.py` conta os lugares livres e marca o lugar pedido. Recusa um lugar ocupado e um que não existe, e a sala fica igual.
- O `moedas_erros.py` dá os resultados certos com as três listas e tem as três linhas sobre o erro que não deu mensagem.
- O `misterio.py` tem o pseudocódigo, a função com um nome novo e a documentação, e uma linha de teste para cada chamada.

![Rodapé](../../imagens/rodape.png)
