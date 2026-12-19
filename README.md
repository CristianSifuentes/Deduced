# Deduced

> Notas de pensamiento lógico.

Notas personales del [Curso de Pensamiento Lógico](https://platzi.com/cursos/pensamiento-logico/) de Platzi (Agustina Bussi, 19 clases), parte de la ruta **AI Software Engineer**.

La idea central del curso: antes de escribir código en Python, JavaScript o PHP hay que saber **pensar el problema**. Diagrama de flujo → pseudocódigo → lenguaje real.

## Índice

0. [Mapa mental y ruta corta](#mapa-mental-y-ruta-corta)
1. [Fundamentos del pensamiento computacional](#1-fundamentos-del-pensamiento-computacional)
2. [Estructuras de datos básicas](#2-estructuras-de-datos-básicas)
3. [Operaciones, comparaciones y lógica](#3-operaciones-comparaciones-y-lógica)
4. [Control del flujo y modularidad](#4-control-del-flujo-y-modularidad)
5. [Aplicaciones prácticas](#5-aplicaciones-prácticas)
6. [Ejercicios](#ejercicios)
7. [Recursos](#recursos)

## Mapa mental y ruta corta

Todo el curso cabe en **seis verbos**: pensar, guardar, calcular, decidir, repetir y aplicar. El resto es sintaxis.

> Versión interactiva (conceptos clicables, pruebas marcables y chuleta de sintaxis): [`mapa/index.html`](mapa/index.html). Descárgala y ábrela en el navegador.

```mermaid
mindmap
  root((Pensamiento lógico))
    Pensar
      Algoritmo
      Diagrama de flujo
      Pseudocódigo
      PSeInt
    Guardar
      Tipos de dato
      Variable
      Acumulador
      Constante
      Lista y matriz
    Calcular
      Aritmética y precedencia
      Módulo %
      Funciones de texto
    Decidir
      Comparación
      Booleano
      Y / O / NO
      Tabla de verdad
      Si / SiNo
      Anidado
      Según
    Repetir y organizar
      Mientras
      Repetir
      Para
      Funciones
    Aplicar
      Python: edad canina
      JS: palíndromo
      PHP: adivina el número
      Reto: ascensor
```

### Ruta corta (≈ 6 h)

Si pasas la prueba de una etapa, sáltate sus videos.

| Etapa | Clases | Tiempo | Idea central | Prueba |
|---|---|---|---|---|
| 1. Pensar en pasos | 1–4 | 45 min | Pasos ordenados + estrategia; el programa se verifica solo | Puente en ≤ 15 min validado en PSeInt |
| 2. Guardar datos | 5–8 | 1 h | Cada dato tiene tipo y lugar: variable, constante, lista, matriz | Conversor de 3 monedas por índice, mostrando el país |
| 3. Transformar datos | 9–10 | 1 h | Operaciones; `%` responde "cada cuántas veces" | Billetera: 20.000 acreditado, 2.200 comisión, 23.800 balance |
| 4. Decidir | 11–13 | 1 h 30 | Comparación → booleano → `Y` / `O` / `NO` | Registro con 5 reglas y bandera `registro_valido` |
| 5. Repetir, modularizar, aplicar | 14–19 | 1 h 45 | Bucles + funciones; después solo cambia la sintaxis | Cajero con menú en bucle y funciones; luego el ascensor |

### Hilo conductor

El curso reutiliza un mismo problema y le agrega una herramienta por clase. Recuerda el problema y recordarás el concepto.

| Problema | Clases | Conceptos que va sumando |
|---|---|---|
| Puente y linterna | 2–4 | algoritmo → acumulador → condicional |
| Conversor de monedas | 5–8 | tipos → constante → listas paralelas → índice |
| Billetera virtual | 9–12 | aritmética y `%` → texto → comparación → `Y` / `O` |
| Cajero automático | 13–15 | Si → anidado → Según → bucle → función |

### Chuleta: misma idea, cuatro sintaxis

| Idea | PSeInt | Python | JavaScript | PHP |
|---|---|---|---|---|
| Mostrar | `Escribir "Hola"` | `print("Hola")` | `console.log("Hola")` | `echo "Hola";` |
| Pedir dato | `Leer x` | `x = input()` | `x = prompt()` | `$x = fgets(STDIN);` |
| Constante | `DOLAR = 4258` | `DOLAR = 4258` | `const DOLAR = 4258` | `const DOLAR = 4258;` |
| Igual / distinto | `==` · `<>` | `==` · `!=` | `===` · `!==` | `===` · `!==` |
| Y / O / NO | `Y` · `O` · `NO` | `and` · `or` · `not` | `&&` · `\|\|` · `!` | `&&` · `\|\|` · `!` |
| Si / sino | `Si … Entonces … SiNo` | `if … elif … else` | `if … else if … else` | `if … elseif … else` |
| Varias opciones | `Segun x Hacer` | `match x:` | `switch (x)` | `switch ($x)` |
| Mientras | `Mientras c Hacer` | `while c:` | `while (c)` | `while ($c)` |
| Al menos una vez | `Repetir … Hasta Que c` | `while True: … break` | `do { } while (c)` | `do { } while ($c);` |
| N veces | `Para i<-0 Hasta n` | `for i in range(n)` | `for (let i=0; i<n; i++)` | `for ($i=0; $i<$n; $i++)` |
| Largo de texto | `Longitud(s)` | `len(s)` | `s.length` | `strlen($s)` |

## Notas

### 1. Fundamentos del pensamiento computacional

#### Clase 1 · Estructuras condicionales: cómo decide el software

- Un ascensor es lógica condicional pura: se detiene si va en tu misma dirección, si no, esperas.
- Condicionales, variables, constantes y bucles son las bases de cualquier lenguaje.
- La IA no reemplaza el pensamiento crítico ni la resolución de problemas; las empresas evalúan cada vez más **cómo razonas**, no qué herramienta conoces.

#### Clase 2 · Algoritmos y diagramas de flujo

- **Algoritmo**: secuencia ordenada y precisa de pasos para resolver un problema concreto (como una receta).
- **Diagrama de flujo**: representación visual del algoritmo.
  - Óvalo / círculo → inicio y fin.
  - Rectángulo → acción o paso.
- Tener los pasos no basta: hace falta una **estrategia** (quién cruza, quién regresa, cuánto tarda cada uno).

**Problema del puente** (hilo conductor del módulo): 4 personas, de noche, un puente que aguanta 2 a la vez y una sola linterna que siempre debe cruzar con alguien. Tiempos: 1, 2, 5 y 8 min. Límite: 15 min. Cada pareja avanza al ritmo del más lento.

#### Clase 3 · Variables y condicionales en algoritmos

- **Variable**: contenedor con nombre que guarda un único dato. `tiempo = 0` la declara e inicializa.
- **Acumulador**: el nuevo valor depende del anterior → `tiempo = tiempo + 8`.
- **Condicional** en diagrama de flujo: rombo con una pregunta de sí/no, p. ej. `¿tiempo <= 15?`.
- Objetivo: que el algoritmo **se verifique solo**, en vez de calcular de cabeza.
- Estrategia ingenua (el más rápido siempre regresa) = 17 min → no sirve. Clave: que los lentos crucen **juntos** y una sola vez.

#### Clase 4 · Automatiza tus algoritmos con PSeInt

- **Pseudocódigo**: algoritmo escrito en texto con palabras reservadas (`Escribir`, `Leer`, `Si … Entonces`), puente entre el diagrama y un lenguaje real.
- [PSeInt](https://pseint.sourceforge.net/) ejecuta pseudocódigo en español (Windows, Linux, Mac).
- Nombre del algoritmo sin espacios ni caracteres especiales. `//` para comentarios.
- Paralelogramo = entrada/salida (`Leer` / `Escribir`).

```
Algoritmo problema_puente
    tiempo = 0
    tiempo = tiempo + 8   // cruzan 1 y 8
    tiempo = tiempo + 1   // regresa 1
    // ...
    Escribir "El tiempo total fue: ", tiempo
    Si tiempo <= 15 Entonces
        Escribir "La estrategia funcionó :)"
    SiNo
        Escribir "La estrategia no funcionó :("
    FinSi
FinAlgoritmo
```

### 2. Estructuras de datos básicas

#### Clase 5 · Tipos de datos

| Tipo | Ejemplo | Para qué |
|---|---|---|
| Número | `27` | Operaciones aritméticas |
| Texto (string) | `"27"`, `"Ana"` | Entre comillas; aunque parezca número, **no** se puede operar |
| Booleano | `Verdadero` / `Falso`, `1` / `0` | Operaciones lógicas |

- Tipo mal asignado = errores: sumar número + texto, o `MAX`/`MIN` sobre fechas guardadas como texto.
- Solución: convertir al formato correcto.
- Existen más tipos según el lenguaje: fechas, correos, ubicaciones…

#### Clase 6 · Variables y constantes

- **Variable**: valor que cambia durante la ejecución (`monto_usuario`).
- **Constante**: no cambia durante la ejecución; por convención en MAYÚSCULAS (`DOLAR = 4258`).
- Ventaja: si el valor cambia se actualiza **en un solo lugar**. Repetir el número "a mano" en varios sitios lleva a inconsistencias (`4200` en un lado, `4201` en otro).
- Muchos datos relacionados → listas / arreglos.

```
DOLAR = 4258
monto_usuario = 0
Escribir "Ingrese el monto a convertir"
Leer monto_usuario
conversion = monto_usuario * DOLAR
```

#### Clase 7 · Listas y matrices

- **Lista / arreglo / array**: varios elementos relacionados bajo un mismo nombre. Los índices empiezan en **0**.
- **Matriz**: cada posición tiene varias dimensiones `[fila, columna]`.
- En PSeInt todos los elementos deben ser del **mismo tipo** (Python sí permite mezclar). Activar en la configuración de PSeInt que los índices empiecen en 0.

```
Dimension monedas[3]
monedas[0] = "dólar"
monedas[1] = "euro"
monedas[2] = "peso argentino"

Dimension valores[3]
valores[0] = 4258
valores[1] = 4300
valores[2] = 3.6

Dimension info[3, 2]
info[0, 0] = "dólar"
info[0, 1] = "Moneda de Estados Unidos"
```

> Dos listas paralelas (`monedas` y `valores`) se relacionan por el mismo índice.

#### Clase 8 · Selección de moneda por índice (conversor)

- El usuario elige un número (0 = dólar, 1 = euro, 2 = peso argentino) que se guarda en `moneda_seleccionada`.
- Ese número se usa **como índice** en ambas listas: `valores[moneda_seleccionada]`.
- Mejora propuesta: usar la segunda columna de la matriz para mostrar el país de la moneda.

```
Leer moneda_seleccionada
Escribir "Elegiste: ", info[moneda_seleccionada, 0]
Leer monto_usuario
Escribir monto_usuario * valores[moneda_seleccionada]
```

### 3. Operaciones, comparaciones y lógica

#### Clase 9 · Cashback y comisiones (aritmética)

Caso: 10 transferencias de $18.000 y 3 de $25.000. Cashback de $2.000 por transferencia, acreditado cada 5. Comisión del 4 % sobre lo que exceda $200.000 al mes.

| Cálculo | Fórmula | Resultado |
|---|---|---|
| Total transferido | `10 * 18000 + 3 * 25000` | 255.000 |
| Cashback total | `13 * 2000` | 26.000 |
| Cashback pendiente | `(13 % 5) * 2000` | 6.000 |
| Cashback acreditado | `26000 - 6000` | 20.000 |
| Comisión | `(255000 - 200000) * 0.04` | 2.200 |
| Balance | `26000 - 2200` | 23.800 |

- **Precedencia**: `*` y `/` antes que `+` y `-`; usa paréntesis cuando dudes.
- **Módulo (`%`)**: resto de la división; ideal para "cada N veces" → cuántas quedan sin completar el ciclo.

#### Clase 10 · Funciones de cadena

| Función (PSeInt) | Qué hace |
|---|---|
| `Concatenar(a, b)` / `a + b` | Une textos |
| `Mayusculas(s)` / `Minusculas(s)` | Cambia mayúsculas/minúsculas |
| `Subcadena(s, ini, fin)` | Extrae una parte (p. ej. la inicial para un ícono de perfil) |
| `Longitud(s)` | Cuenta caracteres |

```
nombre_mayus = Mayusculas(nombre)
icono = Subcadena(nombre_mayus, 0, 0)        // primera letra
tam = Longitud(nombre_mayus)
sin_anio = Subcadena(nombre_mayus, 0, tam - 5) // quita los 4 dígitos del final
```

#### Clase 11 · Operadores de comparación

`>`  `<`  `>=`  `<=`  `=` / `==`  `<>` / `!=` → el resultado siempre es **booleano**.

```
Leer usuario
Si Longitud(usuario) >= 8 Entonces
    Escribir "Todo ok"
SiNo
    Escribir "Nombre muy corto"
FinSi
```

#### Clase 12 · Operadores lógicos y tablas de verdad

| Operador | Verdadero cuando… |
|---|---|
| `Y` (AND) | **todas** las condiciones son verdaderas |
| `O` (OR) | **al menos una** es verdadera |
| `NO` (NOT) | invierte el valor |
| NAND | no todas son verdaderas (NO de AND) |
| NOR | todas son falsas (NO de OR) |

Tabla de verdad de AND:

| A | B | A Y B |
|---|---|---|
| F | F | F |
| F | V | F |
| V | F | F |
| V | V | V |

```
Si edad > 17 Y edad < 100 Entonces
    Escribir "Edad válida"
FinSi
```

> Para expresiones con muchas condiciones, armar la tabla de verdad antes de confiar en el resultado.

### 4. Control del flujo y modularidad

#### Clase 13 · Condicionales (cajero automático)

- **Simple / doble**: `Si … Entonces … SiNo` → validar la clave.
- **Anidada**: un `Si` dentro de otro → solo si la clave es correcta se ofrece cambiarla.
- **Múltiple**: `Segun … Hacer` (`switch` / `match`) → menú con varias opciones.

```
Segun opcion Hacer
    1: Escribir "Saldo: ", saldo
    2: // depositar
    3: // retirar
    De Otro Modo: Escribir "Hasta luego"
FinSegun
```

#### Clase 14 · Bucles

| Bucle | Evalúa la condición | Úsalo cuando… |
|---|---|---|
| `Mientras … Hacer` (while) | **antes** | puede que no deba ejecutarse ni una vez |
| `Repetir … Hasta Que` (do-while) | **después** | debe ejecutarse al menos una vez (p. ej. un menú) |
| `Para i <- 0 Hasta n` (for) | contador automático | sabes cuántas veces repetir / recorrer listas |

Errores típicos: condición mal escrita, variable de control que nunca cambia (bucle infinito), límites del `Para` desfasados.

#### Clase 15 · Modularización con funciones

- Dividir un problema grande en partes pequeñas e independientes → **claridad, reutilización y mantenimiento en un solo lugar**.
- Una función tiene nombre (sin espacios), parámetros y un valor de retorno. En PSeInt se declaran **antes** del `Algoritmo`.
- Llamarla desde el flujo principal y **no duplicar** su lógica afuera.

```
Funcion nuevo_saldo <- RetirarDinero(monto, saldo)
    Si monto <= saldo Entonces
        nuevo_saldo <- saldo - monto
        Escribir "Retiro exitoso. Saldo: ", nuevo_saldo
    SiNo
        nuevo_saldo <- saldo
        Escribir "Fondos insuficientes"
    FinSi
FinFuncion
```

### 5. Aplicaciones prácticas

#### Clase 16 · Calculadora de edad canina (Python)

Regla: 1er año = 15 años humanos, 2º año = +9, cada año siguiente = +5. Acepta la edad en años (`a`) o meses (`m`) y valida la entrada con `while`.

```python
print("Calculadora perruna")

while True:
    unidad = input("¿Edad en años (a) o meses (m)? ").strip().lower()
    if unidad in ("a", "m"):
        break
    print("Unidad incorrecta.")

while True:
    try:
        edad = float(input("Edad del perro: "))
        if edad >= 0:
            break
    except ValueError:
        pass
    print("Ingresa un número positivo.")

if unidad == "m":
    edad /= 12

if edad <= 1:
    humana = edad * 15
elif edad <= 2:
    humana = 15 + (edad - 1) * 9
else:
    humana = 24 + (edad - 2) * 5

print(f"Equivale a {humana:.1f} años humanos.")
```

#### Clase 17 · Palíndromos (JavaScript)

Limpiar (quitar espacios, minúsculas) → separar en letras → invertir → unir → comparar.

```js
const texto = prompt("Frase o palabra:");
const limpio = texto.replaceAll(" ", "").toLowerCase();
const invertido = limpio.split("").reverse().join("");
console.log(limpio === invertido ? "Es un palíndromo" : "No es un palíndromo");
```

Probar en [playcode.io](https://playcode.io/new).

#### Clase 18 · Adivina el número (PHP)

`rand(1, 100)` + bucle `do … while` hasta acertar, con pistas "mayor/menor" y contador de intentos.

```php
<?php
$secreto = rand(1, 100);
$intentos = 0;

do {
    echo "Tu número: ";
    $intento = (int) trim(fgets(STDIN));
    $intentos++;
    if ($intento > $secreto) echo "El secreto es menor\n";
    elseif ($intento < $secreto) echo "El secreto es mayor\n";
} while ($intento !== $secreto);

echo "¡Adivinaste en $intentos intentos!\n";
```

#### Clase 19 · Desafío: optimizar el recorrido de un ascensor

Edificio de 10 pisos, el ascensor parte del piso 1. Minimizar paradas y tiempo.

| Persona | Origen | Destino | Dirección |
|---|---|---|---|
| Yo | 2 | 10 | ↑ |
| Carla | 3 | 4 | ↑ |
| Juan | 8 | 7 | ↓ |
| Pedro | 5 | 1 | ↓ |

Pistas: agrupar por dirección, evitar viajes vacíos, ordenar paradas por cercanía. Primero el diagrama de flujo, luego el código en el lenguaje que quieras.

## Ejercicios

- [ ] **Puente**: encontrar una estrategia de ≤ 15 min y comprobarla en PSeInt.
  <details><summary>Spoiler</summary>

  1 y 2 cruzan (2) → vuelve 1 (3) → 5 y 8 cruzan (11) → vuelve 2 (13) → 1 y 2 cruzan (**15**).
  </details>
- [ ] **Conversor de monedas**: mostrar también el país de la moneda (columna 2 de la matriz) y validar que el índice exista.
- [ ] **Cadenas**: generar el ícono de perfil (inicial) y quitar el año de nacimiento del nombre de usuario.
- [ ] **Registro de usuario**: validar nombre ≥ 8 caracteres, 17 < edad ≤ 100, contraseña < 20 caracteres, confirmación igual, código de país ≠ 54; usar una bandera booleana `registro_valido`.
- [ ] **Cajero**: menú con `Repetir … Hasta Que opcion = 4` y funciones `RetirarDinero` y `DepositarDinero`.
- [ ] **Ascensor**: diagrama de flujo + código.
  <details><summary>Mi propuesta</summary>

  Subida: 2 (yo) → 3 (Carla) → 4 (baja Carla) → 10 (bajo yo). Bajada: 8 (Juan) → 7 (baja Juan) → 5 (Pedro) → 1 (baja Pedro). **8 paradas**, sin cambiar de dirección más de una vez.
  </details>

## Recursos

- [Curso de Pensamiento Lógico — Platzi](https://platzi.com/cursos/pensamiento-logico/)
- [PSeInt](https://pseint.sourceforge.net/) — intérprete de pseudocódigo
- [playcode.io](https://playcode.io/new) — editor de JavaScript en línea
- Siguiente en la ruta: [Skewed](https://github.com/CristianSifuentes/Skewed) (estadística y probabilidad)
