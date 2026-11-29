# Ejercicio 04 — Calculadora

**Nivel:** 🟢 Básico


[⬅ Anterior](../basico/ej03_positivo_negativo_cero.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../basico/ej05_conversion_temperatura.md)

---

## 1. Enunciado

> **Calculadora Básica:** Leer dos números enteros y una opción (1: Suma, 2: Resta, 3: Multiplicación, 4: División). Realizar la operación correspondiente y mostrar el resultado. Validar que no se divida por cero.

## 2. Objetivo

Hacer una operacion (suma, resta, multiplicacion o division) hacer la operacion correspondiente, mostrar el resultado y que no se divida por cero.

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| Numero1, Numero2, Opcion|segun la opcion:<br> 1→ resultado = numero1+numero2<br>2→resultado = numero1-numero2<br>3→resultado = numero1 x numero2<br>4→Si numero2 = 0, error; sino resultado = numero1 / numero2<br> Otro valor → opcion no valida         |   Resultado de la operacion      |

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
|numero1     | entero      |primer numero entero             |
|numero2|entero|segundo numero entero
|opcion|entero|operacion elejida(suma, resta, multiplicacion o division)
|resultado|real|resultado de la operacion (lo coloque real porque la operacion puede dar decimales)

## 4. Pseudocódigo

```text
Algoritmo calculadora_basica
	Definir numero1, numero2, opcion Como Entero
	Definir resultado Como Real
	Escribir "escribe el primer numero"
	Leer numero1
	escribir "escribe el segundo numero"
	leer numero2
	Escribir "seleccione una opcion"
	escribir "1: SUMA"
	Escribir "2: RESTA"
	Escribir "3: MULTIPLICACION"
	Escribir "4: DIVISION"
	Leer opcion
	segun opcion hacer
		1: resultado <- numero1+numero2
			Escribir "El resultado de la suma es: " resultado
		2: resultado <- numero1-numero2
			Escribir "El resultado de la resta es: " resultado
		3: resultado <- numero1*numero2
			Escribir "El resultado de la multiplicacion es: " resultado
			si numero2 <- 0 entonces Escribir "error, ningun numero se puede dividir por cero"
				sino 
			FinSi
		4: resultado <- numero1/numero2
			Escribir "El resultado de la division es: " resultado
			
	FinSegun
	
FinAlgoritmo

```

## 5. Diagrama de flujo

<!-- Guarda tu imagen de PSeInt como diagramas/ej04_calculadora.png (reemplaza la de ejemplo) -->
![Diagrama de flujo ejercicio 04](../../diagramas/ej04_calculadora_basica.svg)

