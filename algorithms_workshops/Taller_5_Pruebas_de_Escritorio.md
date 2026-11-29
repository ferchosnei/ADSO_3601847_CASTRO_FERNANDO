# 📝 Taller 5: Pruebas de Escritorio en Lógica de Programación

| Concepto | Nombre |
| ----- | ---- |
| **Aprendiz** | Fernando castro |
| **Competencia** | Lógica de Programación |
| **Tema** | Metodología de la Prueba de Escritorio |

---

## Parte 1: Resumen — ¿Qué es una prueba de escritorio y por qué es importante?

Una prueba de escritorio es hacer de cuenta que uno es el computador y ejecutar el algoritmo en papel, línea por línea, anotando qué valor tiene cada variable y qué sale en la pantalla. El libro de Omar Iván Trejos la define como *"la simulación de la puesta en marcha de un algoritmo"*, y sirve para saber si el algoritmo de verdad hace lo que tiene que hacer.

Para hacerla se necesita el algoritmo, una tabla con las variables (la memoria), un espacio para lo que sale en pantalla y unos datos de prueba, por ejemplo un número como 5 o -3. Lo más difícil es no "pensar" ni adivinar el resultado: el autor dice que hay que actuar como un computador, que no razona, y obedecer cada orden en el mismo orden en que está escrita.

Es importante porque permite encontrar los errores antes de programar, cuando todavía es fácil corregirlos. El autor dice que un algoritmo sin prueba de escritorio *"no es más que un conjunto de órdenes posiblemente incoherente"*. Además, si el resultado final no coincide con lo que se quería, la misma tabla muestra en qué paso estuvo el error.



---

## Parte 2: Ejercicios resueltos

* Ejercicio 1: Área de un círculo

**Pseudocódigo:**

```text
Algoritmo Area_Circulo
	Definir radio, area, valor_pi Como Real
	
	
	Escribir "Digite el radio del círculo:"
	Leer radio
	area <- valor_pi * radio * radio
	Escribir "El área es: ", area
FinAlgoritmo
```

* Supón que `radio = 5`. Llena la tabla y verifica si el área es correcta (fórmula: π × r²).

| Paso | Instrucción | valor_pi | radio | area | Pantalla |
| ---- | ----------- | -- | ----- | ---- | -------- |
| 1 | Algoritmo (inicio) | 3.1416 | - | - | (vacía) |
| 2 | `Escribir "Digite el radio del círculo:"` | 3.1416 | - | - | "Digite el radio del círculo:" |
| 3 | `Leer radio` | 3.1416 | **5** | - | |
| 4 | `area <- valor_pi * radio * radio` → 3.1416 × 5 × 5 | 3.1416 | 5 | **78.54** | |
| 5 | `Escribir "El área es: ", area` | 3.1416 | 5 | 78.54 | "El área es: 78.54" |
| 6 | FinAlgoritmo | 3.1416 | 5 | 78.54 | |

**¿El resultado coincide con el cálculo manual?** Sí. A mano: π × 5² = 3.1416 × 25 = 78.54, igual que en la tabla.

**Conclusión:** ✅ El algoritmo cumple el objetivo, porque calcula bien el área con la fórmula π × r².

---

### Ejercicio 2: Determinar el mayor de dos números

**Pseudocódigo:**

```text
Algoritmo Mayor_Dos_Numeros
	Definir a, b Como Entero
	
	Escribir "Digite el primer número:"
	Leer a
	Escribir "Digite el segundo número:"
	Leer b
	
	Si a > b Entonces
		Escribir "El mayor es: ", a
	SiNo
		Escribir "El mayor es: ", b
	FinSi
FinAlgoritmo
```

**Caso 1: a = 10, b = 7**

| Paso | Instrucción | a | b | Pantalla |
| ---- | ----------- | - | - | -------- |
| 1 | Algoritmo (inicio) | - | - | (vacía) |
| 2 | `Escribir "Digite el primer número:"` | - | - | "Digite el primer número:" |
| 3 | `Leer a` | **10** | - | |
| 4 | `Escribir "Digite el segundo número:"` | 10 | - | "Digite el segundo número:" |
| 5 | `Leer b` | 10 | **7** | |
| 6 | `Si a > b` → ¿10 > 7? **Verdadero** | 10 | 7 | |
| 7 | `Escribir "El mayor es: ", a` | 10 | 7 | "El mayor es: 10" |
| 8 | FinAlgoritmo | 10 | 7 | |

**Caso 2: a = 3, b = 12**

| Paso | Instrucción | a | b | Pantalla |
| ---- | ----------- | - | - | -------- |
| 1 | Algoritmo (inicio) | - | - | (vacía) |
| 2 | `Escribir "Digite el primer número:"` | - | - | "Digite el primer número:" |
| 3 | `Leer a` | **3** | - | |
| 4 | `Escribir "Digite el segundo número:"` | 3 | - | "Digite el segundo número:" |
| 5 | `Leer b` | 3 | **12** | |
| 6 | `Si a > b` → ¿3 > 12? **Falso**, se va al SiNo | 3 | 12 | |
| 7 | `Escribir "El mayor es: ", b` | 3 | 12 | "El mayor es: 12" |
| 8 | FinAlgoritmo | 3 | 12 | |

**¿En ambos casos muestra el número correcto?** Sí: en el caso 1 muestra 10 y en el caso 2 muestra 12.

**¿Qué pasa si a = b?** Por ejemplo, a = 5 y b = 5: la pregunta ¿5 > 5? es Falso, entonces se va al SiNo y muestra "El mayor es: 5". El número que muestra está bien, pero el mensaje no es del todo cierto, porque ninguno es mayor, son iguales. Para mejorarlo se podría agregar otra condición:

```text
Algoritmo Mayor_Dos_Numeros_Mejorado
	Definir a, b Como Entero
	
	Escribir "Digite el primer número:"
	Leer a
	Escribir "Digite el segundo número:"
	Leer b
	
	Si a = b Entonces
		Escribir "Los dos números son iguales"
	SiNo
		Si a > b Entonces
			Escribir "El mayor es: ", a
		SiNo
			Escribir "El mayor es: ", b
		FinSi
	FinSi
FinAlgoritmo
```


---

### Ejercicio 3: Suma de los primeros N números

**Pseudocódigo:**

```text
Algoritmo Suma_N_Numeros
	Definir n, i, suma Como Entero
	
	Escribir "Digite un número entero positivo:"
	Leer n
	
	suma <- 0
	Para i <- 1 Hasta n Con Paso 1 Hacer
		suma <- suma + i
	FinPara
	
	Escribir "La suma de 1 a ", n, " es: ", suma
FinAlgoritmo
```

**Prueba con n = 5** (la suma debe ser 1 + 2 + 3 + 4 + 5 = 15):

| Paso | Instrucción | n | i | suma | Pantalla |
| ---- | ----------- | - | - | ---- | -------- |
| 1 | Algoritmo (inicio) | - | - | - | (vacía) |
| 2 | `Escribir "Digite un número entero positivo:"` | - | - | - | "Digite un número entero positivo:" |
| 3 | `Leer n` | **5** | - | - | |
| 4 | `suma <- 0` | 5 | - | **0** | |
| 5 | `Para i <- 1` → ¿1 <= 5? Sí | 5 | **1** | 0 | |
| 6 | `suma <- suma + i` → 0 + 1 | 5 | 1 | **1** | |
| 7 | `i = 2` → ¿2 <= 5? Sí | 5 | **2** | 1 | |
| 8 | `suma <- suma + i` → 1 + 2 | 5 | 2 | **3** | |
| 9 | `i = 3` → ¿3 <= 5? Sí | 5 | **3** | 3 | |
| 10 | `suma <- suma + i` → 3 + 3 | 5 | 3 | **6** | |
| 11 | `i = 4` → ¿4 <= 5? Sí | 5 | **4** | 6 | |
| 12 | `suma <- suma + i` → 6 + 4 | 5 | 4 | **10** | |
| 13 | `i = 5` → ¿5 <= 5? Sí | 5 | **5** | 10 | |
| 14 | `suma <- suma + i` → 10 + 5 | 5 | 5 | **15** | |
| 15 | `i = 6` → ¿6 <= 5? **No**, sale del ciclo | 5 | 6 | 15 | |
| 16 | `Escribir "La suma de 1 a ", n, " es: ", suma` | 5 | 6 | 15 | "La suma de 1 a 5 es: 15" |
| 17 | FinAlgoritmo | 5 | 6 | 15 | |

**¿El resultado es 15?** Sí.

**¿Qué pasa si n = 1?**

| Paso | Instrucción | n | i | suma | Pantalla |
| ---- | ----------- | - | - | ---- | -------- |
| 1 | `Leer n` | **1** | - | - | |
| 2 | `suma <- 0` | 1 | - | **0** | |
| 3 | `Para i <- 1` → ¿1 <= 1? Sí | 1 | **1** | 0 | |
| 4 | `suma <- suma + i` → 0 + 1 | 1 | 1 | **1** | |
| 5 | `i = 2` → ¿2 <= 1? **No**, sale del ciclo | 1 | 2 | 1 | |
| 6 | `Escribir …` | 1 | 2 | 1 | "La suma de 1 a 1 es: 1" |

El ciclo da una sola vuelta y la suma es 1, que es correcto.


---

### Ejercicio 4: Contar números pares e impares en un vector

**Pseudocódigo:**

```text
Algoritmo Contar_Pares_Impares
	Definir v, i, pares, impares Como Entero
	Dimension v[5]
	
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite el número ", i, ":"
		Leer v[i]
	FinPara
	
	pares <- 0
	impares <- 0
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Si v[i] MOD 2 = 0 Entonces
			pares <- pares + 1
		SiNo
			impares <- impares + 1
		FinSi
	FinPara
	
	Escribir "Cantidad de pares: ", pares
	Escribir "Cantidad de impares: ", impares
FinAlgoritmo
```

**Prueba con v = [8, 3, 10, 7, 2]**

`MOD` da el residuo de la división. Si el residuo de dividir entre 2 es 0, el número es par.

**Primer ciclo (llenar el vector):**

| Paso | Instrucción | i | v | Pantalla |
| ---- | ----------- | - | - | -------- |
| 1 | `Escribir` / `Leer v[1]` | 1 | [**8**, -, -, -, -] | "Digite el número 1:" |
| 2 | `Escribir` / `Leer v[2]` | 2 | [8, **3**, -, -, -] | "Digite el número 2:" |
| 3 | `Escribir` / `Leer v[3]` | 3 | [8, 3, **10**, -, -] | "Digite el número 3:" |
| 4 | `Escribir` / `Leer v[4]` | 4 | [8, 3, 10, **7**, -] | "Digite el número 4:" |
| 5 | `Escribir` / `Leer v[5]` | 5 | [8, 3, 10, 7, **2**] | "Digite el número 5:" |
| 6 | `pares <- 0`, `impares <- 0` | - | [8, 3, 10, 7, 2] | |

**Segundo ciclo (contar):**

| Paso | i | v[i] | v[i] MOD 2 | ¿= 0? | pares | impares |
| ---- | - | ---- | ---------- | ----- | ----- | ------- |
| - | - | - | - | - | 0 | 0 |
| 7 | 1 | 8 | 0 | Sí → par | **1** | 0 |
| 8 | 2 | 3 | 1 | No → impar | 1 | **1** |
| 9 | 3 | 10 | 0 | Sí → par | **2** | 1 |
| 10 | 4 | 7 | 1 | No → impar | 2 | **2** |
| 11 | 5 | 2 | 0 | Sí → par | **3** | 2 |

**Pantalla final:**
```text
Cantidad de pares: 3
Cantidad de impares: 2
```

**¿Cuántos pares e impares hay?** 3 pares (8, 10 y 2) y 2 impares (3 y 7).


---

### Ejercicio 5: Validar contraseña con 3 intentos

**Pseudocódigo:**

```text
Algoritmo Login
	Definir password Como Caracter
	Definir intentos Como Entero
	Definir acceso Como Logico
	
	intentos <- 0
	acceso <- Falso
	
	Mientras intentos < 3 Y NO acceso Hacer
		Escribir "Digite la contraseña:"
		Leer password
		Si password = "12345" Entonces
			acceso <- Verdadero
		SiNo
			intentos <- intentos + 1
			Escribir "Contraseña incorrecta. Intento ", intentos, " de 3"
		FinSi
	FinMientras
	
	Si acceso Entonces
		Escribir "Bienvenido"
	SiNo
		Escribir "Cuenta bloqueada"
	FinSi
FinAlgoritmo
```

**Caso 1: el usuario ingresa "12345" en el primer intento**

| Paso | Instrucción | password | intentos | acceso | Pantalla |
| ---- | ----------- | -------- | -------- | ------ | -------- |
| 1 | Algoritmo (inicio) | - | - | - | (vacía) |
| 2 | `intentos <- 0` | - | **0** | - | |
| 3 | `acceso <- Falso` | - | 0 | **F** | |
| 4 | `Mientras intentos < 3 Y NO acceso` → (0 < 3) Y NO F → V Y V = **V** | - | 0 | F | |
| 5 | `Escribir "Digite la contraseña:"` | - | 0 | F | "Digite la contraseña:" |
| 6 | `Leer password` | **"12345"** | 0 | F | |
| 7 | `Si password = "12345"` → **Verdadero** | "12345" | 0 | F | |
| 8 | `acceso <- Verdadero` | "12345" | 0 | **V** | |
| 9 | Vuelve al Mientras → (0 < 3) Y NO V → V Y F = **F**, sale | "12345" | 0 | V | |
| 10 | `Si acceso` → **Verdadero** | "12345" | 0 | V | |
| 11 | `Escribir "Bienvenido"` | "12345" | 0 | V | "Bienvenido" |
| 12 | FinAlgoritmo | "12345" | 0 | V | |

**Caso 2: el usuario ingresa "111", "222", "333"**

| Paso | Instrucción | password | intentos | acceso | Pantalla |
| ---- | ----------- | -------- | -------- | ------ | -------- |
| 1 | `intentos <- 0`, `acceso <- Falso` | - | **0** | **F** | (vacía) |
| 2 | `Mientras` → (0 < 3) Y NO F = **V** | - | 0 | F | |
| 3 | `Escribir` / `Leer password` | **"111"** | 0 | F | "Digite la contraseña:" |
| 4 | `Si password = "12345"` → **Falso**, va al SiNo | "111" | 0 | F | |
| 5 | `intentos <- intentos + 1` | "111" | **1** | F | |
| 6 | `Escribir "Contraseña incorrecta…"` | "111" | 1 | F | "Contraseña incorrecta. Intento 1 de 3" |
| 7 | `Mientras` → (1 < 3) Y NO F = **V** | "111" | 1 | F | |
| 8 | `Escribir` / `Leer password` | **"222"** | 1 | F | "Digite la contraseña:" |
| 9 | `Si password = "12345"` → **Falso** | "222" | 1 | F | |
| 10 | `intentos <- intentos + 1` | "222" | **2** | F | |
| 11 | `Escribir "Contraseña incorrecta…"` | "222" | 2 | F | "Contraseña incorrecta. Intento 2 de 3" |
| 12 | `Mientras` → (2 < 3) Y NO F = **V** | "222" | 2 | F | |
| 13 | `Escribir` / `Leer password` | **"333"** | 2 | F | "Digite la contraseña:" |
| 14 | `Si password = "12345"` → **Falso** | "333" | 2 | F | |
| 15 | `intentos <- intentos + 1` | "333" | **3** | F | |
| 16 | `Escribir "Contraseña incorrecta…"` | "333" | 3 | F | "Contraseña incorrecta. Intento 3 de 3" |
| 17 | `Mientras` → (3 < 3) Y NO F → F Y V = **F**, sale | "333" | 3 | F | |
| 18 | `Si acceso` → **Falso**, va al SiNo | "333" | 3 | F | |
| 19 | `Escribir "Cuenta bloqueada"` | "333" | 3 | F | "Cuenta bloqueada" |
| 20 | FinAlgoritmo | "333" | 3 | F | |

**¿Qué mensaje aparece en cada caso?**
- **Caso 1:** "Bienvenido".
- **Caso 2:** tres veces "Contraseña incorrecta" (intento 1, 2 y 3 de 3) y al final "Cuenta bloqueada".


---

## Reflexión final

Cuando empecé, yo creía que hacer la prueba de escritorio era perder el tiempo, porque "se veía" que el algoritmo estaba bien. Pero al hacerla paso a paso me di cuenta de cosas que no había pensado, como que en el ejercicio del mayor de dos números el algoritmo no avisa cuando los números son iguales. También me ayudó a entender mejor los ciclos, porque al anotar el valor de `i` y de `suma` en cada vuelta pude ver cómo va creciendo el acumulador y en qué momento el ciclo se detiene. Lo más difícil fue no adelantarme y no "pensar" el resultado, sino seguir las instrucciones una por una, como dice el autor. Creo que las pruebas de escritorio son muy importantes antes de programar, porque es más fácil corregir un error en una tabla en papel que buscarlo después en el código.
