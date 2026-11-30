![Cabeçalho](../imagens/cabecalho.png)

# Consulta rápida de Markdown

O Markdown é uma forma de escrever texto formatado num ficheiro de texto simples, com a extensão `.md`. Escreves sinais como `#` ou `**`, e o VS Code e o GitHub mostram o texto com títulos, negrito, listas e tabelas. Aqui tens os sinais que mais vais usar, com o que escreves e o que aparece.

## Ver o resultado no VS Code

Abre o ficheiro `.md` e carrega em Ctrl+Shift+V (no macOS, Cmd+Shift+V). Abre-se a pré-visualização, com o texto já formatado. Para a teres ao lado do texto, carrega em Ctrl+K e depois em V (no macOS, Cmd+K e depois V). A pré-visualização muda enquanto escreves.

## Parágrafos

Um parágrafo é texto seguido. Para começares outro, deixa uma linha em branco.

```markdown
Este é o primeiro parágrafo.
Esta linha continua o mesmo parágrafo.

Este já é outro parágrafo.
```

Uma mudança de linha sem linha em branco não conta: as duas primeiras linhas do exemplo aparecem juntas, no mesmo parágrafo.

## Títulos

```markdown
# Título do documento
## Secção
### Parte de uma secção
```

O número de `#` diz o nível. Um `#` é o título principal, e cada `#` a mais desce um nível. Entre o último `#` e o texto há sempre um espaço: `#Título` aparece como texto normal.

## Negrito, itálico e código dentro de uma frase

| Escreves | Aparece |
| --- | --- |
| `**negrito**` | **negrito** |
| `*itálico*` | *itálico* |
| `` `ola.py` `` | `ola.py` |

O texto entre acentos graves aparece com letra de máquina de escrever. Serve para nomes de ficheiros, de variáveis e de funções, e para comandos. No teclado português, o acento grave não aparece logo: depois de carregares na tecla dele, carrega na barra de espaços.

## Listas

```markdown
- Pão
- Leite
    - meio-gordo
- Ovos

1. Abrir o VS Code
2. Criar o ficheiro
3. Correr o programa
```

Aparece assim:

- Pão
- Leite
    - meio-gordo
- Ovos

1. Abrir o VS Code
2. Criar o ficheiro
3. Correr o programa

Numa lista com marcas, cada linha começa por `-` e um espaço. Numa lista numerada, começa pelo número, um ponto e um espaço. Para pores uma lista dentro de outra, começa a linha com quatro espaços. Deixa uma linha em branco antes e depois de cada lista.

## Blocos de código

````markdown
```python
nome = input("Como te chamas? ")
print("Olá,", nome)
```
````

Aparece assim:

```python
nome = input("Como te chamas? ")
print("Olá,", nome)
```

Um bloco de código começa e acaba com uma linha de três acentos graves. Na primeira linha, a seguir aos acentos, escreves o nome da linguagem, como `python`, e o código aparece com cores. Se te esqueceres da linha do fim, o resto do ficheiro fica todo dentro do bloco.

## Ligações e imagens

```markdown
[Documentação do Python](https://docs.python.org/3/)

![O primeiro programa a correr no terminal](imagens/primeiro-programa.png)
```

Numa ligação, o texto que aparece vai entre parênteses retos, e o endereço entre parênteses curvos, sem espaço entre os dois. Uma imagem escreve-se da mesma maneira, com um `!` à frente. O texto entre parênteses retos descreve a imagem, para quem não a consegue ver. O caminho da imagem conta a partir da pasta onde está o ficheiro `.md`.

## Tabelas

```markdown
| Jogador | Pontos |
| --- | ---: |
| Ana | 12 |
| Rui | 9 |
```

Aparece assim:

| Jogador | Pontos |
| --- | ---: |
| Ana | 12 |
| Rui | 9 |

A primeira linha é o cabeçalho. A segunda separa-o do resto, com `---` em cada coluna. Com `---:`, a coluna fica alinhada à direita, como convém aos números. As barras `|` separam as colunas e não precisam de ficar umas por baixo das outras.

## Um ficheiro completo

Um ficheiro que descreve um programa, com um pouco de tudo:

````markdown
# Tabuada

Programa em Python que pede um número de 1 a 10 e escreve a tabuada dele.

## Como correr

```text
python tabuada.py
```

## O que faz

1. Pede um número até ele estar entre 1 e 10.
2. Escreve a tabuada desse número, de 1 a 10.

## Ficheiros

| Ficheiro | O que tem |
| --- | --- |
| `tabuada.py` | o programa |
| `README.md` | esta descrição |
````

![Rodapé](../imagens/rodape.png)
