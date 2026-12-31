# Progreso de la descompilación

Generado por `python tools/build.py progreso`; no se edita a mano. Los conteos salen del
texto de `src/*.c` (una función cuenta como descompilada solo si está definida en C en la
construcción normal) y de la tabla de símbolos.

## Resumen

| Zona | Funciones | Bytes | En C (funciones) | En C (bytes) |
|---|---:|---:|---:|---:|
| Arranque | 2 | 180 | 0 | 0 |
| Código del juego | 450 | 201416 | 434 | 198348 |
| Librerías Sony | 650 | 97488 | 0 | 0 |

Bytes de código del juego descompilados: 198348 de 201416 (98.48 %).
Funciones marcadas `NON_MATCHING`: 0.
Coherencia con el ensamblador: correcta (668 `glabel` en `asm/` + 434 en C = 1102; la tabla declara 1102).

## Por subsistema

| Subsistema | Archivos | En C | `NON_MATCHING` | En ensamblador | Bytes en C | Bytes totales |
|---|---:|---:|---:|---:|---:|---:|
| arranque_y_bucle_principal | 1 | 10 | 0 | 0 | 3404 | 3404 |
| audio_xa_y_spu | 1 | 37 | 0 | 0 | 8220 | 8220 |
| camara_y_bucle_logico | 1 | 11 | 0 | 0 | 14576 | 14576 |
| cargador_de_niveles_y_cd | 2 | 9 | 0 | 2 | 13592 | 14264 |
| colision_y_terreno | 1 | 4 | 0 | 0 | 12480 | 12480 |
| entrada_de_mando | 1 | 6 | 0 | 0 | 2784 | 2784 |
| gestion_y_dibujo_de_objetos | 4 | 34 | 0 | 8 | 16596 | 18624 |
| graficos_y_gte | 3 | 19 | 0 | 0 | 11812 | 11812 |
| inicializacion_de_motor | 1 | 12 | 0 | 4 | 5020 | 5276 |
| interprete_de_eventos | 1 | 195 | 0 | 2 | 11788 | 11900 |
| logica_de_niveles | 3 | 21 | 0 | 0 | 60648 | 60648 |
| manejadores_por_tabla | 1 | 12 | 0 | 0 | 384 | 384 |
| menus_e_interfaz | 1 | 27 | 0 | 0 | 13644 | 13644 |
| movimiento_y_objetos_de_escena | 3 | 27 | 0 | 0 | 18284 | 18284 |
| tarjeta_de_memoria | 1 | 10 | 0 | 0 | 5116 | 5116 |

## Por archivo

| Archivo | En C | `NON_MATCHING` | En ensamblador | Bytes en C | Bytes totales |
|---|---:|---:|---:|---:|---:|
| `src/arranque_y_bucle_principal_2.c` | 10 | 0 | 0 | 3404 | 3404 |
| `src/audio_xa_y_spu.c` | 37 | 0 | 0 | 8220 | 8220 |
| `src/camara_y_bucle_logico.c` | 11 | 0 | 0 | 14576 | 14576 |
| `src/cargador_de_niveles_y_cd.c` | 9 | 0 | 0 | 13592 | 13592 |
| `src/cargador_de_niveles_y_cd_2.c` | 0 | 0 | 2 | 0 | 672 |
| `src/colision_y_terreno.c` | 4 | 0 | 0 | 12480 | 12480 |
| `src/entrada_de_mando.c` | 6 | 0 | 0 | 2784 | 2784 |
| `src/gestion_y_dibujo_de_objetos.c` | 15 | 0 | 0 | 3812 | 3812 |
| `src/gestion_y_dibujo_de_objetos_2.c` | 12 | 0 | 8 | 8576 | 10604 |
| `src/gestion_y_dibujo_de_objetos_3.c` | 1 | 0 | 0 | 564 | 564 |
| `src/gestion_y_dibujo_de_objetos_4.c` | 6 | 0 | 0 | 3644 | 3644 |
| `src/graficos_y_gte.c` | 9 | 0 | 0 | 10072 | 10072 |
| `src/graficos_y_gte_10.c` | 6 | 0 | 0 | 1076 | 1076 |
| `src/graficos_y_gte_12.c` | 4 | 0 | 0 | 664 | 664 |
| `src/inicializacion_de_motor.c` | 12 | 0 | 4 | 5020 | 5276 |
| `src/interprete_de_eventos.c` | 195 | 0 | 2 | 11788 | 11900 |
| `src/logica_de_niveles.c` | 1 | 0 | 0 | 19880 | 19880 |
| `src/logica_de_niveles_2.c` | 3 | 0 | 0 | 2016 | 2016 |
| `src/logica_de_niveles_3.c` | 17 | 0 | 0 | 38752 | 38752 |
| `src/manejadores_por_tabla.c` | 12 | 0 | 0 | 384 | 384 |
| `src/menus_e_interfaz.c` | 27 | 0 | 0 | 13644 | 13644 |
| `src/movimiento_y_objetos_de_escena.c` | 4 | 0 | 0 | 2116 | 2116 |
| `src/movimiento_y_objetos_de_escena_2.c` | 15 | 0 | 0 | 6336 | 6336 |
| `src/movimiento_y_objetos_de_escena_3.c` | 8 | 0 | 0 | 9832 | 9832 |
| `src/tarjeta_de_memoria.c` | 10 | 0 | 0 | 5116 | 5116 |

## Funciones `NON_MATCHING`

Ninguna.

## Rutinas manuscritas (siguen en ensamblador por diseño)

- `RunLogicAction` (56 bytes)
- `TestLogicCond` (56 bytes)
- `func_8003753C` (68 bytes)
- `func_80037580` (68 bytes)
- `func_800375C4` (52 bytes)
- `func_800379A0` (360 bytes)
- `func_80037B08` (248 bytes)
- `func_80037C00` (248 bytes)
- `func_80037CF8` (68 bytes)
- `func_80044664` (496 bytes)
- `func_80044854` (176 bytes)
- `func_80044904` (60 bytes)
- `func_80044940` (112 bytes)
- `func_800449B0` (48 bytes)
- `func_800449E0` (36 bytes)

## Menciones sin símbolo de función (datos incrustados en el código; no cuentan)

- `func_800375F8`
