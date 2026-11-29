# 📝 Taller 3: Manejo de Arrays en Lógica de Programación

| Concepto | Nombre |
| ----- | ---- |
| **Aprendiz** | Fernando castro |
| **Competencia** | Lógica de Programación |
| **Tema** | Arreglos (Vectores y Matrices) |


---

## Parte 1: Resumen — ¿Qué es un arreglo?

Un arreglo es como una fila de cajitas donde se pueden guardar varios datos con un mismo nombre. En vez de crear muchas variables como `nota1`, `nota2`, `nota3`, se crea una sola, por ejemplo `notas[5]`, y cada cajita se busca con un número que se llama **índice**. El libro de Omar Iván Trejos dice que un arreglo es *"un conjunto de variables en donde cada una de ellas puede ser referenciada utilizando su posición relativa"*, y lo compara con la fila de un banco: si dicen "la quinta persona", todos saben cuál es.

Lo importante de un arreglo es que **todos los datos son del mismo tipo** (todos enteros, todos reales, etc.), que tiene un **nombre**, una **dimensión** (cuántos datos caben) y que el **índice siempre es un número entero**. No se puede pedir `notas[1.5]`.

Hay dos tipos que vimos:

- **Vector:** es una sola fila de casillas y se usa con un índice, por ejemplo `notas[3]`.
- **Matriz:** es como una tabla con filas y columnas y se usa con dos índices, por ejemplo `tabla[2][3]` (fila 2, columna 3). El tamaño de una matriz es filas × columnas, por ejemplo una de 3x4 tiene 12 casillas.

Para llenar o recorrer un arreglo se usan los ciclos. En un vector basta un ciclo `Para`, y en una matriz se usan dos ciclos, uno dentro del otro: el de afuera para las filas y el de adentro para las columnas.

---

## Parte 2: Ejercicios resueltos



### 🟢 Nivel Básico (Vectores)

### Ejercicio 1: Llenar y mostrar un vector

* Leer 8 números enteros en un vector y mostrarlos en pantalla en el mismo orden en que fueron ingresados.

**Pseudocodigo**

```text
Algoritmo Llenar_Mostrar_Vector
	Definir numeros, i Como Entero
	Dimension numeros[8]
	
	Para i <- 1 Hasta 8 Con Paso 1 Hacer
		Escribir "Digite el número ", i, ":"
		Leer numeros[i]
	FinPara
	
	Escribir "Los números ingresados son:"
	Para i <- 1 Hasta 8 Con Paso 1 Hacer
		Escribir numeros[i]
	FinPara
FinAlgoritmo
```

**Prueba de escritorio** (el usuario ingresa 4, 9, 15, 2, 7, 10, 3, 6):

| i | numeros[i] | Pantalla |
| - | ---------- | -------- |
| 1 a 8 | 4, 9, 15, 2, 7, 10, 3, 6 | "Digite el número 1:" (consecutivo hasta) "Digite el número 8:" |
| - | - | "Los números ingresados son:" |
| 1 a 8 | — | 4  9  15  2  7  10  3  6 |

---

### Ejercicio 2: Suma de un vector

* Leer 6 números reales en un vector y calcular la suma de todos sus elementos. Mostrar el resultado.

**Pseudocodigo**

```text
Algoritmo Suma_Vector
	Definir numeros, suma Como Real
	Definir i Como Entero
	Dimension numeros[6]
	
	suma <- 0
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir "Digite el número ", i, ":"
		Leer numeros[i]
		suma <- suma + numeros[i]
	FinPara
	
	Escribir "La suma de los números es: ", suma
FinAlgoritmo
```

**Prueba de escritorio** (2.5, 3.0, 4.5, 1.0, 5.5, 3.5):

| i | numeros[i] | suma |
| - | ---------- | ---- |
| - | - | 0 |
| 1 | 2.5 | 2.5 |
| 2 | 3.0 | 5.5 |
| 3 | 4.5 | 10.0 |
| 4 | 1.0 | 11.0 |
| 5 | 5.5 | 16.5 |
| 6 | 3.5 | 20.0 |

**Pantalla:** "La suma de los números es: 20.0"

---

### Ejercicio 3: Contar números pares

* Leer 10 números enteros en un vector y contar cuántos son pares y cuántos son impares. Mostrar ambos resultados.

**Pseudocodigo**

```text
Algoritmo Contar_Pares_Impares
	Definir numeros, i, pares, impares, residuo Como Entero
	Dimension numeros[10]
	
	pares <- 0
	impares <- 0
	
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		Escribir "Digite el número ", i, ":"
		Leer numeros[i]
	FinPara
	
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		
		residuo <- numeros[i]
		Si residuo < 0 Entonces
			residuo <- -residuo
		FinSi
		Mientras residuo >= 2 Hacer
			residuo <- residuo - 2
		FinMientras
		
		Si residuo = 0 Entonces
			pares <- pares + 1
		SiNo
			impares <- impares + 1
		FinSi
	FinPara
	
	Escribir "Cantidad de pares: ", pares
	Escribir "Cantidad de impares: ", impares
FinAlgoritmo
```

**Prueba de escritorio** (4, 7, 10, 3, 8, 15, 22, 1, 6, 9):

| i | numeros[i] | Lo que queda al restar 2 | ¿Par? | pares | impares |
| - | ---------- | ------------------------ | ----- | ----- | ------- |
| 1 | 4 | 0 | Sí | 1 | 0 |
| 2 | 7 | 1 | No | 1 | 1 |
| 3 | 10 | 0 | Sí | 2 | 1 |
| 4 | 3 | 1 | No | 2 | 2 |
| 5 | 8 | 0 | Sí | 3 | 2 |
| 6 | 15 | 1 | No | 3 | 3 |
| 7 | 22 | 0 | Sí | 4 | 3 |
| 8 | 1 | 1 | No | 4 | 4 |
| 9 | 6 | 0 | Sí | 5 | 4 |
| 10 | 9 | 1 | No | 5 | 5 |

**Pantalla:** "Cantidad de pares: 5" / "Cantidad de impares: 5"

---

### Ejercicio 4: Promedio de un vector

* Leer 5 notas (reales) en un vector y calcular su promedio. Mostrar el promedio.

**Pseudocodigo**

```text
Algoritmo Promedio_Notas
	Definir notas, suma, promedio Como Real
	Definir i Como Entero
	Dimension notas[5]
	
	suma <- 0
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite la nota ", i, ":"
		Leer notas[i]
		suma <- suma + notas[i]
	FinPara
	
	promedio <- suma / 5
	Escribir "El promedio es: ", promedio
FinAlgoritmo
```

**Prueba de escritorio** (3.5, 4.0, 2.8, 4.5, 3.2):

| i | notas[i] | suma |
| - | -------- | ---- |
| 1 | 3.5 | 3.5 |
| 2 | 4.0 | 7.5 |
| 3 | 2.8 | 10.3 |
| 4 | 4.5 | 14.8 |
| 5 | 3.2 | 18.0 |

promedio = 18.0 / 5 = **3.6** → **Pantalla:** "El promedio es: 3.6"

---

### Ejercicio 5: Mostrar en orden inverso

* Leer 7 números enteros en un vector y mostrarlos en pantalla en orden inverso (del último al primero).

**Pseudocodigo**

```text
Algoritmo Orden_Inverso
	Definir numeros, i Como Entero
	Dimension numeros[7]
	
	Para i <- 1 Hasta 7 Con Paso 1 Hacer
		Escribir "Digite el número ", i, ":"
		Leer numeros[i]
	FinPara
	
	Escribir "Los números en orden inverso son:"
	Para i <- 7 Hasta 1 Con Paso -1 Hacer
		Escribir numeros[i]
	FinPara
FinAlgoritmo
```

**Prueba de escritorio** (1, 2, 3, 4, 5, 6, 7):

| i (al mostrar) | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| -------------- | - | - | - | - | - | - | - |
| numeros[i] | 7 | 6 | 5 | 4 | 3 | 2 | 1 |

**Pantalla:** 7  6  5  4  3  2  1

---

### 🟡 Nivel Intermedio (Vectores con lógica)

### Ejercicio 6: Buscar el menor

* Leer 8 números enteros en un vector y determinar cuál es el menor y en qué posición se encuentra.

**Pseudocodigo**

```text
Algoritmo Buscar_Menor
	Definir numeros, i, menor, posicion Como Entero
	Dimension numeros[8]
	
	Para i <- 1 Hasta 8 Con Paso 1 Hacer
		Escribir "Digite el número ", i, ":"
		Leer numeros[i]
	FinPara
	
	menor <- numeros[1]
	posicion <- 1
	Para i <- 2 Hasta 8 Con Paso 1 Hacer
		Si numeros[i] < menor Entonces
			menor <- numeros[i]
			posicion <- i
		FinSi
	FinPara
	
	Escribir "El menor es ", menor, " y está en la posición ", posicion
FinAlgoritmo
```

**Prueba de escritorio** (12, 5, 8, -3, 20, 7, -3, 15):

| i | numeros[i] | ¿numeros[i] < menor? | menor | posicion |
| - | ---------- | -------------------- | ----- | -------- |
| - | - | - | 12 | 1 |
| 2 | 5 | Sí | 5 | 2 |
| 3 | 8 | No | 5 | 2 |
| 4 | -3 | Sí | -3 | 4 |
| 5 | 20 | No | -3 | 4 |
| 6 | 7 | No | -3 | 4 |
| 7 | -3 | No (es igual, no menor) | -3 | 4 |
| 8 | 15 | No | -3 | 4 |

**Pantalla:** "El menor es -3 y está en la posición 4"

---

### Ejercicio 7: Contar un valor específico

* Leer 10 números enteros en un vector, luego leer un número adicional y determinar cuántas veces aparece ese número en el vector.

**Pseudocodigo**

```text
Algoritmo Contar_Valor
	Definir numeros, i, buscado, veces Como Entero
	Dimension numeros[10]
	
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		Escribir "Digite el número ", i, ":"
		Leer numeros[i]
	FinPara
	
	Escribir "Digite el número que desea buscar:"
	Leer buscado
	
	veces <- 0
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		Si numeros[i] = buscado Entonces
			veces <- veces + 1
		FinSi
	FinPara
	
	Escribir "El número ", buscado, " aparece ", veces, " veces"
FinAlgoritmo
```

**Prueba de escritorio** (2, 5, 2, 8, 2, 3, 5, 2, 9, 1 y buscado = 2):

| i | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| - | - | - | - | - | - | - | - | - | - | -- |
| numeros[i] | 2 | 5 | 2 | 8 | 2 | 3 | 5 | 2 | 9 | 1 |
| ¿Igual a 2? | Sí | No | Sí | No | Sí | No | No | Sí | No | No |
| veces | 1 | 1 | 2 | 2 | 3 | 3 | 3 | 4 | 4 | 4 |

**Pantalla:** "El número 2 aparece 4 veces"

---

### Ejercicio 8: Vector de factoriales

* Leer 5 números enteros en un vector y calcular el factorial de cada uno, almacenándolos en otro vector. Mostrar ambos vectores.

**Pseudocodigo**

```text
Algoritmo Vector_Factoriales
	Definir numeros, factoriales, i, j, fact Como Entero
	Dimension numeros[5]
	Dimension factoriales[5]
	
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite el número ", i, ":"
		Leer numeros[i]
	FinPara
	
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		fact <- 1
		Para j <- 1 Hasta numeros[i] Con Paso 1 Hacer
			fact <- fact * j
		FinPara
		factoriales[i] <- fact
	FinPara
	
	Escribir "Número  -  Factorial"
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir numeros[i], "  -  ", factoriales[i]
	FinPara
FinAlgoritmo
```

**Prueba de escritorio** (3, 0, 5, 1, 4):

| i | numeros[i] | Multiplicaciones | factoriales[i] |
| - | ---------- | ---------------- | -------------- |
| 1 | 3 | 1 × 2 × 3 | 6 |
| 2 | 0 | (el ciclo no se hace) | 1 |
| 3 | 5 | 1 × 2 × 3 × 4 × 5 | 120 |
| 4 | 1 | 1 | 1 |
| 5 | 4 | 1 × 2 × 3 × 4 | 24 |

---

### Ejercicio 9: Invertir un vector

* Leer 6 números enteros en un vector y crear un nuevo vector con los elementos en orden inverso. Mostrar ambos vectores.

**Pseudocodigo**

```text
Algoritmo Invertir_Vector
	Definir original, invertido, i Como Entero
	Dimension original[6]
	Dimension invertido[6]
	
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir "Digite el número ", i, ":"
		Leer original[i]
	FinPara
	
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		invertido[i] <- original[7 - i]
	FinPara
	
	Escribir "Vector original:"
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir Sin Saltar original[i], "  "
	FinPara
	Escribir ""
	
	Escribir "Vector invertido:"
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir Sin Saltar invertido[i], "  "
	FinPara
	Escribir ""
FinAlgoritmo
```

**Prueba de escritorio** (10, 20, 30, 40, 50, 60):

| i | 7 - i | original[7 - i] | invertido[i] |
| - | ----- | --------------- | ------------ |
| 1 | 6 | 60 | 60 |
| 2 | 5 | 50 | 50 |
| 3 | 4 | 40 | 40 |
| 4 | 3 | 30 | 30 |
| 5 | 2 | 20 | 20 |
| 6 | 1 | 10 | 10 |

---

### Ejercicio 10: Suma de vectores

* Leer dos vectores de 5 elementos cada uno y crear un tercer vector que contenga la suma de los elementos correspondientes. Mostrar el vector resultante.

**Pseudocodigo**

```text
Algoritmo Suma_Vectores
	Definir a, b, c, i Como Entero
	Dimension a[5]
	Dimension b[5]
	Dimension c[5]
	
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite el número ", i, " del vector A:"
		Leer a[i]
	FinPara
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite el número ", i, " del vector B:"
		Leer b[i]
	FinPara
	
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		c[i] <- a[i] + b[i]
	FinPara
	
	Escribir "El vector resultante es:"
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir Sin Saltar c[i], "  "
	FinPara
	Escribir ""
FinAlgoritmo
```

**Prueba de escritorio** (A = 1, 2, 3, 4, 5 y B = 10, 20, 30, 40, 50):

| i | a[i] | b[i] | c[i] = a[i] + b[i] |
| - | ---- | ---- | ------------------ |
| 1 | 1 | 10 | 11 |
| 2 | 2 | 20 | 22 |
| 3 | 3 | 30 | 33 |
| 4 | 4 | 40 | 44 |
| 5 | 5 | 50 | 55 |

---

### 🔴 Nivel Avanzado (Matrices)

### Ejercicio 11: Llenar y mostrar una matriz

* Leer una matriz de 3x3 (9 números enteros) y mostrarla en pantalla en forma de tabla.

**Pseudocodigo**

```text
Algoritmo Mostrar_Matriz
	Definir matriz, i, j Como Entero
	Dimension matriz[3,3]
	
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir "Digite el valor para [", i, "][", j, "]:"
			Leer matriz[i,j]
		FinPara
	FinPara
	
	Escribir "La matriz ingresada es:"
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir Sin Saltar matriz[i,j], "  "
		FinPara
		Escribir ""
	FinPara
FinAlgoritmo
```

**Prueba de escritorio** (1 a 9 por filas). **Pantalla:**

```text
1  2  3
4  5  6
7  8  9
```

---

### Ejercicio 12: Suma de filas y columnas

* Leer una matriz de 4x4 y calcular la suma de cada fila y la suma de cada columna. Mostrar los resultados.

**Pseudocodigo**
```text
Algoritmo Suma_Filas_Columnas
	Definir matriz, i, j, suma Como Entero
	Dimension matriz[4,4]
	
	Para i <- 1 Hasta 4 Con Paso 1 Hacer
		Para j <- 1 Hasta 4 Con Paso 1 Hacer
			Escribir "Digite el valor para [", i, "][", j, "]:"
			Leer matriz[i,j]
		FinPara
	FinPara
	
	Para i <- 1 Hasta 4 Con Paso 1 Hacer
		suma <- 0
		Para j <- 1 Hasta 4 Con Paso 1 Hacer
			suma <- suma + matriz[i,j]
		FinPara
		Escribir "Suma de la fila ", i, ": ", suma
	FinPara
	
	Para j <- 1 Hasta 4 Con Paso 1 Hacer
		suma <- 0
		Para i <- 1 Hasta 4 Con Paso 1 Hacer
			suma <- suma + matriz[i,j]
		FinPara
		Escribir "Suma de la columna ", j, ": ", suma
	FinPara
FinAlgoritmo
```

**Prueba de escritorio** (matriz con los números del 1 al 16):

| | Col 1 | Col 2 | Col 3 | Col 4 | **Suma fila** |
| - | ----- | ----- | ----- | ----- | ------------- |
| **Fila 1** | 1 | 2 | 3 | 4 | **10** |
| **Fila 2** | 5 | 6 | 7 | 8 | **26** |
| **Fila 3** | 9 | 10 | 11 | 12 | **42** |
| **Fila 4** | 13 | 14 | 15 | 16 | **58** |
| **Suma columna** | **28** | **32** | **36** | **40** | |

---

### Ejercicio 13: Buscar un valor en una matriz

* Leer una matriz de 3x3, luego leer un número adicional y determinar si ese número se encuentra en la matriz y en qué posición (fila, columna).

**Pseudocodigo**

```text
Algoritmo Buscar_En_Matriz
	Definir matriz, i, j, buscado Como Entero
	Definir encontrado Como Logico
	Dimension matriz[3,3]
	
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir "Digite el valor para [", i, "][", j, "]:"
			Leer matriz[i,j]
		FinPara
	FinPara
	
	Escribir "Digite el número que desea buscar:"
	Leer buscado
	
	encontrado <- Falso
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Si matriz[i,j] = buscado Entonces
				Escribir "Se encontró en la fila ", i, ", columna ", j
				encontrado <- Verdadero
			FinSi
		FinPara
	FinPara
	
	Si NO encontrado Entonces
		Escribir "El número no está en la matriz"
	FinSi
FinAlgoritmo
```

**Prueba de escritorio** (matriz `4 8 1 / 7 3 9 / 2 6 5`):

| Caso | buscado | ¿Dónde está? | Pantalla |
| ---- | ------- | ------------ | -------- |
| 1 | 9 | matriz[2,3] | "Se encontró en la fila 2, columna 3" |
| 2 | 10 | En ninguna parte | "El número no está en la matriz" |

---

### Ejercicio 14: Transponer una matriz

**Enunciado:** Leer una matriz de 3x3 y crear su matriz transpuesta (intercambiar filas por columnas). Mostrar ambas matrices.

**Pseudocodigo**

```text
Algoritmo Transpuesta
	Definir matriz, transpuesta, i, j Como Entero
	Dimension matriz[3,3]
	Dimension transpuesta[3,3]
	
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir "Digite el valor para [", i, "][", j, "]:"
			Leer matriz[i,j]
		FinPara
	FinPara
	
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			transpuesta[j,i] <- matriz[i,j]
		FinPara
	FinPara
	
	Escribir "Matriz original:"
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir Sin Saltar matriz[i,j], "  "
		FinPara
		Escribir ""
	FinPara
	
	Escribir "Matriz transpuesta:"
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir Sin Saltar transpuesta[i,j], "  "
		FinPara
		Escribir ""
	FinPara
FinAlgoritmo
```

**Prueba de escritorio:**

| Matriz original | Matriz transpuesta |
| --------------- | ------------------ |
| 1  2  3 | 1  4  7 |
| 4  5  6 | 2  5  8 |
| 7  8  9 | 3  6  9 |

La primera fila (1, 2, 3) quedó como primera columna.

---

### Ejercicio 15: Contar números primos en una matriz

**Enunciado:** Leer una matriz de 4x4 y contar cuántos de sus elementos son números primos. Mostrar el total.

**Pseudocodigo**

```text
Algoritmo Primos_En_Matriz
	Definir matriz, i, j, num, d, residuo, contador Como Entero
	Definir es_primo Como Logico
	Dimension matriz[4,4]
	
	Para i <- 1 Hasta 4 Con Paso 1 Hacer
		Para j <- 1 Hasta 4 Con Paso 1 Hacer
			Escribir "Digite el valor para [", i, "][", j, "]:"
			Leer matriz[i,j]
		FinPara
	FinPara
	
	contador <- 0
	Para i <- 1 Hasta 4 Con Paso 1 Hacer
		Para j <- 1 Hasta 4 Con Paso 1 Hacer
			num <- matriz[i,j]
			Si num < 2 Entonces
				es_primo <- Falso
			SiNo
				es_primo <- Verdadero
				d <- 2
				Mientras d * d <= num Y es_primo Hacer
					// Sin MOD: le resto d hasta que quede menos que d
					residuo <- num
					Mientras residuo >= d Hacer
						residuo <- residuo - d
					FinMientras
					Si residuo = 0 Entonces
						es_primo <- Falso
					FinSi
					d <- d + 1
				FinMientras
			FinSi
			
			Si es_primo Entonces
				contador <- contador + 1
			FinSi
		FinPara
	FinPara
	
	Escribir "La matriz tiene ", contador, " números primos"
FinAlgoritmo
```

**Prueba de escritorio:**

| | Col 1 | Col 2 | Col 3 | Col 4 |
| - | ----- | ----- | ----- | ----- |
| **Fila 1** | **2** ✅ | 4 | **7** ✅ | 9 |
| **Fila 2** | **11** ✅ | 15 | 1 | **13** ✅ |
| **Fila 3** | 6 | **17** ✅ | 21 | **3** ✅ |
| **Fila 4** | 25 | **19** ✅ | 8 | 0 |

Primos encontrados: 2, 7, 11, 13, 17, 3, 19 → **Pantalla:** "La matriz tiene 7 números primos"

Ejemplo con el 9: con d = 2 → 9, 7, 5, 3, 1 → queda 1, no es exacto. Con d = 3 → 9, 6, 3, 0 → queda 0, sí es exacto, entonces 9 no es primo.

---

## Reflexión final

Al principio los arreglos me confundían, porque no entendía por qué se ponía un número entre corchetes. Luego entendí que ese número es la posición, como el puesto en una fila. Lo que más me sirvió fue ver que con un ciclo `Para` puedo llenar o mostrar muchos datos sin escribir la misma instrucción una y otra vez. Con las matrices me costó más, porque hay que pensar en filas y columnas al mismo tiempo, pero haciendo las pruebas de escritorio en tablas lo pude ver más claro. Creo que los arreglos son muy importantes en programación porque casi siempre se trabaja con muchos datos, como las notas de un curso o los productos de una tienda, y sería imposible manejarlos con variables sueltas.
