Bienvenido a la Wiki del proyecto de Compiladores B.

## LR1

### Tokenizacion (Análisis Léxico)
Primera módulo del algoritmo LR1. Detalles sobre el modelo en el [Issue 4](https://github.com/patriciomartinez/LR1-Compiladores-B-UASLP/issues/4)

Entrada:
 - Gramática en texto plano.

Salida:
 - Identifica cada producción y obtiene los tokens tanto del lado izquierdo como derecho de la flecha.

Ejemplo.
```
  Tokenizer t = new Tokenizer("A -> aA | a");
  
  t.Productions; // Devuelve List<Production>
  t.Productions[0].Left; // Devuelve List<Token> con los valores de [Token(a), Token(A)]  
```

### Cálculo de Primeros
De forma iterativa se calculan los primeros terminales de cada producción [Issue 8](https://github.com/patriciomartinez/LR1-Compiladores-B-UASLP/issues/8)

Entrada: 
 - Gramática y sus tokens.

Salida:
 - Una estructura que contiene los primeros.

Ejemplo: 
```
class Primeros
{
    public Token NT; // Token del que se calculan los primeros
    public Terminales = new List<Token>() //Lista de tokens terminales 

}

//Ejemplo de llamada al calculo de primeros
List<Primeros> primeros= Primeros.CalculaPrimeros(producciones); // devuelve una lista de la clase Primeros con el calculo de primeros para cada No Terminal.

```

### Cálculo de AFD
Autómata para poder crear la tabla de análisis sintáctico. Detalles sobre el modelo en el [Issue](https://github.com/patriciomartinez/LR1-Compiladores-B-UASLP/issues/3)

Entrada:
 - Conjunto de producciones con sus elementos de primero ya calculados.

Salida:
 - AFD representado por una lista de nodos, cada nodo contiene sus producciones y aristas para llegar al siguiente nodo.

### Tabla de Análisis Sintáctico
Detalles sobre el modelo en el [Issue 7](https://github.com/patriciomartinez/LR1-Compiladores-B-UASLP/issues/7)

Entrada:
 - AFD

Salida:
 - Lista de estados, donde cada estado contiene las acciones a ejecutar por Token. Por ejemplo

| Estado |  + | -  | $ | E |
|:------:|:--:|----|:-:|---|
|    0   | s2 | s4 | a | 1 |
|    1   |    | r4 |   | 1 |

Ejemplo:
```
List<State> states;

print(states[0].nonTerminals["+"].action); // Imprimirá s
print(states[0].nonTerminals["+"].state); // Imprimirá 2
```

### Tabla de acciones
Utiliza la Tabla de Análisis sintáctico para evaluar que una cadena sea correcta.

Entrada:
 - Lista de estados

Salida: 
 - Booleano para indicar si es correcta o no.

### Diagrama General
https://drive.google.com/open?id=1eOoOLFpoAQyruoF5P0EKCtGcQ09V60nT