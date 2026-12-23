<div align="center">

# 🧠 MyCPU

**Una CPU de 4 bits construida desde cero en [SimulIDE](https://simulide.com), empezando por el transistor.**

![SimulIDE](https://img.shields.io/badge/SimulIDE-1.1.0-orange)
![Bits](https://img.shields.io/badge/datos-4_bits-blue)
![RAM](https://img.shields.io/badge/RAM-16_×_4-green)
![Instrucciones](https://img.shields.io/badge/instrucciones-14-purple)

<img src="docs/10-cpu.png" width="720" alt="La CPU completa mostrando 13 (d) en la salida">

</div>

## La idea

Cada archivo usa lo que se construyó en los anteriores:

```mermaid
flowchart LR
    T[1 · Transistores<br>y compuertas] --> L[2 · Latches]
    L --> F[3 · Flip flop] --> R[4 · Registro]
    T --> S[5 · Sumador] --> A[6 · ALU]
    L --> M[7 · RAM]
    F --> P[8 · Contador de<br>programa]
    F --> U[9 · Unidad de<br>control]
    R --> C((10 · CPU))
    A --> C
    M --> C
    P --> C
    U --> C
```

## Antes de probar

1. Abre un archivo en SimulIDE y enciende la simulación con el botón de encendido.
2. Los cuadros son interruptores: haz clic en el **botón gris** de al lado. Naranja = 1, claro = 0.
3. Los círculos son las salidas. Naranja = 1.
4. Los números van en binario. El bit 0 vale 1, el bit 1 vale 2, el bit 2 vale 4 y el bit 3 vale 8. Por ejemplo, 5 = bit 0 + bit 2.

En los archivos con varios circuitos, los nombres terminan en `_a`, `_b`, `_c`... Cada letra es un circuito aparte.

> [!TIP]
> "Pulso de `CLK`" quiere decir prenderlo y volverlo a apagar.
> Empieza cada prueba con los interruptores como vienen al abrir el archivo.

---

## Cómo probar cada archivo

### 1 · Compuertas lógicas

<img src="docs/1-compuertas.png" width="520" alt="Compuertas con transistores">

Cierra los interruptores y mira el LED:

| Compuerta | El LED se enciende cuando... |
|---|---|
| AND | los dos están cerrados |
| OR | al menos uno está cerrado |
| NOT | está abierto |
| NAND | no están los dos cerrados |
| NOR | los dos están abiertos |
| XOR | solo uno está cerrado |

### 2 · Latches: el primer bit de memoria

<img src="docs/2-latches.png" width="520" alt="Latch SR, latch D y latch con reloj">

> [!NOTE]
> Al encender, los dos latches de arriba **titilan**: sus compuertas arrancan iguales y ninguna gana.
> Se estabilizan con el primer cambio en `S`, `R` o `E`.

- **Latch SR:** prende y apaga `R`: la sonda queda en 1. Prende y apaga `S`: queda en 0. Recuerda el último que tocaste. (La sonda está en la salida negada, por eso `S` la pone en 0.)
- **Latch D:** con `E` prendido, la sonda copia a `D`. Apaga `E`, mueve `D` y verás que ya no cambia.
- **"Flip Flop D":** la sonda copia a `D`. En realidad es un latch con reloj; el flip flop de verdad está en el archivo 3.

### 3 · Flip flop

<img src="docs/3-flipflop.png" width="560" alt="Flip flop maestro-esclavo">

Guarda `D` solo en el instante en que `CLK` **sube**.

1. Prende `D_a`: `Q_a` sigue en 0.
2. Prende `CLK_a`: `Q_a` pasa a 1.
3. Apaga `D_a`: `Q_a` sigue en 1. ¡Lo recuerda!
4. Apaga y prende `CLK_a`: ahora sí pasa a 0.

**Latch vs flip flop:** prende `CLK_b` y después `D_b`. El latch cambia enseguida; el flip flop no.

### 4 · Registro de 4 bits

<img src="docs/4-registro.png" width="640" alt="Multiplexor y registro">

- **Multiplexor:** prende `A0_a` y `B1_a`. Se enciende `Y0_a`. Prende `S_a` y pasa a `Y1_a`: elegiste B en vez de A.
- **Registro:** guarda un 5.
  1. Prende `D0_b` y `D2_b`, y da un pulso de `CLK_b`. Se encienden `Q0_b` y `Q2_b`.
  2. Apaga `EN_b`, `D0_b` y `D2_b`, y da otro pulso. El 5 sigue ahí, porque `EN` = 0 no deja escribir.

### 5 · Sumador

<img src="docs/5-sumador.png" width="640" alt="Sumadores">

- **Medio sumador:** prende `A_a` y `CI_a`. 1 + 1 = 10 en binario: `S_a` apagado y `CO_a` encendido.
- **Sumador completo:** prende los tres. 1 + 1 + 1 = 11 en binario: se encienden los dos.
- **Sumador de 4 bits:** pon A = 5 (`A0_c`, `A2_c`) y B = 3 (`B0_c`, `B1_c`).
  - Se enciende solo `S3_c`: **5 + 3 = 8**.
  - Prende `SUB_c` y queda `S1_c`: **5 − 3 = 2**. `CO_c` encendido indica que no quedó negativo.

### 6 · ALU: la calculadora

<img src="docs/6-alu.png" width="560" alt="ALU sumando 3 + 4">

| `OP1` | `OP0` | Resultado |
|:-:|:-:|---|
| 0 | 0 | Y = B |
| 0 | 1 | Y = A + B |
| 1 | 0 | Y = A − B |
| 1 | 1 | Y = A and B |

1. Prende `A0`, `A1` (3), `B2` (4) y `OP0`. Se encienden `Y0`, `Y1` y `Y2`: **3 + 4 = 7**.
2. Apaga `OP0` y `B2`; prende `OP1`, `B0` y `B1`: **3 − 3 = 0**, y se enciende `Z`, que avisa que dio cero.

### 7 · RAM

<img src="docs/7-ram.png" width="720" alt="De la celda de 1 bit a la RAM de 16 palabras">

- **Celda:** prende `D_a`, prende y apaga `WE_a`, y apaga `D_a`. `Q_a` sigue en 1.
- **Decodificador:** prende `A1_b`. Se enciende solo `Y2_b`, porque la dirección es 2.
- **RAM 16×4:** guarda un 5 en la casilla 3.
  1. Dirección 3: prende `A0_e` y `A1_e`. Dato 5: prende `D0_e` y `D2_e`.
  2. Prende y apaga `WE_e`. Se ve el 5 en `Q0_e` y `Q2_e`.
  3. Apaga las direcciones y los datos: ves la casilla 0, vacía.
  4. Vuelve a prender `A0_e` y `A1_e`: el 5 sigue ahí.

### 8 · Contador de programa

<img src="docs/8-pc.png" width="560" alt="Contador de programa">

1. Da tres pulsos de `CLK`: cuenta 1, 2, 3.
2. Prende `D0`, `D3` (9) y `LOAD`, y prende `CLK`: **salta a 9**.
3. Apaga `CLR`: vuelve a 0.

### 9 · Unidad de control

<img src="docs/9-control.png" width="640" alt="Unidad de control">

Lee la operación (`I7`–`I4`) y decide quién escribe.

1. Al encender está `FETCH`: buscando la instrucción.
2. Da un pulso de `CLK`: pasa a ejecutar (`T`). Con todo en 0 se enciende `AWE`, "escribe en A".
3. Prende `I7` (1000, `STA`): se enciende `RAMWE`, "escribe en la RAM".
4. Prende también `I4` (1001, `OUT`): se enciende `OUTWE`, "escribe en la salida".

### 10 · La CPU

Enciéndela y mira **solo el display `SALIDA`**. Muestra la serie de Fibonacci, en la que cada número es la suma de los dos anteriores: `0 1 1 2 3 5 8 d` (`d` es 13 en hexadecimal). Luego vuelve a empezar.

| Display | Qué muestra |
|---|---|
| `PC` | La línea del programa que sigue |
| `OPERACION` y `OPERANDO` | La instrucción actual |
| `A` | El número con el que está trabajando |
| `SALIDA` | **El resultado** |

**Paso a paso:** apaga `AUTO`, prende y apaga `RESET`, y da pulsos de `PASO`. Cada instrucción son dos pulsos: uno la busca y otro la ejecuta.

---

## Haz tu propio programa

Con la simulación apagada, haz clic derecho en la ROM → **Mostrar Tabla de Memoria** y escribe los valores en hexadecimal.

**El más sencillo: 3 + 4**

| Casilla | Valor | Instrucción | Qué hace |
|:-:|:-:|---|---|
| 0 | `03` | LDI 3 | A = 3 |
| 1 | `14` | ADDI 4 | A = 3 + 4 |
| 2 | `90` | OUT | Muestra A |
| 3 | `F0` | HLT | Se detiene |

`SALIDA` queda en **7** y se enciende `HLT`.

<details>
<summary><b>Otro: 3 × 4, sumando 4 tres veces</b></summary>

`00 80 03 81 40 14 80 41 21 81 CC A4 40 90 F0`

`SALIDA` queda en `C`, que es 12.

</details>

### Instrucciones

La primera cifra es la operación y la segunda, `n`, es un número o una casilla de la RAM.

| Código | Nombre | Qué hace | Código | Nombre | Qué hace |
|:-:|---|---|:-:|---|---|
| `0n` | LDI | A = n | `4n` | LDA | A = RAM[n] |
| `1n` | ADDI | A = A + n | `5n` | ADD | A = A + RAM[n] |
| `2n` | SUBI | A = A − n | `6n` | SUB | A = A − RAM[n] |
| `3n` | ANDI | A = A and n | `7n` | AND | A = A and RAM[n] |
| `8n` | STA | RAM[n] = A | `90` | OUT | SALIDA = A |
| `An` | JMP | Salta a n | `Bn` | JC | Salta a n si C = 1 |
| `Cn` | JZ | Salta a n si Z = 1 | `F0` | HLT | Se detiene |

`Z` = 1 si el resultado dio 0. `C` = 1 si la suma se pasó de 15 o si la resta no quedó negativa.

---

## Carpetas

- **`data/`**: los bloques (flip flop, registro, ALU, RAM...) que usan los demás archivos. **No la borres**: sin ella no abren bien. Puedes abrir, por ejemplo, `data/ALU4/ALU4.sim1` para verla por dentro.
- **`docs/`**: las imágenes de este README.

Del archivo 3 en adelante se usan las compuertas de SimulIDE en vez de transistores, para que la simulación sea liviana. La ROM también es un componente de SimulIDE; el resto de la CPU sale de compuertas.
