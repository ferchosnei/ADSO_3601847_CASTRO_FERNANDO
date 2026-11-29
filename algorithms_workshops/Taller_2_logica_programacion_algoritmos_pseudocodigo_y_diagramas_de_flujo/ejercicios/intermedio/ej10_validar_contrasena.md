# Ejercicio 10 — Login

**Nivel:** 🟡 Intermedio


[⬅ Anterior](../intermedio/ej09_serie_fibonacci.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../avanzado/ej11_mayor_menor_vector.md)

---

## 1. Enunciado

> **Validar Contraseña:** Simular un sistema de login. El usuario tiene 3 intentos para ingresar la contraseña correcta ("12345"). Si acierta, mostrar "Bienvenido". Si falla los 3 intentos, mostrar "Cuenta bloqueada".

## 2. Objetivo

Hacer la simulaciond de un inicio de sesión que le da al usuario máximo 3 intentos para escribir la contraseña correcta, y mostrar si entra o si la cuenta queda bloqueada.

## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| contraseña (hasta 3 veces) | intentos = 0, acceso = Falso<br>Mientras intentos < 3 y no haya acceso<br>leer contraseña, intentos = intentos + 1<br>si contraseña = "12345", acceso = Verdadero<br>si no, avisar cuántos intentos quedan<br>Al final: si acceso, "Bienvenido"; si no, "Cuenta bloqueada" | "Bienvenido" o "Cuenta bloqueada" |

**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
| contraseña | Caracter | Contraseña que escribe el usuario |
| intentos | Entero | Contador de intentos usados (máximo 3) |
| acceso | Logico | Indica si el usuario acertó la contraseña (Verdadero) o no (Falso) |
## 4. Pseudocódigo

```text
Algoritmo VALIDAR_CONTRASENA
	Definir CONTRASENA Como Cadena
	Definir intentos Como Entero
	Definir acceso Como Lógico
	intentos <- 0
	acceso <- Falso
	Mientras intentos<3 Y acceso=Falso Hacer
		Escribir 'Ingrese la contraseña:'
		Leer CONTRASENA
		intentos <- intentos+1
		Si CONTRASENA='12345' Entonces
			acceso <- Verdadero
		SiNo
			Si intentos<3 Entonces
				Escribir 'Contraseña incorrecta. Le quedan ', 3-intentos, ' intentos.'
			FinSi
		FinSi
	FinMientras
	Si acceso=Verdadero Entonces
		Escribir 'Bienvenido'
	SiNo
		Escribir 'Cuenta bloqueada'
	FinSi
FinAlgoritmo

```

## 5. Diagrama de flujo

<!-- Guarda tu imagen de PSeInt como diagramas/ej10_login.png (reemplaza la de ejemplo) -->
![Diagrama de flujo ejercicio 10](../../diagramas/ej10_validar_contraseña.svg)

