## O sistema de importação

O código Python em um [módulo](https://docs.python.org/pt-br/3/glossary.html#term-module) obtém acesso ao código em outro módulo pelo processo de [importação](https://docs.python.org/pt-br/3/glossary.html#term-importing) dele. A instrução [import](https://docs.python.org/pt-br/3/reference/simple_stmts.html#import) é a maneira mais comum de invocar o mecanismo de importação.

### Exemplo:
`import math` Importa o módulo math no módulo atual e permite usar funções como pow() e log() escritas no módulo math.

## Funções lambda
Uma função lambda é uma pequena função anônima.

Uma função lambda pode receber qualquer número de argumentos, mas pode conter apenas uma expressão.

### Sintaxe
`lambda argumentos : expressão`
A expressão é executada e o resultado é retornado.

### Exemplo:
`clear = lambda: os.system('cls')` Atribui o argumento( função neste caso ) à variável clear, que se torna uma função com o argumento 'cls'

## O loop while
Com o loop while, podemos executar um conjunto de instruções enquanto uma condição for verdadeira.

### Exemplo:
`i = 1`<br>
`while i < 6:`<br>
`  print(i)`<br>
`  i += 1` <br>
**output--->** 1 2 3 4 5<br>
[while.py](https://github.com/fritzkliewer/programacao/blob/main/while.py)

## O loop For
Os loops `for` são utilizados quando se deseja repetir um bloco de código um número fixo de vezes. O loop `for` é sempre empregado em conjunto com um objeto iterável, como uma lista ou um intervalo (`range`). Em Python, a instrução `for` percorre os elementos de uma sequência, um a um, executando o bloco de código a cada iteração. Diferente do `for`, o loop `while` é utilizado quando uma condição precisa ser verificada a cada iteração, ou quando se deseja repetir um bloco de código indefinidamente.

### Exemplos:
`for x in range(0, 3):`<br>
`  print("Estamos na iteração %d" % (x))`<br>
[for.py](https://github.com/fritzkliewer/programacao/blob/main/for.py)


## Lista
Listas são usadas para armazenar múltiplos itens em uma única variável.

As listas são um dos 4 tipos de dados nativos do Python usados ​​para armazenar coleções de dados; os outros 3 são Tuple, Set e Dictionary, cada um com características e usos diferentes.

Os itens de uma lista são ordenados, mutáveis ​​e permitem valores duplicados.

Os itens de uma lista são indexados: o primeiro item tem o índice [0], o segundo item tem o índice [1], e assim por diante.

Quando dizemos que as listas são ordenadas, isso significa que os itens possuem uma ordem definida, e essa ordem não será alterada.

Se você adicionar novos itens a uma lista, eles serão inseridos ao final dela.

**Nota:** Existem alguns métodos de lista que podem alterar a ordem, mas, de modo geral, a ordem dos itens permanece inalterada.

As listas são mutáveis, o que significa que podemos alterar, adicionar ou remover itens após a criação da lista.

Como as listas são indexadas, elas podem conter itens com o mesmo valor:

Listas são criadas usando colchetes:

`listafrutas = ["maçã", "banana", "cereja", "banana"]` <br>  `print(listafrutas[1])` **output--->** banana