Bienvenido a la Wiki del proyecto de Compiladores B.

## LR1

### Tokenizacion (Análisis Léxico)
Primera módulo del algoritmo LR1.

Entrada:
 - Gramática en texto plano.

Salida:
 - Identifica cada producción y obtiene los tokens tanto del lado izquierdo como derecho de la flecha. También calcula los primeros de cada producción.

Ejemplo.
```
  Tokenizer t = new Tokenizer("A -> aA | a");
  
  t.Productions; // Devuelve List<Production>
  t.Productions[0].Beta; // Devuelve List<Token> con los valores de [Token(a), Token(A)]  
```

### Cálculo de AFD
Grafo para poder crear la tabla de análisis sintáctico.

Entrada:
 - Conjunto de producciones con sus elementos de primero ya calculados.

Salida:
 - AFD representado por una lista de nodos, cada nodo contiene sus producciones y aristas para llegar al siguiente nodo.

### Tabla de Análisis Sintáctico
Entrada:
 - AFD

Salida:
 - Lista de estados, donde cada estado contiene las acciones a ejecutar por Token. Por ejemplo

| Estado |  + | -  | $ | E |
|:------:|:--:|----|:-:|---|
|    0   | s2 | s4 | a | 1 |
|    1   |    | r4 |   | 1 |

```
List<State> states;

print(states[0].nonTerminals["+"].action); // Imprimirá s
print(states[0].nonTerminals["+"].state); // Imprimirá 2
```

### Tabla de acciones
