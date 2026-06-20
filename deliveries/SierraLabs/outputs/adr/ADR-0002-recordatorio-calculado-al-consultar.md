# ADR-0002 · Recordatorio de seguimiento calculado al consultar, no job programado
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

US-02 (`stories.md`, 5 pts, épica E-01) exige: "Dado un contacto sin
actividad registrada por más de 3 días (valor por defecto, configurable),
cuando se cumple ese plazo, entonces el sistema me notifica que debo darle
seguimiento" y "Dado un contacto que ya recibió seguimiento dentro del plazo
configurado, cuando se evalúa el disparo del recordatorio, entonces el
sistema no genera una notificación para ese contacto".

El criterio de aceptación dice "el sistema me notifica" pero no exige que
esa notificación llegue de forma proactiva (push, email, SMS) sin que el
usuario abra la aplicación; tampoco hay ninguna historia en el backlog
(`backlog.json`) que pida un canal de notificación externo. El propio
`mvp-canvas.md` señala como riesgo abierto que no hay evidencia de que los
usuarios tengan el hábito de revisar el sistema, por lo que el mecanismo de
entrega del recordatorio (proactivo vs. al abrir la app) es en sí mismo una
incertidumbre, no un hecho validado.

## Decisión

El "recordatorio" de US-02 se implementa como un **cálculo en tiempo de
consulta**: cuando el usuario abre la lista de contactos o un panel
dedicado, el backend calcula, para cada contacto, si `hoy - fecha_ultima_actividad
> dias_configurados` y, de ser así, lo marca/resalta como "requiere
seguimiento". No existe ningún proceso en background (cron job, scheduler,
cola de tareas) que dispare notificaciones de forma proactiva.

## Alternativas consideradas

- **Job programado (cron) que recorre contactos y envía notificaciones push
  o email** — descartada por ahora: añade un componente nuevo (scheduler,
  posible proveedor de notificaciones externas) sin que el criterio de
  aceptación de US-02 lo exija explícitamente, y sin evidencia de que el
  usuario revise notificaciones push antes que la propia aplicación. Queda
  registrada como open question en `architecture.md`, no como ADR aceptado,
  porque aún no es necesaria.
- **Cola de eventos (ej. mensajería pub/sub) para desacoplar el cálculo del
  recordatorio del resto del sistema** — descartada: no hay volumen de
  contactos ni necesidad de procesamiento asíncrono que lo justifique (ver
  ADR-0001); sería infraestructura sin fuerza que la motive.

## Consecuencias

**Ganamos:** cero infraestructura adicional (sin scheduler, sin proveedor de
notificaciones externas, sin colas), e implementación trivial de probar
(una consulta con filtro de fecha) que cumple literalmente el criterio de
aceptación de US-02.

**Aceptamos como costo:** el recordatorio solo es visible cuando el usuario
abre la aplicación; si el usuario no entra varios días, no recibirá ningún
aviso fuera de la app. Esto es coherente con el riesgo que el propio
`mvp-canvas.md` ya identifica como no validado (si el usuario no genera el
hábito de revisar el sistema, la métrica de éxito del MVP "% de contactos
con seguimiento dentro de 48 horas" se verá afectada) — es información que
el MVP necesita recoger, no un defecto a resolver de antemano con más
infraestructura.
