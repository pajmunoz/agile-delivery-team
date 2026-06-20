# ADR-0004 · Persistencia en base de datos relacional única
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

US-01 exige que el contacto "quede guardado con su nombre/contacto y la
fecha de ingreso" y que su estado (nuevo, en conversación, cerrado) se
pueda actualizar y reflejar de inmediato. US-02 necesita leer la fecha de
última actividad de cada contacto para evaluar el umbral de inactividad
configurado. US-03 necesita agregar contactos y conversiones por origen
dentro de un rango de fechas (`stories.md`). Las tres operaciones —
escritura transaccional de un registro, lectura por umbral de fecha, y
agregación con `GROUP BY` y filtro de rango— son el caso de uso canónico de
una base de datos relacional con SQL.

Ninguna persona ni requisito (`personas.md`, `requisitos.md`,
`evidence-map.json`) menciona datos no estructurados (archivos grandes,
imágenes, texto libre extenso de búsqueda semántica), ni volumen que
justifique un motor distribuido o NoSQL especializado.

## Decisión

Se persiste toda la información del MVP (contactos, su estado, su historial
de actividad/seguimiento, su origen y configuración del umbral de
recordatorio) en una única base de datos relacional, con al menos las
entidades: `contacto` (incluye origen como texto, según ADR-0003),
`evento_seguimiento` (registra cuándo se dio seguimiento, para que ADR-0002
pueda calcular inactividad) y `configuracion_usuario` (guarda el umbral de
días configurado por US-02, con 3 como valor por defecto según la nota de
refinamiento en `stories.md`).

## Alternativas consideradas

- **Base de datos NoSQL orientada a documentos** — descartada: no hay
  variabilidad de esquema entre contactos que lo justifique (todos comparten
  los mismos campos: nombre, fecha, estado, origen); el reporte de US-03
  necesita agregaciones tipo SQL, que son más naturales y más simples de
  razonar/probar en un motor relacional con un usuario no técnico detrás del
  producto (ningún DBA dedicado, según `personas.md`).
- **Almacenamiento en archivos planos / hoja de cálculo como backend** —
  descartada: no soporta de forma confiable concurrencia de escritura ni
  consultas por rango de fechas con agregación, que US-03 exige
  explícitamente.

## Consecuencias

**Ganamos:** consultas de agregación (US-03) y de filtro por fecha (US-02)
simples y eficientes con SQL estándar, integridad transaccional al
actualizar el estado de un contacto, y un motor maduro y de bajo costo
operativo para una pyme pequeña sin presupuesto de infraestructura
dedicado (riesgo implícito en el perfil de las personas, `personas.md`).

**Aceptamos como costo:** si en el futuro se valida un volumen de datos o
necesidad analítica que un motor relacional simple no pueda sostener (sin
evidencia de eso hoy), habrá que revisitar este ADR; no se diseña hoy para
esa escala no evidenciada.
