# Ejercicio 03 — Positivo, negativo o cero.

**Nivel:** 🟢 Básico


[⬅ Anterior](../basico/ej02_area_rectangulo.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../basico/ej04_calculadora_basica.md)

---

## 1. Enunciado

>**Positivo, Negativo o Cero:** Leer un número entero y determinar si es positivo, negativo o cero. Mostrar un mensaje por cada caso.

## 2. Objetivo

Leer un numero entero ingresado por el usuario y determinar si es positivo, negativo o cero.

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
|          |         |         |

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
|numero|si numero > cero es positivo <br> si numero < cero es negativo<br> sino, es cero|positivo, negativo o cero             |

## 4. Pseudocódigo

```text
Algoritmo positivo_negativo_cero
	definir numero Como Entero
	Escribir "Escriba un numero entero:"
	leer numero
	si numero > 0 entonces escribir"El numero ingresado es positivo. "
		sino
	   si numero < 0 entonces escribir"el numero ingresado es negativo. "
	     sino 
		 escribir"el numero ingresado es cero. "
		FinSi
	FinSi
	
FinAlgoritmo
```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 03](../../diagramas/ej03_positivo_negativo_cero.svg)

