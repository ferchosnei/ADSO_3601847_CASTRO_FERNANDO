# Ejercicio 15 — Inventario

**Nivel:** 🔴 Avanzado


[⬅ Anterior](../avanzado/ej14_ordenamiento_burbuja.md) · [🏠 Índice](../../README.md) · [Siguiente ➡](../../README.md)

---

## 1. Enunciado

Sistema de Inventario (Menú): Crear un programa con un menú que permita gestionar un inventario simple (solo nombres de productos en un vector de 10 posiciones). Opciones: 1. Agregar producto, 2. Listar productos, 3. Buscar producto, 4. Salir. Usar un ciclo Mientras para mantener el menú activo.
## 2. Objetivo

Gestionar un inventario de hasta 10 productos mediante un menú que se repite hasta que el usuario decida salir, permitiendo agregar, listar y buscar productos.


## 3. Análisis

| Entradas | Proceso | Salidas |
| -------- | ------- | ------- |
| opcionn (1 a 4)<br>nombre del producto (al agregar)<br>nombre a buscar (al buscar) | cantidad = 0, opcionn = 0<br>Mientras opcionn sea diferente de 4:<br>mostrar menú y leer opcionn<br>1 → si hay espacio, guardar el producto en la siguiente posición; si no, avisar que está lleno<br>2 → si hay productos, mostrarlos todos; si no, avisar que está vacío<br>3 → recorrer el vector comparando; decir si se encontró y en qué posición<br>4 → mensaje de salida<br>Otro → opciónn no válida | El menú<br>Mensajes de confirmación<br>La lista de productos<br>El resultado de la búsqueda |


**Variables**

| Nombre | Tipo | Descripción |
| ------ | ---- | ----------- |
| productos | Caracter (vector de 10) | Vector donde se guardan los nombres de los productos |
| cantidad | Entero | Contador de productos guardados (0 a 10) |
| opcionn | Entero | Opción del menú que elige el usuario |
| nombre | Caracter | Nombre del producto que se va a agregar |
| buscado | Caracter | Nombre del producto que se quiere buscar |
| i | Entero | Posición del vector que se está revisando |
| encontrado | Logico | Indica si el producto buscado se encontró (Verdadero) o no (Falso) |
| posicion | Entero | Posición donde se encontró el producto |

## 4. Pseudocódigo

```text
Algoritmo Inventario
	Definir productos, nombre, buscado Como Caracter
	Definir cantidad, opcionn, i, posicion Como Entero
	Definir encontrado Como Logico
	Dimension productos[10]
	
	cantidad <- 0
	opcionn <- 0
	
	Mientras opcionn <> 4 Hacer
		Escribir ""
		Escribir "===== INVENTARIO ====="
		Escribir "1. Agregar producto"
		Escribir "2. Listar productos"
		Escribir "3. Buscar producto"
		Escribir "4. Salir"
		Escribir "Productos guardados: ", cantidad, " de 10"
		Escribir "Seleccione una opción:"
		Leer opcionn
		
		Segun opcionn Hacer
			1:
				Si cantidad < 10 Entonces
					Escribir "Ingrese el nombre del producto:"
					Leer nombre
					cantidad <- cantidad + 1
					productos[cantidad] <- nombre
					Escribir "Producto agregado en la posición ", cantidad
				SiNo
					Escribir "El inventario está lleno (10 productos)"
				FinSi
			2:
				Si cantidad = 0 Entonces
					Escribir "El inventario está vacío"
				SiNo
					Escribir "Lista de productos:"
					Para i <- 1 Hasta cantidad Con Paso 1 Hacer
						Escribir i, ". ", productos[i]
					FinPara
				FinSi
			3:
				Si cantidad = 0 Entonces
					Escribir "El inventario está vacío, no hay nada que buscar"
				SiNo
					Escribir "Ingrese el nombre del producto a buscar:"
					Leer buscado
					
					encontrado <- Falso
					i <- 1
					Mientras i <= cantidad Y encontrado = Falso Hacer
						Si productos[i] = buscado Entonces
							encontrado <- Verdadero
							posicion <- i
						FinSi
						i <- i + 1
					FinMientras
					
					Si encontrado = Verdadero Entonces
						Escribir "Producto encontrado en la posición ", posicion
					SiNo
						Escribir "El producto no está en el inventario"
					FinSi
				FinSi
			4:
				Escribir "Saliendo del sistema. ¡Hasta luego!"
			De Otro Modo:
				Escribir "Opción no válida, intente de nuevo"
		FinSegun
	FinMientras
FinAlgoritmo
```

## 5. Diagrama de flujo


![Diagrama de flujo ejercicio 15](../../diagramas/ej15_inventario.svg)

