# Ejercicio 11 — Mayor y menor de un vector

**Nivel:** 🔴 Avanzado


[⬅ Anterior](../intermedio/ej10_validar_contrasena.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../avanzado/ej12_suma_matriz.md)

---

## 1. Enunciado

**Mayor y Menor en un Vector:** Leer 10 números enteros en un vector. Determinar cuál es el número mayor, cuál es el menor y en qué posiciones se encuentran.
## 2. Objetivo

Guardar 10 números enteros en un vector, encontrar el mayor y el menor, y mostrar en qué posición del vector está cada uno.

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| 10 números enteros (numeros[1] a numeros[10]) | Leer los 10 números en el vector<br>mayor = numeros[1], posMayor = 1<br>menor = numeros[1], posMenor = 1<br>Para i desde 2 hasta 10:<br>si numeros[i] > mayor, guardar nuevo mayor y su posición<br>si numeros[i] < menor, guardar nuevo menor y su posición | El número mayor y su posición<br>El número menor y su posición |

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
|Numeros    | entero (vector de 10)     |vector donde se guardan los 10 numeros    |
|i|entero|posiciuon del vector que se esta trabajando|
|mayor|entero|numero mayor encontrado hasta el momento|
|menor|entero|numero menor encontrado hasta el momento|
|posmayor|entero|posicion del numero mayor en el vector|
|posmenor|entero|posicion del numero menor en el vector|

## 4. Pseudocódigo

```text
Algoritmo MayorMenorVector
	Definir numeros, i, mayor, menor, posmayor, posmenor Como Entero
	Dimensionar numeros(10)
	Para i<-1 Hasta 10 Con Paso 1 Hacer
		Escribir 'Ingrese el número de la posición ', i, ':'
		Leer numeros[i]
	FinPara
	Escribir 'Vector ingresado:'
	Para i<-1 Hasta 10 Con Paso 1 Hacer
		Escribir numeros[i], '  'Sin Saltar
	FinPara
	Escribir ''
	mayor <- numeros[1]
	posmayor <- 1
	menor <- numeros[1]
	posmenor <- 1
	Para i<-2 Hasta 10 Con Paso 1 Hacer
		Si numeros[i]>mayor Entonces
			mayor <- numeros[i]
			posmayor <- i
		FinSi
		Si numeros[i]<menor Entonces
			menor <- numeros[i]
			posmenor <- i
		FinSi
	FinPara
	Escribir 'El número mayor es ', mayor, ' y está en la posición ', posmayor
	Escribir 'El número menor es ', menor, ' y está en la posición ', posmenor
FinAlgoritmo
```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 11](../../diagramas/ej11_mayor_menor_vector.svg)

