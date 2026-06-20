# Épicas — SierraLabs

Fuente única: `inbox/mvp-canvas.md`, `inbox/user-stories.md`, `inbox/requisitos.md`,
`inbox/personas.md`, `inbox/evidence-map.json`. El MVP cubre únicamente el dolor
compartido por Consultora Independiente y Propietario de Pyme: contactos
desorganizados que llegan por WhatsApp/redes y falta de visibilidad sobre qué
canal convierte realmente en clientes. El dolor del Coordinador Administrativo
(R-01 a R-04) queda explícitamente fuera de alcance según `mvp-canvas.md`, por lo
tanto no genera épica en este delivery.

Dos outcomes distintos componen el MVP, ambos necesarios para cerrar el loop
output→outcome→impact descrito en `mvp-canvas.md`: primero dejar de perder
prospectos (acción inmediata, reduce la fuga), y luego saber dónde invertir el
esfuerzo de marketing (decisión, requiere que el primero ya esté generando datos
de conversión).

---

## E-01 · Dejar de perder prospectos por falta de seguimiento
**Valor (outcome):** Los contactos que llegan por WhatsApp/redes dejan de
"desaparecer" sin atención. El comportamiento que cambia: la consultora o
propietario de pyme pasa de gestionar conversaciones sueltas a actuar sobre un
registro centralizado con alertas de seguimiento. Esto mueve directamente la
métrica de éxito del MVP: "% de contactos registrados que reciben al menos un
seguimiento dentro de las 48 horas siguientes a su ingreso" (`mvp-canvas.md`).
**Origen:** mvp:funcionalidades-minimas-(1)-registro-centralizado,
mvp:funcionalidades-minimas-(2)-recordatorio-seguimiento,
mvp:metrica-de-exito, requisito:R-07, pain:seguimiento-desorganizado,
pain:contactos-sin-organizar
**Prioridad:** 1 (más alta)
**Historias:** US-01, US-02

---

## E-02 · Decidir el marketing con datos reales de conversión en vez de intuición
**Valor (outcome):** La consultora o propietario de pyme deja de evaluar su
marketing por likes, clics o vistas, y empieza a ver qué origen (canal,
campaña, publicación) realmente produjo clientes. El comportamiento que
cambia: de "publicar/invertir por intuición" a "decidir dónde enfocar el
esfuerzo según conversiones reales" (`mvp-canvas.md`, propuesta de valor y
resultado esperado).
**Origen:** mvp:funcionalidades-minimas-(3)-origen-y-conversion,
mvp:funcionalidades-minimas-(4)-reporte-por-origen, requisito:R-06,
pain:publicidad-sin-medicion, pain:sin-medicion-resultados,
pain:bajo-impacto-en-ventas
**Prioridad:** 2
**Historias:** US-03

---

## Justificación de la prioridad (valor antes que solución)

1. **E-01 primero** porque ataca la prueba ácida del MVP definida en
   `mvp-canvas.md`: sin un registro centralizado que efectivamente reciba
   seguimiento, no hay datos de conversión que medir en E-02 — registrar el
   origen de un contacto que nunca fue contactado no genera ninguna conversión
   que reportar. Es además el riesgo más alto: el propio `mvp-canvas.md` señala
   como supuesto abierto que "no hay evidencia de que los usuarios registren
   manualmente sus contactos" ni de que adopten el hábito de seguimiento — si
   esto falla, todo el MVP falla primero aquí.
2. **E-02 después** porque depende de que E-01 ya esté produciendo contactos
   con estado y fecha; sin eso, el reporte de origen/conversión (US-03) no
   tendría datos reales que mostrar. Es valiosa (responde directamente al
   dolor de `publicidad-sin-medicion` y `sin-medicion-resultados`) pero es la
   segunda mitad del loop outcome→impact, no la primera.

---

## Open questions (no resueltas por el inbox — a decidir por el equipo)

- El inbox no especifica el valor de "N días" para disparar el recordatorio de
  seguimiento (US-02 lo menciona como variable sin valor fijo). No se inventa
  un número; queda abierto para refinamiento.
- `mvp-canvas.md` declara como riesgo que "no hay evidencia de integración
  automática con WhatsApp" y que el registro será manual. No se modela ninguna
  historia de integración automática porque no está respaldada por el
  descubrimiento.
- No hay evidencia en el inbox de qué canales/campañas existen como catálogo
  cerrado para "origen del contacto" — `requisitos.md` y `user-stories.md` solo
  dan ejemplos ("publicación X", "campaña Y"). Si el origen debe ser texto
  libre o un catálogo predefinido no está definido en el descubrimiento.

---

## Diagrama del backlog

```mermaid
flowchart TD
  classDef epicHigh fill:#0d9488,color:#fff,stroke:#0f766e,stroke-width:2px;
  classDef epicMed fill:#7c3aed,color:#fff,stroke:#5b21b6,stroke-width:2px;
  classDef story fill:#ccfbf1,color:#0f172a,stroke:#0d9488;

  E01["E-01 · Dejar de perder prospectos<br/>Prioridad 1"]:::epicHigh
  E02["E-02 · Decidir marketing con datos reales<br/>Prioridad 2"]:::epicMed

  US01["US-01 · Registro centralizado de contactos"]:::story
  US02["US-02 · Recordatorio de seguimiento"]:::story
  US03["US-03 · Origen del contacto y reporte de conversión"]:::story

  E01 --> US01
  E01 --> US02
  E02 --> US03
  US01 -. "habilita datos para" .-> US03
```

**Leyenda de color:** teal (`#0d9488`) = épica de prioridad 1 (más alta, ataca
el riesgo y la métrica de éxito principal del MVP). Morado (`#7c3aed`) = épica
de prioridad 2 (depende de la anterior para tener datos reales que reportar).
Teal claro = historias candidatas, agrupadas bajo su épica.
