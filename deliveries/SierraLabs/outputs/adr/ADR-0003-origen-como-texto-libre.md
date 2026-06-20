# ADR-0003 · Origen del contacto modelado como texto libre, no catálogo cerrado
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

US-03 (`stories.md`, 5 pts, épica E-02) trae una decisión de refinamiento ya
tomada por el Developer: "se decide texto libre con sugerencias basadas en
orígenes ya registrados, sin catálogo cerrado, para no bloquear al usuario
con categorías que el inbox no validó" — porque `requisitos.md` y
`user-stories.md` solo dan ejemplos de origen ("publicación X", "campaña Y")
sin definir si debe ser texto libre o catálogo predefinido.

Esa decisión de producto tiene una implicación directa de modelado de datos
que le corresponde a Architecture: el criterio de aceptación de US-03 exige
que el reporte muestre "cuántos contactos y cuántas conversiones hubo por
cada origen (agrupando por el texto exacto del origen registrado)" en un
rango de fechas.

## Decisión

El origen se modela como un campo de texto (`origen: string`) directamente en
la tabla/entidad `contacto`, sin tabla maestra `origenes` ni clave foránea.
El reporte de conversión por origen (US-03) se calcula agrupando
(`GROUP BY origen`) sobre ese texto exacto, filtrado por el rango de fechas
de ingreso o conversión según corresponda. Las "sugerencias" del criterio de
aceptación ("cuando empiezo a escribir, el sistema me sugiere orígenes ya
usados anteriormente") se resuelven con una consulta de valores `DISTINCT`
sobre esa misma columna — no requieren una tabla separada.

## Alternativas consideradas

- **Catálogo cerrado de orígenes (tabla `origenes` con relación foránea desde
  `contacto`)** — descartada: el Developer ya determinó en `stories.md` que
  el origen no debe ser un catálogo cerrado, precisamente porque el inbox no
  valida qué canales/campañas existen de antemano (`epics.md`, open
  questions: "no hay evidencia en el inbox de qué canales/campañas existen
  como catálogo cerrado"). Forzar un catálogo contradiría esa decisión de
  producto ya tomada.
- **Tabla de "orígenes sugeridos" separada, poblada por un proceso aparte**
  — descartada por ahora: añade un componente de sincronización sin
  necesidad, cuando el mismo resultado (sugerir orígenes ya usados) se logra
  con una consulta simple sobre los datos existentes.

## Consecuencias

**Ganamos:** el modelo de datos respeta exactamente la decisión de producto
de US-03 (texto libre, sin bloquear al usuario) y el reporte se implementa
con una agregación SQL estándar, sin tablas ni joins adicionales.

**Aceptamos como costo, explícitamente documentado como open question en
`architecture.md`:** dos contactos con el origen escrito de forma distinta
pero que el usuario considera "el mismo" (ej. "Instagram" vs "instagram" vs
"IG") aparecerán como orígenes distintos en el reporte, porque la agregación
es por texto exacto (así lo exige el propio criterio de aceptación de
US-03). Si esto resulta un problema real una vez que el usuario use el
sistema, se podrá introducir normalización (ej. guardar en minúsculas, o
una capa de "alias") como una decisión nueva — no se anticipa esa solución
hoy porque no hay evidencia de que sea necesaria.
