# Ejercicio 02 — Area de un Rectángulo

**Nivel:** 🟢 Básico


[⬅ Anterior](../basico/ej01_calculo_promedio.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../basico/ej03_positivo_negativo_cero.md)

---

## 1. Enunciado

> **Área de un Rectángulo:** Leer la base y la altura de un rectángulo, calcular y mostrar su área y su perímetro.

## 2. Objetivo

leer la base y la altura de un rectangulo, ingresadas por el usuario y calcular cual es la area y su perimetro

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
|base y altura|base * altura<br>perimetro = 2 x (base + altura)|Perimetro y Area|
**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
|Base|Real|Base del rectangulo|
|Altura|Real|Altura del rectangulo
|Area|Real| Resultado de la base x altura|
|Perimetro|Real|Resultado del perimetro = 2 x (base + altura)|

## 4. Pseudocódigo

```text
Algoritmo area_rectangulo
	Definir area, base, altura, perimetro Como Real
	Escribir 'Escriba la base del rectangulo:'
	Leer base
	Escribir 'Escriba la altura del rectangulo:'
	Leer altura
	area <- base*altura
	perimetro <- 2*(base+altura)
	Escribir 'el area del rectangulo es: ', area
	Escribir 'el perimetro es: ', perimetro
FinAlgoritmo
```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 02](../../diagramas/ej02_area_rectangulo.svg)

