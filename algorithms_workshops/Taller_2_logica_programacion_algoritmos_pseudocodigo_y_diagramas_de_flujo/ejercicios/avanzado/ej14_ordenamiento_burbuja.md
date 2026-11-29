# Ejercicio 14 — Ordenamiento

**Nivel:** 🔴 Avanzado


[⬅ Anterior](../avanzado/ej13_primos_rango.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../avanzado/ej15_inventario.md)

---

## 1. Enunciado

**Ordenamiento Burbuja:** Leer un vector de 8 números enteros y ordenarlo de menor a mayor utilizando el método de burbuja. Mostrar el vector ordenado.
## 2. Objetivo
Leer 8 números en un vector, ordenarlos de menor a mayor con el método de burbuja y mostrar el vector antes y después de ordenarlo.


## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| 8 números enteros (vector[1] a vector[8]) | Leer los 8 números en el vector<br>Para pasada desde 1 hasta 7:<br>Para j desde 1 hasta 8 - pasada:<br>si vector[j] > vector[j+1], intercambiarlos usando aux | El vector original<br>El vector después de cada pasada<br>El vector ordenado de menor a mayor |


**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
| vector | Entero (vector de 8) | Vector donde se guardan los 8 números |
| i | Entero | Posición usada para leer y mostrar el vector |
| pasada | Entero | Número de la pasada (vuelta completa por el vector) |
| j | Entero | Posición que se compara con la siguiente (j y j+1) |
| aux | Entero | Variable auxiliar para intercambiar dos números |

## 4. Pseudocódigo

```text
Algoritmo Ordenamiento_burbuja
	Definir vector, i, pasada, j, aux Como Entero
	Dimension vector[8]
	
	
	Para i <- 1 Hasta 8 Con Paso 1 Hacer
		Escribir "Ingrese el número de la posición " i ":"
		Leer vector[i]
	FinPara
	
	
	Escribir ""
	Escribir Sin Saltar "Vector original:  "
	Para i <- 1 Hasta 8 Con Paso 1 Hacer
		Escribir Sin Saltar vector[i], "  "
	FinPara
	Escribir ""
	Escribir ""
	
	
	Para pasada <- 1 Hasta 7 Con Paso 1 Hacer
		Para j <- 1 Hasta 8 - pasada Con Paso 1 Hacer
			Si vector[j] > vector[j + 1] Entonces
				aux <- vector[j]
				vector[j] <- vector[j + 1]
				vector[j + 1] <- aux
			FinSi
		FinPara
		
		
		Escribir Sin Saltar "Pasada ", pasada, ":         "
		Para i <- 1 Hasta 8 Con Paso 1 Hacer
			Escribir Sin Saltar vector[i] "  "
		FinPara
		Escribir ""
	FinPara
	

	Escribir ""
	Escribir Sin Saltar "Vector ordenado:  "
	Para i <- 1 Hasta 8 Con Paso 1 Hacer
		Escribir Sin Saltar vector[i] "  "
	FinPara
	Escribir ""
FinAlgoritmo
```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 14](../../diagramas/ej14_ordenamiento_burbuja.svg)


