# Misión 6 · Prueba de funcionamiento

El proceso corre en **n8n Cloud** con dos flujos que comparten una hoja de cálculo y un calendario:

- **Flujo A · Entrada de reservaciones:** se dispara con cada correo de reservación. Extrae los datos, los valida, revisa el traslape y registra la reservación o avisa al responsable.
- **Flujo B · Avisos al huésped:** se dispara por horario. Manda las instrucciones de llegada 48 h antes, pide la reseña cuando el huésped ya salió y envía el reporte diario.

## Vista general

```mermaid
flowchart LR
    CORREO["📧 Correo de la plataforma<br/>(Booking, Airbnb, Expedia)"] --> A["⚙️ Flujo A<br/>Entrada de reservaciones"]
    RELOJ["⏰ Reloj<br/>(cada 30 min y cada hora)"] --> B["⚙️ Flujo B<br/>Avisos al huésped"]

    A <--> HOJA[("📊 Hoja «Hotel Catorce · Reservaciones»<br/>Reservaciones · Habitaciones · Conflictos · Configuración")]
    B <--> HOJA
    A --> CAL["📅 Calendario del hotel"]
    A --> RESP["👤 Responsable<br/>(avisos de error y de conflicto)"]
    B --> HUESPED["👤 Huésped<br/>(instrucciones y reseña)"]
    B --> RESP2["👤 Responsable<br/>(reporte diario)"]
```

## Flujo A · Entrada de reservaciones

**Disparador:** Gmail Trigger revisa la bandeja del hotel **cada minuto**. Solo toma correos no leídos que traen las etiquetas `Plataforma`, `Entrada` y `Salida` y que no envió la propia cuenta del hotel (`-from:me`). Así los avisos que manda el sistema no vuelven a entrar como reservaciones.

```mermaid
flowchart TD
    T(["📧 Gmail Trigger<br/>cada minuto"]) --> L{{"🔁 Una por una<br/>(un correo a la vez)"}}
    L -- "loop" --> X["Extraer datos<br/>(Code: busca cada etiqueta)"]
    X --> C["Leer configuración<br/>(Sheets)"]
    C --> H["Leer habitaciones<br/>(Sheets)"]
    H --> V["Validar<br/>(Code)"]
    V --> D{"¿Datos válidos?"}

    D -- "no" --> E1["Agregar error<br/>(Sheets · estado «Error de datos»)"]
    E1 --> E2["✉️ Aviso de error<br/>al responsable"]

    D -- "sí" --> R["Leer registradas<br/>(Sheets)"]
    R --> S["Revisar traslape<br/>(Code)"]
    S --> K{"¿Choca?"}

    K -- "sí" --> C1["Agregar a Conflictos<br/>(Sheets)"]
    C1 --> C2["✉️ Aviso de conflicto<br/>al responsable"]

    K -- "no" --> G1["Agregar reservación<br/>(Sheets · estado «Registrada»)"]
    G1 --> G2["📅 Crear evento<br/>(Calendar, día completo)"]
    G2 --> G3["Guardar id del evento<br/>(Sheets)"]

    E2 --> L
    C2 --> L
    G3 --> L
    L -- "done" --> FIN(["Fin"])
```

| Paso (nodo) | Qué hace |
|---|---|
| Gmail Trigger | Detecta el correo nuevo (RF1). Entrega el cuerpo completo (*Simplify* apagado), no el resumen de Gmail, que se corta a unos 200 caracteres |
| Una por una | Procesa los correos de uno en uno. Cada reservación queda registrada antes de revisar la siguiente, así que dos correos de la misma habitación que llegan en el mismo minuto no pueden pasar los dos |
| Extraer datos | Busca cada etiqueta (`Plataforma:`, `Código:`, `Huésped:`, `Correo:`, `Habitación:`, `Entrada:`, `Salida:`) y saca los 7 datos (RF2). Acepta etiquetas sin acento, fechas `AAAA-MM-DD` o `DD/MM/AAAA` y texto pegado con formato |
| Leer configuración / Leer habitaciones | Traen el correo del responsable y las 14 habitaciones que existen |
| Validar | Revisa que no falte ningún dato, que la habitación exista y que la salida sea posterior a la entrada (RF3) |
| ¿Datos válidos? → Agregar error → Aviso de error | Si algo falla, guarda la fila con estado «Error de datos», avisa al responsable y **sigue con el siguiente correo** |
| Leer registradas → Revisar traslape | Compara contra las reservaciones «Registrada» de la misma habitación: choca si `nueva.entrada < existente.salida` y `nueva.salida > existente.entrada` (RF4, restricción del caso) |
| ¿Choca? → Agregar a Conflictos → Aviso de conflicto | La reservación **no** se registra: queda en Conflictos con el id contra el que chocó y se avisa al responsable |
| Agregar reservación → Crear evento → Guardar id del evento | Registra la reservación, crea su evento de día completo en el calendario y guarda el id del evento en la hoja (RF5) |

## Flujo B · Avisos al huésped

**Disparadores:** dos relojes (Schedule Trigger). Nadie le escribe al flujo: corre solo.

- **Cada 30 minutos:** revisa las reservaciones y manda las instrucciones de llegada o la solicitud de reseña.
- **Cada hora (al minuto 0):** si es la hora de `hora_reporte` de la pestaña Configuración (20), manda el reporte diario. Las otras 23 veces termina sin hacer nada. Así el cliente puede cambiar la hora del reporte desde la hoja, sin tocar el flujo.

```mermaid
flowchart TD
    T1(["⏰ Cada 30 minutos<br/>(Schedule Trigger)"]) --> C1["Leer configuración<br/>(Sheets)"]
    C1 --> R1["Leer reservaciones<br/>(Sheets · Execute Once)"]
    R1 --> E["Elegir avisos<br/>(Code: instrucciones o reseña)"]
    E --> G1["✉️ Enviar aviso<br/>(Gmail · al huésped)"]
    G1 --> M["Marcar aviso<br/>(Sheets · actualiza la fila)"]

    T2(["⏰ Cada hora<br/>(Schedule Trigger)"]) --> C2["Leer configuración<br/>(Sheets)"]
    C2 --> R2["Leer reservaciones<br/>(Sheets · Execute Once)"]
    R2 --> K["Leer conflictos<br/>(Sheets · Always Output Data)"]
    K --> A["Armar reporte<br/>(Code: solo a hora_reporte)"]
    A --> G2["✉️ Enviar reporte<br/>(Gmail · al responsable)"]
```

| Paso (nodo) | Qué hace |
|---|---|
| Cada 30 minutos | Arranca la revisión de avisos al huésped |
| Leer configuración | Trae las horas de anticipación (48), los textos de los correos y el correo del responsable |
| Leer reservaciones | Trae todas las reservaciones. *Execute Once* evita que corra una vez por cada fila de Configuración |
| Elegir avisos | Para cada reservación «Registrada» decide si toca **instrucciones** (llega en 48 h o menos y aún no se le mandaron, RF6) o **reseña** (ya pasó su salida y no se le ha pedido, RF7). Rellena `{huesped}` y `{habitacion}` en los textos. La función `iso()` convierte cualquier formato de fecha de Sheets (`10/12/2026`, `2026-12-10`, hora UTC) a `AAAA-MM-DD`; si una fecha no se entiende, el flujo se detiene con un error que dice qué reservación es |
| Enviar aviso | Manda un correo por cada aviso. Un solo nodo para los dos tipos: no hay lógica repetida |
| Marcar aviso | Escribe la fecha y hora en `instrucciones_enviadas` o `resena_pedida`. En la siguiente vuelta esa reservación ya no recibe el mismo correo |
| Cada hora → Leer configuración → Leer reservaciones → Leer conflictos | Juntan los datos del día. *Always Output Data* deja seguir el flujo aunque la pestaña Conflictos esté vacía |
| Armar reporte | Si es la hora del reporte, cuenta lo del día en hora de México: registradas, traslapes, errores de datos, instrucciones enviadas y reseñas pedidas (RNF1) |
| Enviar reporte | Manda un solo correo al responsable |

| Aviso | Cuándo se manda | Cómo se evita mandarlo dos veces |
|---|---|---|
| Instrucciones de llegada (RF6) | La entrada (15:00) está dentro de las próximas 48 h | Se marca `instrucciones_enviadas`; el código ignora las filas ya marcadas |
| Solicitud de reseña (RF7) | Ya pasó la salida (12:00) | Se marca `resena_pedida` |
| Reporte diario (RNF1) | Todos los días a la hora de `hora_reporte` (20:00) | El código solo continúa en esa hora; el reloj suena una vez por hora |

**Ejecuciones:** unas 72 al día (48 del reloj de 30 minutos y 24 del de cada hora).

### Prueba del Flujo B

Prueba hecha el **6 de diciembre de 2026** en n8n Cloud, con las reservaciones que dejó la prueba del Flujo A. Para que los correos no rebotaran, el `correo_huesped` de HMX4524 y EX-778204 se cambió por un correo del equipo durante la prueba y después se regresó a su valor `@example.com`. Para la prueba 5, `hora_reporte` y `correo_responsable` se cambiaron por un momento y luego se regresaron a `20` y al correo del responsable.

| # | Prueba | Esperado | Obtenido | Pasa |
|---|---|---|---|---|
| 1 | Reservación que llega en menos de 48 h | Un correo de instrucciones y la marca en `instrucciones_enviadas` | 11:04 · HMX4524 (Fernanda Ortiz, llega el 6 dic): correo de instrucciones enviado y `instrucciones_enviadas` = `2026-12-06 11:04` | ✅ |
| 2 | Huésped que ya salió | Un correo de reseña y la marca en `resena_pedida` | 11:04 · EX-778204 (Ricardo Silva, salió el 4 dic): correo de reseña enviado y `resena_pedida` = `2026-12-06 11:04`. No recibió instrucciones porque su entrada ya pasó | ✅ |
| 3 | Reservación con llegada lejana (22 dic) | No recibe nada | 11:04 · BK-10237 no recibió correo ni marca. «Elegir avisos» sacó solo 2 avisos de 11 reservaciones | ✅ |
| 4 | Volver a ejecutar el flujo | Ningún correo nuevo | 11:05 · «Elegir avisos» sacó 0 items; «Enviar aviso» y «Marcar aviso» no corrieron | ✅ |
| 5 | Reporte con `hora_reporte` = hora actual | Un correo con los conteos del día, iguales a la hoja | 11:07 · correo «Reporte diario · 2026-12-06»: registradas 0, traslapes 0, errores de datos 0, instrucciones enviadas 1, reseñas pedidas 1. Coincide con la hoja: las reservaciones y el conflicto se recibieron el 5 dic | ✅ |

### Problemas encontrados y cómo se corrigieron

| Problema | Causa | Corrección |
|---|---|---|
| Con fechas como `10/12/2026` no salían avisos ni marcaba error | El código usaba `DateTime.fromISO` directo y Sheets puede devolver la fecha con día primero | Función `iso()` que acepta los formatos de Sheets; si una fecha no se entiende, el flujo se detiene con un error claro |
| El reporte podía contar mal después de las 18:00 | El Flujo A guarda `recibida_el` en hora UTC | `iso()` pasa cada marca a la hora de México antes de compararla |
| Al marcar un aviso se podían borrar datos de la fila | El nodo de actualización traía todas las columnas vacías | «Marcar aviso» solo actualiza `id`, `instrucciones_enviadas` y `resena_pedida` |

## La hoja «Hotel Catorce · Reservaciones»

| Pestaña | Columnas | Quién escribe |
|---|---|---|
| Reservaciones | id, plataforma, codigo_plataforma, huesped, correo_huesped, habitacion, entrada, salida, estado, evento_calendario, instrucciones_enviadas, resena_pedida, recibida_el, valido, errores | Flujo A (alta) y Flujo B (marcas) |
| Habitaciones | numero, tipo, capacidad | A mano (14 habitaciones) |
| Conflictos | recibida_el, plataforma, codigo_plataforma, habitacion, entrada, salida, choca_con_id, avisado_el | Flujo A |
| Configuración | clave, valor (correo del responsable, textos y horarios) | A mano |

## Archivos exportados

| Archivo | Contenido |
|---|---|
| [`flujo/flujo-a-entrada-reservaciones.json`](flujo/flujo-a-entrada-reservaciones.json) | Flujo A exportado de n8n 3.4.4 |
| [`flujo/flujo-b-avisos.json`](flujo/flujo-b-avisos.json) | Flujo B exportado de n8n |
| [`flujo/datos-prueba.md`](flujo/datos-prueba.md) | Los 12 correos de prueba y su resultado esperado |

Las credenciales de Gmail, Sheets y Calendar viven en n8n; el JSON solo guarda su nombre, nunca la contraseña ni el token (RNF3).

## Prueba del Flujo A

Prueba hecha el **5 de diciembre de 2026** en n8n Cloud, con el flujo publicado, enviando los 12 correos de [`datos-prueba.md`](flujo/datos-prueba.md) desde una cuenta distinta a la del hotel.

| # | Correo | Esperado | Obtenido | Pasa |
|---|---|---|---|---|
| 1 | BK-10234 · hab. 3 · 10→12 dic | Registrada | Registrada, con evento en el calendario | ✅ |
| 2 | HMX4521 · hab. 5 · 09→11 dic | Registrada | Registrada | ✅ |
| 3 | EX-778201 · hab. 9 · 12→14 dic | Registrada | Registrada | ✅ |
| 4 | HMX4522 · hab. 3 · 11→13 dic | Conflicto con la #1 | En Conflictos, choca con BK-10234; llegó el aviso al responsable | ✅ |
| 5 | EX-778202 · hab. 3 · 12→14 dic | Registrada (caso límite) | Registrada | ✅ |
| 6 | BK-10235 · hab. 15 | Error de datos | «habitación inexistente» | ✅ |
| 7 | HMX4523 · 15→13 dic | Error de datos | «la salida no es posterior a la entrada» | ✅ |
| 8 | EX-778203 · sin nombre | Error de datos | «falta huesped» | ✅ |
| 9 | BK-10236 · después de 3 errores | Registrada | Registrada | ✅ |
| 10 | HMX4524 · llega mañana | Registrada | Registrada (6→7 dic) | ✅ |
| 11 | EX-778204 · ya salió | Registrada | Registrada (2→4 dic) | ✅ |
| 12 | BK-10237 · llegada lejana | Registrada | Registrada (22→24 dic) | ✅ |

**Total:** 8 registradas, 1 conflicto y 3 errores de datos, igual a lo esperado. Las reservaciones 10, 11 y 12 quedan listas para probar el Flujo B.

### Problemas encontrados y cómo se corrigieron

| Problema | Causa | Corrección |
|---|---|---|
| Si llegaban varios correos en el mismo minuto, solo se registraba el primero | Los nodos Code leían solo el primer correo del lote | Nodo «Una por una» (Loop Over Items, lote de 1) |
| Los avisos del sistema podían volver a entrar como reservaciones | El disparador leía todos los correos de la bandeja | Filtro de Gmail `-from:me Plataforma Entrada Salida` |
| Correos con la fecha de salida cortada («2026») | El disparador tenía *Simplify* encendido y solo entregaba el resumen de Gmail | *Simplify* apagado: llega el cuerpo completo |
| Correos pegados con formato no se entendían | Espacios especiales y saltos de línea del HTML | Extraer datos limpia el texto antes de buscar las etiquetas |
| Otra automatización de la misma cuenta contestaba y marcaba como leídos los correos | Un activador de Apps Script de otro proyecto | Se desactivó ese activador |

## Supuestos

- Las plataformas mandan los datos con etiqueta al inicio de cada línea (`Habitación: 3`). Un correo sin etiquetas se marca «Error de datos» y se avisa al responsable.
- Las plataformas solo envían reservaciones con fechas futuras, porque no permiten reservar hacia atrás. El sistema no rechaza fechas pasadas; eso además permite probar la solicitud de reseña (RF7) con un huésped que ya salió.
- El traslape se revisa contra la hoja, no contra el calendario. La hoja es la fuente de verdad.
- El día de salida queda libre: una reservación que entra el mismo día que sale otra no es conflicto.

## Video

🎬 [Video de 2 minutos](#): se envía un correo de reservación, no se toca nada y se muestra el resultado en la hoja, el calendario y el aviso. *Se agrega al grabarlo.*
