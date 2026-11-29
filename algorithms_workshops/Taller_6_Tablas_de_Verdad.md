# 📝 Taller 6: Tablas de Verdad y Operadores Lógicos en Lógica de Programación

| Concepto| Nombre |
| ----- | ---- |
| **Aprendiz** | Fernando Castro |
| **Competencia** | Lógica de Programación |
| **Tema** | Operadores Booleanos y Tablas de Verdad |


---

## Parte 1: Resumen — ¿Qué es una tabla de verdad y para qué sirve?

Una tabla de verdad es una tabla donde se ponen **todas las combinaciones posibles** de Verdadero (V) y Falso (F) de unas condiciones, para ver qué resultado da la condición completa en cada caso. En programación sirve para revisar las condiciones que van dentro de un `Si` o de un `Mientras`, sobre todo cuando tienen varias partes unidas.

Los operadores lógicos que vimos son tres:

- **Y (AND):** da Verdadero solo si **todas** las condiciones son verdaderas. El libro de Omar Iván Trejos pone el ejemplo de "tráigame una gaseosa **y** un pan": solo se cumple si traen las dos cosas.
- **O (OR):** da Verdadero si **por lo menos una** condición es verdadera. Como en "tráigame una gaseosa **o** una leche": con traer una ya se cumple.
- **NO (NOT):** le da la vuelta al valor. Lo verdadero queda falso y lo falso queda verdadero.

Para saber cuántas filas lleva la tabla, se multiplica 2 por sí mismo tantas veces como variables haya: con 2 variables son 4 filas, con 3 son 8 y con 4 son 16. Cuando la condición es larga, se resuelve por partes, primero lo que está entre paréntesis y después el resto, y por eso en las tablas puse columnas intermedias. El autor dice que *"con estos tres operadores booleanos podemos construir una gran cantidad de decisiones"*, y eso es lo que se ve en los ejercicios: con solo Y, O y NO se pueden armar reglas para un login, un crédito o una alarma.



---

## Parte 2: Ejercicios resueltos

### 🟢 Nivel Básico (Operadores simples)

### Ejercicio 1: Operador Y



- Condición: `(edad >= 18) Y (tiene_licencia = Verdadero)`
- Completa la tabla de verdad y determina en qué casos una persona puede conducir.

**Tabla de verdad:**

| edad >= 18 | tiene_licencia | (edad >= 18) Y tiene_licencia |
| :-: | :-: | :-: |
| F | F | **F** |
| F | V | **F** |
| V | F | **F** |
| V | V | **V** |

**Pseudocódigo:**

```text
Algoritmo Puede_Conducir
	Definir edad Como Entero
	Definir tiene_licencia Como Logico

	Escribir "Digite su edad:"
	Leer edad
	Escribir "¿Tiene licencia? (Verdadero/Falso):"
	Leer tiene_licencia
	Si (edad >= 18) Y tiene_licencia Entonces
		Escribir "Puede conducir."
	SiNo
		Escribir "No puede conducir."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con edad = 20 y tiene_licencia = Verdadero → V Y V = V → "Puede conducir."  
Con edad = 16 y tiene_licencia = Verdadero → F Y V = F → "No puede conducir."


---

### Ejercicio 2: Operador O


- Condición: `(dia = "sábado") O (dia = "domingo")`
- Completa la tabla de verdad y determina en qué casos es fin de semana.

**Tabla de verdad:**

| dia = "sábado" | dia = "domingo" | Resultado (O) | ¿Es posible? |
| :-: | :-: | :-: | :-: |
| F | F | **F** | Sí |
| F | V | **V** | Sí |
| V | F | **V** | Sí |
| V | V | **V** | No (un día no puede ser sábado y domingo a la vez) |

**Pseudocódigo:**

```text
Algoritmo Fin_De_Semana
	Definir dia Como Caracter

	Escribir "Digite el día de la semana (en minúscula):"
	Leer dia
	Si (dia = "sábado") O (dia = "domingo") Entonces
		Escribir "Es fin de semana."
	SiNo
		Escribir "No es fin de semana."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con dia = "domingo" → F O V = V → "Es fin de semana."  
Con dia = "lunes" → F O F = F → "No es fin de semana."


---

### Ejercicio 3: Operador NO


- Condición: `NO (esta_lloviendo)`
- Completa la tabla de verdad y determina en qué casos se puede salir sin paraguas.

**Tabla de verdad:**

| esta_lloviendo | NO (esta_lloviendo) |
| :-: | :-: |
| F | **V** |
| V | **F** |

**Pseudocódigo:**

```text
Algoritmo Salir_Sin_Paraguas
	Definir esta_lloviendo Como Logico

	Escribir "¿Está lloviendo? (Verdadero/Falso):"
	Leer esta_lloviendo
	Si NO (esta_lloviendo) Entonces
		Escribir "Puede salir sin paraguas."
	SiNo
		Escribir "Mejor lleve paraguas."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con esta_lloviendo = Falso → NO F = V → "Puede salir sin paraguas."


---

### Ejercicio 4: Combinación de Y con NO


- Condición: `(tengo_dinero) Y NO (esta_cerrado)`
- Completa la tabla de verdad y determina en qué casos puedo comprar en la tienda.

**Tabla de verdad:**

| tengo_dinero | esta_cerrado | NO (esta_cerrado) | tengo_dinero Y NO (esta_cerrado) |
| :-: | :-: | :-: | :-: |
| F | F | V | **F** |
| F | V | F | **F** |
| V | F | V | **V** |
| V | V | F | **F** |

**Pseudocódigo:**

```text
Algoritmo Comprar_En_Tienda
	Definir tengo_dinero, esta_cerrado Como Logico

	Escribir "¿Tiene dinero? (Verdadero/Falso):"
	Leer tengo_dinero
	Escribir "¿La tienda está cerrada? (Verdadero/Falso):"
	Leer esta_cerrado
	Si tengo_dinero Y NO (esta_cerrado) Entonces
		Escribir "Puede comprar en la tienda."
	SiNo
		Escribir "No puede comprar."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con tengo_dinero = V y esta_cerrado = F → V Y NO F = V Y V = V → "Puede comprar en la tienda."


---

### Ejercicio 5: Combinación de O con NO


- Condición: `NO (tengo_tarea) O (es_fin_de_semana)`
- Completa la tabla de verdad y determina en qué casos puedo salir a jugar.

**Tabla de verdad:**

| tengo_tarea | es_fin_de_semana | NO (tengo_tarea) | NO (tengo_tarea) O es_fin_de_semana |
| :-: | :-: | :-: | :-: |
| F | F | V | **V** |
| F | V | V | **V** |
| V | F | F | **F** |
| V | V | F | **V** |

**Pseudocódigo:**

```text
Algoritmo Salir_A_Jugar
	Definir tengo_tarea, es_fin_de_semana Como Logico

	Escribir "¿Tiene tarea? (Verdadero/Falso):"
	Leer tengo_tarea
	Escribir "¿Es fin de semana? (Verdadero/Falso):"
	Leer es_fin_de_semana
	Si NO (tengo_tarea) O es_fin_de_semana Entonces
		Escribir "Puede salir a jugar."
	SiNo
		Escribir "Primero debe hacer la tarea."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con tengo_tarea = V y es_fin_de_semana = F → NO V O F = F O F = F → "Primero debe hacer la tarea."


---

### 🟡 Nivel Intermedio (Condiciones compuestas)

### Ejercicio 6: Acceso a un sistema


- Un usuario puede acceder si su contraseña es correcta **Y** su cuenta no está bloqueada.
- Variables: `password_correcta`, `cuenta_bloqueada`.
- Condición: `password_correcta Y NO (cuenta_bloqueada)`.
- Construye la tabla de verdad y escribe el pseudocódigo.

**Tabla de verdad:**

| password_correcta | cuenta_bloqueada | NO (cuenta_bloqueada) | password_correcta Y NO (cuenta_bloqueada) |
| :-: | :-: | :-: | :-: |
| F | F | V | **F** |
| F | V | F | **F** |
| V | F | V | **V** |
| V | V | F | **F** |

**Pseudocódigo:**

```text
Algoritmo Acceso_Sistema
	Definir password Como Caracter
	Definir password_correcta, cuenta_bloqueada Como Logico

	Escribir "Digite la contraseña:"
	Leer password
	password_correcta <- (password = "12345")
	Escribir "¿La cuenta está bloqueada? (Verdadero/Falso):"
	Leer cuenta_bloqueada
	Si password_correcta Y NO (cuenta_bloqueada) Entonces
		Escribir "Acceso permitido."
	SiNo
		Escribir "Acceso denegado."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con password = "12345" y cuenta_bloqueada = V → V Y NO V = V Y F = F → "Acceso denegado."


---

### Ejercicio 7: Descuento en una tienda


- Un cliente recibe descuento si su compra es mayor a $100 **Y** es cliente frecuente, **O** si su compra es mayor a $200.
- Variables: `compra_mayor_100`, `cliente_frecuente`, `compra_mayor_200`.
- Condición: `(compra_mayor_100 Y cliente_frecuente) O compra_mayor_200`.
- Construye la tabla de verdad y escribe el pseudocódigo.

**Tabla de verdad:**

| compra_mayor_100 | cliente_frecuente | compra_mayor_200 | compra_mayor_100 Y cliente_frecuente | Resultado final | ¿Es posible? |
| :-: | :-: | :-: | :-: | :-: | :-: |
| F | F | F | F | **F** | Sí |
| F | F | V | F | **V** | No (si es mayor a 200, también es mayor a 100) |
| F | V | F | F | **F** | Sí |
| F | V | V | F | **V** | No (si es mayor a 200, también es mayor a 100) |
| V | F | F | F | **F** | Sí |
| V | F | V | F | **V** | Sí |
| V | V | F | V | **V** | Sí |
| V | V | V | V | **V** | Sí |

**Pseudocódigo:**

```text
Algoritmo Descuento_Tienda
	Definir compra Como Real
	Definir compra_mayor_100, compra_mayor_200, cliente_frecuente Como Logico

	Escribir "Digite el valor de la compra:"
	Leer compra
	Escribir "¿Es cliente frecuente? (Verdadero/Falso):"
	Leer cliente_frecuente
	compra_mayor_100 <- (compra > 100)
	compra_mayor_200 <- (compra > 200)
	Si (compra_mayor_100 Y cliente_frecuente) O compra_mayor_200 Entonces
		Escribir "El cliente recibe descuento."
	SiNo
		Escribir "El cliente no recibe descuento."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con compra = 150 y cliente_frecuente = V → (V Y V) O F = V → "El cliente recibe descuento."  
Con compra = 150 y cliente_frecuente = F → (V Y F) O F = F → "El cliente no recibe descuento."


---

### Ejercicio 8: Aprobación de un crédito


- Un crédito se aprueba si el solicitante tiene ingresos mayores a $1000 **Y** no tiene deudas, **O** si tiene un fiador.
- Variables: `ingresos_mayores_1000`, `sin_deudas`, `tiene_fiador`.
- Condición: `(ingresos_mayores_1000 Y sin_deudas) O tiene_fiador`.
- Construye la tabla de verdad y escribe el pseudocódigo.

**Tabla de verdad:**

| ingresos_mayores_1000 | sin_deudas | tiene_fiador | ingresos_mayores_1000 Y sin_deudas | Resultado final |
| :-: | :-: | :-: | :-: | :-: |
| F | F | F | F | **F** |
| F | F | V | F | **V** |
| F | V | F | F | **F** |
| F | V | V | F | **V** |
| V | F | F | F | **F** |
| V | F | V | F | **V** |
| V | V | F | V | **V** |
| V | V | V | V | **V** |

**Pseudocódigo:**

```text
Algoritmo Aprobar_Credito
	Definir ingresos Como Real
	Definir ingresos_mayores_1000, sin_deudas, tiene_fiador Como Logico

	Escribir "Digite sus ingresos mensuales:"
	Leer ingresos
	Escribir "¿Está sin deudas? (Verdadero/Falso):"
	Leer sin_deudas
	Escribir "¿Tiene fiador? (Verdadero/Falso):"
	Leer tiene_fiador
	ingresos_mayores_1000 <- (ingresos > 1000)
	Si (ingresos_mayores_1000 Y sin_deudas) O tiene_fiador Entonces
		Escribir "Crédito aprobado."
	SiNo
		Escribir "Crédito rechazado."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con ingresos = 800, sin_deudas = V, tiene_fiador = V → (F Y V) O V = V → "Crédito aprobado."

**Conclusión:** El crédito se aprueba en **5 de los 8 casos**: siempre que tenga fiador, o cuando gana más de $1000 **y** no tiene deudas. Se rechaza si no tiene fiador y además gana poco o tiene deudas.

---

### Ejercicio 9: Validación de un triángulo


- Tres lados forman un triángulo si la suma de dos de ellos es mayor que el tercero. Para los lados `a`, `b`, `c`, la condición es: `(a + b > c) Y (a + c > b) Y (b + c > a)`.
- Construye la tabla de verdad (puedes simplificarla) y escribe el pseudocódigo.

**Tabla de verdad:**

| a + b > c | a + c > b | b + c > a | Resultado (las 3 con Y) |
| :-: | :-: | :-: | :-: |
| F | F | F | **F** |
| F | F | V | **F** |
| F | V | F | **F** |
| F | V | V | **F** |
| V | F | F | **F** |
| V | F | V | **F** |
| V | V | F | **F** |
| V | V | V | **V** |

**Pseudocódigo:**

```text
Algoritmo Validar_Triangulo
	Definir a, b, c Como Real

	Escribir "Digite el lado a:"
	Leer a
	Escribir "Digite el lado b:"
	Leer b
	Escribir "Digite el lado c:"
	Leer c
	Si (a + b > c) Y (a + c > b) Y (b + c > a) Entonces
		Escribir "Los lados sí forman un triángulo."
	SiNo
		Escribir "Los lados no forman un triángulo."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con a = 3, b = 4, c = 5 → (7 > 5) Y (8 > 4) Y (9 > 3) = V Y V Y V = V → "Sí forman un triángulo."  
Con a = 1, b = 2, c = 10 → (3 > 10) = F → "No forman un triángulo."


---

### Ejercicio 10: Clasificación de un número


- Un número es "especial" si es positivo **Y** es par, **O** si es negativo **Y** es impar.
- Variables: `es_positivo`, `es_par`, `es_negativo`, `es_impar`.
- Condición: `(es_positivo Y es_par) O (es_negativo Y es_impar)`.
- Construye la tabla de verdad y escribe el pseudocódigo.

**Tabla de verdad:**

| es_positivo | es_par | es_negativo | es_impar | es_positivo Y es_par | es_negativo Y es_impar | Resultado final | ¿Es posible? |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| F | F | F | F | F | F | **F** | No (todo número es par o impar) |
| F | F | F | V | F | F | **F** | No (el único que no es positivo ni negativo es el 0, y es par) |
| F | F | V | F | F | F | **F** | No (todo número es par o impar) |
| F | F | V | V | F | V | **V** | Sí |
| F | V | F | F | F | F | **F** | Sí |
| F | V | F | V | F | F | **F** | No (par e impar a la vez) |
| F | V | V | F | F | F | **F** | Sí |
| F | V | V | V | F | V | **V** | No (par e impar a la vez) |
| V | F | F | F | F | F | **F** | No (todo número es par o impar) |
| V | F | F | V | F | F | **F** | Sí |
| V | F | V | F | F | F | **F** | No (positivo y negativo a la vez) |
| V | F | V | V | F | V | **V** | No (positivo y negativo a la vez) |
| V | V | F | F | V | F | **V** | Sí |
| V | V | F | V | V | F | **V** | No (par e impar a la vez) |
| V | V | V | F | V | F | **V** | No (positivo y negativo a la vez) |
| V | V | V | V | V | V | **V** | No (positivo y negativo a la vez) |

**Pseudocódigo:**

```text
Algoritmo Numero_Especial
	Definir num, residuo Como Entero
	Definir es_positivo, es_par, es_negativo, es_impar Como Logico

	Escribir "Digite un número entero:"
	Leer num
	es_positivo <- (num > 0)
	es_negativo <- (num < 0)
	// Sin MOD: le resto 2 hasta que quede 0 o 1
	residuo <- num
	Si residuo < 0 Entonces
		residuo <- -residuo
	FinSi
	Mientras residuo >= 2 Hacer
		residuo <- residuo - 2
	FinMientras
	es_par <- (residuo = 0)
	es_impar <- NO (es_par)
	Si (es_positivo Y es_par) O (es_negativo Y es_impar) Entonces
		Escribir "El número es especial."
	SiNo
		Escribir "El número no es especial."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con num = 8 → (V Y V) O (F Y F) = V → "Es especial."  
Con num = -3 → (F Y F) O (V Y V) = V → "Es especial."  
Con num = 5 → (V Y F) O (F Y V) = F → "No es especial."


---

### 🔴 Nivel Avanzado (Aplicación en algoritmos)

### Ejercicio 11: Sistema de login con múltiples condiciones


- Un usuario puede iniciar sesión si:
  - Su nombre de usuario es correcto **Y** su contraseña es correcta, **Y**
  - Su cuenta no está bloqueada, **Y**
  - Ha verificado su correo electrónico **O** ha verificado su teléfono.
- Variables: `usuario_correcto`, `password_correcta`, `cuenta_bloqueada`, `correo_verificado`, `telefono_verificado`.
- Condición: `usuario_correcto Y password_correcta Y NO (cuenta_bloqueada) Y (correo_verificado O telefono_verificado)`.
- Construye la tabla de verdad (puedes agrupar variables) y escribe el pseudocódigo.

**Tabla de verdad:**

Como son 5 variables (32 filas), agrupé `usuario_correcto Y password_correcta` en una sola llamada **credenciales_ok**, porque las dos tienen que ser verdaderas al mismo tiempo. Así la tabla queda de 16 filas.

| credenciales_ok | cuenta_bloqueada | correo_verificado | telefono_verificado | NO (cuenta_bloqueada) | correo O telefono | Resultado final |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| F | F | F | F | V | F | **F** |
| F | F | F | V | V | V | **F** |
| F | F | V | F | V | V | **F** |
| F | F | V | V | V | V | **F** |
| F | V | F | F | F | F | **F** |
| F | V | F | V | F | V | **F** |
| F | V | V | F | F | V | **F** |
| F | V | V | V | F | V | **F** |
| V | F | F | F | V | F | **F** |
| V | F | F | V | V | V | **V** |
| V | F | V | F | V | V | **V** |
| V | F | V | V | V | V | **V** |
| V | V | F | F | F | F | **F** |
| V | V | F | V | F | V | **F** |
| V | V | V | F | F | V | **F** |
| V | V | V | V | F | V | **F** |

**Pseudocódigo:**

```text
Algoritmo Login_Multiple
	Definir usuario, password Como Caracter
	Definir usuario_correcto, password_correcta, cuenta_bloqueada Como Logico
	Definir correo_verificado, telefono_verificado Como Logico

	Escribir "Digite su usuario:"
	Leer usuario
	Escribir "Digite su contraseña:"
	Leer password
	usuario_correcto <- (usuario = "admin")
	password_correcta <- (password = "12345")
	Escribir "¿La cuenta está bloqueada? (Verdadero/Falso):"
	Leer cuenta_bloqueada
	Escribir "¿Verificó su correo? (Verdadero/Falso):"
	Leer correo_verificado
	Escribir "¿Verificó su teléfono? (Verdadero/Falso):"
	Leer telefono_verificado
	Si usuario_correcto Y password_correcta Y NO (cuenta_bloqueada) Y (correo_verificado O telefono_verificado) Entonces
		Escribir "Inicio de sesión exitoso."
	SiNo
		Escribir "No se pudo iniciar sesión."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con usuario = "admin", password = "12345", cuenta_bloqueada = F, correo_verificado = F, telefono_verificado = V → V Y V Y V Y (F O V) = V → "Inicio de sesión exitoso."


---

### Ejercicio 12: Elegibilidad para una beca


- Un estudiante es elegible para una beca si:
  - Tiene un promedio mayor o igual a 8.5 **Y** no tiene materias reprobadas, **O**
  - Tiene un promedio mayor o igual a 9.0 **Y** tiene al menos 2 publicaciones.
- Variables: `promedio_ge_8_5`, `sin_reprobadas`, `promedio_ge_9_0`, `tiene_publicaciones`.
- Condición: `(promedio_ge_8_5 Y sin_reprobadas) O (promedio_ge_9_0 Y tiene_publicaciones)`.
- Construye la tabla de verdad y escribe el pseudocódigo.

**Tabla de verdad:**

| promedio_ge_8_5 | sin_reprobadas | promedio_ge_9_0 | tiene_publicaciones | p8.5 Y sin_reprobadas | p9.0 Y publicaciones | Resultado final | ¿Es posible? |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| F | F | F | F | F | F | **F** | Sí |
| F | F | F | V | F | F | **F** | Sí |
| F | F | V | F | F | F | **F** | No (si es ≥ 9.0 también es ≥ 8.5) |
| F | F | V | V | F | V | **V** | No (si es ≥ 9.0 también es ≥ 8.5) |
| F | V | F | F | F | F | **F** | Sí |
| F | V | F | V | F | F | **F** | Sí |
| F | V | V | F | F | F | **F** | No (si es ≥ 9.0 también es ≥ 8.5) |
| F | V | V | V | F | V | **V** | No (si es ≥ 9.0 también es ≥ 8.5) |
| V | F | F | F | F | F | **F** | Sí |
| V | F | F | V | F | F | **F** | Sí |
| V | F | V | F | F | F | **F** | Sí |
| V | F | V | V | F | V | **V** | Sí |
| V | V | F | F | V | F | **V** | Sí |
| V | V | F | V | V | F | **V** | Sí |
| V | V | V | F | V | F | **V** | Sí |
| V | V | V | V | V | V | **V** | Sí |

**Pseudocódigo:**

```text
Algoritmo Beca
	Definir promedio Como Real
	Definir reprobadas, publicaciones Como Entero
	Definir promedio_ge_8_5, sin_reprobadas, promedio_ge_9_0, tiene_publicaciones Como Logico

	Escribir "Digite su promedio:"
	Leer promedio
	Escribir "¿Cuántas materias tiene reprobadas?"
	Leer reprobadas
	Escribir "¿Cuántas publicaciones tiene?"
	Leer publicaciones
	promedio_ge_8_5 <- (promedio >= 8.5)
	promedio_ge_9_0 <- (promedio >= 9.0)
	sin_reprobadas <- (reprobadas = 0)
	tiene_publicaciones <- (publicaciones >= 2)
	Si (promedio_ge_8_5 Y sin_reprobadas) O (promedio_ge_9_0 Y tiene_publicaciones) Entonces
		Escribir "El estudiante es elegible para la beca."
	SiNo
		Escribir "El estudiante no es elegible para la beca."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con promedio = 9.2, reprobadas = 1, publicaciones = 3 → (V Y F) O (V Y V) = V → "Es elegible."  
Con promedio = 8.7, reprobadas = 1, publicaciones = 0 → (V Y F) O (F Y F) = F → "No es elegible."


---

### Ejercicio 13: Control de acceso a una sala VIP


- Una persona puede entrar a la sala VIP si:
  - Tiene invitación **Y** es mayor de edad, **O**
  - Es socio del club **Y** NO está acompañado de menores.
- Variables: `tiene_invitacion`, `es_mayor`, `es_socio`, `acompanado_menores`.
- Condición: `(tiene_invitacion Y es_mayor) O (es_socio Y NO (acompanado_menores))`.
- Construye la tabla de verdad y escribe el pseudocódigo.

**Tabla de verdad:**

| tiene_invitacion | es_mayor | es_socio | acompanado_menores | invitacion Y mayor | socio Y NO (acompanado) | Resultado final |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| F | F | F | F | F | F | **F** |
| F | F | F | V | F | F | **F** |
| F | F | V | F | F | V | **V** |
| F | F | V | V | F | F | **F** |
| F | V | F | F | F | F | **F** |
| F | V | F | V | F | F | **F** |
| F | V | V | F | F | V | **V** |
| F | V | V | V | F | F | **F** |
| V | F | F | F | F | F | **F** |
| V | F | F | V | F | F | **F** |
| V | F | V | F | F | V | **V** |
| V | F | V | V | F | F | **F** |
| V | V | F | F | V | F | **V** |
| V | V | F | V | V | F | **V** |
| V | V | V | F | V | V | **V** |
| V | V | V | V | V | F | **V** |

**Pseudocódigo:**

```text
Algoritmo Sala_VIP
	Definir edad Como Entero
	Definir tiene_invitacion, es_mayor, es_socio, acompanado_menores Como Logico

	Escribir "¿Tiene invitación? (Verdadero/Falso):"
	Leer tiene_invitacion
	Escribir "Digite su edad:"
	Leer edad
	es_mayor <- (edad >= 18)
	Escribir "¿Es socio del club? (Verdadero/Falso):"
	Leer es_socio
	Escribir "¿Viene acompañado de menores? (Verdadero/Falso):"
	Leer acompanado_menores
	Si (tiene_invitacion Y es_mayor) O (es_socio Y NO (acompanado_menores)) Entonces
		Escribir "Puede entrar a la sala VIP."
	SiNo
		Escribir "No puede entrar a la sala VIP."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con tiene_invitacion = F, edad = 30, es_socio = V, acompanado_menores = V → (F Y V) O (V Y F) = F → "No puede entrar."


---

### Ejercicio 14: Validación de una contraseña segura


- Una contraseña es segura si:
  - Tiene al menos 8 caracteres **Y** contiene al menos una mayúscula, **Y**
  - Contiene al menos un número, **Y**
  - Contiene al menos un carácter especial.
- Variables: `longitud_ok`, `tiene_mayuscula`, `tiene_numero`, `tiene_especial`.
- Condición: `longitud_ok Y tiene_mayuscula Y tiene_numero Y tiene_especial`.
- Construye la tabla de verdad (puedes simplificarla) y escribe el pseudocódigo.

**Tabla de verdad:**

| longitud_ok | tiene_mayuscula | tiene_numero | tiene_especial | Resultado (las 4 con Y) |
| :-: | :-: | :-: | :-: | :-: |
| F | F | F | F | **F** |
| F | F | F | V | **F** |
| F | F | V | F | **F** |
| F | F | V | V | **F** |
| F | V | F | F | **F** |
| F | V | F | V | **F** |
| F | V | V | F | **F** |
| F | V | V | V | **F** |
| V | F | F | F | **F** |
| V | F | F | V | **F** |
| V | F | V | F | **F** |
| V | F | V | V | **F** |
| V | V | F | F | **F** |
| V | V | F | V | **F** |
| V | V | V | F | **F** |
| V | V | V | V | **V** |

**Pseudocódigo:**

```text
Algoritmo Contrasena_Segura
	Definir longitud_ok, tiene_mayuscula, tiene_numero, tiene_especial Como Logico

	Escribir "¿La contraseña tiene al menos 8 caracteres? (Verdadero/Falso):"
	Leer longitud_ok
	Escribir "¿Tiene al menos una mayúscula? (Verdadero/Falso):"
	Leer tiene_mayuscula
	Escribir "¿Tiene al menos un número? (Verdadero/Falso):"
	Leer tiene_numero
	Escribir "¿Tiene al menos un carácter especial? (Verdadero/Falso):"
	Leer tiene_especial
	Si longitud_ok Y tiene_mayuscula Y tiene_numero Y tiene_especial Entonces
		Escribir "La contraseña es segura."
	SiNo
		Escribir "La contraseña no es segura."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con la contraseña "Hola2024!" → longitud V, mayúscula V, número V, especial V → V Y V Y V Y V = V → "Es segura."  
Con "hola2024" → no tiene mayúscula ni especial → F → "No es segura."


---

### Ejercicio 15: Sistema de alerta de temperatura


- Se activa una alarma si:
  - La temperatura es mayor a 40°C **Y** la humedad es mayor al 80%, **O**
  - La temperatura es menor a 0°C **Y** hay viento fuerte.
- Variables: `temp_mayor_40`, `humedad_mayor_80`, `temp_menor_0`, `viento_fuerte`.
- Condición: `(temp_mayor_40 Y humedad_mayor_80) O (temp_menor_0 Y viento_fuerte)`.
- Construye la tabla de verdad y escribe el pseudocódigo.

**Tabla de verdad:**

| temp_mayor_40 | humedad_mayor_80 | temp_menor_0 | viento_fuerte | temp>40 Y humedad>80 | temp<0 Y viento | Resultado final | ¿Es posible? |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| F | F | F | F | F | F | **F** | Sí |
| F | F | F | V | F | F | **F** | Sí |
| F | F | V | F | F | F | **F** | Sí |
| F | F | V | V | F | V | **V** | Sí |
| F | V | F | F | F | F | **F** | Sí |
| F | V | F | V | F | F | **F** | Sí |
| F | V | V | F | F | F | **F** | Sí |
| F | V | V | V | F | V | **V** | Sí |
| V | F | F | F | F | F | **F** | Sí |
| V | F | F | V | F | F | **F** | Sí |
| V | F | V | F | F | F | **F** | No (no puede estar sobre 40 y bajo 0 a la vez) |
| V | F | V | V | F | V | **V** | No (no puede estar sobre 40 y bajo 0 a la vez) |
| V | V | F | F | V | F | **V** | Sí |
| V | V | F | V | V | F | **V** | Sí |
| V | V | V | F | V | F | **V** | No (no puede estar sobre 40 y bajo 0 a la vez) |
| V | V | V | V | V | V | **V** | No (no puede estar sobre 40 y bajo 0 a la vez) |

**Pseudocódigo:**

```text
Algoritmo Alerta_Temperatura
	Definir temperatura, humedad Como Real
	Definir temp_mayor_40, humedad_mayor_80, temp_menor_0, viento_fuerte Como Logico

	Escribir "Digite la temperatura en °C:"
	Leer temperatura
	Escribir "Digite la humedad en %:"
	Leer humedad
	Escribir "¿Hay viento fuerte? (Verdadero/Falso):"
	Leer viento_fuerte
	temp_mayor_40 <- (temperatura > 40)
	humedad_mayor_80 <- (humedad > 80)
	temp_menor_0 <- (temperatura < 0)
	Si (temp_mayor_40 Y humedad_mayor_80) O (temp_menor_0 Y viento_fuerte) Entonces
		Escribir "¡ALERTA! Se activa la alarma."
	SiNo
		Escribir "Condiciones normales."
	FinSi
FinAlgoritmo
```

**Prueba:**  
Con temperatura = 42, humedad = 85, viento = F → (V Y V) O (F Y F) = V → "¡ALERTA!"  
Con temperatura = -3, humedad = 50, viento = F → (F Y F) O (V Y F) = F → "Condiciones normales."


---

## Reflexión final

Al principio las tablas de verdad me parecían solo un ejercicio de llenar V y F, pero cuando las usé con los algoritmos entendí para qué sirven. Me di cuenta de que el `Y` es muy exigente, porque con una sola condición falsa ya todo da falso, y que el `O` es más "flexible", porque con una sola verdadera ya alcanza. Lo que más me costó fue el `NO` combinado con los otros, por ejemplo en el de la tienda cerrada, porque tenía que pensar al revés. Hacer columnas intermedias me ayudó mucho a no confundirme. También aprendí que hay combinaciones que en la tabla aparecen pero que en la realidad no pueden pasar. Creo que las tablas de verdad son importantes porque, antes de escribir un `Si` con muchas condiciones, permiten revisar todos los casos y estar seguro de que el programa va a tomar la decisión correcta.
