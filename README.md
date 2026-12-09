# push_swap

Ordenación de una pila de enteros con un conjunto limitado de operaciones sobre dos pilas, buscando el menor
número de movimientos. Proyecto del cursus de 42.

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Make](https://img.shields.io/badge/Make-427819?style=for-the-badge&logo=gnu&logoColor=white)
![42](https://img.shields.io/badge/42-000000?style=for-the-badge&logo=42&logoColor=white)

## Objetivo del subject

El programa recibe una lista de enteros (la pila `a`, el primero es la cima) y debe imprimir por la salida
estándar la secuencia de instrucciones que la deja ordenada de menor a mayor, usando una pila auxiliar `b`
vacía al inicio. Si la entrada no es válida debe escribir `Error` en la salida de error.

| Instrucción | Efecto |
| --- | --- |
| `sa` / `sb` / `ss` | Intercambia los dos primeros elementos de `a`, de `b` o de ambas |
| `pa` / `pb` | Pasa el primer elemento de `b` a `a` / de `a` a `b` |
| `ra` / `rb` / `rr` | Rota hacia arriba: el primero pasa a ser el último |
| `rra` / `rrb` / `rrr` | Rota hacia abajo: el último pasa a ser el primero |

## Características

- **Parseo flexible**: acepta los números como argumentos separados o en una misma cadena
  (`./push_swap "3 2 1" 5 4`), con un `ft_split` propio.
- **Validación**: rechaza argumentos vacíos o solo con espacios, caracteres no numéricos, valores fuera del
  rango de `int` y duplicados (`Error\n` por stderr).
- Si la pila ya está ordenada no imprime nada.
- **Estrategia según el tamaño** (`src/algorithm/sort.c`):
  - 2 elementos: como mucho un `sa`.
  - 3 elementos: `sort_three`, caso a caso, con 2 instrucciones como máximo.
  - 4 y 5 elementos: `sort_five` pasa los mínimos a `b`, ordena los 3 restantes y los devuelve.
  - Más de 5: normaliza los valores a índices (`assign_indexes`) y aplica **ordenación por chunks**
    (5 chunks hasta 100 números, 11 a partir de ahí). Empuja a `b` cada rango de índices, rotando `b` para
    dejar la mitad superior del chunk abajo, y después devuelve a `a` siempre el máximo de `b` por el camino
    de rotación más corto (`rb` o `rrb`).

## Rendimiento

Medido con entradas aleatorias (20 ejecuciones por tamaño, valor máximo observado) y comprobando que el
resultado queda ordenado:

| Tamaño | Instrucciones (máx.) |
| --- | --- |
| 3 | 2 |
| 5 | 10 |
| 100 | ~680 |
| 500 | ~5940 |

## Estructura del proyecto

```
.
├── Makefile
├── include/
│   └── push_swap.h              # t_node, operaciones y prototipos
├── src/
│   ├── main.c                   # Validación de argumentos y flujo principal
│   ├── parse/                   # split, atoi con control de overflow, duplicados, liberación de memoria
│   ├── movements/               # sa/sb/ss, pa/pb, ra/rb/rr, rra/rrb/rrr
│   └── algorithm/               # sort, sort_small, chunk_sort, assign_indexes, stack_utils
└── RESPUESTAS_EVALUACION.md     # Notas para la defensa: flujo, parseo y algoritmo explicados
```

## Compilación

```sh
make        # genera ./push_swap
make clean  # borra los .o
make fclean # borra los .o y el ejecutable
make re     # recompila desde cero
```

Se compila con `-Wall -Wextra -Werror`.

## Uso

```sh
./push_swap 2 1 3
# sa

./push_swap "3 2 1"
# sa
# rra

./push_swap 1 1
# Error
```

### Cómo probarlo

Contar instrucciones con 100 números aleatorios:

```sh
ARG=$(shuf -i 1-1000 -n 100 | tr '\n' ' '); ./push_swap $ARG | wc -l
```

Comprobar que el resultado es correcto con el `checker` que proporciona 42 para tu sistema:

```sh
ARG=$(shuf -i 1-1000 -n 500 | tr '\n' ' '); ./push_swap $ARG | ./checker_linux $ARG
# OK
```

Memoria:

```sh
valgrind --leak-check=full ./push_swap 5 4 3 2 1
```

## Normas

El código sigue la Norma de 42 (cabeceras de 42, sin bucles `for`, funciones cortas repartidas en ficheros por
responsabilidad). Para comprobarlo:

```sh
norminette src include
```

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
