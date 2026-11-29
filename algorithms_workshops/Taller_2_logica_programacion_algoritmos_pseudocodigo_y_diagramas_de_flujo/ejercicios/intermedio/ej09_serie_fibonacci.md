# Ejercicio 09 — Fibonacci

**Nivel:** 🟡 Intermedio


[⬅ Anterior](../intermedio/ej08_contar_vocales_cadena.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../intermedio/ej10_validar_contrasena.md)

---

## 1. Enunciado

> **Serie de Fibonacci:** Leer un número N y mostrar los primeros N términos de la serie de Fibonacci (0, 1, 1, 2, 3, 5, 8...).

## 2. Objetivo

Mostrar los primeros numeros (N) términos de la serie de Fibonacci, en el que cada término es la suma de los dos anteriores.

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| n | Si n <= 0, mostrar error<br>Si no: a = 0, b = 1<br>Para i desde 1 hasta n <br>mostrar a<br>siguiente = a + b<br>a = b<br>b = siguiente | Los primeros n términos de la serie, o un mensaje de error |

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
| n | Entero | Cantidad de términos que quiere ver el usuario |
| i | Entero | Contador del ciclo (número del término que se muestra) |
| a | Entero | Término actual de la serie; empieza en 0 |
| b | Entero | Término que sigue; empieza en 1 |
| siguiente | Entero | Suma de a + b; sirve para avanzar en la serie |

## 4. Pseudocódigo

```text
Algoritmo serie_fibonacci
	Definir n, i, a, b, siguiente Como Entero
	Escribir '¿cuantos numeros de la serie fibonacci quiere ver? '
	Leer n
	Si n<=0 Entonces
		Escribir 'Error, tiene que ingresar un numero mayor que cero (0)'
	SiNo
		a <- 0
		b <- 1
		Para i<-1 Hasta n Con Paso 1 Hacer
			Escribir 'Termino ', i, ':', a
			siguiente <- a+b
			a <- b
			b <- siguiente
		FinPara
	FinSi
FinAlgoritmo

```

## 5. Diagrama de flujo

![Diagrama de flujo ejercicio 09](../../diagramas/ej09_serie_fibonacci.svg)

