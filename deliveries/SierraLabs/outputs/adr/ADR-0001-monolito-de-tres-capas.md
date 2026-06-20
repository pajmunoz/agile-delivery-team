# ADR-0001 · Monolito web de tres capas en lugar de microservicios
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

Las tres historias en Definition of Ready (US-01, US-02, US-03 — ver
`stories.md`) operan sobre la misma entidad central: el contacto. US-01 lo
crea y le da estado; US-02 lee su última actividad para decidir si dispara un
recordatorio; US-03 lee su origen y su conversión para el reporte. Las dos
épicas del backlog (E-01, E-02) describen un único producto para un único
tipo de usuario: "Consultora Independiente" o "Propietario de Pyme"
(`personas.md`), que operan su negocio solas o casi solas.

`mvp-canvas.md` no reporta evidencia de volumen alto de contactos, múltiples
equipos de desarrollo, necesidad de despliegue independiente por módulo, ni
de que distintas partes del sistema deban escalar a ritmos distintos. La
única complejidad organizacional mencionada (varios roles administrando un
sitio institucional) corresponde al Coordinador Administrativo, cuyo dolor
(`R-01` a `R-04`) está explícitamente fuera de alcance del MVP
(`mvp-canvas.md`, sección "Fuera de alcance").

## Decisión

Se construye una aplicación web monolítica de tres capas: cliente web, una
única API/backend con módulos internos (Contactos, Recordatorios, Reportes)
y una base de datos relacional compartida. No se separan estos módulos en
servicios independientes desplegables por separado.

## Alternativas consideradas

- **Arquitectura de microservicios** (un servicio por módulo: contactos,
  recordatorios, reportes) — descartada: ningún requisito o persona exige
  escalado independiente, despliegue independiente por equipo, ni tolerancia
  a fallos aislados entre módulos. El costo operativo (orquestación, red,
  observabilidad distribuida) no tiene contraparte de valor en el backlog
  actual; sería sobre-diseño para un usuario individual o pyme pequeña.
- **Backend serverless por función** — descartada por la misma razón: añade
  complejidad de despliegue y cold-starts sin que haya evidencia de tráfico
  variable o picos que lo justifiquen.

## Consecuencias

**Ganamos:** un solo código base y un solo despliegue, transacciones simples
entre los tres módulos (ej. registrar conversión en US-03 y que el reporte
lo refleje de inmediato sin sincronización entre servicios), menor costo de
infraestructura y operación — relevante porque la pyme/consultora no tiene
presupuesto de infraestructura dedicado (no hay evidencia de que lo tenga).

**Aceptamos como costo:** si en el futuro aparece evidencia real de que un
módulo necesita escalar o desplegarse de forma independiente (por ejemplo,
si se valida la integración con WhatsApp del open question en
`architecture.md`), se deberá revisitar este ADR y posiblemente extraer ese
módulo. Hoy esa evidencia no existe.
