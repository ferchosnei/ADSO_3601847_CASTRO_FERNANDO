# Ejercicio 08 — Contar vocales de una cadena.

**Nivel:** 🟡 Intermedio


[⬅ Anterior](../intermedio/ej07_factorial_de_un_numero.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../intermedio/ej09_serie_fibonacci.md)

---

## 1. Enunciado

> **Contar Vocales en una Cadena:** Leer una cadena de texto (palabra o frase corta) y contar cuántas vocales contiene. Mostrar el total.

## 2. Objetivo
Leer un texto letra por letra, contar cuántas vocales contiene y mostrar el total, usando solo ciclos, contadores y condicionales anidados.



## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| letra del texto una por una termiando con un punto (.)|contador = 0<br>mientras letra sea diferente de (.)<br>si es vocal minuscula, contar<br>sino, si es vocal MAYUSCULA, contar<br> sino, sien vocal con tilde, contar<br>Leer la siguiemte letra|cantidad de vocales|

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
|letra|caracter| letra que ingresa el usuario en cada ronda del ciclo
|contador| entero|contador de vocales encontradas|

## 4. Pseudocódigo

```text
Algoritmo contar_vocales_cadena
	definir  letra Como Caracter
	definir contador Como Entero
	
	contador <- 0
	
	Escribir "Escriba la frase letra por letra (presione enter despues de cana una): "
	Escribir "Escriba un punto (.) para terminar "
	Leer letra
	
	Mientras letra <> "." Hacer
		si letra ="a" o letra = "e" o letra = "i" o letra = "o" o letra = "u" Entonces
			
			contador <- contador + 1
		SiNo
		   si letra = "á" o letra = "é" o letra = "í" o letra = "ó" o letra = "ú" o letra = "ü" Entonces
				contador <- contador + 1
		  sino 
				si letra = "A" o letra  = "E" o letra = "I" o letra = "O" o letra = "U" Entonces
					contador <- contador + 1
			  SiNo
					
					si letra = "Á" o letra = "É"  o letra = "Í" o letra = "Ó" o letra = "Ú" o letra = "Ü" Entonces
						contador <- contador + 1
					FinSi
				FinSi
			FinSi
		FinSi
		Leer letra
	FinMientras 
	Escribir "El texto tiene " contador "vocales"
	
	
FinAlgoritmo
```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 08](../../diagramas/ej08_contar_vocales_cadena.svg)

