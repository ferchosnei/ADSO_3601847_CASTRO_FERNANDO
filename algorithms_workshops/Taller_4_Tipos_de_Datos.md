# 📝 Taller 4: Tipos de Datos en Lógica de Programación

| Concepto | Nombre |
| ----- | ---- |
| **Aprendiz** | Fernando castro |
| **Competencia** | Lógica de Programación |
| **Tema** | Variables y Tipos de Datos |


---

## Parte 1: Resumen — La importancia de los tipos de datos

Un tipo de dato dice qué clase de información puede guardar una variable. El libro de Omar Iván Trejos dice que las variables son *"como unas cajitas de diferentes tamaños"*, y entendí que el tipo de dato es lo que define cómo es esa cajita: qué se puede guardar en ella, qué operaciones se pueden hacer y cuánto espacio ocupa en la memoria.

Los tipos básicos que vimos son:

- **Entero:** números sin decimales, como 25 o -96. Funcionan con la aritmética entera, que **no genera decimales**: 7 / 2 da 3 y no 3.5.
- **Real:** números con decimales, como 12.3. Aquí sí salen decimales: 7.0 / 2.0 da 3.5.
- **Carácter:** un solo símbolo, como 'A' o '5'. Por dentro el computador lo guarda como un número del código ASCII (la 'A' es 65 y la 'a' es 97).
- **Lógico:** solo puede ser Verdadero o Falso. Sirve para las condiciones.
- **Cadena:** un grupo de caracteres entre comillas dobles, como "Hola".

Lo que más me llamó la atención es que si escojo mal el tipo, el algoritmo puede dar resultados equivocados sin que salga ningún error. Por ejemplo, si guardo un promedio en una variable Entera, se pierden los decimales y la nota sale mal. Por eso hay que pensar el tipo de cada variable **antes** de escribir el algoritmo.

---

## Parte 2: Ejercicios resueltos


### Ejercicio 1: Calcular el área de un triángulo

* Leer la base y la altura de un triángulo, y calcular su área (fórmula: base × altura / 2).

**¿Qué tipo de dato usarías para la base y la altura? ¿Entero o Real? ¿Por qué?**
Real, porque las medidas pueden tener decimales, por ejemplo una base de 4.5 cm.

**¿Qué tipo de dato usarías para el área?**
Real también, porque al dividir entre 2 puede salir decimal. Por ejemplo, base 5 y altura 3 da 15 / 2 = 7.5. Si fuera Entero daría 7 y estaría mal.

**Pseudocódigo:**

```text
Algoritmo Area_Triangulo
	Definir base, altura, area Como Real
	
	Escribir "Digite la base del triángulo:"
	Leer base
	Escribir "Digite la altura del triángulo:"
	Leer altura
	
	area <- base * altura / 2
	Escribir "El área del triángulo es: ", area
FinAlgoritmo
```

**Prueba de escritorio:**

| base | altura | area | Pantalla |
| ---- | ------ | ---- | -------- |
| 5 | 3 | 7.5 | "El área del triángulo es: 7.5" |
| 4.5 | 2 | 4.5 | "El área del triángulo es: 4.5" |

---

### Ejercicio 2: Determinar si un número es positivo

* Leer un número y determinar si es positivo. Mostrar un mensaje.

**¿Qué tipo de dato usarías para el número? ¿Entero o Real? ¿Por qué?**
Real, porque así funciona con cualquier número, con o sin decimales (por ejemplo 5 o -2.7). Si solo me pidieran números enteros, usaría Entero.

**¿Necesitas una variable lógica? ¿Para qué?**
No es obligatoria, porque puedo poner la condición directo en el `Si`. Pero la usé para guardar si el número es positivo o no, y así queda más claro qué se está preguntando.

**Pseudocódigo:**

```text
Algoritmo Numero_Positivo
	Definir numero Como Real
	Definir es_positivo Como Logico
	
	Escribir "Digite un número:"
	Leer numero
	
	es_positivo <- numero > 0
	Si es_positivo Entonces
		Escribir "El número es positivo"
	SiNo
		Escribir "El número no es positivo"
	FinSi
FinAlgoritmo
```

**Prueba de escritorio:**

| numero | es_positivo | Pantalla |
| ------ | ----------- | -------- |
| 8 | Verdadero | "El número es positivo" |
| -2.7 | Falso | "El número no es positivo" |
| 0 | Falso | "El número no es positivo" |

---

### Ejercicio 3: Convertir una letra a mayúscula

* Leer una letra minúscula y convertirla a mayúscula usando el código ASCII (restar 32).

**¿Qué tipo de dato usarías para la letra?**
Carácter, porque es un solo símbolo. Y como por dentro es un número ASCII, se le puede restar 32: la 'a' es 97 y 97 - 32 = 65, que es la 'A'.

**¿Qué pasa si el usuario ingresa un número en lugar de una letra?**
Se le resta 32 igual y sale otro símbolo que no tiene sentido. Por ejemplo, '5' es 53 en ASCII, y 53 - 32 = 21, que no es ninguna letra. Para evitarlo, primero reviso que la letra esté entre 'a' y 'z'. Si no, muestro un mensaje de error.



**Pseudocódigo:**

```text
Algoritmo Convertir_Mayuscula
	Definir letra, mayuscula Como Caracter
	
	Escribir "Digite una letra minúscula:"
	Leer letra
	
	Si letra >= "a" Y letra <= "z" Entonces
		// PSeInt no deja restarle 32 a una letra, por eso se usa Mayusculas()
		mayuscula <- Mayusculas(letra)
		Escribir "La letra en mayúscula es: ", mayuscula
	SiNo
		Escribir "Error: debe digitar una letra minúscula"
	FinSi
FinAlgoritmo
```

**Prueba de escritorio:**

| letra | Código ASCII | ¿Entre 'a' y 'z'? | mayuscula | Pantalla |
| ----- | ------------ | ----------------- | --------- | -------- |
| 'a' | 97 | Sí | 'A' (65) | "La letra en mayúscula es: A" |
| 'm' | 109 | Sí | 'M' (77) | "La letra en mayúscula es: M" |
| '5' | 53 | No | — | "Error: debe digitar una letra minúscula" |

---

### Ejercicio 4: Calcular el promedio de tres notas

* Leer tres notas (pueden tener decimales) y calcular su promedio.

**¿Qué tipo de dato usarías para las notas? ¿Entero o Real? ¿Por qué?**
Real, porque el enunciado dice que pueden tener decimales, por ejemplo 3.5.

**¿Qué tipo de dato usarías para el promedio?**
Real, porque al dividir entre 3 casi siempre salen decimales. Si fuera Entero, por ejemplo con notas 3, 4 y 4, daría 11 / 3 = 3 en vez de 3.67, y eso le baja la nota al estudiante.

**Pseudocódigo:**

```text
Algoritmo Promedio_Tres_Notas
	Definir nota1, nota2, nota3, promedio Como Real
	
	Escribir "Digite la primera nota:"
	Leer nota1
	Escribir "Digite la segunda nota:"
	Leer nota2
	Escribir "Digite la tercera nota:"
	Leer nota3
	
	promedio <- (nota1 + nota2 + nota3) / 3
	Escribir "El promedio es: ", promedio
FinAlgoritmo
```

**Prueba de escritorio:**

| nota1 | nota2 | nota3 | promedio | Pantalla |
| ----- | ----- | ----- | -------- | -------- |
| 3.5 | 4.0 | 4.5 | 4.0 | "El promedio es: 4.0" |
| 3 | 4 | 4 | 3.67 | "El promedio es: 3.67" |

---

### Ejercicio 5: Validar si un usuario puede votar

* Leer la edad de una persona y determinar si puede votar (mayor o igual a 18 años). Mostrar un mensaje.

**¿Qué tipo de dato usarías para la edad? ¿Entero o Real? ¿Por qué?**
Entero, porque la edad se dice en años completos (18, 25), nadie dice que tiene 18.7 años.

**¿Necesitas una variable lógica? ¿Para qué?**
Sí, la usé para guardar si la persona puede votar o no (Verdadero o Falso). Así el `Si` queda más fácil de leer.

**Pseudocódigo:**

```text
Algoritmo Puede_Votar
	Definir edad Como Entero
	Definir puede_votar Como Logico
	
	Escribir "Digite su edad:"
	Leer edad
	
	puede_votar <- edad >= 18
	Si puede_votar Entonces
		Escribir "Usted puede votar"
	SiNo
		Escribir "Usted todavía no puede votar"
	FinSi
FinAlgoritmo
```

**Prueba de escritorio:**

| edad | puede_votar | Pantalla |
| ---- | ----------- | -------- |
| 20 | Verdadero | "Usted puede votar" |
| 18 | Verdadero | "Usted puede votar" |
| 15 | Falso | "Usted todavía no puede votar" |

---

### Ejercicio 6: Concatenar nombre y apellido

**Enunciado:** Leer el nombre y el apellido de una persona, y mostrar el nombre completo.

**¿Qué tipo de dato usarías para el nombre y el apellido? ¿Carácter o Cadena? ¿Por qué?**
Cadena, porque un nombre tiene varias letras y el tipo Carácter solo guarda una. En el pseudocódigo del libro se declara como Carácter con un tamaño, por ejemplo `nombre[30]`. En PSeInt no hace falta el tamaño: se declara como `Caracter` y ya guarda el texto completo.

**¿Cómo se concatenan las cadenas en pseudocódigo?**
En el pseudocódigo del libro se usa el signo `+`, que en cadenas no suma sino que pega un texto con otro. En PSeInt se usa `Concatenar(texto1, texto2)`. Hay que agregar un espacio `" "` en medio para que no queden pegados, por eso concateno dos veces: primero el nombre con el espacio y después eso con el apellido.

**Pseudocódigo:**

```text
Algoritmo Nombre_Completo
	Definir nombre, apellido, nombre_completo Como Caracter
	
	Escribir "Digite su nombre:"
	Leer nombre
	Escribir "Digite su apellido:"
	Leer apellido
	
	nombre_completo <- Concatenar(Concatenar(nombre, " "), apellido)
	Escribir "Su nombre completo es: ", nombre_completo
FinAlgoritmo
```

**Prueba de escritorio:**

| nombre | apellido | nombre_completo | Pantalla |
| ------ | -------- | --------------- | -------- |
| "Ana" | "Gómez" | "Ana Gómez" | "Su nombre completo es: Ana Gómez" |

Si no pongo el `" "`, saldría "AnaGómez".

---

### Ejercicio 7: Diferencia entre aritmética entera y real

* Realizar las siguientes operaciones y mostrar los resultados: `a = 10 / 3` (con variables enteras) y `b = 10.0 / 3.0` (con variables reales).

**¿Qué diferencia hay entre los resultados?**
`a` da **3** y `b` da **3.3333…**

**¿Por qué ocurre esta diferencia?**
Porque `a` es Entero y usa la aritmética entera, que corta los decimales y deja solo la parte entera. `b` es Real y sí guarda los decimales. No es que una esté mal: cada tipo sigue sus propias reglas.


**Pseudocódigo:**

```text
Algoritmo Entera_vs_Real
	Definir a, resto Como Entero
	Definir b Como Real
	

	a <- 0
	Mientras resto >= 3 Hacer
		resto <- resto - 3
		a <- a + 1
	FinMientras
	
	
	b <- 10.0 / 3.0
	
	Escribir "Resultado con enteros: ", a
	Escribir "Resultado con reales: ", b
FinAlgoritmo
```

**Prueba de escritorio:**

| Instrucción | a | b | Pantalla |
| ----------- | - | - | -------- |
| `Mientras resto >= 3` (10 → 7 → 4 → 1) | 3 | - | |
| `b <- 10.0 / 3.0` | 3 | 3.3333 | |
| `Escribir … a` | 3 | 3.3333 | "Resultado con enteros: 3" |
| `Escribir … b` | 3 | 3.3333 | "Resultado con reales: 3.3333" |

---

### Ejercicio 8: Calcular el salario neto

* Leer el salario bruto de un empleado y el porcentaje de descuento (ej: 0.10 para 10%). Calcular y mostrar el salario neto.

**¿Qué tipo de dato usarías para el salario y el descuento? ¿Entero o Real? ¿Por qué?**
Real para los dos. El descuento es un número como 0.10, que tiene decimales, y al multiplicar el salario por el descuento también pueden salir decimales.

**¿Qué pasa si el descuento se ingresa como entero (ej: 10 en lugar de 0.10)? ¿Cómo lo corregirías?**
El cálculo daría muy mal: con salario 1.000.000 y descuento 10, el descuento sería 10.000.000 y el salario neto saldría negativo. Para corregirlo, si el descuento es mayor que 1, entiendo que la persona lo escribió como porcentaje y lo divido entre 100. Así 10 se convierte en 0.10.

**Pseudocódigo:**

```text
Algoritmo Salario_Neto
	Definir salario_bruto, descuento, salario_neto Como Real
	
	Escribir "Digite el salario bruto:"
	Leer salario_bruto
	Escribir "Digite el porcentaje de descuento (ej: 0.10 para 10%):"
	Leer descuento
	
	Si descuento > 1 Entonces
		descuento <- descuento / 100
	FinSi
	
	salario_neto <- salario_bruto - (salario_bruto * descuento)
	Escribir "El salario neto es: ", salario_neto
FinAlgoritmo
```

**Prueba de escritorio:**

| salario_bruto | descuento leído | descuento usado | salario_neto | Pantalla |
| ------------- | --------------- | --------------- | ------------ | -------- |
| 1000000 | 0.10 | 0.10 | 900000 | "El salario neto es: 900000" |
| 1000000 | 10 | 0.10 | 900000 | "El salario neto es: 900000" |

---

### Ejercicio 9: Determinar si un carácter es una vocal

**Enunciado:** Leer un carácter y determinar si es una vocal (a, e, i, o, u). Mostrar un mensaje.

**¿Qué tipo de dato usarías para el carácter?**
Carácter, porque es un solo símbolo.

**¿Cómo compararías el carácter con las vocales?**
Comparándolo con cada vocal y uniendo las comparaciones con el operador `O`, porque basta con que sea igual a una de ellas. También puse las mayúsculas para que funcione si la escriben así.

**Pseudocódigo:**

```text
Algoritmo Es_Vocal
	Definir letra Como Caracter
	
	Escribir "Digite un carácter:"
	Leer letra
	
	Si letra = "a" O letra = "e" O letra = "i" O letra = "o" O letra = "u" O letra = "A" O letra = "E" O letra = "I" O letra = "O" O letra = "U" Entonces
		Escribir "El carácter es una vocal"
	SiNo
		Escribir "El carácter no es una vocal"
	FinSi
FinAlgoritmo
```

**Prueba de escritorio:**

| letra | ¿Es igual a alguna vocal? | Pantalla |
| ----- | ------------------------- | -------- |
| 'e' | Sí | "El carácter es una vocal" |
| 'U' | Sí | "El carácter es una vocal" |
| 'b' | No | "El carácter no es una vocal" |

---

### Ejercicio 10: Calcular el factorial de un número

* Leer un número entero positivo y calcular su factorial (ej: 5! = 120). Mostrar el resultado.

**¿Qué tipo de dato usarías para el número y el factorial? ¿Entero o Real? ¿Por qué?**
El número es Entero, porque el factorial solo existe para enteros positivos (no hay 4.5!). El factorial también sería Entero, porque es una multiplicación de enteros y nunca da decimales.

**¿Qué pasa si el número es muy grande? ¿Qué tipo de dato usarías para evitar desbordamiento?**
El factorial crece muy rápido. Por ejemplo, 12! = 479.001.600, pero 13! = 6.227.020.800, y eso ya no cabe en un entero normal, que llega más o menos hasta 2.147.483.647. Cuando no cabe se dice que hay **desbordamiento** y el resultado sale mal. Para evitarlo usaría un tipo **Real** (o un entero largo, si el lenguaje lo tiene), porque guarda números mucho más grandes.

**Pseudocódigo:**

```text
Algoritmo Factorial
	Definir n, i Como Entero
	Definir factorial Como Real
	
	Escribir "Digite un número entero positivo:"
	Leer n
	
	Si n < 0 Entonces
		Escribir "Error: el número debe ser positivo"
	SiNo
		factorial <- 1
		Para i <- 1 Hasta n Con Paso 1 Hacer
			factorial <- factorial * i
		FinPara
		Escribir "El factorial de ", n, " es: ", factorial
	FinSi
FinAlgoritmo
```

**Prueba de escritorio (n = 5):**

| i | factorial |
| - | --------- |
| - | 1 |
| 1 | 1 |
| 2 | 2 |
| 3 | 6 |
| 4 | 24 |
| 5 | 120 |

**Pantalla:** "El factorial de 5 es: 120"

---

## Reflexión final

Antes de este taller yo pensaba que daba lo mismo poner Entero o Real, y que lo importante era que el algoritmo hiciera la operación. Pero con el ejercicio de 10 / 3 me di cuenta que el mismo cálculo da 3 o 3.33 dependiendo del tipo de la variable, y eso puede dañar un resultado sin que uno lo note, por ejemplo en un promedio o en un salario. También aprendí que las letras por dentro son números (el código ASCII), y por eso se les puede restar 32 para pasarlas a mayúscula. Creo que es importante elegir bien los tipos de datos antes de programar porque es como escoger el recipiente correcto: si es muy pequeño, el dato no cabe (como el factorial de 13), y si es del tipo equivocado, el dato se daña.
