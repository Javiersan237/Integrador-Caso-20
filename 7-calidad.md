# Misión 7 · Calidad

## Cómo se midió

> **Pendiente:** la medición con cronómetro todavía no se hace. Este apartado describe cómo se hará; los tiempos se llenan al terminarla.

El 6 de diciembre de 2026, uno del equipo hizo el proceso a mano con 5 reservaciones y el otro lo cronometró. Después se cronometró el proceso automatizado con las mismas 5 reservaciones, enviadas como correo a la cuenta del hotel.

### Las 5 reservaciones medidas

| # | Plataforma | Código | Habitación | Entrada → Salida |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |

### Tiempos

| # | A mano (min:seg) | Automatizado: del envío del correo a la fila en la hoja (min:seg) |
|---|---|---|
| 1 | pendiente | pendiente |
| 2 | pendiente | pendiente |
| 3 | pendiente | pendiente |
| 4 | pendiente | pendiente |
| 5 | pendiente | pendiente |
| **Promedio** | pendiente | pendiente |

## Indicadores

| Indicador | Antes (a mano) | Después (automatizado) | Cómo se midió |
|---|---|---|---|
| Tiempo por reservación (registrar, revisar traslape y anotar en el calendario) | pendiente | pendiente | Cronómetro, promedio de las 5 reservaciones |
| Errores (reservaciones mal capturadas o traslapes que pasan) | pendiente | pendiente | Se comparan las 5 filas con los correos originales |
| Propio del caso: avisos al huésped enviados a tiempo (instrucciones 48 h antes y reseña al salir) | pendiente | pendiente | Revisión de las columnas `instrucciones_enviadas` y `resena_pedida` |

## Prueba de cada requisito

Las pruebas del Flujo A son las del 5 de diciembre y las del Flujo B las del 6 de diciembre de 2026, descritas en [`6-flujo.md`](6-flujo.md). Los datos de entrada son los correos de [`flujo/datos-prueba.md`](flujo/datos-prueba.md).

| Prueba | Requisito | Datos de entrada | Esperado | Obtenido | Pasa |
|---|---|---|---|---|---|
| P1 | RF1 · Detectar cada correo | Los 12 correos de prueba de Booking, Airbnb y Expedia | Los 10 o más correos se procesan sin que nadie intervenga | Los 12 se procesaron: 8 registradas, 1 conflicto y 3 errores de datos (6-flujo.md, prueba del Flujo A) | ✅ |
| P2 | RF2 · Extraer los 7 datos | Los 12 correos de prueba | Los 7 datos guardados coinciden con los del correo | Se compararon las 11 filas de Reservaciones y la de Conflictos con los correos: plataforma, código, huésped, correo, habitación, entrada y salida coinciden en todas (revisado el 6 dic) | ✅ |
| P3 | RF3 · Validar los datos | Correos 6 (habitación 15), 7 (fechas al revés) y 8 (sin nombre), luego el 9 | Los 3 quedan «Error de datos», el responsable recibe 3 avisos y el 9 sí se registra | Los 3 quedaron «Error de datos» con su motivo y el 9 se registró (6-flujo.md, pruebas 6 a 9). Que llegaron los 3 avisos de error: pendiente de confirmar | ⚠️ |
| P4 | RF4 · Rechazar traslape | Correo 4 (hab. 3, 11→13) y correo 5 (hab. 3, 12→14) con la hab. 3 ocupada del 10 al 12 | El 4 no se registra, queda en Conflictos y llega el aviso; el 5 sí se registra | El 4 quedó en Conflictos con `choca_con_id` = BK-10234 y llegó el aviso; el 5 se registró (6-flujo.md, pruebas 4 y 5) | ✅ |
| P5 | RF5 · Evento en el calendario | Las 8 reservaciones registradas | Cada «Registrada» tiene su evento con habitación, huésped, plataforma y fechas | Las 8 tienen id de evento guardado en `evento_calendario`. Revisar en el calendario que los datos de cada evento coincidan: pendiente | ⚠️ |
| P6 | RF6 · Instrucciones 48 h antes | HMX4524 (llega el 6 dic) y BK-10237 (llega el 22 dic) | La de 48 h recibe un solo correo de instrucciones; la lejana no recibe nada | HMX4524 recibió las instrucciones y quedó marcada; BK-10237 no recibió nada (6-flujo.md, pruebas 1 y 3 del Flujo B). Prueba con ejecución manual; con el flujo publicado corre cada 30 min | ✅ |
| P7 | RF7 · Solicitud de reseña | EX-778204 (salió el 4 dic) | Recibe un solo correo de reseña; al volver a correr no se envía otro | Recibió la reseña; en la segunda ejecución salieron 0 avisos (6-flujo.md, pruebas 2 y 4 del Flujo B) | ✅ |
| P8 | RF8 · Corre en la nube | Un correo enviado desde un celular, con las dos computadoras apagadas | Queda registrado en la hoja y en el calendario | pendiente | pendiente |
| P9 | RNF1 · Reporte diario | La hoja del 6 dic, con `hora_reporte` = hora actual | Llega un correo con los conteos del día y coinciden con la hoja | Llegó «Reporte diario · 2026-12-06» con registradas 0, traslapes 0, errores 0, instrucciones 1 y reseñas 1, igual que la hoja (6-flujo.md, prueba 5 del Flujo B). Que llegue solo a las 20:00 con el flujo publicado: pendiente | ⚠️ |
| P10 | RNF2 · Registro en máximo 5 min | 5 correos cronometrados | Ninguno tarda más de 5 minutos en aparecer en la hoja | pendiente (sale de la tabla de tiempos automatizados) | pendiente |
| P11 | RNF3 · Sin credenciales en el repositorio | Búsqueda de «password», «token» y «key» en todos los archivos | No aparece ninguna credencial | Solo aparecen en el texto de 3-requisitos.md y 6-flujo.md que explica la regla. Los JSON guardan las credenciales solo con su `id` y su nombre. Tampoco hay correos reales: solo `@example.com` (revisado el 6 dic) | ✅ |

## Revisión de código

Javier revisó el Flujo B y Yordi revisó el Flujo A.

| Revisión | Sí / No | Dónde (archivo y línea) | Commit de la corrección |
|---|---|---|---|
| Hay lógica repetida en dos o más lugares | pendiente | | |
| Hay archivos o código que no se usan | pendiente | | |
| Las versiones del archivo coinciden con la ficha del stack | pendiente | | |
| Hay páginas web, HTML o archivos de interfaz que el proyecto no pide | pendiente | | |
| Hay contraseñas o datos fijos escritos dentro del código | pendiente | | |
