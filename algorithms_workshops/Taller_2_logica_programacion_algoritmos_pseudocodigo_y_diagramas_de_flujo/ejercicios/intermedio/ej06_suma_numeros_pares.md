# Ejercicio 06 — Suma de numero pares

**Nivel:** 🟡 Intermedio


[⬅ Anterior](../basico/ej05_conversion_temperatura.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../intermedio/ej07_factorial_de_un_numero.md)

---

## 1. Enunciado

> **Suma de Números Pares:** Leer un número entero N y calcular la suma de todos los números pares comprendidos entre 1 y N. Mostrar el resultado.

## 2. Objetivo

Calcular y mostrar la suma de  los numeros pares que hay entre 1 y N ingresados por el usuario.

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| n  | suma = 0<br>Para i desde 2 hasta n, avanzando de 2 en 2:<br> suma = suma + i |Suma de los numeros pares        |         

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
|       n |entero      |Numero limite que ingresa el usuario             |
|i|Entero|Variable del ciclo , (toma los valores 2, 4, 6... hasta n)|
|suma| Entero| Acumulador donde se van sumando todos los numeros pares

## 4. Pseudocódigo

```text
Algoritmo suma_numeros_pares
	Definir n, i, suma Como Entero
	Escribir 'digite un numero entero n : '
	Leer n
	suma <- 0
	Para i<-2 Hasta n Con Paso 2 Hacer
		suma <- suma+i
		Escribir 'la suma de los numeros pares entre 1 y ', n, ' es ', suma
	FinPara
FinAlgoritmo

```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 06](../../diagramas/ej06_suma_numeros_pares.svg)


