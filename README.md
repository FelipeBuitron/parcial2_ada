# Examen práctico: Árboles y Heaps

**Curso:** Fundamentos de Análisis y Diseño de Algoritmos (segundo examen parcial)
**Integrantes:** Andrés Felipe [apellido] y [nombre de tu pareja]
**Lenguaje:** Python 3

## Ejercicios resueltos

| # | Ejercicio (HackerRank) | Tema | Archivo | Tiempo | Espacio |
|---|---|---|---|---|---|
| 1 | Tree: Height of a Binary Tree | Trees | `altura_arbol.py` | O(n) | O(h) |
| 2 | Jesse and Cookies | Heaps | `jesse_cookies.py` | O(n log n) | O(1) adicional |

## Cómo ejecutar

### Requisitos
- Python 3 instalado (https://www.python.org/downloads). Al instalar en Windows, marcar la casilla **"Add python.exe to PATH"**.
- No se necesitan librerías externas: solo se usa `heapq`, que viene con Python.

### Pasos
1. Descargar el repositorio: botón verde **Code → Download ZIP** y descomprimirlo.
2. Abrir una terminal dentro de la carpeta (en Windows: escribir `cmd` en la barra de direcciones del Explorador y presionar Enter).
3. Ejecutar el ejercicio que se quiera probar e ingresar los datos por teclado.

### Ejercicio 1: altura de un árbol
```
python altura_arbol.py
```
Entrada: en la primera línea la cantidad de nodos, y en la segunda los valores separados por espacios.

Ejemplo:
```
7
3 5 2 1 4 6 7
```
Salida esperada: `3`

### Ejercicio 2: Jesse and Cookies
```
python jesse_cookies.py
```
Entrada: en la primera línea `n` y `k` (cantidad de galletas y dulzor mínimo), y en la segunda los dulzores de las galletas.

Ejemplo:
```
6 7
1 2 3 9 10 12
```
Salida esperada: `2`

Si Python no se reconoce con `python`, probar con `py`.

## Explicación breve de las soluciones

**Ejercicio 1.** Se usa recursión. La altura de un árbol vacío es -1 y la de un nodo es 1 más la mayor altura de sus dos hijos. Cada nodo se visita una sola vez, por eso el tiempo es O(n). La pila de llamadas llega hasta la altura del árbol, por eso el espacio es O(h).

**Ejercicio 2.** Se usa un montón mínimo (`heapq`). En cada paso se extraen las dos galletas menos dulces, se inserta la nueva (`menor + 2 × segundo menor`) y se cuenta una mezcla, hasta que todas sean mayores o iguales a k. `heapify` cuesta O(n) y cada vuelta cuesta O(log n) con a lo sumo n − 1 vueltas, por lo que el total es O(n log n).

## Entregables

- Informe de complejidad computacional: [enlace o nombre del archivo]
- Video del ejercicio 1: [enlace]
- Video del ejercicio 2: [enlace]# Examen práctico: Árboles y Heaps

**Curso:** Fundamentos de Análisis y Diseño de Algoritmos (segundo examen parcial)
**Integrantes:** Andrés Felipe [apellido] y [nombre de tu pareja]
**Lenguaje:** Python 3

## Ejercicios resueltos

| # | Ejercicio (HackerRank) | Tema | Archivo | Tiempo | Espacio |
|---|---|---|---|---|---|
| 1 | Tree: Height of a Binary Tree | Trees | `altura_arbol.py` | O(n) | O(h) |
| 2 | Jesse and Cookies | Heaps | `jesse_cookies.py` | O(n log n) | O(1) adicional |

## Cómo ejecutar

### Requisitos
- Python 3 instalado (https://www.python.org/downloads). Al instalar en Windows, marcar la casilla **"Add python.exe to PATH"**.
- No se necesitan librerías externas: solo se usa `heapq`, que viene con Python.

### Pasos
1. Descargar el repositorio: botón verde **Code → Download ZIP** y descomprimirlo.
2. Abrir una terminal dentro de la carpeta (en Windows: escribir `cmd` en la barra de direcciones del Explorador y presionar Enter).
3. Ejecutar el ejercicio que se quiera probar e ingresar los datos por teclado.

### Ejercicio 1: altura de un árbol
```
python altura_arbol.py
```
Entrada: en la primera línea la cantidad de nodos, y en la segunda los valores separados por espacios.

Ejemplo:
```
7
3 5 2 1 4 6 7
```
Salida esperada: `3`

### Ejercicio 2: Jesse and Cookies
```
python jesse_cookies.py
```
Entrada: en la primera línea `n` y `k` (cantidad de galletas y dulzor mínimo), y en la segunda los dulzores de las galletas.

Ejemplo:
```
6 7
1 2 3 9 10 12
```
Salida esperada: `2`

Si Python no se reconoce con `python`, probar con `py`.

## Explicación breve de las soluciones

**Ejercicio 1.** Se usa recursión. La altura de un árbol vacío es -1 y la de un nodo es 1 más la mayor altura de sus dos hijos. Cada nodo se visita una sola vez, por eso el tiempo es O(n). La pila de llamadas llega hasta la altura del árbol, por eso el espacio es O(h).

**Ejercicio 2.** Se usa un montón mínimo (`heapq`). En cada paso se extraen las dos galletas menos dulces, se inserta la nueva (`menor + 2 × segundo menor`) y se cuenta una mezcla, hasta que todas sean mayores o iguales a k. `heapify` cuesta O(n) y cada vuelta cuesta O(log n) con a lo sumo n − 1 vueltas, por lo que el total es O(n log n).
