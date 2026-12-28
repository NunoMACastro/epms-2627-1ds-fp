![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Seleção

## O que vais construir

Vais construir dois programas para uma noite de jogo. O `balanco.py` pergunta quantas partidas jogaste e quantos pontos fizeste, e decide o que mostrar. O `cofres.py` diz que cofre abre cada chave que apanhaste.

No fim, com 6 partidas e 120 pontos, o `balanco.py` mostra:

```text
Quantas partidas jogaste? 6
Quantos pontos fizeste ao todo? 120
Partidas jogadas: 6
Total: 120 pontos
Média por partida: 20.0 pontos
Em média, fizeste 10 pontos ou mais por partida.
Meta atingida!
Fim do balanço.
```

1. [Fase 1: As comparações dão `True` ou `False`](#fase-1-as-comparações-dão-true-ou-false)
2. [Fase 2: Decidir com `if`](#fase-2-decidir-com-if)
3. [Fase 3: Os dois pontos e a indentação marcam o bloco](#fase-3-os-dois-pontos-e-a-indentação-marcam-o-bloco)
4. [Fase 4: Dois caminhos, com `if` e `else`](#fase-4-dois-caminhos-com-if-e-else)
5. [Fase 5: Mais de dois caminhos, com a cadeia `elif`](#fase-5-mais-de-dois-caminhos-com-a-cadeia-elif)
6. [Fase 6: A ordem das condições conta](#fase-6-a-ordem-das-condições-conta)
7. [Fase 7: Uma decisão dentro de outra](#fase-7-uma-decisão-dentro-de-outra)
8. [Fase 8: Validar os valores antes de os usar](#fase-8-validar-os-valores-antes-de-os-usar)
9. [Fase 9: Escolher entre valores certos com `match`](#fase-9-escolher-entre-valores-certos-com-match)

## O que precisas

- A pasta `fp-python`, aberta no VS Code, e o terminal a trabalhar nela.
- O comando que corre o Python no teu computador, `python`, `py` ou `python3`. Onde o texto diz `python`, usa o teu.
- O Python 3.10 ou mais recente, para a fase 9. Confirma com `python --version`. Deve aparecer uma linha como `Python 3.13.2`, e o número a seguir ao 3 tem de ser 10 ou mais.

## Fase 1: As comparações dão `True` ou `False`

Experimentas comparações na consola, sem criar ficheiros. Rever: [As comparações dão `True` ou `False`](../03-selecao.md#as-comparações-dão-true-ou-false).

1. Abre a consola do Python e escreve só o que está a seguir a cada `>>>`:

   ```text
   >>> 120 >= 100
   True
   >>> 99 >= 100
   False
   >>> type(99 >= 100)
   <class 'bool'>
   ```

   A consola respondeu `True` ou `False` a cada comparação, e o `type` mostra que a resposta é um `bool`.

2. Agora com uma variável, como num programa:

   ```text
   >>> partidas = 6
   >>> partidas > 0
   True
   >>> partidas = 0
   >>> partidas > 0
   False
   >>> partidas == 0
   True
   ```

   As linhas com um só `=` não mostram resposta, porque guardam um valor. A linha com `==` pergunta se a variável vale 0, e não muda nada. A mesma pergunta, `partidas > 0`, deu `True` e depois `False`, porque a variável mudou entre as duas.

3. Sai da consola com `exit()`.

### Paragem 1

Sabes prever se uma comparação dá `True` ou `False`, e a consola confirma-o.

## Fase 2: Decidir com `if`

O programa passa a escrever "Meta atingida!" só quando os pontos chegam aos 100. O `Se` do pseudocódigo passa a `if`. Rever: [Decidir com `if`](../03-selecao.md#decidir-com-if).

1. O balanço começa por ler os dois valores e mostrá-los. Cria o ficheiro `balanco.py`, com esta primeira versão:

   ```python
   # balanco.py: o balanço de uma noite de jogo.

   partidas = int(input("Quantas partidas jogaste? "))
   total_pontos = int(input("Quantos pontos fizeste ao todo? "))
   print("Partidas jogadas:", partidas)
   print("Total:", total_pontos, "pontos")
   print("Fim do balanço.")
   ```

2. Corre o programa:

   ```bash
   python balanco.py
   ```

   Responde 6 e 120. O que deves ver: as duas perguntas, `Partidas jogadas: 6`, `Total: 120 pontos` e `Fim do balanço.`. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

3. A meta é uma regra, e fica numa constante. A seguir ao comentário do topo, acrescenta:

   ```python
   META_PONTOS = 100
   ```

4. Antes da linha `print("Fim do balanço.")`, acrescenta a decisão:

   ```python
   # Esta mensagem só aparece quando a condição é verdadeira.
   if total_pontos >= META_PONTOS:
       print("Meta atingida!")
   ```

5. Antes de correres, prevê o que aparece com 4 partidas e 99 pontos. Corre com 6 e 120, e depois com 4 e 99. Para repetires o comando, carrega na seta para cima do teclado e em Enter.

   O que deves ver: com 120, `Meta atingida!` antes da última linha. Com 99, a mensagem não aparece, porque `99 >= 100` dá `False` e o bloco é saltado. `Fim do balanço.` aparece nos dois casos, porque está na margem.

6. Testa a fronteira. A resposta muda entre 99 e 100 pontos, e a meta conta a partir dos 100, incluindo os 100. Corre com 4 partidas e cada valor desta tabela:

   | Pontos | "Meta atingida!" aparece? |
   | ---: | --- |
   | 99 | não |
   | 100 | sim |
   | 101 | sim |

   O que deves ver: o 100 já mostra a mensagem, porque `100 >= 100` dá `True`. Com 150, não se notava a diferença entre o `>=` e o `>`, porque os dois dão `True`.

7. Provoca um erro, para o reconheceres. Na linha do `if`, apaga o `>`, para ficar `if total_pontos = META_PONTOS:`, e corre. O que deves ver, sem nenhuma pergunta antes:

   ```text
     File "C:\Users\aluno\Documents\fp-python\balanco.py", line 9
       if total_pontos = META_PONTOS:
          ^^^^^^^^^^^^^^^^^^^^^^^^^^
   SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?
   ```

   Um só `=` guarda um valor, e numa condição queres perguntar. Volta a pôr o `>=` e confirma com 6 e 120.

### Paragem 2

O `balanco.py` diz "Meta atingida!" só a partir dos 100 pontos.

## Fase 3: Os dois pontos e a indentação marcam o bloco

Experimentas o que acontece quando uma linha muda de margem e quando faltam os dois pontos. Os dois pontos abrem o bloco, e a indentação diz o que está lá dentro. Rever: [Os dois pontos e a indentação marcam o bloco](../03-selecao.md#os-dois-pontos-e-a-indentação-marcam-o-bloco).

1. Na última linha, põe quatro espaços antes do `print("Fim do balanço.")`, para ela entrar no bloco do `if`. Antes de correres, prevê o que muda com 4 partidas e 99 pontos.

   O que deves ver: a linha `Fim do balanço.` desapareceu. Passou a pertencer ao bloco, e com 99 o bloco é saltado. Não há mensagem nenhuma: é um erro de lógica, e só um caso em que a condição é falsa o mostra. Tira os quatro espaços.

2. Apaga os dois pontos no fim da linha do `if` e corre. O que deves ver, antes de qualquer pergunta:

   ```text
     File "C:\Users\aluno\Documents\fp-python\balanco.py", line 9
       if total_pontos >= META_PONTOS
                                     ^
   SyntaxError: expected ':'
   ```

   O Python recusa o programa antes de executar qualquer linha, e o `^` aponta para o sítio onde faltam os dois pontos. Volta a pô-los e confirma com 6 e 120.

### Paragem 3

O programa está como no fim da fase 2, e já reconheces os dois erros.

## Fase 4: Dois caminhos, com `if` e `else`

O programa passa a mostrar a média por partida, só quando houve partidas, e escreve outra mensagem nos outros casos. O `Senão` passa a `else`, com os dois pontos e sem condição. Rever: [Dois caminhos, com `if` e `else`](../03-selecao.md#dois-caminhos-com-if-e-else) e [Uma conta que só se faz num dos ramos](../03-selecao.md#uma-conta-que-só-se-faz-num-dos-ramos).

1. Vê primeiro o problema. A seguir à linha `print("Total:", total_pontos, "pontos")`, acrescenta:

   ```python
   media = total_pontos / partidas
   print("Média por partida:", media, "pontos")
   ```

   Corre com 6 e 120. O que deves ver: `Média por partida: 20.0 pontos`, a seguir ao total.

2. Corre agora com 0 partidas e 0 pontos. O que deves ver no fim:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\fp-python\balanco.py", line 8, in <module>
       media = total_pontos / partidas
               ~~~~~~~~~~~~~^~~~~~~~~~
   ZeroDivisionError: division by zero
   ```

   O programa correu até à divisão e parou a meio: é um erro de execução.

3. Substitui as duas linhas que acrescentaste no passo 1 por estas:

   ```python
   # Sem este if, com zero partidas, a conta seria uma divisão por zero e o programa parava.
   if partidas > 0:
       media = total_pontos / partidas
       print("Média por partida:", media, "pontos")
   else:
       print("Não houve partidas, por isso não há média.")
   ```

   Depois do `print`, o VS Code deixa o cursor quatro espaços para dentro. Se o `else:` não voltar sozinho à margem, apaga esses espaços.

4. Corre com cada linha desta tabela:

   | Partidas | Pontos | A linha da média |
   | ---: | ---: | --- |
   | 6 | 120 | `Média por partida: 20.0 pontos` |
   | 1 | 15 | `Média por partida: 15.0 pontos` |
   | 0 | 0 | `Não houve partidas, por isso não há média.` |

   O que deves ver: em cada caso, a linha da tabela e, no fim, `Fim do balanço.`. Com 0 partidas, o programa já não para. Nunca aparecem as duas mensagens da média, porque só se executa um dos dois blocos.

### Paragem 4

O `balanco.py` mostra a média só quando houve partidas.

## Fase 5: Mais de dois caminhos, com a cadeia `elif`

A mensagem da meta passa a ter três casos, conforme os pontos. O `Senão se` passa a `elif`, e só se executa o bloco da primeira condição verdadeira. Rever: [Mais de dois caminhos, com a cadeia `elif`](../03-selecao.md#mais-de-dois-caminhos-com-a-cadeia-elif).

1. Com 200 pontos ou mais, o programa diz que fizeste o dobro. Com 100 ou mais, diz que a meta foi atingida. Abaixo dos 100, diz quantos faltam. Substitui as três linhas da meta, desde o comentário `# Esta mensagem só aparece quando a condição é verdadeira.` até ao `print("Meta atingida!")`, por estas:

   ```python
   # A condição mais exigente vem primeiro: quem chega ao dobro também chegou à meta.
   if total_pontos >= 2 * META_PONTOS:
       print("O dobro da meta! Que grande noite.")
   elif total_pontos >= META_PONTOS:
       print("Meta atingida!")
   else:
       print("Pontos que faltam para a meta:", META_PONTOS - total_pontos)
   ```

   A condição do `elif` não diz que o total é menor do que 200. Quando o programa lá chega, a primeira condição já deu `False`, e isso já se sabe.

2. Esta cadeia tem duas fronteiras, nos 100 e nos 200 pontos. Corre com 4 partidas e cada valor desta tabela:

   | Pontos | A mensagem da meta |
   | ---: | --- |
   | 99 | `Pontos que faltam para a meta: 1` |
   | 100 | `Meta atingida!` |
   | 101 | `Meta atingida!` |
   | 199 | `Meta atingida!` |
   | 200 | `O dobro da meta! Que grande noite.` |
   | 201 | `O dobro da meta! Que grande noite.` |

   O que deves ver: em cada caso, uma só mensagem da meta, a da tabela. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

### Paragem 5

O `balanco.py` escreve a mensagem da meta certa nos três casos. O ficheiro completo, com as duas decisões:

```python
# balanco.py: o balanço de uma noite de jogo.
META_PONTOS = 100

partidas = int(input("Quantas partidas jogaste? "))
total_pontos = int(input("Quantos pontos fizeste ao todo? "))
print("Partidas jogadas:", partidas)
print("Total:", total_pontos, "pontos")
# Sem este if, com zero partidas, a conta seria uma divisão por zero e o programa parava.
if partidas > 0:
    media = total_pontos / partidas
    print("Média por partida:", media, "pontos")
else:
    print("Não houve partidas, por isso não há média.")
# A condição mais exigente vem primeiro: quem chega ao dobro também chegou à meta.
if total_pontos >= 2 * META_PONTOS:
    print("O dobro da meta! Que grande noite.")
elif total_pontos >= META_PONTOS:
    print("Meta atingida!")
else:
    print("Pontos que faltam para a meta:", META_PONTOS - total_pontos)
print("Fim do balanço.")
```

## Fase 6: A ordem das condições conta

Trocas de propósito a ordem da cadeia, para veres o que acontece. A primeira condição verdadeira ganha, e por isso a que apanha menos valores vem primeiro. Rever: [A ordem das condições conta](../03-selecao.md#a-ordem-das-condições-conta).

1. Troca as duas primeiras condições da cadeia e as suas mensagens, para ficarem assim:

   ```python
   if total_pontos >= META_PONTOS:
       print("Meta atingida!")
   elif total_pontos >= 2 * META_PONTOS:
       print("O dobro da meta! Que grande noite.")
   ```

2. Antes de correres, prevê o que aparece com 4 partidas e 200 pontos.

   O que deves ver: `Meta atingida!`, e não o dobro da meta. Com 200, `200 >= 100` é verdadeira e ganha, e o `elif` nunca chega a ser avaliado. É um erro de lógica, e só os casos de 200 ou mais o mostram.

3. Volta a pôr a ordem da fase 5 e corre com 200, para confirmares que volta a aparecer o dobro da meta.

### Paragem 6

O programa está como na paragem 5.

## Fase 7: Uma decisão dentro de outra

O programa passa a dizer se fizeste, em média, 10 pontos ou mais por partida. A média só existe quando houve partidas, e por isso a decisão nova vai para dentro do bloco do `if partidas > 0:`. Rever: [Uma decisão dentro de outra](../03-selecao.md#uma-decisão-dentro-de-outra).

1. A seguir à linha `META_PONTOS = 100`, acrescenta a constante:

   ```python
   MEDIA_BOA = 10
   ```

2. No bloco do `if partidas > 0:`, a seguir ao `print` da média, acrescenta estas três linhas. O comentário e o `if` levam quatro espaços, e o `print` novo leva oito:

   ```python
       # Este if está dentro do bloco do if partidas > 0, porque só aí existe média.
       if media >= MEDIA_BOA:
           print("Em média, fizeste", MEDIA_BOA, "pontos ou mais por partida.")
   ```

   A decisão da média deve ficar assim:

   ```python
   # Sem este if, com zero partidas, a conta seria uma divisão por zero e o programa parava.
   if partidas > 0:
       media = total_pontos / partidas
       print("Média por partida:", media, "pontos")
       # Este if está dentro do bloco do if partidas > 0, porque só aí existe média.
       if media >= MEDIA_BOA:
           print("Em média, fizeste", MEDIA_BOA, "pontos ou mais por partida.")
   else:
       print("Não houve partidas, por isso não há média.")
   ```

3. A fronteira está numa média de 10 pontos. Corre um caso por linha:

   | Partidas | Pontos | Média | A mensagem da média boa aparece? |
   | ---: | ---: | --- | --- |
   | 4 | 39 | `9.75` | não |
   | 4 | 40 | `10.0` | sim |
   | 4 | 41 | `10.25` | sim |
   | 0 | 0 | não há média | não |

   O que deves ver: a coluna da direita da tabela. Com 0 e 0, o bloco de fora é saltado inteiro, também o `if` de dentro.

4. Provoca um erro: passa essas três linhas para a margem, para baixo do `print` do `else` da média. Com 6 e 120, tudo corre bem. Com 0 e 0, o que deves ver no fim é `NameError: name 'media' is not defined`, porque a variável só nasce dentro do bloco que foi saltado. Volta a pôr as três linhas dentro do bloco.

### Paragem 7

O `balanco.py` diz se a média foi boa, e só decide quando há média.

## Fase 8: Validar os valores antes de os usar

O programa passa a recusar valores impossíveis antes de fazer contas. O `ou` do pseudocódigo passa a `or`, e basta uma das comparações dar `True` para o valor ser recusado. Rever: [Juntar condições com `and`, `or` e `not`](../03-selecao.md#juntar-condições-com-and-or-e-not) e [Validar os valores antes de os usar](../03-selecao.md#validar-os-valores-antes-de-os-usar).

1. Numa noite não cabem mais de 12 partidas, e os pontos não podem ser negativos. A seguir ao comentário do topo, acrescenta a constante:

   ```python
   MAXIMO_PARTIDAS = 12
   ```

2. Tudo o que o programa já fazia passa a depender de os valores serem válidos. Seleciona com o rato as linhas desde o `print("Partidas jogadas:", partidas)` até ao último `print` da cadeia da meta, o dos pontos que faltam. O `print("Fim do balanço.")` fica de fora. Carrega uma vez na tecla Tab.

   O que deves ver: todas as linhas selecionadas ganharam quatro espaços. O VS Code pode sublinhá-las a vermelho até acabares o passo seguinte. Se ganharam espaços a mais, carrega em Shift+Tab.

3. A seguir à linha `total_pontos = int(input(...))`, encostadas à margem, acrescenta estas linhas:

   ```python
   # A validação vem primeiro: com valores impossíveis, nenhuma conta faz sentido.
   if partidas < 0 or partidas > MAXIMO_PARTIDAS or total_pontos < 0:
       print("Valores inválidos: confirma as partidas e os pontos.")
   else:
   ```

   O comentário, o `if` e o `else:` ficam na margem, e o aviso quatro espaços para dentro. A linha a seguir ao `else:` é o `print` das partidas, que já lá está, com os seus quatro espaços.

4. Provoca um erro. Na linha 12, o `print("Partidas jogadas:", partidas)`, tira os quatro espaços e corre. O programa nem chega às perguntas, e o que deves ver é:

   ```text
     File "C:\Users\aluno\Documents\fp-python\balanco.py", line 12
       print("Partidas jogadas:", partidas)
       ^^^^^
   IndentationError: expected an indented block after 'else' statement on line 11
   ```

   Depois de uma linha que acaba em dois pontos, o Python exige pelo menos uma linha indentada. Volta a pôr os quatro espaços.

5. As partidas têm fronteiras no 0 e no 12, e os pontos no 0. Antes de correres, prevê o que aparece com 13 partidas e 10 pontos. Corre cada caso da tabela:

   | Partidas | Pontos | O que aparece antes de "Fim do balanço." |
   | ---: | ---: | --- |
   | -1 | 10 | o aviso dos valores inválidos |
   | 0 | 0 | o balanço, com "Não houve partidas" e os 100 pontos que faltam |
   | 1 | 10 | o balanço, com a média de 10.0 pontos, a média boa e os 90 pontos que faltam |
   | 11 | 110 | o balanço, com a média de 10.0 pontos, a média boa e "Meta atingida!" |
   | 12 | 150 | o balanço, com a média de 12.5 pontos, a média boa e "Meta atingida!" |
   | 13 | 10 | o aviso dos valores inválidos |
   | 4 | -1 | o aviso dos valores inválidos |
   | 4 | 0 | o balanço, com a média de 0.0 pontos e os 100 pontos que faltam |
   | 4 | 1 | o balanço, com a média de 0.25 pontos e os 99 pontos que faltam |

   O que deves ver: o que a tabela diz. Se o 12 der o aviso, confirma que a condição é `partidas > MAXIMO_PARTIDAS`, sem o igual. O `Fim do balanço.` aparece sempre, também depois do aviso, porque ficou na margem.

### Paragem 8

O `balanco.py` está completo:

```python
# balanco.py: o balanço de uma noite de jogo.
MAXIMO_PARTIDAS = 12
META_PONTOS = 100
MEDIA_BOA = 10

partidas = int(input("Quantas partidas jogaste? "))
total_pontos = int(input("Quantos pontos fizeste ao todo? "))
# A validação vem primeiro: com valores impossíveis, nenhuma conta faz sentido.
if partidas < 0 or partidas > MAXIMO_PARTIDAS or total_pontos < 0:
    print("Valores inválidos: confirma as partidas e os pontos.")
else:
    print("Partidas jogadas:", partidas)
    print("Total:", total_pontos, "pontos")
    # Sem este if, com zero partidas, a conta seria uma divisão por zero e o programa parava.
    if partidas > 0:
        media = total_pontos / partidas
        print("Média por partida:", media, "pontos")
        # Este if está dentro do bloco do if partidas > 0, porque só aí existe média.
        if media >= MEDIA_BOA:
            print("Em média, fizeste", MEDIA_BOA, "pontos ou mais por partida.")
    else:
        print("Não houve partidas, por isso não há média.")
    # A condição mais exigente vem primeiro: quem chega ao dobro também chegou à meta.
    if total_pontos >= 2 * META_PONTOS:
        print("O dobro da meta! Que grande noite.")
    elif total_pontos >= META_PONTOS:
        print("Meta atingida!")
    else:
        print("Pontos que faltam para a meta:", META_PONTOS - total_pontos)
print("Fim do balanço.")
```

## Fase 9: Escolher entre valores certos com `match`

Constróis o programa dos cofres, primeiro com uma cadeia de `if` e depois com `match`. O `match` compara um valor com vários valores fixos, e o `case _` apanha os outros. Rever: [Escolher entre valores certos com `match`](../03-selecao.md#escolher-entre-valores-certos-com-match).

1. Cria o ficheiro `cofres.py`, com esta primeira versão:

   ```python
   # cofres.py: diz que cofre abre cada chave que apanhaste no jogo.
   print("1 Chave de bronze")
   print("2 Chave de prata")
   print("3 Chave de ouro")
   print("4 Chave de cristal")
   chave = int(input("Que chave apanhaste? "))
   if chave == 1:
       print("Abre o cofre azul.")
   elif chave == 2:
       print("Abre o cofre verde.")
   elif chave == 3:
       print("Abre o cofre amarelo.")
   elif chave == 4:
       print("Abre o cofre vermelho.")
   else:
       print("Essa chave não abre nenhum cofre.")
   ```

2. Corre com o 2, e depois com o 5:

   ```bash
   python cofres.py
   ```

   O que deves ver: com o 2, `Abre o cofre verde.`. Com o 5, `Essa chave não abre nenhum cofre.`, porque o 5 não é igual a nenhum dos quatro números.

3. Todas as condições têm a mesma forma, `chave ==` e um número. Substitui a cadeia inteira, desde o `if chave == 1:` até ao último `print`, por estas linhas:

   ```python
   # Cada case compara a chave com um valor fixo; o case _ apanha todos os outros.
   match chave:
       case 1:
           print("Abre o cofre azul.")
       case 2:
           print("Abre o cofre verde.")
       case 3:
           print("Abre o cofre amarelo.")
       case 4:
           print("Abre o cofre vermelho.")
       case _:
           print("Essa chave não abre nenhum cofre.")
   ```

4. Experimenta cada chave da tabela:

   | Chave | O que aparece |
   | ---: | --- |
   | 1 | `Abre o cofre azul.` |
   | 2 | `Abre o cofre verde.` |
   | 3 | `Abre o cofre amarelo.` |
   | 4 | `Abre o cofre vermelho.` |
   | 5 | `Essa chave não abre nenhum cofre.` |
   | 0 | `Essa chave não abre nenhum cofre.` |

   O que deves ver: o mesmo que a versão com `if` dava. Se o Python recusar a linha do `match`, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

5. Provoca um erro. Move o `case _:` e o seu `print` para logo a seguir à linha `match chave:`. Antes de correres, prevê o que acontece. O que deves ver:

   ```text
     File "C:\Users\aluno\Documents\fp-python\cofres.py", line 9
       case _:
            ^
   SyntaxError: wildcard makes remaining patterns unreachable
   ```

   Quer dizer que o caso que apanha tudo torna inalcançáveis os seguintes. Volta a pôr o `case _` no fim e corre com o 3.

### Paragem 9

O `cofres.py` diz que cofre abre cada chave, com `match`. A cadeia da meta, no `balanco.py`, fica com `if`. Pergunta se o total chega a 100 ou a 200, e não se é igual a um valor fixo.

## Se alguma coisa falhar

1. Guardaste o ficheiro? O Python corre o que está no disco, e não o que vês no ecrã.
2. Estás na pasta certa? No terminal, o texto antes do cursor tem de ter `fp-python` no fim, antes do `>` ou do `%`.
3. Estás na consola do Python sem quereres? Se a linha começa por `>>>`, escreve `exit()` e carrega em Enter.
4. O programa ficou parado? Está à espera da tua resposta. Clica no terminal, escreve-a e carrega em Enter.
5. Não tens a pasta `fp-python`, ou não te lembras de como se cria um ficheiro ou se abre o terminal ou a consola? Vê [Preparar o projeto](01-do-pseudocodigo-ao-python-laboratorio.md#preparar-o-projeto) e as fases 1 e 2 do laboratório 01.

### `SyntaxError: expected ':'`

Faltam os dois pontos no fim da linha que a mensagem mostra.

### `IndentationError: expected an indented block after ...`

A linha a seguir a uns dois pontos ficou encostada à margem. Põe quatro espaços antes dela, com a tecla Tab.

### `SyntaxError: invalid syntax. Maybe you meant '==' ...`

Numa condição, escreveste um só `=`. Para perguntar se dois valores são iguais, usa `==`.

### `SyntaxError: invalid syntax` na linha do `else` ou do `elif`

A linha tem espaços a mais, ou há uma linha encostada à margem entre o bloco do `if` e ela. O `else` e o `elif` ficam na margem do seu `if`, logo a seguir ao bloco.

### `IndentationError: unexpected indent`

Esta linha tem espaços a mais, ou uma linha acima dela ficou encostada à margem sem dever. Compara as margens com as do ficheiro completo, na paragem 5 ou na paragem 8.

### `IndentationError: unindent does not match any outer indentation level`

A margem desta linha não é a de nenhum bloco acima dela. Conta os espaços: são 0, 4, 8 ou 12. Se estiverem certos, foi uma linha acima que ficou sem os seus.

### `SyntaxError: invalid syntax` na linha do `match`

O teu Python é anterior à versão 3.10, que não conhece o `match`. Confirma com `python --version`, fica com a versão com `if` da fase 9 e avisa o professor.

### `NameError: name 'media' is not defined`

O `if` da média boa ficou fora do bloco do `if partidas > 0:`. Compara as margens com as da paragem 8.

### `ValueError: invalid literal for int() with base 10`

Escreveste letras, ou um número com casas decimais, numa pergunta que espera um número inteiro.

### Aparecem mensagens a mais, ou falta uma mensagem

Uma linha ficou dentro de um bloco a que não pertence, ou fora de um a que pertencia. Compara a indentação de cada linha com a do ficheiro completo, na paragem 5 ou na paragem 8.

## Desafios

Faz cada desafio num ficheiro novo, como `balanco_desafio_1.py`, com o código do programa copiado para lá. Calcula os casos à mão antes de correres.

1. Com 0 partidas e 30 pontos, o `balanco.py` diz que não houve partidas e que faltam 70 pontos. Cada valor sozinho é válido, mas juntos não fazem sentido. Muda o programa para que, neste caso, escreva "Valores inválidos: sem partidas, não pode haver pontos." e não faça o balanço. Testa com 0 e 30, com 0 e 0, e com 3 e 30. Pista: a condição junta duas comparações, e as duas têm de ser verdadeiras. Rever: [Juntar condições com `and`, `or` e `not`](../03-selecao.md#juntar-condições-com-and-or-e-not).
2. Com 12 partidas e 200 pontos, a média aparece como `16.666666666666668`. Muda o programa para a média aparecer só com uma casa decimal. Testa também com 7 partidas e 100 pontos. Rever: [O `round` arredonda um número](../02-dados-e-interacao.md#o-round-arredonda-um-número).
3. No `cofres.py`, a pessoa passa a escrever o nome da chave, em minúsculas, em vez do número: `bronze`, `prata`, `ouro` ou `cristal`. Muda o menu e o `match`, com os mesmos cofres. Escolhe tu os casos de teste, e inclui uma palavra com maiúscula, como `Ouro`. Pista: a resposta passa a ser um texto, e os valores dos `case` também. Rever: [Escolher entre valores certos com `match`](../03-selecao.md#escolher-entre-valores-certos-com-match).

## Antes de terminares

- [ ] O `balanco.py` dá os resultados das tabelas das fases 2, 4, 5, 7 e 8.
- [ ] O `balanco.py` nunca para com `ZeroDivisionError`, mesmo com 0 partidas.
- [ ] O `cofres.py` corre com `match`, com os seis casos da fase 9.

![Rodapé](../../imagens/rodape.png)
