# Sprint 1 — Los prospectos quedan registrados y reciben seguimiento a tiempo, y el negocio sabe qué origen los convierte en clientes
**Capacidad:** 20 · **Comprometido:** 13
| Historia | Pts | Épica | Prioridad |
|----------|-----|-------|-----------|
| US-01    | 3   | E-01  | 1         |
| US-02    | 5   | E-01  | 2         |
| US-03    | 5   | E-02  | 3         |

## Verificación de Definition of Ready

- **US-01 · Registro centralizado de contactos** — `open_questions` vacío, 2 criterios Gherkin, estimación 3 pts, sin dependencias. Lista.
- **US-02 · Recordatorio de seguimiento por inactividad** — `open_questions` vacío (la variable "N días" del inbox quedó resuelta como decisión de refinamiento negociable: default de 3 días configurable), 3 criterios Gherkin, estimación 5 pts, depende de US-01 (comprometida en este mismo sprint, prioridad 1). Lista.
- **US-03 · Origen del contacto y reporte de conversión** — `open_questions` vacío (la variable "texto libre vs. catálogo" quedó resuelta como decisión de refinamiento negociable: texto libre con sugerencias), 3 criterios Gherkin, estimación 5 pts, depende de US-01 (comprometida en este mismo sprint, prioridad 1). Lista.

Las 3 historias del backlog cumplen DoR. El total (13 pts) cabe dentro de la
capacidad de 20 pts, por lo que se compromete el backlog completo en orden de
prioridad y respetando dependencias (US-01 antes de US-02 y US-03).

## Por qué este orden

Sigue la justificación de `epics.md`: E-01 (US-01, US-02) ataca primero la
métrica de éxito del MVP y el riesgo más alto (que el usuario adopte el hábito
de registrar y dar seguimiento). E-02 (US-03) depende de que E-01 ya esté
generando contactos con estado y fecha; sin esos datos, el reporte de origen y
conversión no tendría qué reportar.

## Fuera del sprint

Ninguna historia queda fuera. El backlog completo (3 historias, 13 pts) entra
dentro de la capacidad de 20 pts sin necesidad de recortar alcance.
