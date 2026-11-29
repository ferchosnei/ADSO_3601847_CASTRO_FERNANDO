# Ejercicio 07 — Factorial

**Nivel:** 🟡 Intermedio


[⬅ Anterior](../intermedio/ej06_suma_numeros_pares.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../intermedio/ej08_contar_vocales_cadena.md)

---

## 1. Enunciado

> **Factorial de un Número:** Leer un número entero positivo y calcular su factorial (ej: 5! = 54321 = 120). Mostrar el resultado.

## 2. Objetivo

Calcular y mostar el factorial de un numero entero positivo ingresado por el usuario.

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
|     n     |si n > 0 mostrar error<br>Sino factorial = 1<br>para i desde 1 hasta n<br>Factorial = factorial x i         | Factorial de n o un mensaje de error         |

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
|    n    |entero      |numero que ingresa el usuario             |
|i | entero| Variable de control de ciclo que (va de 1 hasta n)
|factorial | entero | Acumulador de multiplicacion; empieza en 1|

## 4. Pseudocódigo

```text
Algoritmo factorial_de_un_numero
	Definir n, i, factorial Como Entero
	Escribir 'Digite un numero entero positivo n : '
	Leer n
	Si n<0 Entonces
		Escribir 'Error, debes digitar un numero positivo'
	SiNo
		factorial <- 1
		Para i<-1 Hasta n Con Paso 1 Hacer
			factorial <- factorial*i
		FinPara
		Escribir 'El factorial de ', n, 'es ', factorial
	FinSi
FinAlgoritmo

```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 07](../../diagramas/ej07_factorial_de_un_numero.svg)

