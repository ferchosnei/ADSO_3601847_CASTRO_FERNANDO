# Ejercicio 01 — Calculo de promedio

**Nivel:** 🟢 Básico


[⬅ Anterior](../../README.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../basico/ej02_area_rectangulo.md)

---

## 1. Enunciado

> **Cálculo de Promedio:** Leer tres notas de un estudiante y calcular su promedio. Mostrar el resultado en pantalla.

## 2. Objetivo

Calcular y mostrar el promedio de tres notas ingresadas por el usuario.

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| nota1, nota2, nota3 | promedio = (nota1 + nota2 + nota3) / 3 | El promedio del estudiante |

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
| nota1 | Real | Primera nota del estudiante |
| nota2 | Real | Segunda nota del estudiante |
| nota3 | Real | Tercera nota del estudiante |
| promedio | Real | Suma de las tres notas dividida entre 3 |

## 4. Pseudocódigo

```text
Algoritmo Promedio
	Definir nota1, nota2, nota3, promedio Como Real
	
	Escribir "Ingrese la primera nota:"
	Leer nota1
	Escribir "Ingrese la segunda nota:"
	Leer nota2
	Escribir "Ingrese la tercera nota:"
	Leer nota3
	
	promedio <- (nota1 + nota2 + nota3) / 3
	
	Escribir "El promedio es: ", promedio
FinAlgoritmo
```

## 5. Diagrama de flujo

<!-- Guarda tu imagen de PSeInt como diagramas/ej01_promedio.png (reemplaza la de ejemplo) -->
![Diagrama de flujo ejercicio 01](../../diagramas/ej01_calculo_promedio.svg)

