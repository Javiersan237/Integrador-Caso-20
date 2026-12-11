# Misión 4 · Los planos

## Diagrama de casos de uso

Los **actores** son quienes están fuera del sistema: tres personas o empresas y un sistema externo (el reloj que dispara el Flujo B). Cada óvalo dentro del recuadro es algo que el sistema hace por ellos.

```mermaid
flowchart LR
    PLAT["🏢 Plataforma de reservas<br/>(Booking, Airbnb, Expedia)"]
    RELOJ["⏰ Reloj<br/>(cada 30 minutos)"]
    HUESPED["👤 Huésped"]
    RESP["👤 Responsable del hotel"]

    subgraph SISTEMA["Sistema de reservaciones · Hotel Catorce"]
        CU1(["CU1 · Recibir reservación"])
        CU2(["CU2 · Extraer y validar datos"])
        CU3(["CU3 · Detectar traslape"])
        CU4(["CU4 · Registrar en hoja y calendario"])
        CU5(["CU5 · Avisar al responsable"])
        CU6(["CU6 · Enviar instrucciones de llegada"])
        CU7(["CU7 · Solicitar reseña"])
        CU8(["CU8 · Enviar reporte diario"])
    end

    PLAT --> CU1
    CU1 -. incluye .-> CU2
    CU2 -. incluye .-> CU3
    CU3 -. incluye .-> CU4
    CU2 -. si hay error .-> CU5
    CU3 -. si hay traslape .-> CU5
    CU4 -. si falla el calendario .-> CU5
    CU5 --> RESP

    RELOJ --> CU6
    RELOJ --> CU7
    RELOJ --> CU8
    CU6 --> HUESPED
    CU7 --> HUESPED
    CU8 --> RESP
```

| Caso de uso | Qué hace | Actor |
|---|---|---|
| CU1 · Recibir reservación | Detecta cada correo de reservación que llega a la cuenta del hotel | Plataforma de reservas |
| CU2 · Extraer y validar datos | Saca los datos del correo y revisa que no falte nada, que la habitación exista, que las fechas sean reales, que la salida sea después de la entrada y que el correo del huésped tenga forma de correo | Plataforma de reservas |
| CU3 · Detectar traslape | Revisa si la habitación ya está reservada en fechas que se enciman | Plataforma de reservas |
| CU4 · Registrar en hoja y calendario | Guarda la reservación en la hoja y crea su evento en el calendario; si el calendario falla, la marca «SIN EVENTO» y avisa al responsable (CU5) | Plataforma de reservas |
| CU5 · Avisar al responsable | Manda un correo cuando hay un error de datos, un traslape, un evento que no se pudo crear o una fecha no válida en la hoja | Responsable del hotel |
| CU6 · Enviar instrucciones de llegada | Manda las instrucciones 48 h antes de la entrada | Reloj, Huésped |
| CU7 · Solicitar reseña | Pide una reseña cuando el huésped ya salió | Reloj, Huésped |
| CU8 · Enviar reporte diario | Manda al responsable el resumen del día | Reloj, Responsable del hotel |

## Diagrama de clases

Cada clase corresponde a una pestaña de la hoja «Hotel Catorce · Reservaciones» o a un tipo de correo que manda el sistema.

```mermaid
classDiagram
    class Reservacion {
        +id
        +plataforma
        +codigoPlataforma
        +huesped
        +correoHuesped
        +habitacion
        +entrada
        +salida
        +estado
        +eventoCalendario
        +instruccionesEnviadas
        +resenaPedida
        +recibidaEl
        +errores
        +extraerDeCorreo(texto)
        +validar()
        +chocaCon(otra)
        +registrar()
        +marcarInstrucciones()
        +marcarResena()
        +marcarError(motivo)
    }

    class Habitacion {
        +numero
        +tipo
        +capacidad
        +existe(numero)
    }

    class Conflicto {
        +recibidaEl
        +plataforma
        +codigoPlataforma
        +huesped
        +correoHuesped
        +habitacion
        +entrada
        +salida
        +chocaConId
        +avisadoEl
        +registrar()
    }

    class Aviso {
        +tipo
        +destinatario
        +asunto
        +texto
        +armarTexto(plantilla, reservacion)
        +armarReporte(reservaciones, conflictos)
        +enviar()
    }

    class Configuracion {
        +clave
        +valor
        +obtener(clave)
        +marcarReporte(fecha)
    }

    Reservacion "*" --> "1" Habitacion : ocupa
    Conflicto "*" --> "1" Reservacion : choca con
    Aviso ..> Reservacion : usa sus datos
    Aviso ..> Configuracion : toma textos y horarios
```

| Clase | Qué representa | Dónde vive |
|---|---|---|
| Reservacion | Una reservación que llega por correo | Pestaña Reservaciones |
| Habitacion | Una de las 14 habitaciones del hotel | Pestaña Habitaciones |
| Conflicto | Una reservación rechazada por traslape, con sus 7 datos, y la reservación contra la que chocó | Pestaña Conflictos |
| Aviso | Un correo que manda el sistema: instrucciones, reseña, error, conflicto o reporte | Se arma y se envía en n8n (no se guarda) |
| Configuracion | Un ajuste que se puede cambiar sin tocar el flujo (horas, hora del reporte, textos) y la fecha del último reporte enviado | Pestaña Configuración |


## Tabla de trazabilidad

Cada requisito de `3-requisitos.md` con el caso de uso que lo cumple, las clases que usa y el paso del flujo en n8n. Actualizada el 9 dic 2026 con los flujos corregidos y con el intercambio de RF8 (ahora reporte diario) y RNF1 (ahora funcionamiento en la nube).

| Requisito | Caso de uso | Clase | Paso del flujo (nodo de n8n) |
|---|---|---|---|
| RF1 · Detectar cada correo | CU1 · Recibir reservación | Reservacion | Flujo A · 1. Gmail Trigger (filtro `-from:me {Plataforma Reservación Reservacion Reserva}`) → Loop «Una por una» |
| RF2 · Extraer los 7 datos | CU2 · Extraer y validar datos | Reservacion, Conflicto | Flujo A · 2. Code «Extraer datos» → Sheets «Agregar reservación», «Agregar error» o «Agregar a Conflictos» (los 7 datos en las tres) |
| RF3 · Validar los datos | CU2 · Extraer y validar datos, CU5 · Avisar al responsable | Reservacion, Habitacion, Aviso | Flujo A · 3. Code «Validar» → IF «¿Datos válidos?» → Gmail «Aviso de error» |
| RF4 · Rechazar traslape (restricción) | CU3 · Detectar traslape, CU5 · Avisar al responsable | Reservacion, Conflicto, Aviso | Flujo A · 4. Google Sheets «Leer registradas» → Code «Revisar traslape» → IF «¿Choca?» → Google Sheets «Agregar a Conflictos» → Gmail «Aviso de conflicto» |
| RF5 · Crear evento en el calendario | CU4 · Registrar en hoja y calendario, CU5 · Avisar al responsable | Reservacion, Aviso | Flujo A · 5. Google Sheets «Agregar reservación» → Google Calendar «Crear evento» → «Guardar id del evento»; si falla: «Marcar sin evento» → Gmail «Aviso sin evento» |
| RF6 · Instrucciones 48 h antes | CU6 · Enviar instrucciones de llegada | Reservacion, Aviso, Configuracion | Flujo B · Cada 30 minutos → Leer configuración → Leer reservaciones → Leer conflictos → Code «Revisar hoja» → Gmail «Enviar correo» → IF «¿Es el reporte?» (no) → Sheets «Marcar fila» |
| RF7 · Solicitud de reseña | CU7 · Solicitar reseña | Reservacion, Aviso, Configuracion | Flujo B · Code «Revisar hoja» (rama de reseña) → Gmail «Enviar correo» → Sheets «Marcar fila» |
| RF8 · Reporte diario | CU8 · Enviar reporte diario | Aviso, Configuracion, Reservacion, Conflicto | Flujo B · Code «Revisar hoja» (rama del reporte, desde `hora_reporte` y si `ultimo_reporte` no es hoy) → Gmail «Enviar correo» → IF «¿Es el reporte?» (sí) → Sheets «Marcar reporte» |
| RNF1 · Corre en la nube | Todos | Todas | n8n Cloud (los dos flujos publicados; ejecuciones en modo *Trigger*) |
| RNF2 · Registro en máximo 5 min | CU1 a CU5 | Reservacion | Flujo A completo: el Gmail Trigger revisa cada minuto, pero el tiempo total también incluye la entrega del correo y la ejecución hasta el último paso (evento, conflicto o aviso de error) |
| RNF3 · Sin credenciales en el repo | Todos | Configuracion | Credenciales de n8n (fuera del repo) |

**Comprobación:**
- Ningún requisito sin caso de uso: los 8 RF y los 3 RNF tienen al menos uno.
- Ninguna clase sin requisito: Reservacion (RF1 a RF8, RNF1, RNF2), Habitacion (RF3), Conflicto (RF2, RF4, RF8), Aviso (RF3 a RF8), Configuracion (RF6, RF7, RF8, RNF3).
