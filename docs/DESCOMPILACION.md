# Descompilación: del ensamblador a C con verificación byte a byte

Este documento es el contrato de C del proyecto. Explica cómo está organizado el código fuente,
cómo se mueve una función del ensamblador original a C que compile exactamente al mismo código,
cómo se comprueba y cómo se mide el avance. Toda la cadena corre de forma nativa en Windows (ver
`docs/TOOLCHAIN.md`); el compilador y su elección están justificados en `docs/COMPILADOR.md`.

## Resumen del flujo

```text
python tools/build.py split            # genera asm/ y src/ (solo crea los .c que no existen)
python toolchain/m2c/m2c.py ...        # borrador en C de la función (opcional)
  (editar src/<archivo>.c)
python tools/build.py diff <función>   # compara la función compilada con su original
python tools/build.py build            # compila los .c, ensambla el resto y enlaza
python tools/build.py verify           # el ejecutable completo debe ser idéntico (OK)
python tools/build.py progreso         # actualiza docs/PROGRESO.md, build/progreso.json y la seccion del README
```

El criterio final es siempre `verify`: el ejecutable reconstruido debe tener el SHA-256 del
original. `diff` es la herramienta de trabajo diario porque compara una sola función y muestra
dónde difiere; no sustituye a `verify`.

## Organización del código

| Ruta | Contenido |
|---|---|
| `src/<subsistema>[_N].c` | Código del juego, un archivo por unidad de compilación propuesta (ver `docs/ARCHIVOS_ORIGEN.md`). Los archivos de un mismo subsistema se numeran. |
| `include/common.h` | Tipos de ancho fijo y `NULL`. Todo `.c` empieza con `#include "common.h"`. |
| `include/macro.h` | Macro `INCLUDE_ASM`. Lo incluye `common.h`. |
| `include/gte.h` | Comandos del GTE por mnemónico (ver «Comandos del GTE»). Se incluye en lugar de `psyq/INLINE_C.H`. |
| `include/globales.h` | Tipos de la memoria que comparten los subsistemas (`Objeto` de 0x1F4 bytes, `EstadoCamara`, `AcumuladorNodos`, `EntradaVisible`...) y la declaración única de cada variable `D_` y de cada rutina que usan dos o más archivos. |
| `include/arranque.h` | `EstadoPrincipal` (0x80010000..0x8001013F) con el bloque `Mando` y el banco de 256 registros de 8 bits. |
| `include/eventos.h` | Registro de acción del intérprete de eventos; incluye `arranque.h` y `globales.h`. |
| `include/objetos.h` | Pozos de objetos y de ayudantes (`NodoLista`, `Ayuda`, `EntradaId`, `EntradaPunto`), sus variables y los prototipos de la reserva, las listas y el dibujo de la escena. |
| `include/motor.h` | Tipos del movimiento y de la animación (`Movimiento`, `TrabajoMov`, `NodoSecuencia`, `ProyeccionSprite`) y los prototipos de las rutinas del motor. |
| `include/geometria.h` | Colisión y volúmenes: `ZonaColision`, `ResultadoBaldosa`, las áreas de consulta y las macros vectoriales. |
| `include/menus.h` | Dibujo de escena y polígonos: `ModeloDibujo`, `VistaDibujo`, `EstadoDibujo` y las primitivas. |
| `include/cargador.h` | Tabla de sectores, registros por archivo, contenedor cargado y contexto del descompresor. |
| `asm/boot.s`, `asm/libs.s` | Ensamblador que no se descompila en esta fase: arranque del SDK y librerías Sony. |
| `asm/nonmatchings/<archivo>/<función>.s` | Ensamblador original de cada función que sigue pendiente, con el `rodata` que usa si su archivo tiene subsegmento `.rodata`. Lo incluye `INCLUDE_ASM`. |
| `asm/matchings/<archivo>/<función>.s` | Ensamblador original de las funciones que ya están en C. Es el objetivo de `diff`. |
| `asm/data/` | Datos, cadenas, tablas de saltos y zona de ceros (`data`, `rodata`, `bss`), en trozos con el nombre del archivo que los posee. |
| `build/simbolos_entrada.txt` | Lo genera `split`; sale vacío mientras `config/symbols.txt` ya define la función de entrada (`func_80014A08`), y solo la declara si esa tabla no la tiene. |

`asm/`, `build/`, `expected/` y `toolchain/` están ignorados por git; se regeneran con `split` y
`build`. `src/` e `include/` sí se versionan.

El código del juego (`0x80014AC4..0x80045DA0`) está repartido en 25 archivos por subsistema. Cada
corte cae en el inicio de una función y figura en `docs/ARCHIVOS_ORIGEN.md`; el nombre del
subsistema es el del archivo sin el sufijo numérico y es la unidad de reparto de la traducción:

| Archivo | Desde | Hasta (exclusivo) | Funciones | Bytes |
|---|---|---|---:|---:|
| `src/tarjeta_de_memoria.c` | `0x80014AC4` | `0x80015EC0` | 10 | 5116 |
| `src/arranque_y_bucle_principal_2.c` | `0x80015EC0` | `0x80016C0C` | 10 | 3404 |
| `src/graficos_y_gte.c` | `0x80016C0C` | `0x80019364` | 9 | 10072 |
| `src/colision_y_terreno.c` | `0x80019364` | `0x8001C424` | 4 | 12480 |
| `src/movimiento_y_objetos_de_escena.c` | `0x8001C424` | `0x8001CC68` | 4 | 2116 |
| `src/movimiento_y_objetos_de_escena_2.c` | `0x8001CC68` | `0x8001E528` | 15 | 6336 |
| `src/movimiento_y_objetos_de_escena_3.c` | `0x8001E528` | `0x80020B90` | 8 | 9832 |
| `src/logica_de_niveles.c` | `0x80020B90` | `0x80025938` | 1 | 19880 |
| `src/logica_de_niveles_2.c` | `0x80025938` | `0x80026118` | 3 | 2016 |
| `src/manejadores_por_tabla.c` | `0x80026118` | `0x80026298` | 12 | 384 |
| `src/logica_de_niveles_3.c` | `0x80026298` | `0x8002F9F8` | 17 | 38752 |
| `src/interprete_de_eventos.c` | `0x8002F9F8` | `0x80032874` | 196 | 11900 |
| `src/camara_y_bucle_logico.c` | `0x80032874` | `0x80036164` | 11 | 14576 |
| `src/gestion_y_dibujo_de_objetos.c` | `0x80036164` | `0x80037048` | 15 | 3812 |
| `src/gestion_y_dibujo_de_objetos_2.c` | `0x80037048` | `0x800399C8` | 20 | 10604 |
| `src/gestion_y_dibujo_de_objetos_3.c` | `0x800399C8` | `0x80039BFC` | 1 | 564 |
| `src/gestion_y_dibujo_de_objetos_4.c` | `0x80039BFC` | `0x8003AA38` | 6 | 3644 |
| `src/menus_e_interfaz.c` | `0x8003AA38` | `0x8003DF84` | 27 | 13644 |
| `src/audio_xa_y_spu.c` | `0x8003DF84` | `0x8003FFA0` | 37 | 8220 |
| `src/entrada_de_mando.c` | `0x8003FFA0` | `0x80040A80` | 6 | 2784 |
| `src/graficos_y_gte_10.c` | `0x80040A80` | `0x80040EB4` | 6 | 1076 |
| `src/cargador_de_niveles_y_cd.c` | `0x80040EB4` | `0x800443CC` | 9 | 13592 |
| `src/graficos_y_gte_12.c` | `0x800443CC` | `0x80044664` | 4 | 664 |
| `src/cargador_de_niveles_y_cd_2.c` | `0x80044664` | `0x80044904` | 2 | 672 |
| `src/inicializacion_de_motor.c` | `0x80044904` | `0x80045DA0` | 16 | 5276 |

Las fronteras están en `config/splat.yaml` como subsegmentos de tipo `c`. El orden de las
funciones dentro de cada `.c` es el orden de direcciones: el enlazador coloca el código en el
orden en que el compilador lo emite, así que nunca se reordenan.

### Cortes de la propuesta que no se aplicaron

La propuesta tiene 36 filas (23 de confianza alta y 13 media). Se aplican todas las de confianza
alta salvo la primera, y de las medias las que dejan archivos de tamaño útil:

| Corte | Confianza | Razón |
|---|---|---|
| `arranque_y_bucle_principal` (`0x80014A08`) | alta | Son 188 bytes de código de arranque escrito a mano (`start`) y un bloque de cuatro palabras; no es traducible a C y se queda en `asm/boot.s`. |
| `graficos_y_gte_2` a `graficos_y_gte_9` (`0x80016ED0..0x80019180`) | media | Ocho rutinas de cálculo de matrices que no se llaman entre sí, cada una en su propio archivo de una función (304 a 4.588 bytes). Se funden con `graficos_y_gte` en un solo archivo de nueve funciones independientes, como sugiere la propia propuesta. |
| `logica_de_niveles_4` (`0x8002F968`) | media | Dejaba un archivo de 144 bytes con tres funciones; se funde con `logica_de_niveles_3`. |
| `graficos_y_gte_11` (`0x80040D98`) | media | Dejaba un archivo de 284 bytes; se funde con `graficos_y_gte_10`. |

Los demás cortes de confianza media (`movimiento_y_objetos_de_escena_2` y `_3`,
`logica_de_niveles_2`) se aplicaron: la compilación y `verify` no se rompen y los archivos miden
entre 2 y 10 KB. La numeración de `graficos_y_gte_10` y `graficos_y_gte_12` conserva la de la
propuesta para que los nombres coincidan con ella.

### Cómo se genera `src/`

`split` ejecuta el particionador. Si `src/<archivo>.c` no existe, lo crea con una línea
`INCLUDE_ASM` por función; si ya existe, **no lo toca** y solo escribe el ensamblador de las
funciones que siguen en `INCLUDE_ASM` (en `asm/nonmatchings/`) y el de las ya descompiladas (en
`asm/matchings/`). Por eso `split` es idempotente y se puede repetir sin perder trabajo.

Para mover una frontera entre dos archivos hay que cambiar el desplazamiento en `splat.yaml` y
trasladar a mano las líneas de las funciones afectadas de un `.c` al otro. Cuando la partición
cambia mucho (renombrar o repartir archivos), lo seguro es regenerar: mover `src/` aparte,
`clean`, `split` (crea los `.c` con una línea `INCLUDE_ASM` por función con las rutas nuevas),
reinsertar los bloques de C escritos en el lugar de su `INCLUDE_ASM` y repetir `split` para que
las funciones ya en C pasen a `asm/matchings/`. No se editan a mano las rutas de `INCLUDE_ASM`.

## Qué es del kit y qué es del juego

La reconstrucción, la comparación, el permutador y el medidor de progreso viven en el kit `psx-decomp-kit`;
lo propio del juego se declara en `psxdecomp.toml`. La tabla completa de paquetes y su procedencia está en
[Qué es del kit y qué es del juego](TOOLCHAIN.md#qué-es-del-kit-y-qué-es-del-juego) (`docs/TOOLCHAIN.md`).

## Datos y rodata por archivo

El script del enlazador que genera el particionador tiene el orden fijo texto, datos,
datos de solo lectura y ceros, y coloca las secciones de cada objeto C en la posición de su
subsegmento. Por eso un archivo posee sus datos declarando subsegmentos **con su mismo nombre**:

- **`data` (ensamblador de datos).** El tramo `0x8005DEA0..0x8005F000` contiene las tablas
  privadas de cada archivo (secuencias de teclas, tablas de punteros a rutinas, tablas de
  sectores). Está dividido en trozos `[desplazamiento, data, <archivo>]`; cada uno genera
  `asm/data/<archivo>.data.s` y se enlaza en su sitio. La tabla de punteros `0x8005E35C`, que
  lee el despachador de `camara_y_bucle_logico` y varios subsistemas más, tiene su propio trozo
  `tablas_compartidas`. Estas tablas son datos inicializados (`.data`), no rodata: el compilador
  las emite en `.data` y el enlazador las coloca en el grupo de datos. Para que un archivo C
  posea un tramo, se divide el trozo de ensamblador y se declara `[desplazamiento, .data, <archivo>]`
  (con punto) con el nombre del `c`; el trozo de ensamblador anterior **debe llamarse distinto**
  (`tarjeta_de_memoria_tablas`), porque el particionador resuelve los trozos por nombre y dos
  entradas con el mismo nombre se pisan. Primer tramo migrado: la cadena del archivo de partida de
  la tarjeta de memoria (`0x8005E04C`, 24 bytes), que vive en `src/tarjeta_de_memoria.c` como
  `char D_8005E04C[] = "bu00:BASLUS-00838 BBLIT";`. El símbolo interior `D_8005E051` (otras
  funciones leen la cadena desde su sexto byte) queda como símbolo absoluto del enlazador.
- **`.rodata` con punto (rodata migrado).** Para las tablas de salto de un `switch` y las
  cadenas del tramo `0x80067E34..0x800683B8`, un subsegmento `[desplazamiento, .rodata, <archivo>]`
  hace que el particionador *migre* cada símbolo de solo lectura al `.s` de la función que lo usa
  (sección `.rodata` dentro del propio `asm/nonmatchings/<archivo>/<función>.s`) y que el
  enlazador recoja `build/src/<archivo>.c.o(.rodata)` en la posición correcta. Sin el punto
  (`rodata`) el particionador genera un archivo ensamblador aparte y los símbolos se duplican.
  Archivos con rodata migrado: `camara_y_bucle_logico` (`0x80067E64`, tabla de `func_80035244`),
  `gestion_y_dibujo_de_objetos` (`0x80067E80`, tabla de `AplicarCuadro`) y `menus_e_interfaz`
  (`0x80067E9C`, tabla de `func_8003C1C8`), `audio_xa_y_spu` (`0x80067EF0`) y
  `cargador_de_niveles_y_cd` (`0x80067F18`) y `tarjeta_de_memoria` (`0x80067E34`, la cadena del título que
  copia `func_800151FC`, escrita como literal en el C). El resto del rodata sigue en trozos de
  ensamblador (`rodata`, `rodata_constante`, `rodata_resto`).
- **Símbolos de solo lectura sin función propia (`INCLUDE_RODATA`).** Un símbolo que ninguna
  función del archivo referencia directamente (la ruta `\LEVEL5\MERLIN.BZZ;1` y su puntero, las
  cadenas y punteros del cargador) no viaja dentro de un `.s` de función: el particionador lo escribe
  en `asm/nonmatchings/<archivo>/<símbolo>.s` y lo incluye en el `.c`, en orden de direcciones, con
  `INCLUDE_RODATA("asm/nonmatchings/<archivo>", <símbolo>);`. La macro (en `include/macro.h`) abre
  la sección `.rodata`, incluye el `.s` y vuelve a `.text`. Para pasar uno de estos símbolos a C se
  sustituye su línea `INCLUDE_RODATA` por la definición (`const char D_X[] = "...";`) respetando
  el orden y el relleno originales; `verify` delata cualquier desajuste.

Cada objeto C se comprueba al compilarlo: solo puede generar `.text` y las secciones que su
nombre declara en `splat.yaml` (`.rodata` o `.data` si hay subsegmento con punto). Cualquier otra
sección con contenido hace fallar la construcción con el archivo y la sección
(`inicializacion_de_motor.c.o: genera 4 bytes en la seccion inesperada '.data'`).

### Cómo mover una función con `switch`

1. El archivo debe tener el subsegmento `.rodata` con su nombre, en el desplazamiento donde está la
   tabla (ver arriba). Si no lo tiene, añadirlo en `splat.yaml` entre el trozo anterior y el siguiente
   (cada trozo termina donde empieza el siguiente) y regenerar `src/`.
2. Escribir la función con `switch` en C en su sitio. El compilador emite la tabla en `.rdata`
   (que el ensamblador llama `.rodata`) con una entrada por caso; el relleno de casos ausentes lo
   aporta la etiqueta del caso por omisión.
3. `diff <función>` muestra las filas `.rodata+0x..` (una por entrada de la tabla): si todas
   coinciden, la tabla y los destinos de los casos están en el mismo orden y distancia que el original.
4. `build` y `verify`. Una tabla distinta en tamaño desplaza todo lo que sigue y `verify` lo delata.

Resultado con `func_80035244` (siete casos): el C que escribió el desarrollador reproduce la tabla
completa (las siete entradas coinciden en `diff`) pero la función no llega a puntuación 0
(1.510 con `-G0`, 600 con `-G8` y la mejor variante del banco), así que queda como
`NON_MATCHING` (ver `docs/PROGRESO.md`). Las diferencias restantes están en el texto, no en la
sección de datos: la posición del almacén en `0x104($gp)`, las constantes `0x47` y `1`, que el
original carga una vez antes del bucle, y el orden de los incrementos de los punteros.


## Tipos y macros

`include/common.h` define `u8`, `u16`, `u32`, `s8`, `s16`, `s32`, `vu8`, `vu16`, `vu32` y `NULL`
para el R3000 (`char` 8 bits, `short` 16, `int` y `long` 32). El compilador es GCC 2.8.1, es decir
C89 estricto:

- Sin comentarios `//`.
- Sin declaraciones después de sentencias: todas las variables locales al inicio del bloque.
- Sin `stdint.h`, sin `bool`, sin inicializadores designados, sin arreglos de longitud variable.

`INCLUDE_ASM(carpeta, función)` inserta en `.text` el ensamblador original de una función. La
carpeta es una cadena literal relativa a la raíz del repositorio:

```c
INCLUDE_ASM("asm/nonmatchings/tarjeta_de_memoria", func_80014BA0);
```

La macro preprocesa a un `__asm__` de nivel superior que ensambla el `.s` con `.set noat` y
`.set noreorder` (el ensamblador original usa `$at` y rellena a mano los huecos de salto) y
después restaura los valores que espera el compilador. Las macros de etiquetas (`glabel`,
`endlabel`, `nonmatching`) se cargan una sola vez al incluir `common.h`; incluir el archivo de
macros dos veces es un error del ensamblador.

## Cómo mover una función de ensamblador a C

1. **Elegir** la función y localizar su archivo: `asm/nonmatchings/<archivo>/<función>.s` y la
   línea `INCLUDE_ASM` en `src/<archivo>.c`.
2. **Borrador** (opcional):
   `python toolchain/m2c/m2c.py --target mipsel-gcc-c asm/nonmatchings/<archivo>/<función>.s`.
   El resultado es un punto de partida, casi nunca el C original.
3. **Escribir** la función en `src/<archivo>.c` **en el lugar de su `INCLUDE_ASM`** (mismo orden
   que las direcciones). Mientras no coincida, envolverla así:

   ```c
   #ifdef NON_MATCHING
   /* Pendiente: puntuacion 120 con la configuracion versionada (g = 8 del archivo). Reparto de registros. */
   s32 func_80030D60(void* a0, Rango* a1)
   {
       /* mejor intento */
   }
   #else
   INCLUDE_ASM("asm/nonmatchings/interprete_de_eventos", func_80030D60);
   #endif
   ```

   La construcción normal no define `NON_MATCHING`, así que sigue usando el ensamblador y el
   ejecutable no cambia. `diff` sí lo define y compara el intento.

   **Posición exacta del comentario de pendientes.** Lo primero que hay debajo de cada
   `#ifdef NON_MATCHING` es un comentario (`/* ... */` o `//`) cuyo texto empieza por
   `Pendiente: puntuacion N`, con `N` la puntuación de `diff`, seguido del motivo técnico en una frase.
   Es el comentario que `progreso` copia a `docs/PROGRESO.md` como motivo del intento. Un comentario
   encima del `#ifdef`, después del código, o que empiece por otro texto no cuenta, y `progreso` termina
   con error (`N funcion(es) NON_MATCHING sin la linea 'Pendiente: puntuacion N'...`) con el archivo, la
   línea del `#ifdef` y la función de cada bloque afectado, sin escribir `docs/PROGRESO.md`.
4. **Comparar**: `python tools/build.py diff func_80030D60`. La puntuación 0 y el código de
   salida 0 indican que las instrucciones y los símbolos coinciden. Cualquier otra puntuación
   termina con código 1 y muestra las dos columnas (objetivo y compilado) con una marca en las
   filas distintas (`r` registro, `i` inmediato, `|` instrucción, `<` y `>` sobrante).
5. **Cerrar la función**: cuando `diff` da 0, quitar `#ifdef NON_MATCHING`, `#else`, el
   `INCLUDE_ASM` y `#endif`, dejando solo el C. Después de esto ya no existe
   `asm/nonmatchings/<archivo>/<función>.s`; `split` escribe el original en `asm/matchings/`.
6. **Verificar**: `python tools/build.py build` y `python tools/build.py verify` deben imprimir
   `OK`. Si no, la función cambió algo más (tamaño, relleno, símbolos) que `diff` no ve.
7. **Registrar**: `python tools/build.py progreso`.

### Reglas de escritura para que el particionador vea la función

El particionador decide qué funciones ya están en C leyendo el texto de `src/*.c` con una
expresión regular. Si no reconoce una definición, sigue declarando el símbolo como indefinido y el
enlazador falla con un símbolo duplicado. Por eso:

- El tipo de retorno es **una sola palabra**, con el `*` pegado al tipo: `Ranura* func_80036204(...)`,
  no `struct Ranura *func_80036204(...)`. Usar `typedef` para las estructuras.
- Una función auxiliar (`static`) que solo usa un intento `NON_MATCHING` va **fuera** del bloque
  condicional; dentro, `progreso` la tomaría por una función sin `INCLUDE_ASM`.
- `progreso` y `diff` rechazan con un mensaje claro lo que el particionador no reconocería.

## Declarar datos externos

Los datos del juego se nombran `D_80XXXXXX` y viven en el ensamblador de `asm/data/` o fuera de la
imagen (hardware y variables de RAM por debajo de `0x80014A00`). Mientras no se identifiquen, se
declaran en el propio `.c` con el tipo mínimo que haga coincidir el código:

```c
extern u8 D_8006AA70[];          /* tabla de bytes */
extern u32 D_80069698;           /* palabra */
```

- Un arreglo sin tamaño (`u8 D_X[]`) genera acceso por dirección base más índice, que es lo que
  suele tener el original; un escalar genera una carga directa.
- Dos variables contiguas que el original lee con un único `lui` (misma parte alta) deben
  declararse como miembros de una misma estructura o arreglo; como variables externas distintas
  GCC emite un `lui` por cada una (es la diferencia de `func_8002F990`).
- Un símbolo que usan dos o más archivos se declara una sola vez, en `include/globales.h` o en la
  cabecera de su subsistema, con el ancho y el signo que fija el ensamblador (`lb`, `lbu`, `lh`,
  `lhu`, `lw`): dos declaraciones con tipos distintos no las detecta el enlazador y cada una cambia
  el código del archivo que la ve. Si una rutina lee el dato con otro ancho, se deja un cast local
  con la instrucción que lo exige (`D_8006955E` es `vu8` y `func_80044854` lo lee como `u16`, porque
  el original usa `lhu`). Un campo de una estructura compartida que se lee con dos signos se resuelve
  con un cast local o con una unión con nombre (`GiroObjeto` en `Objeto`).
- Una estructura describe una sola vez cada región de memoria: `Objeto` es el objeto de escena
  completo (la reserva, la lógica, el volumen y el dibujo), `EstadoPrincipal` el estado de
  `0x80010000` y `EstadoCamara` el de `D_8006D928`. Las variables sueltas `D_8001xxxx` que
  conviven con `EstadoPrincipal` son los accesos con la forma simbólica (un `lui` por acceso) que el
  original usa en algunas rutinas; no se acceden por la estructura porque eso comparte el `lui`.
- Una rutina compartida se prototipa en la cabecera de su subsistema con los tipos de su
  definición. Un parámetro estrecho (`u8`, `s16`) hace que cada llamador recorte el argumento; si el
  original pasa el valor sin recortar y la rutina lo recorta dentro, el parámetro es `s32` y el
  recorte un cast (`func_8002F990`).
- No hay que definir el símbolo: el enlazador lo resuelve contra `asm/data/` o contra
  `build/undefined_syms_auto.txt`. Definir un dato en C solo es posible cuando también se migra su
  zona (ver trampas).
  Excepción: una variable pequeña direccionada por `$gp` se define (sin `extern`) en el archivo que la
  usa; ver «Datos pequeños y `$gp`».
- Cuando se identifique el propósito, se renombra en `config/symbols.txt` (única fuente de
  nombres) y se regenera con `split`.

## Opciones de compilación por archivo

`config/opciones_compilacion.toml` declara, por archivo `src/<nombre>.c`, opciones que `build`,
`diff` y `probar` aplican por igual (una sola función las lee, así que las tres órdenes compilan
cada archivo con exactamente las mismas banderas). Tiene tres tablas:

```toml
[archivos.interprete_de_eventos]   # umbral de datos pequeños (-G) de ese archivo, 0 a 64
g = 8

[enlace]                           # valor de $gp que fija el arranque del juego
gp = 0x80069320

[datos_pequenos]                   # variables que el código direcciona con desplazamiento($gp)
D_800694A8 = 0x800694A8
```

Los archivos que no figuran usan `-G0`. Hoy compilan con `g = 8` los ocho archivos cuyo original
usa datos pequeños o almacenes simbólicos: `camara_y_bucle_logico`, `arranque_y_bucle_principal_2`,
`tarjeta_de_memoria`, `entrada_de_mando`, `graficos_y_gte`, `graficos_y_gte_10`, `graficos_y_gte_12` e
`interprete_de_eventos`. La regla para añadir uno es empírica: una función que sale con puntuación
distinta de cero en `-G0` y 0 con `-G8` demuestra que el original usó datos pequeños.

Con un `-G` mayor que cero el compilador emite las variables externas pequeñas en forma
simbólica (`sh $2,D_80069662`, que el ensamblador expande con `lui $at`), como el original, en
lugar de `lui` más desplazamiento. Efecto medido en `func_80035244` (archivo
`camara_y_bucle_logico`): 1.510 con `-G0`, 1.025 con `-G8` y 600 con `-G8` y la mejor variante del
banco. La coincidencia exacta requiere además las constantes cargadas antes del bucle y el almacén
fuera del hueco de retardo; el motivo queda en `docs/PROGRESO.md`.

## Datos pequeños y `$gp`

El arranque del juego fija `$gp` en `0x80069320` (`lui gp,0x8007 ; addiu gp,gp,-0x6CE0`). Con datos
pequeños (`-G8`) el código accede a las variables de unos pocos bytes con `desplazamiento($gp)` en
lugar de `lui` más desplazamiento. El soporte tiene cuatro piezas que se apoyan entre sí.

### Orden de emisión de GCC y la macro `INCLUDE_ASM`

Con `-G0` `CC1PSX.EXE` emite las funciones C en el mismo orden en que aparecen en el fuente, entre los
bloques `__asm__` de las funciones aún en ensamblador. Con `-G` mayor que cero emite primero todas las
directivas `.globl` y deja **todos los cuerpos de funciones C al final**, después de cada `__asm__` de
nivel superior: en un archivo mixto las funciones C acaban fuera de su posición y el ejecutable ya no
coincide. La solución es la que documenta `maspsx` para este caso: `INCLUDE_ASM` (`include/macro.h`)
envuelve el `__asm__` en una función ficticia `__maspsx_include_asm_hack_<NOMBRE>` cuyas líneas llevan la
marca `# maspsx-keep`; `maspsx` comenta todo lo demás del envoltorio y deja el ensamblador en su sitio,
de modo que el orden del fuente vuelve a ser el de salida con cualquier `-G`. Se comprobó con
`interprete_de_eventos` (`g = 8`), que mezcla funciones en C, intentos `NON_MATCHING` e `INCLUDE_ASM` y
reproduce el ejecutable con `verify` en OK.

Ejemplo sintético, compilado de verdad con el compilador del proyecto: dos funciones C con un
`INCLUDE_ASM` entre ellas.

```c
s32 func_primera_c(s32 x) { return x + D_80069338; }
INCLUDE_ASM("asm_ejemplo", func_en_asm);
s32 func_segunda_c(s32 x) { return x * 2; }
```

Orden en que `CC1PSX.EXE` emite las etiquetas, con la macro anterior (un `__asm__` suelto, sin función
de relleno) y con la actual, y orden final de las funciones en `.text` del objeto:

| Macro | `-G` | Salida de `cc1` (abreviada) | Orden en `.text` |
|---|---|---|---|
| sin relleno | 0 | `.globl primera`, `primera:`, `[asm func_en_asm]`, `.globl segunda`, `segunda:` | primera, en_asm, segunda (correcto) |
| sin relleno | 8 | `.globl primera`, `[asm func_en_asm]`, `.globl segunda`, `primera:`, `segunda:` | en_asm, primera, segunda (**roto**) |
| con relleno | 0 | `.globl primera`, `primera:`, `.globl hack_en_asm`, `hack_en_asm:`, `[asm func_en_asm]`, `.globl segunda`, `segunda:` | primera, en_asm, segunda (correcto) |
| con relleno | 8 | `.globl primera`, `.globl hack_en_asm`, `.globl segunda`, `primera:`, `hack_en_asm:`, `[asm func_en_asm]`, `segunda:` | primera, en_asm, segunda (correcto) |

Con `-G8` y sin relleno todos los `.globl` salen primero y el `__asm__` de nivel superior cae antes
de cualquier cuerpo de función C: el ensamblador original queda al principio del archivo. Con el
relleno, el `__asm__` pasa a ser el cuerpo de una función más y sigue el orden de las demás. Para repetir la
medición basta compilar un archivo como el del ejemplo con `-G0` y con `-G8` y comparar el orden de las
etiquetas y de los cuerpos en la salida de `cc1`; la tabla resume ese resultado.

### Declarar una variable pequeña

`maspsx` solo reescribe a `$gp` los símbolos que el **propio archivo define** (en `.sbss`, `.sdata` o
como común); un símbolo `extern` queda como `lui`. Por eso:

1. Se declara la variable en el archivo que la usa como **definición tentativa, sin `extern`**:
   `u8 D_800694A8;`. Con `--use-comm-section` (que `build` pasa a `maspsx`) queda como símbolo común y
   la reubicación `GPREL16` apunta al símbolo mismo.
2. Se añade `D_800694A8 = 0x800694A8` a `[datos_pequenos]`. `build` escribe `build/gp.ld` con
   `_gp = 0x80069320;` y una asignación por símbolo, y lo pasa al enlazador después del script
   principal: la asignación sustituye al símbolo común y el desplazamiento resultante es el exacto del
   original (`lw v0,0x188(gp)`). Son símbolos absolutos: no mueven ningún byte.
3. Se define en cada archivo que lo accede por `$gp`; los que lo acceden por `lui` lo ven `extern`, con la
   declaración única de `include/globales.h`. `D_800694A8` se define en `cargador_de_niveles_y_cd`,
   `graficos_y_gte_10` y `graficos_y_gte_12`, y `D_800694A4` y `D_80069488` en los dos primeros, porque
   las funciones de cada archivo los direccionan por `$gp` y ya coinciden: el enlazador funde las
   definiciones comunes en un solo símbolo, y declararlos `extern` en cabecera empeora cuatro funciones.
   `D_800693B8` (`s16`, `sh`/`lhu` con `0x98($gp)`) se define en `logica_de_niveles`,
   `logica_de_niveles_3` y `movimiento_y_objetos_de_escena_2`, y `D_800693C0` (`s32`, `lw`/`sw` con
   `0xA0($gp)`) en `logica_de_niveles` y `logica_de_niveles_3`, por el mismo motivo. Esa es la lista completa de datos pequeños definidos
   en más de un archivo; los demás (`D_800693F0`, `D_800693F6`, `D_800693F8`, `D_80069402`, `D_80069416`,
   `D_8006947C`, `D_80069480`, `D_80069490` y `D_8006949C`) se definen en un solo archivo.

Datos pequeños de `tarjeta_de_memoria` (`g = 8`), todos definidos solo en ese archivo y usados por
`func_80015E94`, que los direcciona por `$gp` (el original usa `sb zero,0x3c($gp)`,
`addiu a1,gp,0x40` y `addiu a2,gp,0x48`; `0x80069320` más cada desplazamiento da la dirección):

| Símbolo | Dirección | Tipo | Evidencia en `func_80015E94` |
|---|---|---|---|
| `D_8006935C` | `0x8006935C` | `u8` | `sb zero,0x3c($gp)`: bandera de operación pendiente, a cero antes de `MemCardSync` |
| `D_80069360` | `0x80069360` | `s32` | `addiu a1,gp,0x40`: segundo argumento de `MemCardSync`, pasado por dirección |
| `D_80069368` | `0x80069368` | `s32` | `addiu a2,gp,0x48`: tercer argumento de `MemCardSync`, pasado por dirección |

Cuando `config/symbols.txt` declare esos datos pequeños se retirarán de `[datos_pequenos]` (hoy figuran
allí porque el ejecutable original no los nombra).

### Detectar un acceso por `$gp`

En el ensamblador de la función (`asm/nonmatchings/<archivo>/<función>.s`) se busca
`desplazamiento($gp)`: la dirección de la variable es `0x80069320` más el desplazamiento con signo
(`0x188($gp)` es `0x800694A8`). El mnemónico da el tamaño (`lb`/`sb` un byte, `lh`/`sh` dos, `lw`/`sw`
cuatro). En el juego hay 63 desplazamientos distintos. Si el original accede así a una variable, ese
archivo se compiló con datos pequeños y se declara con `g = 8`. La variable de registro
`register u8* base_gp __asm__("$28");` (`include/globales.h`) sigue siendo válida para acceder por
desplazamiento a una zona sin nombre, pero en algunos casos reserva el marco antes de cargar la bandera
y el orden de las instrucciones ya no es el del original: una variable definida en el archivo es
preferible.

### Cuando `maspsx` no reescribe el símbolo

- **Variable externa que debía ser pequeña**: el código sale con `lui` más desplazamiento. Se define en el
  archivo (pasos 1 y 2) en lugar de declararla `extern`.
- **`addiu rX,$gp,desplazamiento` (dirección de una variable pequeña)**: ASPSX 2.79 no lo emite; con la 2.80 fijada (`gp_allow_la` en `maspsx`) sí. Hace falta
  ASPSX 2.80 o posterior (`gp_allow_la` en `maspsx`). Las tres funciones de `tarjeta_de_memoria` que lo
  necesitan (`func_80014AC4`, `func_80015E94` y `SondearTarjeta`) coinciden con la 2.80.

### Comparación por bytes (`diff` y `probar`)

`asm-differ` compara instrucción por instrucción con los símbolos como los escribe el objeto, de modo que
un C que accede a `0x800694A8` por `$gp` y el original pueden diferir solo en la **forma** (inmediato
numérico frente a símbolo) aunque tras enlazar produzcan los mismos bytes. Cuando la puntuación no es 0,
`diff` y `probar` enlazan el candidato y el original por separado en la dirección de la función
(`config/symbols.txt`), resolviendo los símbolos contra `build/SLUS_008.elf` de la última construcción
correcta, y comparan los bytes. Si coinciden, la función **puntúa 0**, igual que una que coincide instrucción
por instrucción: la forma de una referencia (símbolo o número) no es una diferencia. `diff` termina con código 0 y
deja el número de referencias en forma numérica y la puntuación que dio `asm-differ` como nota aparte, antes
del veredicto:

```text
nota: 14 referencias en forma numerica (asm-differ puntua 70)
func_800400C0 (src/entrada_de_mando.c): puntuacion 0 (coincide en bytes)
```

Una función con coincidencia exacta imprime solo `func_8003E034 (src/audio_xa_y_spu.c): puntuacion 0`. La nota es
información para quien quiera escribir esas referencias en forma simbólica; no cambia el estado de la función. Una
función «cerrada» (definida en C en la construcción normal) cuenta igual en `progreso` y en `docs/PROGRESO.md` haya
coincidido de una forma o de otra: esos documentos no distinguen entre las dos. `probar` marca la variante con
`(bytes iguales)` y la ordena como coincidente. Sin `build/SLUS_008.elf` o sin la dirección en la
tabla de símbolos no se hace la comparación por bytes y vale la puntuación de `asm-differ`.

## Banco de variantes (`probar`)

`python tools/build.py probar <función> <carpeta>` (módulo `psxdecomp.diff.variantes`) compila cada `.c` de la carpeta como una
variante completa de la función (con su `#include "common.h"`, tipos y `extern`), con las
mismas opciones que el archivo donde vive la función, la compara con `asm-differ` contra el
ensamblador original y muestra una tabla ordenada de menor a mayor puntuación:

```text
variante  puntuacion
i.c       690
d.c       1025
rota.c    error: CC1PSX.EXE: termino con codigo 33
```

Una variante que no compila aparece con su error y no detiene a las demás.
El código de salida es 0 solo si la mejor tiene puntuación 0. Límites: 200 variantes por carpeta, 256
KiB cada una, nombres simples (`[A-Za-z0-9_.-]`). Todo el trabajo queda en `build/diff/`; no escribe
en `src/`. Se usa antes de `diff`: se prueban muchas formulaciones, se copia la mejor a `src/` bajo
`NON_MATCHING` y se sigue con `diff`.

Una variante que no define la función pedida (define otra, o está vacía o solo la declara) también es una fila de
error: tras compilarla se consulta la tabla de símbolos del objeto y, si `.text` no trae la función con tamaño
mayor que cero, la fila dice `error: la variante no define <función>`. Esa fila no lleva puntuación, no se envía a
`asm-differ` (que puntuaría el hueco contra el original con un número alto pero válido) y queda al final de la
tabla, igual que una que no compila:

```text
variante  puntuacion
ok.c      70 (bytes iguales)
otra.c    error: la variante no define func_800400C0
```

## Permutador (`permutar`)

`python tools/build.py permutar <funcion>` (uso y limites en `docs/RUNBOOK.md`) busca de forma automatica la
reformulacion de C que cierra una funcion `NON_MATCHING`. Es una busqueda local: parte del C vigente, aplica de
una a tres mutaciones a una variante elegida al azar, mide cada resultado con el compilador real y conserva el
que no empeora. Antes de sortear recorre el vecindario completo del C original (todas las variantes de una sola
mutacion, unas 700 distintas en una funcion de 6 KB): una mejora que esta a una mutacion se halla siempre, no
por azar. Las mutaciones son transformaciones del arbol del C (`psxdecomp.permutador.c` lo lee y lo vuelve a
escribir; `psxdecomp.permutador.analisis` calcula tipos y efectos; `psxdecomp.permutador.mutaciones` las aplica; `psxdecomp.permutador.busqueda` dirige la escalada y `psxdecomp.permutador.evaluacion` mide cada variante) y todas conservan
el significado de la funcion bajo la hipotesis de aliasing del RUNBOOK:

| Mutacion | Que cambia | Por que puede mover el reparto de registros |
|---|---|---|
| Orden de declaraciones | Mueve una variable local a otro lugar de la serie inicial (nunca antes de una variable que su inicializador usa). | El numero de cada variable desempata la asignacion de registros y fija la reserva de pila. |
| Orden de sentencias | Intercambia dos sentencias de expresion consecutivas que no se leen ni se escriben entre si; las llamadas, las macros de funcion y el flujo de control son barreras. | Cambia la vida de los valores y la planificacion de los huecos de salto. |
| Introducir un temporal | Copia una subexpresion pura de tipo conocido a una local declarada antes y asignada justo antes de su sentencia (una aparicion o todas las iguales de la sentencia) y que puede subir la asignacion por encima de sentencias
independientes; nunca desde un operando que solo se evalua a veces (`&&`, `\|\|`, `?:`). | Alarga la vida de un valor y le fija un registro. |
| Eliminar un temporal | Sustituye por su expresion un temporal de un solo uso, asignado justo antes. | Es la operacion inversa; deshace los temporales que el original no tenia. |
| Ancho de un temporal | Cambia una local entera entre `s32`, `u32`, `s16` y `u16` si todo valor que recibe cabe en ambos tipos y el cambio no altera el tipo de las expresiones donde se lee (o esas lecturas no dependen del signo). | Cambia las extensiones (`sll`/`sra`) y la instruccion de carga. |
| Copiar un parametro | Copia un parametro de solo lectura a una local al inicio y usa la copia. | Libera el registro de argumento. |
| Operandos conmutados | Intercambia los operandos puros de `+ * & \| ^ == !=` o invierte una comparacion y sus operandos. | Cambia cual operando se carga primero. |
| Indice o puntero | `p[i]` por `*(p + i)` y a la inversa; `p->c` por `(*p).c` y a la inversa. | Cambia la variable de induccion y el modo de direccionamiento. |
| Condicion invertida | Niega la condicion de un `if` con `else` (invirtiendo la comparacion, por De Morgan o con `!`) e intercambia las ramas. | Cambia cual rama queda como salto y cual como caida. |
| `for` y `while` | `for` por `while` con su inicio antes y su paso al final, y `while` por `for` (a veces con su ultima sentencia como paso); nunca si el cuerpo tiene un `continue` propio. | Cambia la posicion de la inicializacion y del paso. |
| Asignacion compuesta | `x = x op e` por `x op= e` y a la inversa, para `+ - \| & ^ << >>` (y `x = e op x` en los conmutativos); solo con destino y operando puros, de modo que `x` se evalua una vez en las dos formas. | La forma compuesta carga `x` una sola vez y conserva el resultado en su registro; la otra deja una copia `move` entre registros. |
| Local de campo | Lee un campo o un elemento (`orden->tipo`) en una local nueva del tipo exacto, asignada en una sentencia anterior del mismo bloque (hasta 8 antes); solo cruza sentencias, con todo lo que contienen, sin escrituras que alcancen esa memoria (ruta de campo solapada, `*p`, `p[i]`, variables de su direccion), llamadas, saltos ni etiquetas. | La lectura pasa a ser la primera carga del tramo y el valor ocupa un registro propio durante todo el. |
| Releer en la condicion | Sustituye por su fuente una local asignada una vez desde una expresion pura que lee memoria y usada en la condicion de un bucle; la local y su declaracion desaparecen. Exige que nada entre la asignacion y la ultima lectura (cuerpos de bucle incluidos) escriba esa memoria. | La carga de la guarda y la de la condicion se funden y desaparece la copia `move` de la cuenta. |
| Unificar locales | Funde dos locales del mismo tipo con vidas disjuntas (todas las sentencias del cuerpo que usan la primera terminan antes de la primera que usa la segunda, y esa sentencia asigna la segunda antes de leerla); sin `goto`, sin direccion tomada. | Una variable menos cambia la numeracion de pseudoregistros y el reparto de los registros salvados. |
| Partir local | Reparte una local usada en dos o mas ramas de un `if`/`else if`/`switch` (sin usos fuera de ellas y asignada al empezar cada rama) en una local por rama. | Cada rama vive en su tramo y el compilador la reparte aparte. |
| Propagar la copia de un campo | Elimina una local `f` asignada una vez desde `x op c` (`x` es un campo o elemento puro) cuyo primer uso es `x = f;` y cuyos demas usos son comparaciones o un almacen final `x = f op2 c2;`: la copia pasa a `x op= c;` y el almacen a `x op2= c2;`. Exige que entre la copia y el ultimo uso nada escriba `x` (ruta solapada, miembro de la misma union, `*p`, `p[i]`) ni llame a funciones, que `f` y `x` sean enteros del mismo ancho (y del mismo signo si son de menos de 32 bits; con distinto signo de 32 bits se excluyen `>>` y las comparaciones de orden) y que `f` no se lea de otra forma. | La copia explicita crea un `move` que el compilador mantiene en otro registro mientras vive `f`; la asignacion compuesta reutiliza el valor cargado. |
| Introducir la copia de un campo | Inversa: dos asignaciones compuestas al mismo campo, en el mismo bloque y sin escrituras ni llamadas entre ellas, pasan a `f = x op c; x = f;` y `x = f op2 c2;` con `f` del tipo exacto del campo. Peso menor que la directa. | Permite al barrido deshacer la propagacion y explorar la forma con la copia. |

Hipotesis de aliasing de las mutaciones (`psxdecomp.permutador.analisis`). Un acceso a memoria se identifica por la ruta de
sus campos (`orden->tipo` es `tipo`, `o->u78.b` es `u78.b`) y dos accesos con rutas distintas no se solapan.
Se tratan como dependientes: las rutas iguales; las que son prefijo una de otra (`u78` y `u78.b`: la estructura
o la union entera frente a un miembro); `*p`; y los indices sin campo (`p[i]`), que no dicen a que objeto
apuntan y pueden caer sobre cualquier campo, de modo que ninguna sentencia con un acceso a memoria se mueve por
encima de un `p[i] = x` ni al reves. Los campos de una misma `union`, con nombre (`Objeto.u78`, `GiroObjeto`) o
anonima, son el mismo almacenamiento aunque se llamen distinto: `construir_tabla` los agrupa (`TablaTipos.uniones`,
`grupos_anonimos`, `alias_de_campos`) y las rutas se escriben con el representante del grupo, de modo que una
escritura a `o->u78.corto` alcanza una lectura de `o->u78.entero`. Un nombre de campo que aparece en dos uniones
funde ambos grupos (mas conflictos, nunca menos). Limite: los campos de una estructura anonima dentro de una
union no se funden con el resto de la union.

Las mutaciones que no se aplican, y por que:

- **Ensamblador en linea, `volatile`, `register`, barreras y particion de sentencias de ensamblador.** Son los
  recursos que «Ensamblador en linea admitido» no admite como estado final: no existen en el original y solo
  mueven el reparto del compilador. Ninguna mutacion los escribe y, ademas, `variante_permitida` descarta antes
  de compilar cualquier variante que tenga mas apariciones de `__asm__`, `asm(`, `volatile`, `register` o
  `GLOBAL_ASM` que el C de partida (los comentarios y las cadenas no cuentan).
- **Mover o partir las macros de funcion (`GEO_*`, `gte_*`) y las llamadas.** Cada una es una sentencia opaca:
  ninguna sentencia se mueve a traves de ella y sus argumentos no se reescriben, para no cambiar el orden de
  efectos ni el ensamblador que emiten.
- **Cambios que alteran el valor o el tipo de una expresion** (mascaras, sumas de cero, moldes, relleno de la
  pila, calificadores de tipo, duplicar asignaciones). Producirian un C que ya no hace lo mismo o que el original
  no escribio: el permutador solo propone reformulaciones equivalentes.
- **`goto` y desenrollado de bucles.** No se generan: introducir saltos o repetir cuerpos cambia la estructura
  que se quiere reproducir, y desenrollar a mano un bucle que el original conserva no es una reformulacion.

La busqueda guarda el mejor resultado en `build/permutar/<funcion>/` y nunca modifica `src/`.

## Invalidación de la salida

Una construcción elimina antes de empezar el ejecutable (`build/SLUS_008.38`), el binario plano,
el ELF y el mapa de la anterior. Si la construcción falla a mitad (por ejemplo por una sección no
declarada) no queda ningún ejecutable y `verify` imprime `FAIL el ejecutable reconstruido no
existe` con código 1. Antes de este cambio sobrevivía el ejecutable anterior y `verify` lo aprobaba
aunque ya no correspondiera al código. `split` y `clean` también lo eliminan.

## Comandos del GTE

Las macros de comando de `psyq/INLINE_C.H` (`gte_rtv0`, `gte_rtpt`...) emiten `nop; nop; .word
0x....`, donde la palabra es una ficha que el programa DMPSX del SDK sustituye por la
instrucción real. Aquí el flujo es `cc1`, `maspsx` y `as`, sin DMPSX, y la ficha llega sin sustituir
al objeto (`0x0000013f` en lugar de `0x4a486012`). Se evaluó integrar `DMPSX.EXE`: espera un
objeto de ASPSX (`DMPSX object-file [-b][-o output-file]`) y rechaza el objeto ELF de GNU `as`
(`DMPSX: Illegal input file format`), así que no es aplicable sin cambiar todo el ensamblado.

Decisión: `include/gte.h` redefine los 64 comandos que tienen equivalente como
`__asm__ volatile ("nop; nop; <mnemónico>")`, con el mnemónico de `asm/include/gte_macros.inc`
(que `macro.h` carga), y produce la misma palabra que el ejecutable. Se incluye **en lugar de**
`psyq/INLINE_C.H` (lo incluye él mismo, con `TYPES.H` y `LIBGTE.H`). `gte_rt` no tiene mnemónico y
su uso es un error de compilación a propósito. Las macros de carga y lectura de registros
(`gte_ldv0`, `gte_stlvnl`, `gte_SetRotMatrix`...) son ensamblador directo y se usan tal cual:
`func_8001CE64` coincide con puntuación 0.

## Ensamblador en línea admitido

Como estado final solo se admite ensamblador en línea que reproduce instrucciones que el original ejecuta y que
el compilador no puede generar desde C, cada uno con comentario técnico en el código:

- Instrucciones GTE sueltas sin macro de `INLINE_C.H` y las macros de `include/gte.h`.
- Macros vectoriales de `include/geometria.h` y `include/motor.h`: emiten exactamente las instrucciones de rutinas
  manuscritas del juego (temporales `$8..$12` fijos) en una sola sentencia, y su lista de registros destruidos
  contiene solo los que el cuerpo escribe. `GEO_RELLENAR_1000` (`include/geometria.h`) son dos sentencias: el
  original carga la constante `0x1000` detrás del `move $t0` de la dirección, en un registro que elige el compilador
  (`$t7` en `func_80026FEC`, `0x8002ADFC`; `$t4` en `LogicaZonaEventos`, `0x8002BF74`); en una sola sentencia la
  carga sale delante y `func_80026FEC` da 700. Hay dos excepciones acotadas, `MOTOR_UNOS_W` y `GEO_DISTANCIA_APROX_A`.
  Primera: `MOTOR_UNOS_W` (`include/motor.h`) escribe `$8..$12` y omite `$12` de su lista. Evidencia: en el original (`AvanzarAnimacionSprite`) el temporal del cociente de las
  cinco multiplicaciones es `$t4` (`mflo $t4` en `0x8001E930`, `0x8001E950`, `0x8001E970`, `0x8001E9BC` y
  `0x8001E9E4`) y la rutina manuscrita de `0x8001ECE8..0x8001ED00` también escribe `$t4`; con `$12` declarado el
  compilador elige `$t5` y la función da 50, sin declararlo da 0. Condición de uso: quien la invoque no puede tener
  un valor vivo en `$t4` a través de la macro (el compilador no lo protege), y el resultado debe ser idéntico byte a
  byte al original.
  Segunda: `GEO_DISTANCIA_APROX_A` (`include/geometria.h`) escribe `$7` (`addu $7,$10,$0`, `addu $7,$2,$0` y
  `srl $7,$7,2`) y lo omite de su lista. Evidencia: en `func_800353B0`, que contiene la rutina
  (`0x80035698..0x8003571C`), el original usa `$a3` como registro de recarga de las macros de la GTE (primera
  aparición en `0x80035454`), y el compilador solo lo elige si ninguna lista de la función nombra `$7`; con `$7`
  declarado elige `$t7` y la función da 235, sin declararlo coincide. Condición de uso: quien la invoque no puede
  tener ningún valor vivo en `$a3` a través de la macro (el compilador no lo protege); antes de usarla en otra
  función se comprueba en el ensamblador generado, y el resultado debe ser idéntico byte a byte al original. En sus
  usos actuales (`func_800353B0` y `func_80026FEC`) no hay ninguno.
  Estas son las únicas dos omisiones admitidas: la lista de destruidos de cualquier otra macro o sentencia debe
  estar completa.
- Instrucciones `mtc2`, `mfc2` y `rtpt` sueltas de `func_8003BDD0` (`src/menus_e_interfaz.c`), con macros propias
  porque el original no lleva los `nop` de las de `include/gte.h`. Excepción acotada: `GTE_LEER_Z` (tres usos, los
  `mfc2` de `$17` a `$19`) declara su destino como operando de entrada aunque la instrucción lo escribe. Evidencia:
  el original da `$t4..$t6` a las tres profundidades, detrás de los cuatro valores que viven en todo el bucle
  (`$t0..$t3`); como salida la función da 340, como entrada y salida 135 y como entrada 0. Condición de uso: el
  destino se escribe con `mfc2` antes de cualquier lectura en la misma vuelta y ningún valor anterior se aprovecha
  (el compilador no sabe que cambia), y el resultado debe ser idéntico byte a byte al original. No se admite en
  ninguna otra función sin medirlo así.
- `register u8* base_gp __asm__("$28")` en `include/globales.h`: acceso por desplazamiento a los datos pequeños
  de `$gp`, vigente mientras `-G8` por archivo no lo sustituya del todo.
- Cambio de pila de `func_80016218` (`src/arranque_y_bucle_principal_2.c`, líneas 204 y 226): al entrar guarda `$sp`
  en el scratchpad (`0x1F8003FC`) y pasa a usarlo como pila; al salir lo restaura. El original ejecuta esas
  instrucciones sobre `$sp` y C no tiene forma de expresar una escritura en el registro de pila, así que no hay
  alternativa sin ensamblador.

**Lectura con molde `volatile` respaldada por una relectura del original.** No es ensamblador, pero es la única
forma de `volatile` admitida en una lectura: `x = *(volatile T*)&dato` escribe la lectura de un dato que el
compilador, sin el molde, reutilizaría del registro y eliminaría. Se admite solo si se cumplen las cuatro
condiciones a la vez: (1) el original almacena el dato con `sw` y lo vuelve a cargar con `lw` de la misma dirección
por la misma base (o por el mismo símbolo con su `lui`), sin ningún almacén a ese dato ni llamada entre ambas
instrucciones, en lugar de reutilizar el registro; (2) el molde tiene el mismo tipo, ancho y signo que el dato, de
modo que el valor leído es el mismo; (3) un comentario junto a la sentencia, o la cabecera de la función, cita las
direcciones del almacén y de la relectura; (4) la cifra sin el molde está medida y es peor que con él. Hay dos usos,
y ninguno más se admite sin cumplir las cuatro condiciones. Cada uso lleva su fila en esta tabla y, junto a su
sentencia, un comentario que cita exactamente las dos direcciones de su fila:

| Función | Archivo | Dirección del `sw` | Dirección del `lw` | Cifra sin el molde | Cifra con el molde |
|---|---|---|---|---:|---:|
| `ActualizarCamaraSeguimiento` | `src/camara_y_bucle_logico.c` | `0x80033408` | `0x80033410` | 920 | 490 |
| `func_80020B90` | `src/logica_de_niveles.c` | `0x800223FC` | `0x8002240C` | 960 | 815 |

- `ActualizarCamaraSeguimiento`: la relectura de `D_800695B8` (`zp = *(u16* volatile*)&D_800695B8;`). Sin el molde, 920;
  con él, la función coincide, y la columna «Cifra con el molde» recoge la puntuación bruta de asm-differ (490).
- `func_80020B90`: la relectura de `desp.x` de la suma con `D_80069D40[0]` (`*(volatile s32*)&sc->desp.x`), dentro de la
  envoltura de la tabla de referencias sin código; el `sw 0x20` de `desp.z` se interpone entre el almacén y la relectura de
  `desp.x`, sin almacenar en el propio dato. Sin el molde, 960; con él, la función coincide. El valor de la columna
  «Cifra con el molde» de esta fila es la puntuación bruta de asm-differ (815), que cuenta las referencias escritas en
  forma numérica; los bytes son iguales y la herramienta informa 0.

**Calificador `volatile` en la declaración de un dato compartido con una rutina asíncrona.** Cuando un global cambia
fuera del flujo de quien lo consulta, `volatile` es su declaración correcta en C, no una barrera: sin él el
compilador puede suponer que entre dos accesos de una función nadie más escribe el dato. Va en la definición y en
su `extern` de `include/` (nunca por molde ni para una sola función) y se admite solo si se cumplen las cuatro
condiciones a la vez: (1) lo escribe una rutina que se ejecuta como retrollamada de interrupción o de la
biblioteca del sistema, mientras otra función lo lee; se citan la rutina y la instrucción que escribe; (2) el
original lo relee sin que medie una llamada, y se citan las direcciones; (3) todas las funciones en C que usan el
dato coinciden byte a byte con el calificador; (4) la cifra sin él está medida en la función que lo necesita. No se
admite sobre un dato que ninguna rutina asíncrona escribe. Hay un uso:

| Dato | Declaración | Escritura asíncrona | Relectura sin llamada | Cifra sin el calificador | Con el calificador |
|---|---|---|---|---:|---|
| `D_80069480` | `include/globales.h` y su definición en `src/cargador_de_niveles_y_cd.c` | `CallbackSectorListo`, `sw` en `0x80041104` | `func_80044854`, desde `0x8004485C` | 540 (`CargarContenedor`) | coincide |

- `D_80069480`: `CallbackSectorListo`, registrada con `CdReadyCallback`, lo incrementa (`lw` en `0x800410F8` y `sw`
  en `0x80041104`). `func_80044854`, rutina manuscrita que se conserva en ensamblador, lo sondea en un bucle sin
  llamadas desde `0x8004485C` (`lw` en `0x80044864`). Las dos funciones en C que lo usan, `CallbackSectorListo` y
  `CargarContenedor`, coinciden con el calificador. Sin él `CargarContenedor` da 540: `move s1,zero` pasa de
  `0x80041818` al hueco de retardo de la llamada en `0x80041808`, que el original deja con `nop`. En `diff` la
  función coincidente da 420, la puntuación bruta de asm-differ (instrucciones iguales con distinto texto de
  operando).

Barreras vacías, sentencias partidas fuera de las cuatro condiciones de
[Operación escrita en dos sentencias con causa en la expansión](#operación-escrita-en-dos-sentencias-con-causa-en-la-expansión), `register __asm__("$N")` locales, `"+r"`, `volatile` fuera de la lectura
respaldada y de la declaración descritas arriba y registros destruidos de más no se admiten: la función queda `NON_MATCHING` o en `INCLUDE_ASM` con su comentario. Las únicas
referencias sin código admitidas son las de [Referencias sin código](#referencias-sin-código).

## Asignación sin lectura en una rama de un `switch`

Una asignación cuyo valor no se lee es en general un almacén muerto y no se admite. Hay una excepción acotada: la
asignación a un puntero de recorrido sin lectura posterior en una rama de un `switch` cuyas demás ramas la tienen
y la leen. Es la misma sentencia de una escritura uniforme del original, y en la rama que no lee su efecto se ve en
el ensamblador. Se admite solo si se cumplen las cuatro condiciones a la vez:

1. La misma sentencia (`aux = campos_mem;` tras la copia del búfer) aparece en todas las ramas hermanas del mismo
   `switch`, y en ellas se lee.
2. En la rama sin lectura, el original emite la instrucción correspondiente o su efecto en el reparto y en el
   orden es visible en el ensamblador; se cita lo que se ve, con su dirección.
3. No existe una escritura equivalente sin ella: se mide la misma sentencia colocada donde su valor sí se lee
   (asignar antes de la llamada y pasarle el puntero) y da la misma cifra que quitarla.
4. La cifra sin ella está medida y es peor que con ella.

Junto a la sentencia va un comentario de una línea con la razón técnica y la oración «La forma del fuente original
que producia este reparto se desconoce.» No se admite ninguna otra asignación sin lectura. Hay un uso:

| Función | Archivo | Sentencia y rama | Efecto en el original | Cifra sin ella | Con ella |
|---|---|---|---|---:|---|
| `CargarContenedor` | `src/cargador_de_niveles_y_cd.c` | `aux = campos_mem;` en `case 0x19` de las entidades | `move a1,s4` en `0x80043B98` | 620 | coincide |

- `CargarContenedor`: la etiqueta `0x19` copia cuatro bytes y avanza el cursor sin leerlos; las demás ramas de su
  `switch` que copian asignan `aux` y lo leen. La sentencia no deja instrucción propia (`0x80043B94` a `0x80043BA8`
  son los tres argumentos, la llamada, el salto y el avance del cursor); su efecto está en el segundo argumento de
  la llamada, que el original pasa desde un registro (`move a1,s4` en `0x80043B98`) y que sin la sentencia sale como
  `addiu a1,sp,0x128`, la única línea que cambia en `diff` (620). Asignar antes de la llamada y pasarle `aux` también
  da 620. Con la sentencia la función coincide (`diff` informa la puntuación bruta 420).

## Operación escrita en dos sentencias con causa en la expansión

Partir una operación en dos sentencias sobre la misma variable (`x = A; x = x + B;`, `a <<= 8; a >>= 8;`,
`a = a << 8; *p = a >> 8;`) no se admite en general: es una forma de mover el reparto sin razón conocida. Hay una
excepción acotada, que tiene causa en el compilador. Con `-O2`, la expansión a RTL de GCC 2.8.1 solo escribe en el
pseudo de una variable el resultado de la operación de nivel superior de una sentencia; cada valor intermedio nace
en un pseudo propio. Ese pseudo solo acaba en el registro de la variable si la asignación local los une, y eso
exige que los dos sean locales de un mismo bloque. La variable no lo es cuando vive en varios bloques, ni cuando en
la escritura de una sentencia muere más de una vez dentro de su bloque: en los dos casos sale de la asignación local
(`-dl`: «dies in 2 places» y sin registro local), la reparte la asignación global, ninguna pasada posterior une los
dos pseudos y el intermedio toma otro registro. Lo segundo es lo que pasa al recortar una variable de un solo bloque
con `a = (a << 8) >> 8;`: la variable muere en el `sll`, que la lee y escribe en el pseudo intermedio, vuelve a
nacer en el `sra` y muere otra vez en su último uso; en dos sentencias el `sll` y el `sra` reescriben su propio
pseudo, que muere una sola vez y sigue siendo local. Cuando el original tiene el intermedio en el registro de la
variable, la escritura admitida que lo reproduce es una asignación propia a la variable por cada instrucción que
opera sobre ese registro. Se admite solo si se cumplen las cuatro condiciones a la vez:

1. En el ensamblador original el valor intermedio de la operación está en el mismo registro que la variable de
   destino, y esa variable vive en varios bloques o, además de la operación, el original la usa por ese mismo
   registro (se cita la instrucción); las instrucciones se citan con su dirección.
2. El volcado de la expansión (`-dr`) de la escritura en una sentencia muestra que el intermedio nace en un pseudo
   distinto del de la variable y el ensamblador generado los deja en registros distintos; con las dos sentencias el
   intermedio es el pseudo de la variable. Se citan los pseudos.
3. La escritura sin la partición está medida y no coincide, y con las dos sentencias la función mejora; se dan las
   dos cifras. Cuando la operación usa el intermedio más de una vez no hay una sentencia única sin cambiar otra
   cosa: se miden las DOS escrituras, la subexpresión repetida en una sola sentencia y una local propia para el
   intermedio con la composición sobre la variable de destino; se dan ambas cifras y ninguna coincide.
4. Las dos sentencias son contiguas, operan sobre una variable real de la función con nombre descriptivo, no añaden
   valores ni almacenes a memoria que el original no tenga, y la semántica es idéntica a la de la sentencia única.
   Las dos sentencias son la que asigna el intermedio y la que lo consume; asignaciones en ramas anteriores a una
   reunión no cuentan como la primera.

Junto a cada uso va un comentario de una línea que empieza por «Operacion en dos sentencias:» y cita la instrucción
del original; la cabecera de la función da las instrucciones, los pseudos y las cifras. No se admite una operación
partida cuyo efecto solo se conoce por la cifra, ni para mover el reparto de registros de otras variables, ni sobre
una variable que reúne valores que el original guarda en registros distintos. Hay tres funciones con usos:

| Función | Archivo | Variable y sentencias | Instrucciones del original | Cifra en una sentencia | Con las dos |
|---|---|---|---|---:|---|
| `func_8003AE08` | `src/menus_e_interfaz.c` | (1) `paquete <<= 8; paquete >>= 8;` (2) `paquete = siguiente << 8; paquete >>= 8;` | (1) `sll v1,v1,8` en `0x8003AE9C` y `sra v1,v1,8` en `0x8003AEA0` (2) `sll v1,a0,8` en `0x8003AF1C` y `sra v1,v1,8` en `0x8003AF28` | (1) 10 (2) 485 | coincide |
| `func_8003AF8C` | `src/menus_e_interfaz.c` | (1) `color = 0x80 - ...; color = color + (...);` (2) `palabra = *(u32*)trabajo; palabra \|= 0x09000000;` (3) `primitivo = primitivo << 8; primitivo = primitivo >> 8;` | (1) `subu a3,v1,v0` en `0x8003AFF4` y `addu a3,a3,v0` en `0x8003B008` (2) `lw a2,0(a0)` en `0x8003B1EC` y `or a2,a2,v0` en `0x8003B1F4` (3) `sll a1,a1,8` en `0x8003B218` y `sra a1,a1,8` en `0x8003B21C` | (1) 330 / 30 (2) 475 (3) 315 | coincide |
| `func_80045150` | `src/inicializacion_de_motor.c` | (1) `color = 0x80 - ...; color = color + (...);` (2) `direccion <<= 8; direccion >>= 8;` | (1) `subu a2,v1,v0` en `0x800451F4` y `addu a2,a2,a0` en `0x80045210` (2) `sll v0,v0,8` en `0x80045260` y `sra v0,v0,8` en `0x80045264` | (1) 740 / 210 (2) 340 | coincide |

Cada cifra de la columna «en una sentencia» es la de la función con solo esa operación reescrita y las demás como
están. Donde el intermedio se usa más de una vez hay dos cifras: subexpresión repetida / local propia.

La prueba `tests/test_business_operacion_en_dos_sentencias.py` cruza esta tabla con `src/` en los dos sentidos:
cada comentario «Operacion en dos sentencias:» está dentro del cuerpo de una función con fila y en el archivo de la
fila; las columnas de instrucciones y de cifras llevan la numeración de «Variable y sentencias», y en la de
instrucciones cada dirección va tras el número de su operación y no se repite en otra; cada operación numerada tiene
exactamente un comentario, que abre y cierra en la misma línea y cita solo direcciones de esa operación; una fila que
dice «coincide» no puede ser de una función `NON_MATCHING`; y el número de funciones que anuncia el párrafo anterior a
la tabla es el de sus filas. Las cifras no se comprueban.

- `func_8003AE08`: `paquete` es la dirección del primer paquete, su enlace de 24 bits y el enlace del segundo, todos
  en `$v1` en el original (`lw v1` en `0x8003AE5C`); con el enlace del segundo en una variable propia, escrito
  también en dos sentencias, la cifra es 160. (1) Con las dos sentencias los dos desplazamientos escriben el
  pseudo 83 de la variable; en una, el `sll` escribe el pseudo 106 y salen `sll v0,v1,8` y `sra v1,v0,8`. (2) En una sentencia el `sll` escribe el pseudo 125, local de su bloque, y
  salen `sll v0,a1,8` y `sra a0,v0,8`. Con las dos operaciones así escritas la función solo necesita la
  envoltura del almacén del cursor (tabla de [Referencias sin código](#referencias-sin-código)).
- `func_8003AF8C`: (1) el brillo se calcula en `$a3`, el registro del color, que la otra rama carga con una
  constante (`lui a3` en `0x8003B00C`) y que se almacena al final (`0x8003B214`); en una sentencia la resta nace en
  el pseudo 103 y toma `$v1`, con las dos escribe el 83 del color; con la intensidad en una local propia la cifra
  es 30. (2) La entrada de la ranura se carga en `$a2`, el registro de la palabra, que se almacena tras la unión de
  las ramas de la bandera (`0x8003B210`); en una sentencia la carga nace en el pseudo 186, con las dos en el 88.
  (3) El recorte se hace sobre `$a1`, el puntero al primitivo; en una sentencia el `sll` escribe el pseudo 191 y
  salen `sll v0,a2,8` y `sra a2,v0,8`, con las dos escribe el 84. La lista elegida en cada rama y la ranura no son
  una operación partida: son dos valores que el original lleva en `$a0` (`lw a0,4(v1)` en `0x8003B170`, `addu
  a0,a0,v0` en `0x8003B1E8`, usado hasta `0x8003B220`) y comparten la variable `trabajo`; con la ranura en una
  variable propia la cifra es 600 y con la lista y la ranura juntas en una variable propia, 295. Con las tres
  operaciones y la variable compartida la función coincide sin ninguna envoltura.
- `func_80045150`: (1) la intensidad se calcula en `$a2`, el registro del color, que la otra rama carga con una
  constante (`lui a2` en `0x80045214`) y que se almacena tras la unión (`0x80045250`); en una sentencia la resta nace
  en el pseudo 112, con las dos en el 90 del color; con la intensidad en una local propia la cifra es 210. (2) La
  dirección de la primitiva está en `$v0`, por el que se
  almacenan el color y el enlace y del que se copia el puntero a los miembros (`addu v1,v0,zero` en `0x80045258`);
  en una sentencia el `sll` escribe el pseudo 131 y salen `sll v0,v1,8` y `sra a1,v0,8`, con las dos los dos
  desplazamientos escriben el 91 y la copia queda delante del `sll`, que reescribe el pseudo que ella lee.

## Referencias sin código

**Qué es.** Una referencia sin código es una construcción de la función que no emite ninguna instrucción pero que
el analizador de flujo cuenta como uso de una variable, de modo que el asignador global (que ordena los pseudos
por referencias ponderadas entre longitud de vida, `floor_log2(R) * R / L`) los reparte como el original, o de modo que el optimizador de bucles tome la misma decisión
de izado que el original; o, en la local de reserva de pila, que el marco de la función mida lo que mide el del original. Hay seis formas:

| Forma | Qué es | Mecanismo |
|---|---|---|
| envoltura | Una `do { ... } while (0)` alrededor de sentencias reales de la función | La condición constante la elimina el optimizador de saltos y el ensamblador es idéntico al que saldría sin ella, pero las notas de bucle que deja el parser actúan sobre el reparto o sobre la planificación. De prioridad: el analizador de flujo cuenta las referencias de su cuerpo con un nivel más de profundidad y, con ese peso extra, dos pseudos que se disputaban un registro salvado se reparten como en el original. De planificación: la nota de inicio de bucle limita el bloque que el planificador de instrucciones reordena y las instrucciones conservan el orden del original |
| decremento-incremento | El par `x--; x++;` (o `x++; x--;`) sobre una variable que ya existe en la función | El combinador anula el par y no queda instrucción, pero cada sentencia suma una referencia de lectura y otra de escritura a la variable (cuatro por par, ponderadas por la profundidad del bucle donde esté) |
| condición vacía | `if (x) {}` o `if (p->campo) {}` sobre una variable o un campo real | El optimizador de saltos elimina la condición sin rama antes del análisis de flujo; medido sobre un campo cargado de memoria (`w->cur`), la lectura desaparece con ella y los usos ponderados no cambian (solo se desplaza la numeración de los pseudos): puede servir para mover un empate por número de pseudo, no para sumar referencias |
| local sin uso | Una local con inicializador que ninguna sentencia lee | La asignación no deja instrucción y el efecto sobre el asignador solo existe si el volcado lo muestra para esa función. Medido en `func_8003B354` (`src/menus_e_interfaz.c`, 270 a 0): una asignación muerta de la base de la tabla en una local da el mismo 0 que su uso real, y quitarla da 915, de modo que la forma actúa en este binario; la función conserva el uso real (la local se lee) y no queda ninguna referencia de esta forma en `src/` |
| sentencia duplicada en ambas ramas | La misma sentencia escrita en dos o más caminos que terminan en una misma cola (las ramas de un `if`/`else` o varios saltos a una etiqueta común), con una variable propia por camino si hace falta | Cada variable por rama es un pseudo local de su bloque y el asignador local lo reparte antes que los pseudos globales, como en el original, que tiene ese valor como local de cada rama. Las colas de los caminos quedan idénticas y el salto cruzado (cross-jumping) del compilador las vuelve a fusionar en una sola, así que la sentencia replicada no deja instrucciones propias |
| local de reserva de pila | Un arreglo de `s32` sin inicializador, declarado en la función y que ninguna sentencia lee ni escribe | El compilador no emite ninguna instrucción para ella, pero le reserva su tamaño en el marco: el `addiu sp` baja otro tanto y los desplazamientos de pila de las locales declaradas después y de los registros salvados suben ese tamaño, como en el original, que declaraba una local que el compilador eliminó. No cambia el reparto de registros: solo el tamaño y la disposición del marco |

**Cuándo se admite.** Solo si se cumplen las tres condiciones a la vez, para las cinco primeras formas (la local de
reserva de pila tiene las suyas, más abajo, y no lleva la oración fija):

1. El volcado de `cc1` muestra la decisión del compilador que la referencia cambia (la prioridad de dos pseudos del
   asignador, el umbral de izado del optimizador de bucles o el orden de dos instrucciones en el planificador) y la
   referencia la cambia de forma predecible. En el
   caso del asignador, el volcado da las cifras de la disputa (usos ponderados, longitud de vida y prioridad de cada
   pseudo, antes y después de la referencia) y la referencia añadida la resuelve con `floor_log2(R) * R / L`. En la
   asignación local (`-dl`) la vida que entra en la fórmula es la distancia entre el nacimiento y la muerte del pseudo
   contada en instrucciones del bloque, que se lee del listado del volcado; en la global (`-dg`) es la que el volcado
   imprime. En el
   caso del optimizador de bucles, el volcado de bucles (`-dL`, `.loop`) da el pseudo que se iza (con su vida y su ahorro) y el
   número de instrucciones del bucle con el que se iza (`moved to`) o no (`not desirable`): la referencia cambia ese
   número y con él la decisión (`func_8001E1A4`: dos pares `x--; x++` llevan el bucle de 172 a 176 instrucciones, y
   con 174 se iza la dirección y con 175 o más no). Además se comprueba en el volcado que la referencia no genera
   ninguna instrucción. En el caso del planificador de instrucciones, la nota de inicio de bucle que deja la envoltura
   limita el bloque que el planificador reordena. Se admite cuando los volcados de planificación (`-dS` antes del
   reparto de registros, `-dR` después) muestran, sin la envoltura, la instrucción concreta que el planificador mueve
   por encima de otra (se citan las dos instrucciones, con su pseudo o registro y su dependencia) y, con ella, el orden
   del original. El volcado comprueba además que la envoltura no genera ninguna instrucción y que el reparto de
   registros (`.greg`) no cambia por ella, o se dice qué cambia. Una envoltura cuyo efecto solo se conoce por la
   cifra, sin esas dos instrucciones identificadas en el volcado, no se admite. En la sentencia duplicada en ambas ramas el volcado puede ser el de planificación posterior
   al reparto (`-dR`): muestra la sentencia replicada en el bloque de cada camino y, con una sola copia tras la unión,
   el planificador moviendo otra instrucción por encima de ella.
2. El comentario de cabecera de la función dice que la referencia (o la envoltura) no genera código, da la causa
   medida y termina el párrafo con la oración fija «La forma del fuente original que producia este reparto se
   desconoce.» La causa medida es, según el mecanismo, los pseudos con sus usos ponderados, longitud de vida,
   prioridad y registro que toma cada uno en el original; el pseudo que se iza con su vida, su ahorro y el
   número de instrucciones del bucle en cada caso; o, en el planificador, las dos instrucciones y su orden con y sin
   la envoltura. Lo que no esté medido se marca como inferencia.
3. La referencia va sobre una variable real de la función, sin valores nuevos ni almacenes, y la semántica no
   cambia: en una envoltura el cuerpo es código real de la función, sin `break` ni `continue` que cambien de
   destino y sin sentencias añadidas solo para que haya algo dentro.

**Sentencia duplicada en ambas ramas.** Se admite con dos o más caminos que acaban en la misma cola (las ramas de un `if`/`else` o varios saltos a una etiqueta común) cuando el original tiene un valor como local de cada camino y las
colas de los caminos son idénticas, de modo que el volcado muestra el valor como pseudo local de cada bloque y el
ensamblador original una sola cola compartida. Además de las tres condiciones: (a) la sentencia replicada es código
real de la función, escrito tal cual en cada camino, con una variable propia por camino solo si el reparto la exige y sin
valores ni almacenes nuevos; (b) cada sentencia replicada lleva en su línea anterior el comentario de una línea
`/* Sentencia replicada: es la misma que la de las otras ramas. */`, que es el que localiza la prueba; (c) la
cabecera dice qué colas fusiona el original, qué pseudos cambian de bloque o de orden por la variable de cada rama y
qué registro toma cada uno. Si tras duplicar las colas el compilador no las fusiona (el ensamblador gana
instrucciones), la forma no se aplica.

**Frontera de la sentencia duplicada.** La forma regulada es la sentencia de texto idéntico repetida en caminos que
se reúnen, de modo que una sola copia escrita tras la reunión sería equivalente y la repetición existe solo para
guiar al compilador. Las salidas propias de cada camino (`return`, `continue` o `break` con su propia condición)
son flujo de control corriente de C89 y no se cuentan: varios caminos que acaban en `if (cmp) { continue; }
return 1;` no se reúnen en ningún punto donde una sola copia no exija un resultado intermedio o un `goto`, y
aunque dos de ellos terminen en la misma comparación, el compilador los comparte por salto cruzado igual que el
original. Esas funciones no llevan marca ni fila; la cabecera explica qué distingue a cada camino.

**Local de reserva de pila.** Se admite un arreglo de `s32` que completa el marco de la función cuando el original
tiene un marco mayor que el que genera el C sin él. Se cumplen las cinco condiciones a la vez:

1. El marco del original es mayor que el que genera el C sin la local, y la diferencia es exactamente el tamaño de la
   reserva. Se cita el `addiu sp` del original con su dirección y su tamaño, el del C sin la local y los bytes de la
   reserva (`func_80038884`: `addiu sp, sp, -0x50` en `0x80038884`; sin la local sale `-0x48`; reserva de 8 bytes).
2. La cifra medida con `diff` sin la local es distinta de 0 y con ella es 0 o menor. Se cita (`func_80038884`: 154 sin
   la local y 0 con ella). Si la cifra sin la local también es 0, la local sobra y se quita. En una función
   pendiente (`NON_MATCHING`, cifra distinta de 0) la condición se lee como «con la local la cifra es menor que sin
   ella»: la cabecera cita las dos cifras y la fila lleva el estado «NON_MATCHING» con la cifra vigente.
3. La reserva es un arreglo de `s32` del tamaño justo (`s32 reserva[N];`, el nombre empieza por `reserva`), sin
   inicializador, declarado en la posición que deja los demás desplazamientos de pila como en el original, y ninguna
   sentencia de la función la nombra: ni la lee ni la escribe ni toma su dirección.
4. La declaración lleva encima, en su propia línea, el comentario fijo
   `/* Reserva de pila: local sin uso que completa el marco del original. */`, que es el que localiza la prueba. La
   cabecera de la función dice el marco del original con su `addiu sp`, el marco sin la local y la cifra sin la
   local, con la forma «Reserva de pila: el original reserva 0xNNN (`addiu sp` en 0xDDDDDDDD) y sin la local el marco
   es 0xMMM; la cifra medida sin la local es X y con ella Y.» La frase de los marcos va con esa redacción exacta
   (`el original reserva 0xNNN (`addiu sp` en 0xDDDDDDDD) y sin la local el marco es 0xMMM`, con la dirección de ocho
   dígitos) y la prueba exige que NNN menos MMM sea igual a 4 por el número de elementos del arreglo `reserva` (la
   suma de todos los arreglos de la función si hay varios; «sin la local» es entonces sin todas). La frase de las
   dos cifras va con esa redacción exacta
   (`la cifra medida sin la local es X y con ella Y`, en una o varias líneas del comentario): Y es menor que X; si la
   función coincide, Y es 0; si es pendiente, Y es la cifra de la columna Estado de su fila.
5. La función tiene su fila en la tabla de abajo con la forma «reserva de pila» y el número de arreglos de reserva
   que declara (una función con tres reservas separadas por otras locales cuenta tres). La columna «Qué decide» de
   esa fila empieza con la misma frase fija de la cabecera, con los mismos marcos, la misma dirección y las mismas
   cifras (con varias reservas se usa tal cual, «la local» se lee como «la reserva», y una frase corta añadida tras
   ella dice cuántos arreglos son y dónde van).

La forma solo rellena el marco: no se usa para cambiar el reparto de registros, que sería otra forma y exige sus
propias condiciones.

**Qué sigue sin admitirse.** Barreras `asm`, `register __asm__("$N")`, `volatile` sin el respaldo de una relectura
del original (el apartado de la lectura con molde `volatile` de arriba; tampoco el `volatile` sin uso que reserva pila) ni
calificar `volatile` una declaración fuera de las cuatro condiciones del dato compartido con una rutina asíncrona
([Ensamblador en línea admitido](#ensamblador-en-línea-admitido)), partir una sentencia en varias fuera de las cuatro condiciones de
[Operación escrita en dos sentencias con causa en la expansión](#operación-escrita-en-dos-sentencias-con-causa-en-la-expansión)
(tampoco la operación partida cuyo efecto solo se conoce por la cifra, ni la que mueve el reparto de otras
variables), la cadena de varios nombres para un mismo dato, la variable compartida entre valores que el original
tiene en registros distintos, la lectura por desplazamiento en bytes o por puntero de bytes en lugar del acceso
que usa el original, la sentencia duplicada que no es la misma
sentencia real de la función (la duplicada solo para sumar referencias o en una rama que no la ejecuta), el molde de
puntero a función contra la fusión de colas, los almacenes muertos y las asignaciones sin lectura (salvo, únicamente, la
del puntero de recorrido en las cuatro condiciones de
[Asignación sin lectura en una rama de un `switch`](#asignación-sin-lectura-en-una-rama-de-un-switch)), las lecturas muertas con una variable nueva, la
auto-referencia `u8 x = -x;` y la local sin inicializador y sin uso, salvo la reserva de pila regulada arriba.
Tampoco se admiten las reservas que cambian el reparto de registros en vez del marco, ni cualquier local sin uso
(del tipo y el tamaño que sea) que no cumpla las cinco condiciones: un arreglo de otro tipo que `s32`, un `SVECTOR`
o un arreglo de bytes sin uso no son la forma regulada. Los que reservaban pila se midieron con `s32` del mismo
tamaño y la cifra no cambia, de modo que se declaran como `s32 reserva[N];` con el comentario fijo; una reserva
que algún tipo distinto de `s32` exija para dar la cifra tendría que citar en la cabecera la cifra con `s32`.

**Cómo se cuentan.** La tabla de abajo lista cada función con su forma y su número de referencias. La prueba
`tests/test_business_envolturas_sin_codigo.py` la cruza con `src/` en los dos sentidos: cada `} while (0);`, cada
par `x--; x++;`, cada `if (...) {}`, cada local con inicializador que nadie lee (los usos se cuentan sobre el texto sin comentarios de bloque, así que citar
el nombre en un comentario no la convierte en usada), cada comentario de sentencia
replicada y cada declaración de reserva de pila con su comentario fijo, fuera de una macro, debe estar en la tabla
con la misma forma y el mismo número, y cada fila debe tener su declaración. La cabecera de su función debe llevar
«no genera código» (o «no generan código») y la oración fija; la de una reserva de pila, «Reserva de pila:»,
`addiu sp` y «sin la local», con la frase de los marcos de la condición 4 y la diferencia entre el marco del original
y el marco sin la local igual a 4 por el número de elementos de sus arreglos `reserva`. Una local cuyo nombre empieza por `reserva`, de cualquier tipo (`u8 reserva[8];`,
`SVECTOR reserva;`, `s32 reserva[N];`), que ninguna sentencia nombra y no lleva el comentario fijo hace fallar la
prueba, igual que la que lo lleva pero no es un arreglo de `s32`; las locales con otro nombre no se detectan.
La columna Estado también se cruza con `src/`: `coincide` si la función no tiene su `INCLUDE_ASM` en el `#else` de
un bloque `#ifdef NON_MATCHING`, y `NON_MATCHING <cifra>` si lo tiene; una fila que dice lo contrario, un estado con
otra forma o dos filas de una misma función con estados distintos hacen fallar la prueba. En las reservas de pila la
prueba lee de la cabecera las dos cifras de la frase fija y exige que la cifra con la local sea menor que la cifra
sin ella, que sea 0 si la función coincide y que, si es pendiente, sea la cifra de la fila. También exige que
la columna «Qué decide» de la fila lleve la frase de los marcos y la de las dos cifras con los mismos números, y
la misma dirección del `addiu sp`, que la cabecera. La prueba también rechaza, con el archivo, la función y la línea,
cualquier `break;` o `continue;` que pertenezca directamente a una envoltura (la condición 3 de arriba): los de un
`for`, un `while`, un `do` o un `switch` anidados dentro de ella pertenecen a ese bloque y se aceptan, y las palabras
dentro de comentarios, cadenas, macros o identificadores no cuentan. Al añadir o quitar una
referencia se actualiza la tabla en el mismo cambio.

La prueba también vigila la lectura con molde `volatile` de [Ensamblador en línea admitido](#ensamblador-en-línea-admitido)
con el mismo diseño: detecta en `src/` todo molde de puntero con `volatile` desreferenciado (`*(volatile T*)&dato`,
`*(T* volatile*)&dato` o `((volatile T*)p)[i]`; no cuentan `__asm__ volatile`, las globales `volatile`, los tipos
`vu8`/`vu16`/`vu32` ni la palabra dentro de comentarios, cadenas o macros del archivo, y una macro de un encabezado
que encierre el molde no se sigue). Cada uso debe tener su fila en la tabla de esa sección y cada fila su uso en ese
archivo y función; el comentario junto a la sentencia (el de bloque que termina en la línea anterior o el de su
misma línea) debe citar exactamente dos direcciones `0x8...`, y son el `sw` y el `lw` de su fila; y la cifra sin el
molde debe ser peor que la cifra con él. Un uso sin fila, una fila sin uso, un comentario sin las dos direcciones o
con otras direcciones hacen fallar la prueba, con el archivo, la función y la línea.

Sobre la sentencia duplicada, la prueba rechaza además dos marcas de igual sentencia que están en el mismo bloque de
llaves sin ninguna bifurcación entre ellas (`if`, `else`, `switch`, `case`, `goto`, `return`, `break`, `continue`,
bucles, `?` o una etiqueta): una tras otra en línea recta son una sentencia repetida, no una duplicada por rama.
Es la comprobación mínima decidible sobre el texto; no analiza el flujo, de modo que dos marcas en bloques
distintos se aceptan aunque sus caminos no se reúnan (la frontera de arriba sigue siendo una decisión de quien
escribe la cabecera).

| Función | Archivo | Forma | Referencias | Estado | Qué decide |
|---|---|---|---:|---|---|
| `func_80018D98` | `src/graficos_y_gte.c` | envoltura | 1 | coincide | Orden de `a` y del puntero a la diferencia (13 usos, 0,382 frente a 0,381) |
| `func_80018F80` | `src/graficos_y_gte.c` | envoltura | 2 | coincide | Orden de `a` y del puntero a la diferencia (14 usos, 0,3818 frente a 0,3810) |
| `func_8003A3D0` | `src/gestion_y_dibujo_de_objetos_4.c` | envoltura | 2 | coincide | Orden de sonda, salida, objeto y área (0,604 / 0,179) |
| `func_80045498` | `src/inicializacion_de_motor.c` | envoltura | 1 | coincide | `x0` en `$fp` frente al objeto (0,062 frente a 0,055) |
| `func_8001E600` | `src/movimiento_y_objetos_de_escena_3.c` | envoltura | 3 | coincide | Lecturas del fotograma (`-dS`): sin la primera, la carga de u (insn 60) queda detrás del `andi` de la profundidad de color (insn 69) y las de v y la anchura (insn 58 y 62) detrás del desplazamiento de la columna (insn 76); cambia además el reparto local: sin ella v y su suma (6 usos, vida 10, 1,20) van por delante de la anchura y su desplazamiento (7 usos, vida 14, 1,00) y toman `$a1`, y con ella v (7 usos, vida 17, 0,82) queda detrás de la anchura (8 usos, vida 20, 1,20), que toma `$a1`. Puntero al sprite (`-dS`): sin la segunda, las cargas del crudo y del campo 0x0E (insn 108 y 113) suben por delante de la suma de +0 (insn 92). Almacén de `s10` (`-dl`): la anchura y su desplazamiento pasan de 5 a 8 usos sobre 20 instrucciones (0,50 a 1,20) y se reparten antes que v y su suma (7 usos sobre 17, 0,82): anchura en `$a1` y v en `$a2`. Sin cada una, en ese orden, la puntuación es 55, 485 y 40 |
| `func_80038884` | `src/gestion_y_dibujo_de_objetos_2.c` | sentencia duplicada en ambas ramas | 3 | coincide | Índice y temporales de k / 2 como pseudos locales de cada rama, todos en `$a2`; las tres colas las fusiona el salto cruzado |
| `func_8003F06C` | `src/audio_xa_y_spu.c` | sentencia duplicada en ambas ramas | 2 | coincide | Nivel del volumen como pseudo local de cada rama (registros 94 y 95, 6 usos sobre 3 instrucciones): nivel en `$v0` y desplazado en `$v1` |
| `LogicaObjetoMovil` | `src/logica_de_niveles_3.c` | sentencia duplicada en ambas ramas | 2 | coincide | Llamada a `ApplyMatrixLV` de los modos 0x10 y 0x400: el original prepara los argumentos en cada camino y comparte un solo `jal`; con la llamada en cada rama el pase de saltos con fusión de colas (`-dJ`) borra una de las dos llamadas idénticas y deja un salto del camino 0x10 a la otra, con los argumentos preparados por camino (0), y con la llamada tras una etiqueta común no hay cola idéntica que fundir y los argumentos se calculan tras la unión (1699) |
| `func_80032B2C` | `src/camara_y_bucle_logico.c` | envoltura | 2 | coincide | Orden de reparto: parámetro `a1`, puntero a `v28`, puntero a `rot`, `a0` y puntero a `i58` en `$s2` a `$s6` (0,175 / 0,159 / 0,130 / 0,126 / 0,106); en el acierto, objeto en curso por delante de `max.vy` (1,80 frente a 1,75). Sin la envoltura de la última prueba y el acierto la puntuación es 171; sin la del guardado de `rot`, 63 |
| `ActualizarCamaraSeguimiento` | `src/camara_y_bucle_logico.c` | envoltura | 3 | coincide | Planificador. En cada rama del giro por botón (dos envolturas), sin ella `-dS` emite la carga de `D_80069402` (pseudo 97, sin dependencias) por encima del `ori` de las banderas (pseudos 924 y 943) y de su `sh` a `0x80` de la cámara; con ella depende del `ori`, tiene antidependencia con el `sh` y queda detrás (875 sin la primera, 790 sin la segunda, 1160 sin las dos); en `.greg`, por la primera cambia solo el pseudo 97, de a0 a v0, y por la segunda el 97, de a0 a v0, el 925, de a2 a a0, y el 935, de a1 a v1. En la cola común (una), sin ella `-dR` emite el `addu v0,v0,v1` por encima de `sw v1,D_80069408`, sin dependencia entre los dos; con ella el `addu` tiene antidependencia con el `sw` y queda detrás (555 sin ella); `.greg` no cambia. Ninguna genera instrucciones |
| `func_8001E1A4` | `src/movimiento_y_objetos_de_escena_2.c` | decremento-incremento | 2 | coincide | Izado de la dirección de `D_8006B558`: el bucle pasa de 172 a 176 instrucciones y con 175 o más no se iza |
| `main` | `src/arranque_y_bucle_principal_2.c` | envoltura | 2 | coincide | Dos disputas. Tabla de tiempos `D_8006CF68` en `$s7` y constante 3 en `$s8` (0,0213 frente a 0,0188; sin esa envoltura 0,0177 y puntuación 225). En local-alloc, la cantidad del puntero de la pila de botones (pseudos 326 y 338) frente a su derivado 330: sin la envoltura del cuerpo del `if` de la demostración 6,5 frente a 8,0 y el puntero toma `v1`; con ella 12,19 frente a 12,0 y toma `v0`, como el original (310 sin ella y 0 con ella; limitada a las cuatro lecturas, 940) |
| `func_8001C998` | `src/movimiento_y_objetos_de_escena.c` | sentencia duplicada en ambas ramas | 6 | coincide | Máscara de las banderas `mascara = ~9; m = o->flags14 & mascara;` (dos sentencias) escrita en tres ramas: cuatro cargas de las banderas en `-dR` (la del principio y una por copia) y dos en `-dJ` y `-dd`; el ensamblador final tiene una sola carga y un solo almacén en 0x188 a 0x194, a los que saltan las tres ramas |
| `AplicarCuadro` | `src/gestion_y_dibujo_de_objetos.c` | envoltura | 2 | coincide | Orden de la ayuda y del área de trabajo: la ayuda sube de 56 a 64 usos (prioridad 2,41 a 3,31) y pasa por delante del área (2,82 a 2,90), que toma `$s1` y deja `$s0` a la ayuda; con una sola envoltura la ayuda queda en 58 usos (2,50) o en 62 (2,67) y el reparto no cambia |
| `func_80020A90` | `src/movimiento_y_objetos_de_escena_3.c` | envoltura | 1 | coincide | Operando del `sll` de la comparación del peldaño: sin la envoltura lee el acumulador (`sll v0,a0,0x10`, 5) y con ella la suma, como el original (`sll v0,v0,0x10`, 0); la suma pasa de 4 a 7 usos ponderados y de 2 a 3 instrucciones de vida |
| `LogicaDirectorCamara` | `src/logica_de_niveles_3.c` | condición vacía | 1 | coincide | Orden de izado del par `lui`/`addiu` de `D_8006D928` y de la matriz del scratchpad: sin la condición la matriz se iza como 1632 y el par como 1634 y 1636 (sale delante, `diff` 160); con ella el par como 1641 y 1643 y la matriz como 1645 (sale detrás) |
| `func_8001E528` | `src/movimiento_y_objetos_de_escena_3.c` | decremento-incremento | 1 | coincide | Orden de la coordenada u (pseudo 93) y del puntero al fotograma (83): u pasa de 6 a 10 usos (de 0,80 a 2,0 frente a 1,04), toma a3 y el puntero t0; la pareja va en la rama de la llamada porque junto a la carga de u alarga su cadena y el planificador sube la carga por encima de la lectura del puntero del sprite (60) |
| `func_80026FEC` | `src/logica_de_niveles_3.c` | sentencia duplicada en ambas ramas | 30 | coincide | Cierre del contador de cuadros `D_800693B4 = t->w114;` en la rama del primer cuadro y al final de la que acumula la diferencia: con la sentencia en cada rama la relectura de `t->w114` es un pseudo local del bloque que empieza en la etiqueta de la rama (2 usos sobre 8 insns, en a0), el pase que borra cargas redundantes tras el reparto no la elimina y el salto cruzado deja un solo almacén final (cinco referencias a `D_800693B4` antes del cruce y cuatro después), como el original; con una sola copia tras la unión la carga queda en la unión, en v0 (0 con la sentencia en cada rama y 630 con una sola). Llamada de cierre de la composición `func_8001CFCC(&o->coord);` en la rama que copia el giro del portador y en la de la comprobación de apoyo: el salto cruzado las fusiona (21 referencias al símbolo en el volcado de saltos antes del cruce y 20 después, igual que las 20 llamadas del original) y la preparación del argumento queda dentro de cada camino; con una sola llamada tras una etiqueta de unión cae en el hueco de retardo de la llamada (0 con las dos llamadas y 610 con una sola). Colocación del hijo (siete sentencias en cada uno de los dos bloques que crean o reutilizan el hijo, que saltan a `efectos_tras_disparadores`; el salto cruzado deja una sola copia): en el volcado del optimizador de bucles (`-dL`) con la réplica el bucle de los disparadores tiene 727 instrucciones y la constante 1 (vida 5, ahorro 5; 29 × 5 × 5 = 725) no se iza; con una sola copia y un salto a ella tiene 706 y la constante se iza a s4 (1300 con una sola copia). Paso de la secuencia (seis sentencias en cada uno de los dos caminos que avanzan el contador de pasos, de `o->w17C += 1;` a la puesta a cero de `o->trabajo.ticks`): en el volcado de reparto (`-dl`) el índice recortado, su doble, el puntero a la secuencia y la suma son pseudos locales del bloque de cada camino (2760 a 2763 y 2792 a 2795), el doble queda atado al índice (v0) y la suma al puntero (v1), y el salto cruzado funde las dos colas desde la carga de la secuencia, como el original, que reúne los caminos en 0x8002B868; con una sola copia el índice cruza de bloque en una variable y la suma cae en v0 (0 con la cola en cada camino y 365 con una sola copia) |
| `func_800353B0` | `src/camara_y_bucle_logico.c` | sentencia duplicada en ambas ramas | 5 | coincide | Las cifras de comparación son puntuaciones brutas de asm-differ (la función coincidente da 45). Dos grupos. Copia del objeto en curso `t = sc->cur;` en los tres caminos que llegan a la llamada única de `func_800351B4`: el original carga `sc->cur` en `a0` en cada camino; con una sola asignación tras `llamar` 310; `t` es un solo pseudo (84, tres cargas, 16 usos sobre 12 insns, prioridad 5,33) que toma `a0`. Almacén `sc->cur->w24 = (0x400 - sc->i40) >> 7;` de la prueba de atenuación, escrita al final de la proyección simple y tras las dos proyecciones: el original tiene la prueba propia de la proyección simple y un solo almacén; el objeto de cada prueba es un pseudo de su camino (329 y 419, 8 usos sobre 12 insns) que choca con `v0` y `v1` y toma `a0`; con una sola prueba 2595 |
| `func_800353B0` | `src/camara_y_bucle_logico.c` | decremento-incremento | 1 | coincide | Orden de los punteros fijos del contexto: `pz` (pseudo 87) pasa de 6 a 18 usos ponderados y de 0,030 a 0,180 por delante de la constante -3 (0,041) y de `sx` (0,030); reparto del original `pz` en `s2`, -3 en `s3` y `sx` en `s4` (en puntuación bruta de asm-differ, 90 sin el par y 45 con él, con los mismos bytes que el original) |
| `func_80017478` | `src/graficos_y_gte.c` | sentencia duplicada en ambas ramas | 9 | coincide | Colas de la seleccion `mejor = w->actual; mejor_d = w->dist2; salida_y = w->caja;` en tres ramas (tres sentencias por rama): el original tiene dos colas, la de la rama de dos objetos marcados con 8 (0x8001858C a 0x80018598, con `move s7,v1`) y la comun (0x8001859C a 0x800185A8, que relee de memoria). En `-dj` las tres copias cargan `salida_y` de memoria (pseudo 86, insns 2780, 2794 y 2849); en `-dJ` la de la rama de dos marcados queda en `move s7,v1` (insn 2780) con un salto a la etiqueta compartida (3158) y las otras dos recargan; sin la cola propia 520 frente a 0 |
| `func_80037FE8` | `src/gestion_y_dibujo_de_objetos_2.c` | sentencia duplicada en ambas ramas | 2 | coincide | Asignación del puntero de estado del grupo 0xB8 `e_b8 = ESTADO_PRINCIPAL;` al final del camino del grupo 0xB6 y en la rama contraria: `.sched2` tiene las dos (`lui s4` en el bloque de cada camino) y `.jump2` una sola tras la unión, que queda en el hueco de retardo del `beqz` de 0x800383DC como en el original (0x800383E0). Con una sola asignación antes de la prueba el pseudo (89) tiene un solo almacén con nota de constante y en `-dS` la carga del byte 0xF9 (insn 719) solo depende de la llamada anterior: el planificador la sube sobre la carga del dígito (insn 715) y su almacén en `ids[2]` (insn 717), y s3 y s4 se intercambian (660). Con las dos, la carga (insn 727) depende de los tres almacenes de `ids` (insns 691, 710 y 725) y queda detrás; el puntero a `ids` (pseudo 507, 9 usos sobre 50, 0,54) toma `$s3`, `e_b8` (5 sobre 29, 0,34) `$s4` y `e` (pseudo 88, 7 sobre 51, 0,27) `$s3` en los grupos 0xB6 y 0xBA |
| `func_80039094` | `src/gestion_y_dibujo_de_objetos_2.c` | envoltura | 1 | coincide | Valor leído de la barra (pseudo 85) en `$a0` por detrás del byte extendido de la comparación `beq` (pseudo 186, que toma `$v1`): con la envoltura 11 usos sobre 17 instrucciones (1,94) frente a 6 sobre 6 (2,0); sin ella 8 sobre 17 (1,41) frente a 3 sobre 6 (0,5), el valor toma `$v1`, el otro cae en `$a0` y la puntuación es 340; margen de 0,06, reparto corto |
| `BarrerTerreno` | `src/colision_y_terreno.c` | sentencia duplicada en ambas ramas | 2 | coincide | Lectura de la clase `clase_plano = w->celdas[0];` en las dos ramas de los planos 0x7E y 0x7F: el original lee `lhu v1,0x198(s0)` en cada rama (0x8001BE74 y 0x8001BE98) y comparte una sola cola desde 0x8001BEA0 que almacena la clase al final (`sh v1,0(s3)`, 0x8001BEAC). La cola ya es comun por la etiqueta `plano`, así que no hay nada que fundir por salto cruzado y el ensamblador generado no gana instrucciones. Se supone, sin verificar en un volcado del estado final, que con la sentencia en cada rama la carga queda en el bloque de su rama, en `v1`, y cruza el salto hasta el almacén final; con una sola copia tras la etiqueta la carga pasa a la cola, el planificador la deja tras el almacén de las banderas y la toma en `v0`. Con la sentencia en cada rama la cifra es 0 y con una sola copia 305 |
| `func_8003AE08` | `src/menus_e_interfaz.c` | envoltura | 1 | coincide | Almacén del cursor `D_80076188 = siguiente;` (planificador): en el listado del primer planificador (`-dS`), sin ella la carga de `puntos[8]` (pseudo 106, insn 91) no depende del almacén (insn 88) y sale por delante; con ella (insn 105) queda detrás del almacén (insn 92), que va entre las notas de comienzo y de fin de bucle, como en el original (0x8003AEBC y 0x8003AEC0) (260 sin ella y 0 con ella) |
| `func_80038884` | `src/gestion_y_dibujo_de_objetos_2.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x50 (`addiu sp` en 0x80038884) y sin la local el marco es 0x48; la cifra medida sin la local es 154 y con ella 0. |
| `func_80045498` | `src/inicializacion_de_motor.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x58 (`addiu sp` en 0x800454A0) y sin la local el marco es 0x50; la cifra medida sin la local es 569 y con ella 0. |
| `LogicaBloqueEmpujable` | `src/logica_de_niveles_3.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x38 (`addiu sp` en 0x8002D68C) y sin la local el marco es 0x30; la cifra medida sin la local es 188 y con ella 0. |
| `func_800330AC` | `src/camara_y_bucle_logico.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x48 (`addiu sp` en 0x800330AC) y sin la local el marco es 0x38; la cifra medida sin la local es 490 y con ella 0. |
| `AvanzarAnimacionSprite` | `src/movimiento_y_objetos_de_escena_3.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x78 (`addiu sp` en 0x8001E720) y sin la local el marco es 0x68; la cifra medida sin la local es 361 y con ella 0. La reserva queda antes del giro. |
| `func_8001F268` | `src/movimiento_y_objetos_de_escena_3.c` | reserva de pila | 3 | coincide | Reserva de pila: el original reserva 0xB8 (`addiu sp` en 0x8001F268) y sin la local el marco es 0x70; la cifra medida sin la local es 1280 y con ella 0. La reserva son 3 arreglos de 16, 24 y 32 bytes, que dejan el vector de aparición en +0x28 y +0x30 y el acumulador de nodos en +0x58. |
| `func_8001D994` | `src/movimiento_y_objetos_de_escena_2.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x50 (`addiu sp` en 0x8001D994) y sin la local el marco es 0x18; la cifra medida sin la local es 122 y con ella 0. |
| `LogicaEfectoAnclado` | `src/logica_de_niveles_3.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x48 (`addiu sp` en 0x8002EAA4) y sin la local el marco es 0x28; la cifra medida sin la local es 286 y con ella 0. |
| `func_80018664` | `src/graficos_y_gte.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x28 (`addiu sp` en 0x80018664) y sin la local el marco es 0x20; la cifra medida sin la local es 58 y con ella 0. |
| `func_80014E24` | `src/tarjeta_de_memoria.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x220 (`addiu sp` en 0x80014E24) y sin la local el marco es 0x20; la cifra medida sin la local es 4131 y con ella 0. |
| `SondearTarjeta` | `src/tarjeta_de_memoria.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x40 (`addiu sp` en 0x800156F4) y sin la local el marco es 0x38; la cifra medida sin la local es 451 y con ella 0. |
| `SondearTarjeta` | `src/tarjeta_de_memoria.c` | envoltura | 1 | coincide | Reparto del recorrido del directorio (`-dl`, `-dg`): sin ella el desplazamiento de la entrada (pseudo 572, 0,87) va por detrás del de la ranura (382, 1,17) y de la copia del relleno (394, 0,91) y cae en a3; con ella (1,78) va por delante de las copias (1,75 y 1,27) y toma a2. No genera código; sin ella la puntuación es 645 |
| `func_80020B90` | `src/logica_de_niveles.c` | envoltura | 1 | coincide | Planificador. Sin ella `-dR` emite `sw v1,0x20(s3)` (pseudo 1333) por encima de `sw v0,0x18(s3)` (pseudo 1330), sin dependencia entre los dos, y el `sw 0x18` queda tras el `lui` y el `addiu` de `D_80069D40`; con ella la nota de inicio de bucle tras el `sw 0x20` hace que ese `lui` tenga antidependencia con los dos almacenes, que salen en el orden del original. No genera instrucciones y `.greg` no cambia. Sin ella la cifra es 1055 y con ella, junto al molde `volatile` de la relectura de `desp.x`, la función coincide (0) |
| `func_80020B90` | `src/logica_de_niveles.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x48 (`addiu sp` en 0x80020B90) y sin la local el marco es 0x40; la cifra medida sin la local es 969 y con ella 0. |
| `func_8004048C` | `src/entrada_de_mando.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x28 (`addiu sp` en 0x80040494) y sin la local el marco es 0x20; la cifra medida sin la local es 619 y con ella 0. |
| `CargarContenedor` | `src/cargador_de_niveles_y_cd.c` | reserva de pila | 1 | coincide | Reserva de pila: el original reserva 0x210 (`addiu sp` en 0x800415A0) y sin la local el marco es 0x208; la cifra medida sin la local es 1158 y con ella 0. Son cifras netas: `diff` no compara esta funcion por bytes (el objeto de referencia pide el simbolo de datos `D_80067F18`, que el archivo ya no exporta al compilarse desde C la funcion y sus constantes) e informa 1578 y 420. Los 420 son 84 lineas en las que la instruccion es la misma y cambia el texto de un operando: 78 de datos pequenos (`%gp_rel(simbolo)` frente al desplazamiento numerico sobre `gp`) y 6 de los bytes `0x80010041`, `0x80010050` y `0x800100E6` (`%hi/%lo` frente a la constante). Las lineas de tablas de saltos y literales no puntuan. La funcion coincide byte a byte (`verify`): 11820 bytes de codigo y 1184 de datos de solo lectura. La reserva es 1 arreglo de 8 bytes antes de `tamanos`. |

## Medir el progreso

`python tools/build.py progreso` escribe `docs/PROGRESO.md` (legible) y `build/progreso.json`
(para otras herramientas, claves en camelCase); la orden y la sección del README las genera el kit
(`psxdecomp.progreso`). Los conteos se derivan del código real:

- Una función está **en C** si el archivo la define en la construcción normal y no tiene
  `INCLUDE_ASM`.
- Está **`NON_MATCHING`** si su definición está bajo `#ifdef NON_MATCHING` y la rama normal usa
  `INCLUDE_ASM`.
- Los bytes salen del tamaño declarado en `config/symbols.txt`.
- Los intentos pendientes, con su puntuación y su motivo, se listan en la sección «Funciones
  `NON_MATCHING`» de `docs/PROGRESO.md`; este documento no repite la lista.
- Control de coherencia: los `glabel` de `asm/` más las funciones en C deben sumar las funciones
  de la tabla; si no, `progreso` termina con error y hay que ejecutar `split`.
- Guardia de pendientes: todo bloque `#ifdef NON_MATCHING` debe llevar la línea `Pendiente: puntuacion N`
  bajo el `#ifdef` (ver «Cómo mover una función de ensamblador a C»); si falta, `progreso` termina con error.
- **Rutinas manuscritas.** Una función que se queda en `INCLUDE_ASM` porque el original es una rutina
  escrita a mano (sin `addiu sp`, temporales fijos, marca `Handwritten` del particionador) lleva encima,
  sin línea en blanco de por medio, un comentario que dice «rutina escrita a mano en el original» (también
  vale «Rutina de GTE escrita a mano en el original»). `progreso` las lista aparte, con su tamaño, en la
  categoría «Rutinas manuscritas» de `docs/PROGRESO.md` (y en `manuscritas` de `build/progreso.json`); no
  cuentan como funciones en C. Además avisa (por la salida de errores, sin cambiar el código de salida y en
  la sección «`INCLUDE_ASM` sin comentario» del documento) de cada `INCLUDE_ASM` sin ningún comentario
  encima en un archivo que ya tiene funciones en C: o es una rutina manuscrita sin marcar o falta explicar
  por qué sigue en ensamblador. Los `INCLUDE_ASM` de la rama `#else` de un bloque `NON_MATCHING` son intentos
  pendientes y no se clasifican.

### Sección de progreso del README

`progreso` reescribe también la sección «Progreso» de `README.md`, entre los marcadores
`<!-- progreso:inicio -->` y `<!-- progreso:fin -->`. Si no existen, los inserta tras el primer párrafo
(un título no cuenta como párrafo); si hay marcadores repetidos, desparejados o en orden inverso, termina con
error y no escribe nada. La tabla se refiere solo al código del juego:

| Fila | Qué cuenta |
|---|---|
| Funciones del juego | Las de la tabla de símbolos en la zona del juego |
| Coincidentes byte a byte | Las definidas en C en la construcción normal |
| En C, pendientes de afinar | Las que están bajo `#ifdef NON_MATCHING` |
| Escritas a mano, conservadas en ensamblador | Las marcadas como rutina manuscrita |
| Sin traducir | El resto |
| Bytes coincidentes y porcentaje | Tamaño de las coincidentes sobre el del código del juego |

Debajo de la tabla va el bloque con los comandos exactos para reproducirla (`clean`, `split`, `build`,
`verify` con el SHA-256 esperado, `progreso` y `diff <función>`). La escritura conserva los finales de línea
del archivo (CRLF o LF) y solo cambia lo que hay entre los marcadores; dos ejecuciones seguidas el mismo día y
sobre el mismo commit no cambian nada. Sin `README.md`, `progreso` avisa y sigue; `--sin-readme` lo omite.

**Flujo:** regenerar con `progreso` antes de cada commit que cambie `src/`, y confirmar con `git diff README.md`
que solo cambió la sección. El hash que muestra es el del commit anterior (el que estaba en `HEAD` al medir).

Las funciones triviales vacías (`jr ra; nop`) también entran como `INCLUDE_ASM`: pasarlas a C es
una decisión del desarrollador, así el progreso solo cuenta lo que alguien escribió.

## Qué hace cada orden

| Orden | Efecto |
|---|---|
| `split` | Copia el original a `expected/`, ejecuta el particionador y genera `asm/`, `src/` (los `.c` que falten) y el script del enlazador. No toca `asm/overlay/`. |
| `build` | Para cada objeto del script del enlazador: ensambla el `.s` o compila el `.c` (preprocesador, `CC1PSX.EXE -O2 -G<g>`, `maspsx --aspsx-version=2.80`, `as`). Enlaza en el orden del script y escribe `build/SLUS_008.38`. Antes de empezar elimina la salida de la construcción anterior (ver «Invalidación de la salida»). |
| `verify` | Compara el SHA-256 con el del original. Imprime `OK` o `FAIL` con el desplazamiento de la primera diferencia; si no existe el ejecutable reconstruido imprime `FAIL ... no existe` y devuelve 1. |
| `diff <función>` | Compila el `.c` que contiene la función con `NON_MATCHING`, ensambla el original y ejecuta `asm-differ`. Código 0 si la puntuación informada es 0: instrucciones iguales o bytes enlazados iguales (en ese caso informa 0 y añade una nota con las referencias en forma numérica y la puntuación de `asm-differ`). Una función que sigue solo en `INCLUDE_ASM` se rechaza: compararla consigo misma daría 0 sin significar nada. |
| `probar <función> <carpeta>` | Compila y puntúa cada variante `.c` de la carpeta contra el original y muestra la tabla ordenada. Código 0 si la mejor coincide (puntuación 0 o bytes iguales). |
| `permutar <función>` | Busca con mutaciones que conservan el significado la forma de C que hace coincidir una función `NON_MATCHING`, midiendo cada variante como `diff`. Deja `mejor.c` y el estado en `build/permutar/<función>/`; no toca `src/`. Código 0 si llega a 0, 1 si mejora sin cerrar y 2 si no mejora (ver «Permutador»). |
| `progreso` | Escribe `docs/PROGRESO.md`, `build/progreso.json` y la sección «Progreso» del `README.md` (`--sin-readme` la omite). No necesita el disco ni el toolchain. Termina con error si algún bloque `NON_MATCHING` no lleva la línea `Pendiente: puntuacion N`. |
| `verificar-config` | Falla (código 1) por cada clave de `[datos_pequenos]` (`config/opciones_compilacion.toml`) cuya dirección ya declara `config/symbols.txt` (mismo nombre, otro nombre u otro tipo). `split` imprime los mismos hallazgos como avisos al terminar, sin fallar. No necesita el disco ni el toolchain. |
| `clean` | Elimina `asm/`, `expected/` y los artefactos propios de `build/`. Conserva `asm/overlay/`, `expected/overlay/`, `build/overlay/`, `build/emulador/` y `build/bblit_prueba.*`, que son de otras herramientas. |

Los objetos intermedios (`.i`, `.s` y `.o` de cada compilación) quedan en `build/src/` y los de
`diff` en `build/diff/`.

## Trampas conocidas

- **Funciones llamadas `.L<direccion>` por el particionador.** Si otra función salta con `j` al inicio de
  una función que `config/symbols.txt` no nombra, `splat` la trata como etiqueta local: el `.s` se llama
  `.L80044904.s` y el esqueleto `.c` lleva `INCLUDE_ASM(..., .L80044904)`, que no compila. `split` las
  renombra a `func_<direccion>` en el archivo, en las directivas, en los saltos que las referencian y en
  los esqueletos de `src/`. Las etiquetas locales de dentro de una función no se tocan.
- **Los esqueletos regenerados no traen los datos que posee el código.** Con `src/` borrado, `split` genera
  los 25 `.c` y todos compilan, pero el enlace falla por los símbolos de los subsegmentos `.data` que
  pertenecen a un archivo C (hoy `D_8005E04C`, de `tarjeta_de_memoria`): el esqueleto no lleva ningún
  `INCLUDE` de ese dato. Por eso `src/` forma parte del repositorio y no se regenera.

- **Datos y tablas de salto que el compilador emite.** `CC1PSX.EXE` deja las constantes, las
  cadenas y las tablas de salto de un `switch` en `.rdata` (que el ensamblador llama `.rodata`)
  y las variables inicializadas en `.data`. Solo se aceptan si el archivo declara el
  subsegmento correspondiente (ver «Datos y rodata por archivo»); si no, la construcción falla
  con el archivo y la sección en lugar de producir un ejecutable con los datos movidos.
- **Datos incrustados en el código.** Hay bloques de datos entre funciones (por ejemplo
  `0x800375F8`, cinco palabras, y los cuatro de `0x80014AB4`). El particionador los emite como
  `dlabel` con `.word`; entran por `INCLUDE_ASM` como cualquier otra pieza y no cuentan como
  función en `progreso`. No se pueden pasar a C.
- **`-G` no es igual para todos los archivos.** El valor por omisión es `-G0`, pero muchas funciones
  del juego usan `desplazamiento($gp)` o almacenes simbólicos, señal de que su archivo original se
  compiló con `-G8`. Ver «Opciones de compilación por archivo» y «Datos pequeños y `$gp`».
- **`CC1PSX.EXE` no preprocesa.** Por eso `#include` y las macros pasan antes por `CPPPSX.EXE`
  con `-Iinclude`. La macro `INCLUDE_ASM` usa `#NAME` y concatenación de cadenas, que el
  preprocesador del SDK soporta.
- **`maspsx` se cuelga si hereda la entrada estándar y exige la ruta absoluta del ensamblador**
  (`--gnu-as-path`). La herramienta lo lanza siempre con la entrada cerrada y con la ruta
  resuelta desde el lock del toolchain.
- **Relleno entre objetos.** El enlazador alinea cada objeto a 16 bytes por omisión y el
  arranque mide 196 bytes; `splat.yaml` fija `subalign: 4` para que los objetos queden
  contiguos como en el original.
- **Símbolos fundidos.** La tabla `config/symbols.txt` separa ya las rutinas hoja que antes
  estaban fundidas en `func_8002F9F8` y `func_80030ECC` (cada una es ahora una función de 0x38
  bytes más sus rutinas) y fusiona `CargarContenedor` y `func_80042BB8` en una sola función de
  0x2E2C bytes (evidencia en `docs/GHIDRA.md`). Ya no hace falta ningún archivo de símbolos
  adicional.
- **`asm-differ` y el tamaño de la función.** Con un archivo C entero como objeto, `asm-differ`
  volcaría todo lo que sigue a la función. `diff` lo corta tras tantos `jr $ra` como tiene el
  original (opción `-s` repetida), y genera `diff_settings.py` en la carpeta de trabajo de la
  ejecucion (`build/diff/<función>-<pid>-<sufijo>/`, exclusiva y eliminada al terminar) con la ruta de
  `objdump` resuelta en ese momento.
- **`asm-differ` y el límite de líneas.** `asm-differ` solo compara las primeras 1024 instrucciones de
  cada lado (`--max-lines`); lo que pasa de ahí no puntúa. `diff` y `probar` cuentan las instrucciones del
  original de la función (huecos de salto incluidos) y pasan `--max-lines` igual a ese número más 64 de
  margen, nunca menos de 1024. La puntuación cubre, por tanto, la función entera: en las funciones de más
  de 1024 instrucciones sube respecto a la que daba el corte antiguo (más instrucciones comparadas), y la
  cifra anotada en un comentario `Pendiente` con el límite viejo deja de coincidir. Las funciones de 1024
  instrucciones o menos puntúan igual que antes.
- **Aviso de cifra vieja en `Pendiente`.** `diff` deja la puntuación informada en
  `build/diff/<función>.resultado.json`. `progreso` la contrasta con la cifra del comentario `Pendiente` de
  cada `NON_MATCHING` y, si difieren, imprime `aviso:` por la salida de errores (no cambia el código de
  salida). Solo cuenta una medición posterior a la última edición del archivo C; nunca ejecuta `diff`, y sin
  medición (o con una ilegible) no dice nada. La cifra se corrige a mano en el comentario.
- **Diferencias típicas entre el C y el original.** Los nombres de registro y el orden de
  instrucciones dependen de cómo se escriba el C; probar variantes (`while` por `for`, una variable
  intermedia, el tipo de una variable local) antes de concluir que la función no coincide. Los
  símbolos de datos distintos entre el candidato y el objetivo (`D_8001013C` frente a una
  dirección absoluta) suelen indicar que falta agrupar variables en una estructura.
- **Rutas y saltos de línea.** Las rutas con espacios y paréntesis (el
  disco, por ejemplo) son válidas: ningún proceso hijo recibe una cadena de shell. Los archivos
  generados se escriben con salto de línea LF.
