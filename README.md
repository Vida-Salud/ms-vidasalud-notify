# VidaSalud - Microservicio de Notificaciones

Consume los comandos que `ms-vidasalud-appointments` publica en RabbitMQ y los ejecuta: envía correos al paciente,
emite tickets de admisión, libera cupos y genera comprobantes. No expone API REST (solo Actuator).

| | |
| --- | --- |
| Puerto | 8092 (`/actuator/health/liveness` y `/actuator/health/readiness`) |
| Colas que consume | `q.cmd.email`, `q.cmd.admission`, `q.cmd.record` |
| DLQ (sin consumidor, TTL 24 h) | `q.cmd.email.dlq`, `q.cmd.admission.dlq`, `q.cmd.record.dlq` vía DLX `cmd.dead.dlx` |
| Contrato | `infra/docs/mensajes-v1.md` |

## Qué hace cada cola

| Cola | Bindings | `type` | Acción |
| --- | --- | --- | --- |
| `q.cmd.email` | `cmd.direct` (`email.send`), `cmd.topic` (`email.*`), `cmd.fanout` | `email.confirmada`, `email.llamado-box`, `email.cierre`, `email.cancelada`, `atencion.cancelada` | Envía el correo por SMTP (Mailpit en desarrollo) |
| `q.cmd.admission` | `cmd.direct` (`admission.ticket`), `cmd.topic` (`admission.#`), `cmd.fanout` | `admission.ticket`, `atencion.cancelada` | Emite el ticket de admisión o libera el cupo del box |
| `q.cmd.record` | `cmd.direct` (`record.gen`), `cmd.topic` (`record.*`) | `record.gen` | Genera el comprobante de la atención |

Notify declara los exchanges, colas, DLX y DLQ al arrancar. Las colas de trabajo tienen `x-message-ttl` de 10 minutos
y `x-max-length` de 1000; lo que expira o desborda va a la DLQ. El destinatario del correo se arma con el nombre del
paciente normalizado y el dominio `vidasalud.cl` (por ejemplo, `ana.perez@vidasalud.cl`).

## Manejo de errores (`ProcesadorMensajes`)

ACK manual y `prefetch: 1`: cada consumidor tiene un solo mensaje sin confirmar a la vez.

| Caso | Resultado |
| --- | --- |
| Mensaje inválido (JSON roto, sin `eventId`, `type` o `data`) | NACK sin requeue → DLQ, sin reintentos |
| Duplicado (`cola:eventId` ya procesado) | ACK, se ignora |
| Éxito | Se registra el `eventId` y ACK |
| Error permanente (tipo no soportado, faltan datos) | NACK sin requeue → DLQ |
| Error temporal (SMTP caído, timeout) u otra excepción | 3 reintentos (1 s, 2 s, 4 s) → DLQ |
| Apagado durante un reintento | NACK con requeue: vuelve a su cola |

La idempotencia se guarda en memoria (últimos 10.000 `eventId` por instancia): un reinicio la pierde.

## Demo de la DLQ

Con el perfil `demo` (`SPRING_PROFILES_ACTIVE=demo`, o `NOTIFY_PERFIL=demo` en `infra/apps/.env`) se activa la
simulación de fallas: el paciente `FALLA_TEMPORAL` provoca un error temporal (reintenta y termina en la DLQ) y
`FALLA_PERMANENTE` uno permanente (va directo a la DLQ). En producción debe quedar deshabilitado.

## Variables de entorno

Copia `.env.example` a `.env` (no se versiona).

| Variable | Por defecto | Uso |
| --- | --- | --- |
| `RABBITMQ_ADDRESSES` | `localhost:5672,localhost:5673` | Nodos del clúster RabbitMQ |
| `RABBITMQ_USER` | `vidasalud` | Usuario RabbitMQ |
| `RABBITMQ_PASS` | — | Contraseña RabbitMQ |
| `MAIL_HOST` | `localhost` | Servidor SMTP |
| `MAIL_PORT` | `1025` | Puerto SMTP (Mailpit) |
| `MAIL_FROM` | `notificaciones@vidasalud.cl` | Remitente |

## Ejecución

```bash
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
./mvnw verify                   # tests
```

Con Docker, junto al resto del sistema: `cd infra/apps && docker compose up -d --build notify`.
Los correos se ven en la bandeja de Mailpit (http://localhost:8025).

Java 21 · Spring Boot 4.0.8 · Spring AMQP · Spring Mail · Actuator.
