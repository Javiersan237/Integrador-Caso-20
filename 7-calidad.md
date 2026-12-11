# Misión 7 · Calidad

## Cómo se midió

Uno del equipo hace el proceso con 5 reservaciones y el otro lo cronometra con el cronómetro del celular (resolución: 1 segundo). Las dos formas se miden **hasta el mismo punto final**, el último paso de cada caso:

| Caso | Punto final a mano | Punto final automatizado |
|---|---|---|
| Reservación normal | Queda apuntada en el calendario | Aparece el evento en Google Calendar |
| Traslape | Se decide no registrarla y se avisa al responsable | Llega el aviso de conflicto al responsable |
| Error de datos | Se detecta el error y se avisa al responsable | Llega el aviso de error al responsable |

**A mano (6 dic 2026):** leer el correo, anotar los datos, revisar que la habitación no esté ocupada en esas fechas y apuntarla en el calendario (o avisar si choca o le falta algo).
**Automatizado (ronda 2, ⏳ dic 2026):** con el Flujo A publicado, desde que se pulsa «Enviar» en el correo hasta el punto final de la tabla. Se usan las mismas 5 reservaciones con fechas nuevas.

### Las 5 reservaciones medidas

| # | Plataforma | Código | Habitación | Qué se prueba | Punto final |
|---|---|---|---|---|---|
| 1 | Booking | BK-10240 | 4 | Reservación normal | Evento en el calendario |
| 2 | Airbnb | HMX4530 | 6 | Reservación normal | Evento en el calendario |
| 3 | Expedia | EX-778210 | 8 | Reservación normal | Evento en el calendario |
| 4 | Airbnb | HMX4531 | 4 | Traslape con BK-10240 (misma habitación y fechas) | Aviso de conflicto |
| 5 | Airbnb | HMX4532 | 7 | Fechas al revés | Aviso de error |

### Tiempos observados

| # | A mano (min:seg) | Automatizado (min:seg) |
|---|---|---|
| 1 | 9:22 | ⏳ |
| 2 | 9:11 | ⏳ |
| 3 | 8:40 | ⏳ |
| 4 | 8:46 | ⏳ |
| 5 | 8:41 | ⏳ |
| **Promedio** | **8:56 (536 s)** | **⏳** |

Reducción = (536 s − promedio automatizado) ÷ 536 s = **⏳ %**.

> En la primera medición (6 dic) el tiempo automatizado se tomó solo hasta la fila de la hoja (1:00 en las 5). La revisión del docente señaló que no era el mismo punto final que a mano; por eso se volvió a medir hasta el evento o el aviso.

## Indicadores

| Indicador | Cómo se cuenta | Antes (a mano) | Después (automatizado) |
|---|---|---|---|
| Tiempo por reservación | Promedio de las 5, mismo punto final | 8:56 | ⏳ |
| Errores de captura | Datos mal guardados ÷ datos guardados. Cada reservación tiene 7 datos: 5 × 7 = **35**. Un dato es error si no coincide letra por letra con el correo | ⏳ de 35 | ⏳ de 35 |
| Traslapes que se escapan | Traslapes registrados como reservación ÷ traslapes enviados | ⏳ de 1 | ⏳ de 1 |
| Propio del caso: avisos a tiempo | Avisos que llegaron en su ventana (instrucciones: entre 48 h y 0 h antes de la entrada; reseña: máximo 30 min después de que toca) ÷ avisos que tocaban, en las rondas 1 y 2 | ⏳ de ⏳ | ⏳ de ⏳ |

**Lo que falló durante las pruebas automatizadas y cómo se corrigió:**

- **Flujo A:** algunos correos no se leyeron bien porque, al copiarlos y pegarlos para enviarlos, el texto llevaba caracteres ocultos y Gmail convierte la dirección de correo en un enlace. Se ajustó el nodo «Extraer datos». Después de la revisión del docente: el filtro del disparador ya no deja fuera los correos sin `Entrada`/`Salida`, Validar rechaza fechas imposibles y correos sin @, Conflictos guarda los 7 datos y hay ruta de error si Calendar falla.
- **Flujo B:** el reporte diario no siempre llegaba por un error de configuración (commits `2378e7c`, `ccfeed1` y `f9c640f`). Después de la revisión: un solo reloj y un solo nodo Code (sin lógica repetida), una fecha no válida ya no detiene el lote y el reporte guarda `ultimo_reporte` para no repetirse.

## Prueba de cada requisito

Ronda 1: Flujo A el 5 dic y Flujo B el 6 dic de 2026. Ronda 2: flujos corregidos, publicados y **sin ejecución manual** (⏳ dic 2026). Todo está en [`6-flujo.md`](6-flujo.md); los correos, en [`flujo/datos-prueba.md`](flujo/datos-prueba.md). Las capturas del historial de ejecuciones de n8n están en el issue de entrega.

| Prueba | Requisito | Datos de entrada | Esperado | Obtenido | Pasa |
|---|---|---|---|---|---|
| P1 | RF1 · Detectar cada correo | Correos 1–12 y 13 (sin `Salida`) | Todos se procesan sin que nadie intervenga; el 13 entra y queda «Error de datos» | Ronda 1: los 12 se procesaron (8 registradas, 1 conflicto, 3 errores). Ronda 2: ⏳ | ⏳ |
| P2 | RF2 · Extraer los 7 datos | Correos 1–12 y 16–17 | Registradas y traslapes: los 7 datos coinciden con el correo. Errores: los datos presentes coinciden y el faltante queda vacío con su motivo | Ronda 1: las 8 registradas coinciden en los 7 datos. Errores 6, 7 y 8: ⏳ revisar en la hoja que los datos presentes coinciden (en el #8 el huésped debe estar vacío, con «falta huesped»). La fila de Conflictos de la ronda 1 **no** guardaba huésped ni correo (se corrigió el mapeo). Ronda 2: el traslape 16/17 guarda los 7 datos ⏳ | ⏳ |
| P3 | RF3 · Validar los datos | Correos 6, 7, 8, 13, 14 y 15, después el 9 | Los 6 quedan «Error de datos» con su motivo, 6 avisos al responsable, y el 9 se registra | Ronda 1: 6, 7 y 8 correctos y el 9 se registró. Ronda 2 (13, 14, 15): ⏳ | ⏳ |
| P4 | RF4 · Rechazar traslape | Correos 4 y 5 (hab. 3); 16 y 17 enviados al mismo tiempo | El 4 a Conflictos con aviso y el 5 registrado; de 16 y 17, uno registrado y el otro en Conflictos | Ronda 1: el 4 quedó en Conflictos con `choca_con_id` = BK-10234 y aviso; el 5 se registró. Ronda 2: ⏳ | ⏳ |
| P5 | RF5 · Evento en el calendario | Todas las reservaciones registradas | Cada «Registrada» tiene su evento con habitación, huésped, plataforma y fechas | Ronda 1: las 8 tienen su evento y coinciden. Ronda 2: ⏳ | ⏳ |
| P6 | RF6 · Instrucciones 48 h antes | Correo 18 (llega mañana) y BK-10237 (llegada lejana) | Instrucciones en máximo 30 min **sin ejecución manual**, una sola vez; la lejana no recibe nada | Ronda 1 fue con ejecución manual (no cuenta para este criterio). Ronda 2: ⏳ (hora del correo y ejecución en modo *Trigger*) | ⏳ |
| P7 | RF7 · Solicitud de reseña | Correo 19 (salió ayer) | Reseña en máximo 30 min sin ejecución manual; en las vueltas siguientes no se repite | Ronda 1 (manual): recibió la reseña y la segunda vuelta sacó 0 avisos. Ronda 2: ⏳ | ⏳ |
| P8 | RF8 · Reporte diario | La hoja del día, `hora_reporte` = 20, flujo publicado, sin tocar nada | Un solo reporte entre 20:00 y 20:30 con los conteos de la hoja; `ultimo_reporte` = hoy | Ronda 1: se probó cambiando la hora a las 11:07 (prueba del contenido, no del horario). Ronda 2: ⏳ (hora de llegada y conteos) | ⏳ |
| P9 | RNF1 · Corre en la nube | Un correo enviado desde un celular, con las dos computadoras apagadas | Queda en la hoja y en el calendario; la ejecución aparece en modo *Trigger* | ⏳ (captura del historial de ejecuciones con la hora) | ⏳ |
| P10 | RNF2 · Máximo 5 min | Las 5 reservaciones cronometradas | Ninguna tarda más de 5 min hasta su punto final | ⏳ (tabla de tiempos) | ⏳ |
| P11 | RNF3 · Sin credenciales en el repositorio | Búsqueda de «password», «token», «key» y direcciones de correo en todos los archivos | Ninguna credencial ni correo real | Los JSON guardan cada credencial solo con su `id` y su nombre (no son claves). El correo fijo de «Enviar reporte» se quitó en `b940804`. Solo hay correos `@example.com`. Se repite la búsqueda con los JSON corregidos: ⏳ | ⏳ |

## Revisión de código

Javier revisó el Flujo B y Yordi revisó el Flujo A.

| Revisión | Sí / No | Dónde (archivo y nodo) | Commit de la corrección |
|---|---|---|---|
| Hay lógica repetida en dos o más lugares | Sí (corregida) | `flujo/flujo-b-avisos.json`: la lectura de la configuración y la función `iso()` estaban copiadas en «Elegir avisos» y «Armar reporte», y las lecturas de la hoja estaban dos veces, una por cada reloj | Se juntaron en un solo reloj, una sola cadena de lecturas y un solo nodo Code («Revisar hoja»); un solo nodo Gmail para todos los correos. Commit: `89dd8e3` |
| Hay archivos o código que no se usan | No | Todos los nodos de los dos flujos están conectados | — |
| Las versiones del archivo coinciden con la ficha del stack | Sí | Los JSON guardan la versión de cada nodo (`typeVersion`: Code 2, Sheets 4.5, Gmail 2.1, Calendar 1.3, If 2.2…) y coinciden con la ficha de `5-herramientas.md`. La versión de la plataforma no viene en el JSON: se comprobó en n8n Cloud, Ayuda → Acerca de n8n | — |
| Hay páginas web, HTML o archivos de interfaz que el proyecto no pide | No | Los correos se envían como texto (`emailType: text`). El Flujo A solo lee el HTML del correo que llega, para quitarle las etiquetas | — |
| Hay contraseñas o datos fijos escritos dentro del código | Sí | «Enviar reporte» tenía el correo del hotel escrito (corregido: sale de Configuración). Siguen fijas la hora de entrada (15:00), la de salida (12:00) y los asuntos de los correos en «Revisar hoja» | `b940804`. Horas y asuntos se dejan fijos porque son reglas del hotel que no cambian; si cambian, se pasan a Configuración |
| El flujo se detiene si una fila trae un dato malo | Sí (corregida) | «Elegir avisos» lanzaba un error y detenía el lote con una fecha que no se entendía | «Revisar hoja» aparta la fila, anota el motivo y sigue con las demás. Commit: ⏳ |
