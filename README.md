# Hotel Catorce · Caso 20

**Hotel Catorce** es un hotel pequeño en Real de Catorce, San Luis Potosí. Recibe sus reservaciones por correo
desde varias plataformas de reservas.

## El proceso que se automatiza

1. **Llega una reservación por correo** desde una plataforma → se registra sola en el calendario del hotel.
2. **48 horas antes de la llegada** → el huésped recibe las instrucciones para llegar y hacer su check-in.
3. **Al salir** → se le pide al huésped una reseña de su estancia.

**Restricción:** la misma habitación puede llegar reservada por dos plataformas en fechas que se traslapan.
El sistema la detecta y avisa al responsable en lugar de registrar las dos.

Todo corre en la nube, sin la computadora encendida.

## Equipo

| Integrante | Rol |
|---|---|
| Javier Aram Ortega Cortez | Flujo A: reservaciones, validación y traslapes |
| Yordi Hernandez Coronado  | Flujo B: instrucciones, reseñas y reporte diario |

## Video

🎬 [Video de 2 minutos del proceso funcionando](https://drive.google.com/file/d/1PFZqX0hfsdSnabP8ramB9sMATKdrULRD/view?usp=drive_link)

## Resultados

| Indicador | A mano | Automatizado |
|---|---|---|
| Tiempo por reservación | 8:56 min | 1:00 min |
| Errores de captura | Claves y correos ilegibles que hubo que corregir | 0 en las 5 reservaciones medidas; el traslape se detectó y se avisó al responsable |
| Avisos al huésped | Escritos uno por uno, más lento | Salen solos y a tiempo |

La medición, la prueba de cada requisito y la revisión de código están en [7-calidad.md](7-calidad.md).

## Herramientas

n8n Cloud (flujos A y B) · Gmail · Google Calendar · Google Sheets. Los flujos exportados están en [/flujo](flujo/).

## Contenido

| Misión | Archivo |
|---|---|
| 2. El negocio | [2-negocio.md](2-negocio.md) |
| 3. Requisitos | [3-requisitos.md](3-requisitos.md) |
| 4. Los planos | [4-planos.md](4-planos.md) |
| 5. Las herramientas | [5-herramientas.md](5-herramientas.md) |
| 6. Prueba de funcionamiento | [6-flujo.md](6-flujo.md) · [/flujo](flujo/) |
| 7. Calidad | [7-calidad.md](7-calidad.md) |
