# Misión 7 · Calidad

## Cómo se midió

El 6 de diciembre de 2026, uno del equipo hizo el proceso a mano con 5 reservaciones y el otro lo cronometró. Hacerlo a mano significa leer el correo, anotar los datos de la reservación, revisar que la habitación no esté ocupada en esas fechas y apuntarla en el calendario. Después se cronometró el proceso automatizado con las mismas 5 reservaciones, enviadas como correo a la cuenta del hotel: desde que se envía el correo hasta que la fila aparece en la hoja.

### Las 5 reservaciones medidas

| # | Plataforma | Código | Habitación | Entrada → Salida | Qué se prueba |
|---|---|---|---|---|---|
| 1 | Booking | BK-10240 | 4 | 7 dic → 9 dic | Reservación normal |
| 2 | Airbnb | HMX4530 | 6 | 7 dic → 9 dic | Reservación normal |
| 3 | Expedia | EX-778210 | 8 | 7 dic → 9 dic | Reservación normal |
| 4 | Airbnb | HMX4531 | 4 | 7 dic → 9 dic | Traslape con BK-10240 (misma habitación y fechas) |
| 5 | Airbnb | HMX4532 | 7 | 9 dic → 7 dic | Fechas al revés (debe quedar «Error de datos») |

### Tiempos

| # | A mano (min:seg) | Automatizado: del envío del correo a la fila en la hoja (min:seg) |
|---|---|---|
| 1 | 9:22 | 1:00 |
| 2 | 9:11 | 1:00 |
| 3 | 8:40 | 1:00 |
| 4 | 8:46 | 1:00 |
| 5 | 8:41 | 1:00 |
| **Promedio** | **8:56** | **1:00** |

El proceso automatizado tarda cerca de 1 minuto porque el disparador de Gmail en n8n revisa el buzón cada minuto. Es **8 minutos menos por reservación (89 % menos tiempo)**, y además nadie tiene que estar frente a la computadora.

## Indicadores

| Indicador | Antes (a mano) | Después (automatizado) | Cómo se midió |
|---|---|---|---|
| Tiempo por reservación (registrar, revisar traslape y anotar en el calendario) | 8:56 en promedio | 1:00 en promedio | Cronómetro, promedio de las 5 reservaciones |
| Errores (reservaciones mal capturadas o traslapes que pasan) | Sí hubo: algunas claves y correos quedaron con letra ilegible y se tuvieron que corregir al final | 0 en los datos guardados: el traslape de HMX4531 se detectó y las fechas al revés de HMX4532 quedaron como «Error de datos» | Se comparan las 5 filas con los correos originales |
| Propio del caso: avisos al huésped enviados a tiempo (instrucciones 48 h antes y reseña al salir) | Se mandaron todos, pero escritos a mano uno por uno y más lento | Todos a tiempo, sin que nadie los escriba | Revisión de las columnas `instrucciones_enviadas` y `resena_pedida` |

**Lo que falló durante las pruebas automatizadas y cómo se corrigió:**

- **Flujo A:** algunos correos no se leyeron bien porque, al copiarlos y pegarlos para enviarlos, el texto llevaba caracteres ocultos (sangrías y espacios invisibles), y porque Gmail convierte la dirección de correo en un enlace. Se ajustó el nodo «Extraer datos» y los correos de prueba se enviaron en texto plano.
- **Flujo B:** el reporte diario no siempre llegaba por un error de configuración. Se corrigió en los commits `2378e7c`, `ccfeed1` y `f9c640f`.

## Prueba de cada requisito

Las pruebas del Flujo A son las del 5 de diciembre y las del Flujo B las del 6 de diciembre de 2026, descritas en [`6-flujo.md`](6-flujo.md). Los datos de entrada son los correos de [`flujo/datos-prueba.md`](flujo/datos-prueba.md) y las 5 reservaciones de la medición.

| Prueba | Requisito | Datos de entrada | Esperado | Obtenido | Pasa |
|---|---|---|---|---|---|
| P1 | RF1 · Detectar cada correo | Los 12 correos de prueba de Booking, Airbnb y Expedia | Los 10 o más correos se procesan sin que nadie intervenga | Los 12 se procesaron: 8 registradas, 1 conflicto y 3 errores de datos (6-flujo.md, prueba del Flujo A) | ✅ |
| P2 | RF2 · Extraer los 7 datos | Los 12 correos de prueba | Los 7 datos guardados coinciden con los del correo | Se compararon las 11 filas de Reservaciones y la de Conflictos con los correos: plataforma, código, huésped, correo, habitación, entrada y salida coinciden en todas (revisado el 6 dic) | ✅ |
| P3 | RF3 · Validar los datos | Correos 6 (habitación 15), 7 (fechas al revés) y 8 (sin nombre), luego el 9 | Los 3 quedan «Error de datos», el responsable recibe 3 avisos y el 9 sí se registra | Los 3 quedaron «Error de datos» con su motivo, llegaron los 3 avisos al responsable y el 9 se registró (6-flujo.md, pruebas 6 a 9) | ✅ |
| P4 | RF4 · Rechazar traslape | Correo 4 (hab. 3, 11→13) y correo 5 (hab. 3, 12→14) con la hab. 3 ocupada del 10 al 12 | El 4 no se registra, queda en Conflictos y llega el aviso; el 5 sí se registra | El 4 quedó en Conflictos con `choca_con_id` = BK-10234 y llegó el aviso; el 5 se registró (6-flujo.md, pruebas 4 y 5). En la medición, HMX4531 también se detectó como traslape de BK-10240 | ✅ |
| P5 | RF5 · Evento en el calendario | Las 8 reservaciones registradas | Cada «Registrada» tiene su evento con habitación, huésped, plataforma y fechas | Las 8 tienen su evento y se revisó en el calendario que la habitación, el huésped, la plataforma y las fechas coinciden | ✅ |
| P6 | RF6 · Instrucciones 48 h antes | HMX4524 (llega el 6 dic) y BK-10237 (llega el 22 dic) | La de 48 h recibe un solo correo de instrucciones; la lejana no recibe nada | HMX4524 recibió las instrucciones y quedó marcada; BK-10237 no recibió nada (6-flujo.md, pruebas 1 y 3 del Flujo B). Prueba con ejecución manual; con el flujo publicado corre cada 30 min | ✅ |
| P7 | RF7 · Solicitud de reseña | EX-778204 (salió el 4 dic) | Recibe un solo correo de reseña; al volver a correr no se envía otro | Recibió la reseña; en la segunda ejecución salieron 0 avisos (6-flujo.md, pruebas 2 y 4 del Flujo B) | ✅ |
| P8 | RF8 · Corre en la nube | Un correo enviado desde un celular, con las dos computadoras apagadas | Queda registrado en la hoja y en el calendario | Con las dos computadoras apagadas, el correo quedó registrado en la hoja y en el calendario | ✅ |
| P9 | RNF1 · Reporte diario | La hoja del día, con `hora_reporte` = 20 y el flujo publicado | Llega un correo con los conteos del día a las 20:00 y coinciden con la hoja | El reporte llegó solo a las 20:00 con los conteos de la hoja. Antes, a veces no llegaba por un error de configuración, corregido en `2378e7c`, `ccfeed1` y `f9c640f` | ✅ |
| P10 | RNF2 · Registro en máximo 5 min | Las 5 reservaciones cronometradas | Ninguna tarda más de 5 minutos en aparecer en la hoja | Las 5 aparecieron en la hoja en 1:00 (tabla de tiempos) | ✅ |
| P11 | RNF3 · Sin credenciales en el repositorio | Búsqueda de «password», «token», «key» y direcciones de correo en todos los archivos | No aparece ninguna credencial ni correo real | No hay contraseñas ni llaves: los JSON guardan las credenciales solo con su `id` y su nombre. El correo del hotel que estaba escrito en «Enviar reporte» se quitó (ver la revisión de código); ahora sale de la pestaña Configuración. Tampoco hay otros correos reales: solo `@example.com` | ✅ |

## Revisión de código

Javier revisó el Flujo B y Yordi revisó el Flujo A.

| Revisión | Sí / No | Dónde (archivo y línea) | Commit de la corrección |
|---|---|---|---|
| Hay lógica repetida en dos o más lugares | Sí | `flujo/flujo-b-avisos.json`: la lectura de la configuración y la función `iso()` están copiadas en «Elegir avisos» (línea 89) y en «Armar reporte» (línea 476); los nodos «Leer configuración» y «Leer reservaciones» también están dos veces, una por cada disparador | Se deja así: en n8n un nodo Code no puede usar funciones de otro, y cada disparador necesita sus propias lecturas. Está señalado con un comentario en «Armar reporte» |
| Hay archivos o código que no se usan | No | Todos los nodos de los dos flujos están conectados | — |
| Las versiones del archivo coinciden con la ficha del stack | Sí | Los dos JSON se exportaron de n8n 3.4.4, como dice la ficha de `5-herramientas.md`. El JSON no guarda la versión de n8n, solo la de cada nodo (Sheets 4.5, Gmail 2.1, Code 2) | — |
| Hay páginas web, HTML o archivos de interfaz que el proyecto no pide | No | Los correos se envían como texto (`emailType: text`). El Flujo A solo lee el HTML del correo que llega, para quitarle las etiquetas | — |
| Hay contraseñas o datos fijos escritos dentro del código | Sí | `flujo/flujo-b-avisos.json` línea 450: «Enviar reporte» tenía el correo del hotel escrito. Ahora usa `{{ $json.correo }}`, que trae `correo_responsable` de la pestaña Configuración. También están fijas la hora de entrada (15:00) y de salida (12:00) y los asuntos de los correos en «Elegir avisos» | Correo del reporte: corregido (commit «Flujo B: el reporte toma el correo de Configuración»). Horas y asuntos: se dejan fijos porque son reglas del hotel que no cambian; si cambian, se pasan a la pestaña Configuración |
