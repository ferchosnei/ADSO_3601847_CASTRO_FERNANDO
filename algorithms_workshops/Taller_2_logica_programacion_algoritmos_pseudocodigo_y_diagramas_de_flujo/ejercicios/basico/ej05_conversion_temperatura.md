# Ejercicio 05 — Conversion de Temperatura

**Nivel:** 🟢 Básico


[⬅ Anterior](../basico/ej04_calculadora_basica.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../intermedio/ej06_suma_numeros_pares.md)

---

## 1. Enunciado

> **Conversión de Temperatura:** Leer una temperatura en grados Celsius y convertirla a grados Fahrenheit. Mostrar el resultado.

## 2. Objetivo

Leer una temperatura en grados celsius ingresada por el usuario y convertirla a grados faharenheit y mostrar el resultado.

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| grados celsius   |faharenheit = (celsius x 1.8) + 32          |Temperatura en grados faharenheit         |
|

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
| Celsius  |Real      |Temperatura en grados celsius que ingresa el usuario|
|Faharenheit|Real| Temperatura convertida a grados faharenheit. 
||

## 4. Pseudocódigo

```text
Algoritmo conversion_temperatura
	definir celsius, fahrenheit Como Real
	escribir"Ingrese la temperatura en grados celsius"
	Leer celsius
	fahrenheit <- (celsius*1.8) + 32
	Escribir celsius "°c equivalen " fahrenheit "°F"
	
FinAlgoritmo

```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 05](../../diagramas/ej05_conversion_temperatura.svg)

