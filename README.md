# CifradoHill
Alumno: Leonel Zapata Angulo
Grupo: 1-A
Materia: Fundamentos de Álgebra

📝 1. Descripción del Proyecto

Este proyecto implementa el Cifrado Hill, un algoritmo clásico de criptografía basado en álgebra lineal.
La aplicación permite encriptar y desencriptar mensajes utilizando una matriz clave 2×2, aplicando operaciones modulares para transformar letras en vectores numéricos y viceversa.

El programa está diseñado como una interfaz web interactiva, donde el usuario introduce un mensaje y la matriz clave, y el sistema realiza todo el proceso matemático automáticamente.

🔐 2. Descripción del Algoritmo (Cifrado Hill)

El Cifrado Hill es un método de cifrado por bloques que utiliza multiplicación de matrices en módulo 26 para transformar el texto.

El proceso básico es:

El mensaje se convierte en números (A=0, B=1, … Z=25).

Se agrupa en parejas de dos caracteres, formando vectores columna.

Cada vector se multiplica por la matriz clave 2×2.

El resultado se aplica módulo 26.

Se convierte nuevamente en letras para obtener el mensaje cifrado.

▶️ 3. Instrucciones de Uso
🔹 Encriptar

Escribe un mensaje usando solo letras A–Z (el programa elimina todo lo demás).

Ingresa los valores de la matriz clave 2×2.

Haz clic en Encriptar.

El resultado aparecerá en el recuadro inferior.

🔹 Desencriptar

Escribe el texto cifrado usando letras A–Z.

Introduce la misma matriz clave usada para encriptar.

Presiona Desencriptar.

Si la matriz no tiene inversa módulo 26, se mostrará un mensaje de error.

🔢 4. Matemáticas Utilizadas
📌 4.1 Representación del Alfabeto

Cada letra se transforma en un número según:

Letra	Valor
A	0
B	1
...	...
Z	25

Esto permite operar matemáticamente sobre el texto.

📌 4.2 Matriz Clave (2×2)

El usuario proporciona una matriz:

𝐾
=
(
𝑎
	
𝑏


𝑐
	
𝑑
)
K=(
a
c
	​

b
d
	​

)

Para que el cifrado sea reversible, la matriz debe ser invertible módulo 26.

📌 4.3 Encriptación

Cada par de números del mensaje se agrupa en:

𝑃
=
(
𝑝
1


𝑝
2
)
P=(
p
1
	​

p
2
	​

	​

)

Luego se multiplica:

𝐶
=
𝐾
⋅
𝑃
m
o
d
 
 
26
C=K⋅Pmod26

El resultado C es el vector cifrado.

📌 4.4 Determinante e Inversa de la Matriz

El determinante se calcula como:

det
⁡
(
𝐾
)
=
𝑎
𝑑
−
𝑏
𝑐
det(K)=ad−bc

La matriz es invertible si:

det
⁡
(
𝐾
)
det(K) tiene inversa modular en mod 26.

La inversa se calcula como:

𝐾
−
1
=
det
⁡
(
𝐾
)
−
1
(
𝑑
	
−
𝑏


−
𝑐
	
𝑎
)
m
o
d
 
 
26
K
−1
=det(K)
−1
(
d
−c
	​

−b
a
	​

)mod26
📌 4.5 Desencriptación

Para recuperar el mensaje original se multiplica:

𝑃
=
𝐾
−
1
⋅
𝐶
m
o
d
 
 
26
P=K
−1
⋅Cmod26

Si la matriz no tiene inversa, no es posible desencriptar.

🎨 5. Personalización del Proyecto
🎨 Estilo visual personalizado

Tema oscuro con fondo degradado entre negro y rojo.

Bordes y acentos en color dorado para un estilo elegante.

Tipografía tipo máquina de escribir (Courier New) para dar sensación criptográfica.

Sombras rojas para dar efecto visual de resaltado.

✔️ Mejoras y validaciones implementadas

Contador de caracteres en tiempo real.

Conversión automática del mensaje a mayúsculas.

Eliminación de caracteres no permitidos.

Vista previa de la matriz del mensaje generada dinámicamente.

Relleno automático del mensaje con “X” (valor 23) si tiene longitud impar.

🧩 Extras y funciones adicionales

Cálculo de la matriz inversa módulo 26 directamente en JavaScript.

Mensajes de error estilizados en caso de clave inválida.

Interfaz completamente responsiva.
