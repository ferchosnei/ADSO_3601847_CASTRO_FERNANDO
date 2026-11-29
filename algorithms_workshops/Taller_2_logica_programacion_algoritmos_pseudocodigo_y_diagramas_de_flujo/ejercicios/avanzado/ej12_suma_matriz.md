# Ejercicio 12 — Suma de una matriz

**Nivel:** 🔴 Avanzado


[⬅ Anterior](../avanzado/ej11_mayor_menor_vector.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../avanzado/ej13_primos_rango.md)

---

## 1. Enunciado

**Suma de Matriz:** Leer una matriz de 3x3 (9 números enteros). Calcular la suma de todos sus elementos y la suma de su diagonal principal.

## 2. Objetivo

Leer una matriz de 3 filas por 3 columnas, mostrarla en pantalla señalando su diagonal principal, y calcular la suma de todos sus elementos y la suma de la diagonal.


## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| 9 números enteros (matriz[1,1] a matriz[3,3]) | Leer la matriz con dos ciclos anidados (filas y columnas)<br>sumaTotal = 0, sumaDiagonal = 0<br>Recorrer la matriz con dos ciclos anidados:<br>sumaTotal = sumaTotal + matriz[f,c]<br>si f = c, el número es de la diagonal: sumaDiagonal = sumaDiagonal + matriz[f,c] y se muestra entre corchetes | La matriz con la diagonal marcada<br>Los números de la diagonal<br>La suma total<br>La suma de la diagonal |


**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
| matriz | Entero (matriz de 3x3) | Matriz donde se guardan los 9 números |
| f | Entero | Número de la fila (1 a 3) |
| c | Entero | Número de la columna (1 a 3) |
| sumaTotal | Entero | Acumulador de todos los elementos |
| sumaDiagonal | Entero | Acumulador de los elementos de la diagonal principal |


## 4. Pseudocódigo

```text
Algoritmo suma_matriz
	Definir matriz, f, c, sumaTotal, sumaDiagonal Como Entero
	Dimension matriz[3,3]

	Para f <- 1 Hasta 3 Con Paso 1 Hacer
		Para c <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir "Ingrese el número de la fila " f ", columna " c ":"
			Leer matriz[f,c]
		FinPara
	FinPara
	
	sumaTotal <- 0
	sumaDiagonal <- 0
	
	
	Escribir ""
	Escribir "Matriz ingresada (la diagonal principal está entre [ ]):"
	Para f <- 1 Hasta 3 Con Paso 1 Hacer
		Para c <- 1 Hasta 3 Con Paso 1 Hacer
			sumaTotal <- sumaTotal + matriz[f,c]
			
			Si f = c Entonces
				sumaDiagonal <- sumaDiagonal + matriz[f,c]
				Escribir Sin Saltar "[" matriz[f,c] "]  "
			SiNo
				Escribir Sin Saltar " " matriz[f,c] "   "
			FinSi
		FinPara
		Escribir ""
	FinPara
	

	Escribir ""
	Escribir Sin Saltar "Diagonal principal: "
	Para f <- 1 Hasta 3 Con Paso 1 Hacer
		Escribir Sin Saltar matriz[f,f]
		Si f < 3 Entonces
			Escribir Sin Saltar " + "
		FinSi
	FinPara
	Escribir " = " sumaDiagonal
	
	Escribir "Suma de todos los elementos: " sumaTotal
	Escribir "Suma de la diagonal principal: " sumaDiagonal
FinAlgoritmo
```

## 5. Diagrama de flujo

<!-- Guarda tu imagen de PSeInt como diagramas/ej12_suma_matriz.png (reemplaza la de ejemplo) -->
![Diagrama de flujo ejercicio 12](../../diagramas/ej12_suma_matriz.svg)

