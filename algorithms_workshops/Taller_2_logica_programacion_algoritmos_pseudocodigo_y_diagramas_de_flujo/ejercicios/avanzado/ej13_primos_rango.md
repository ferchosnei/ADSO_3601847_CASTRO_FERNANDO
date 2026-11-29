# Ejercicio 13 — Primos en un rango

**Nivel:** 🔴 Avanzado


[⬅ Anterior](../avanzado/ej12_suma_matriz.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../avanzado/ej14_ordenamiento_burbuja.md)

---

## 1. Enunciado
**Números Primos en un Rango:** Leer dos números enteros (inicio y fin). Mostrar todos los números primos que existen en ese rango. Se debe crear una función EsPrimo(n) que retorne verdadero o falso.
## 2. Objetivo

Mostrar todos los números primos que hay entre dos números ingresados por el usuario, usando una función `EsPrimo(n)` que indique si un número es primo.


## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| inicio, numfinal | Si inicio > numfinal, intercambiarlos<br>Para num desde inicio hasta numfinal:<br>si EsPrimo(num) es verdadero, mostrarlo y contarlo<br><br>**Función EsPrimo(n):**<br>si n < 2, no es primo<br>si no, probar divisores d = 2, 3, 4… mientras d × d <= n:<br>restar d a n hasta que quede menos que d<br>si lo que queda es 0, n no es primo | Los números primos del rango y cuántos son, o un mensaje si no hay ninguno |


**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
| inicio | Entero | Primer número del rango |
| numfinal| Entero | Último número del rango |
| num | Entero | Número del rango que se está revisando |
| aux | Entero | Variable auxiliar para intercambiar inicio y numfinal |
| contador | Entero | Cantidad de primos encontrados |

## 4. Pseudocódigo

```text
Funcion primo <- EsPrimo(n)
	Definir primo Como Logico
	Definir d, residuo Como Entero
	
	Si n < 2 Entonces
		primo <- Falso
	SiNo
		primo <- Verdadero
		d <- 2
		
		Mientras d * d <= n Y primo = Verdadero Hacer
			
			residuo <- n
			Mientras residuo >= d Hacer
				residuo <- residuo - d
			FinMientras
			
			Si residuo = 0 Entonces
				primo <- Falso
			FinSi
			
			d <- d + 1
		FinMientras
	FinSi
FinFuncion

Algoritmo PrimosRango
	Definir inicio, numfinal, num, aux, contador Como Entero
	
	Escribir "Ingrese el número de inicio del rango:"
	Leer inicio
	Escribir "Ingrese el número final del rango:"
	Leer numfinal
	
	Si inicio > numfinal Entonces
		aux <- inicio
		inicio <- numfinal
	numfinal<- aux
FinSi

contador <- 0

Escribir "Números primos entre ", inicio, " y " numfinal ":"
Para num <- inicio Hasta numfinal Con Paso 1 Hacer
	Si EsPrimo(num) Entonces
		Escribir Sin Saltar num "  "
		contador <- contador + 1
	FinSi
FinPara
Escribir ""

Si contador = 0 Entonces
	Escribir "No hay números primos en ese rango"
SiNo
	Escribir "Total de primos encontrados: " contador
FinSi
FinAlgoritmo
```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 13](../../diagramas/ej13_funcion_primo_esprimo_n.svg)

![Diagrama de flujo ejercicio 13](../../diagramas/ej13_primos_rango.svg)

