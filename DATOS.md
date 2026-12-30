# Estructura de los datos del tracker

El tracker guarda **un solo objeto** con todo el estado. Es el mismo formato en los tres lugares:

- `lindenmere/privado` en Firestore (solo la máster lo lee);
- el botón «Exportar JSON» / «Importar JSON» de la vista de máster;
- `datos.ejemplo.json` (ejemplo sin trama real, se puede ver con `tracker/?prueba`).

A partir de ese objeto, el tracker arma solo la versión pública (`lindenmere/publico`), que
**no** incluye: lugares ocultos, nombre y descripción de lugares con niebla, pistas sin revelar,
vecinos ocultos, tiradas privadas o sin revisar, la `nota` de las tiradas, `trama`, el Desgaste exacto,
los contadores internos (`repeticion`, `dia`), ni `privado` y `memoriaPendiente` de los personajes.

Los archivos con la trama real se nombran `*.privado.json` para que git los ignore.

## Campos

### `estado`
| Campo | Tipo | Qué es |
|---|---|---|
| `repeticion` | número ≥ 1 | Contador interno. Solo máster. |
| `aviso` | número ≥ 0 | Sube cuando la máster activa la pantalla de las campanas. Los jugadores la ven si tienen el tracker abierto. |
| `franja` | 0, 1, 2 | 0 Mañana, 1 Tarde, 2 Noche. Los jugadores ven solo la actual. |
| `desgaste` | 0 a 20 | Exacto, solo máster. Los jugadores solo ven la niebla del mapa, en 5 niveles. |
| `revelacion` | sí/no | Muestra, intermitente, el mapa alternativo. |

### `lugares[]`
| Campo | Qué es |
|---|---|
| `id` | `l1` a `l9`. No cambiar: las posiciones del mapa dependen de esto. |
| `x`, `y`, `r` | Posición (en % del mapa) y tamaño de la nube. |
| `estado` | `oculto` (no aparece), `niebla` (punto sin nombre), `despejado` (se ve todo). |
| `nombre`, `desc` | Solo llegan a los jugadores cuando el lugar está `despejado`. |

### `pjs[]` (máximo 9)
| Campo | Qué es |
|---|---|
| `id` | Identificador interno (lo crea el tracker). |
| `nombre`, `lema`, `retrato`, `grupo`, `color`, `ficha` | Identidad. `retrato` y `ficha` son enlaces. `color` se toma del grupo. |
| `lugar` | `id` del lugar donde está ahora. |
| `arraigo` | 0 a 10, visible para el jugador. |
| `pa`, `heridas`, `pociones`, `rituales` | `[actual, máximo]`. Inconsciente cuando `heridas[0]` llega a `heridas[1]`. |
| `pd` | `[usados, total]` de Puntos de Destino. |
| `inventario[]` | `{t: nombre, d: descripción, img: enlace de Imgur, i: icono, ancla: sí/no}`. Hasta 6. Los objetos de la trastienda llevan además `tienda` (id del catálogo) y `uid`. |
| `encargos[]` | `{t: encargo, r: recompensa, usado: sí/no, ch: chelines, cumplido: sí/no}`. Al marcar «Cumplido» se suman los chelines. |
| `pistas[]`, `olvidadas[]` | Claves de `pistas` que conoce y las que olvidó. |
| `memoriaPendiente` | Solo máster. Marca una tirada pendiente. |
| `privado` | Solo máster: `porque`, `recuerdo`, `miedo`, `canto`, `aventuras`, `fechas`, `notas`. |
| `chelines` | Moneda de La trastienda. Público. |
| `lindenmere` | Penalizador revelado (0 a -3). Se calcula solo al cerrar la noche; si es 0 no se muestra. Público. |

Iconos posibles en `i`: `reloj`, `camara`, `foto`, `libreta`, `prismaticos`, `varita`, `bolsa`, `billete`, `caja`, `otro`.

### `pistas{}`
Clave → `{t: texto, lugar: id de lugar, dia: número, revelada: sí/no}`. Solo las reveladas llegan a los jugadores, sin `dia` (dato interno).

### `vecinos[]`
`{id, nombre, rol, paso: 0 a 3, visible: sí/no}`. `paso` es el hilo: 1 trato, 2 confianza, 3 aliado.

### `registro[]`
`{turno: texto, tiradas: [...]}`. El nombre del turno es «Turno N». Cada tirada:
`{pj, acc, atr: {n, v}, hab: {n, v}, mod, d, dif, privada, nota}`. El resultado y los grados se calculan solos.
Las que llegan del foro traen además `revisar: true`, `pid`, `url` (no las ven los jugadores hasta que las guardes).

`nota` es texto libre solo para la máster: por qué esa dificultad y qué información dio. No llega a los jugadores.

«Pegar tiradas» acepta este formato, con `nombre` en vez de `pj`:

```json
{"tipo":"lindenmere-tiradas","turno":"Turno 1","tiradas":[{"nombre":"Nombre Apellido","acc":"Acción","atr":{"n":"Percepción","v":2},"hab":{"n":"Alerta","v":1},"mod":0,"d":6,"dif":9,"privada":false,"nota":"Texto para la máster"}]}
```

### «Pegar turno»
Un solo pegado con todo lo que dejó un turno. Todos los bloques son opcionales y lo que ya está no se duplica:

```json
{"tipo":"lindenmere-turno","turnos":2,
 "tiradas":{"turno":"Turno 1","tiradas":[]},
 "pistas":[{"t":"Qué se descubrió","lugar":"l1","de":["Nombre Apellido"]}],
 "compartir":[{"clave":"clave de una pista que ya existe","con":["Nombre Apellido"]}],
 "vecinos":[{"nombre":"Nombre","antes":"Nombre anterior, si cambió","rol":"Lo que se sabe","paso":1,"visible":true}],
 "lugares":[{"id":"l1","nombre":"Nombre","estado":"despejado","estan":["Nombre Apellido"],"pistas":["clave"]}],
 "asistencia":{"1":{"Nombre Apellido":"Rápido"}}}
```

`turnos` es cuántos turnos tiene que haber en Asistencias. Los valores de asistencia son `Rápido`, `Normal`, `Lento` y `No posteó`.
Una pista llega a los jugadores salvo que lleve `"revelada": false`. El hilo de un vecino (`paso`) nunca retrocede.
En `lugares`, `estan` dice quién está ahora ahí y `pistas` mueve pistas que ya existen a ese lugar.
No toca la franja ni el Arraigo.

### `trama` (solo máster)
| Campo | Qué es |
|---|---|
| `indicadores[]` | `{id, nombre, opciones: [...], valor}`. Aparecen como selectores en el panel de máster. |
| `finales[]` | `{nombre, requisitos: [...]}`. Un final aparece como disponible si cumple todos sus requisitos. |
| `memoria` | `{texto, base}`. Si existe, la ficha muestra la dificultad de la tirada pendiente: `base + Arraigo`. |
| `notas` | Texto libre que se muestra en el panel de máster. |

Requisitos posibles:
- `{"tipo": "indicador", "id": "...", "min": n}`: el indicador tiene que estar en la opción `n` o más.
- `{"tipo": "despiertos", "min": n}`: al menos `n` vecinos con el hilo en 3.

### `tienda` (solo máster, salvo `abierta`)
| Campo | Qué es |
|---|---|
| `penal` | `{idObjeto: número}`. Los penalizadores secretos. Se cargan desde `tienda.privado.json` («Importar penalizadores» en la trastienda). |
| `activos[]` | Penalizadores en curso: `{pj, objetoId, valor, tipo, desde: {repeticion, franja}, item}`. Los consumibles se borran al cerrar la noche (con su objeto); los persistentes, al «Deshacerse» del objeto. |
| `abierta` | sí/no. Mientras sea «no», los jugadores no ven la trastienda aunque el lugar esté despejado. Es lo único de este bloque que se publica (como `estado.trastienda`). |
| `compras` | `{idPJ: número}`. Compras seguidas desde el último cierre (a la tercera, aviso narrativo para la máster). |

El catálogo de la trastienda (nombre, descripción, precio, bonificador, tipo) está en el código del tracker, sin penalizadores.
Al cerrar la noche, el total de cada PJ (con tope de -3) se copia a `pjs[].lindenmere`: es lo único que ven los jugadores.
En el Registro, una tirada puede llevar `medianoche: true` (solo máster) y `lind` (el penalizador aplicado, negativo), que se suma al total sin cambiar la dificultad.
