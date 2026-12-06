# Misión 4 · Los planos

## Diagrama de casos de uso

Los **actores** son quienes están fuera del sistema: tres personas o empresas y un sistema externo (el reloj que dispara el Flujo B). Cada óvalo dentro del recuadro es algo que el sistema hace por ellos.

```mermaid
flowchart LR
    PLAT["🏢 Plataforma de reservas<br/>(Booking, Airbnb, Expedia)"]
    RELOJ["⏰ Reloj<br/>(cada 30 min y una vez al día)"]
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
| CU2 · Extraer y validar datos | Saca los datos del correo y revisa que la habitación exista, que la salida sea después de la entrada y que no falte nada | Plataforma de reservas |
| CU3 · Detectar traslape | Revisa si la habitación ya está reservada en fechas que se enciman | Plataforma de reservas |
| CU4 · Registrar en hoja y calendario | Guarda la reservación en la hoja y crea su evento en el calendario | Plataforma de reservas |
| CU5 · Avisar al responsable | Manda un correo cuando hay un error de datos o un traslape | Responsable del hotel |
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
        +extraerDeCorreo(texto)
        +validar()
        +chocaCon(otra)
        +registrar()
        +marcarInstrucciones()
        +marcarResena()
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
| Conflicto | Una reservación rechazada por traslape y la reservación contra la que chocó | Pestaña Conflictos |
| Aviso | Un correo que manda el sistema: instrucciones, reseña, error, conflicto o reporte | Se arma y se envía en n8n (no se guarda) |
| Configuracion | Un ajuste que se puede cambiar sin tocar el flujo (horas, hora del reporte, textos) | Pestaña Configuración |


## Tabla de trazabilidad

Cada requisito de `3-requisitos.md` con el caso de uso que lo cumple, las clases que usa y el paso del flujo en n8n. Los nombres de los nodos se ajustan cuando cada flujo quede construido.

| Requisito | Caso de uso | Clase | Paso del flujo (nodo de n8n) |
|---|---|---|---|
| RF1 · Detectar cada correo | CU1 · Recibir reservación | Reservacion | Flujo A · 1. Gmail Trigger |
| RF2 · Extraer los 7 datos | CU2 · Extraer y validar datos | Reservacion | Flujo A · 2. Code «Extraer datos» |
| RF3 · Validar los datos | CU2 · Extraer y validar datos, CU5 · Avisar al responsable | Reservacion, Habitacion, Aviso | Flujo A · 3. Code «Validar» → IF «¿Datos válidos?» → Gmail «Aviso de error» |
| RF4 · Rechazar traslape (restricción) | CU3 · Detectar traslape, CU5 · Avisar al responsable | Reservacion, Conflicto, Aviso | Flujo A · 4. Google Sheets «Leer registradas» → Code «Revisar traslape» → IF «¿Choca?» → Google Sheets «Agregar a Conflictos» → Gmail «Aviso de conflicto» |
| RF5 · Crear evento en el calendario | CU4 · Registrar en hoja y calendario | Reservacion | Flujo A · 5. Google Sheets «Agregar reservación» → Google Calendar «Crear evento» |
| RF6 · Instrucciones 48 h antes | CU6 · Enviar instrucciones de llegada | Reservacion, Aviso, Configuracion | Flujo B · Cada 30 minutos → Leer configuración → Leer reservaciones → Code «Elegir avisos» → Gmail «Enviar aviso» → Sheets «Marcar aviso» |
| RF7 · Solicitud de reseña | CU7 · Solicitar reseña | Reservacion, Aviso, Configuracion | Flujo B · Code «Elegir avisos» (rama de reseña) → Gmail «Enviar aviso» → Sheets «Marcar aviso» |
| RF8 · Corre en la nube | Todos | Todas | n8n Cloud (los dos flujos activos) |
| RNF1 · Reporte diario | CU8 · Enviar reporte diario | Aviso, Configuracion, Reservacion, Conflicto | Flujo B · Cada hora → Leer configuración (reporte) → Leer reservaciones (reporte) → Leer conflictos → Code «Armar reporte» → Gmail «Enviar reporte» |
| RNF2 · Registro en máximo 5 min | CU1 · Recibir reservación | Reservacion | Flujo A · 1. Gmail Trigger (intervalo de revisión) |
| RNF3 · Sin credenciales en el repo | Todos | Configuracion | Credenciales de n8n (fuera del repo) |

**Comprobación:**
- Ningún requisito sin caso de uso: los 8 RF y los 3 RNF tienen al menos uno.
- Ninguna clase sin requisito: Reservacion (RF1 a RF8), Habitacion (RF3), Conflicto (RF4, RNF1), Aviso (RF3, RF4, RF6, RF7, RNF1), Configuracion (RF6, RF7, RNF1, RNF3).
