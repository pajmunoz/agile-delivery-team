# Historias refinadas — SierraLabs

Historias derivadas de `inbox/user-stories.md` y `inbox/requisitos.md`, refinadas
por el Developer hasta cumplir INVEST + Definition of Ready. Ninguna historia
supera 8 puntos, por lo que no fue necesario dividir ninguna.

Dos historias (US-02 y US-03) tenían un `open_question` bloqueante en el backlog
del PO porque el inbox deja un punto sin definir. En ambos casos se tomó una
**decisión de refinamiento negociable** (no un hecho del descubrimiento) para
destrabar la historia; queda documentada en cada una bajo "Nota de refinamiento".

---

### US-01 · Registro centralizado de contactos   ·   épica E-01   ·   3 pts
**Como** consultora independiente o propietario de pyme, **quiero** registrar en
un solo lugar los contactos que me escriben, con su estado y fecha de ingreso,
**para** dejar de depender de conversaciones sueltas de WhatsApp y no perder
prospectos.

Criterios de aceptación (Gherkin):
- Dado que recibo un mensaje de alguien interesado, cuando lo registro en el
  sistema, entonces queda guardado con su nombre/contacto y la fecha de ingreso.
- Dado un contacto ya registrado, cuando actualizo su estado (nuevo, en
  conversación, cerrado), entonces el sistema refleja ese estado.

Origen: us:US-01, requisito:R-07

---

### US-02 · Recordatorio de seguimiento por inactividad   ·   épica E-01   ·   5 pts
**Como** consultora independiente, **quiero** recibir un recordatorio cuando un
contacto lleva varios días sin seguimiento, **para** no dejar que los prospectos
desaparezcan sin que yo actúe.

Criterios de aceptación (Gherkin):
- Dado un contacto sin actividad registrada por más de 3 días (valor por
  defecto), cuando se cumple ese plazo, entonces el sistema me notifica que
  debo darle seguimiento.
- Dado que el usuario quiere un umbral distinto al default, cuando ajusta el
  número de días de inactividad en la configuración, entonces el sistema usa
  ese valor configurado para disparar futuros recordatorios en lugar del
  default de 3 días.
- Dado un contacto que ya recibió seguimiento dentro del plazo configurado,
  cuando se evalúa el disparo del recordatorio, entonces el sistema no genera
  una notificación para ese contacto.

Nota de refinamiento (decisión negociable del Developer, no un hecho del
inbox): `user-stories.md` deja "N días" como variable sin valor fijo. Para que
la historia sea testeable y entre en Definition of Ready, se fija un default de
**3 días, configurable por el usuario**. Si el equipo o el usuario validan otro
valor, se ajusta el default sin cambiar la estructura del criterio (umbral
configurable).

Dependencias: US-01

Origen: us:US-02

---

### US-03 · Origen del contacto y reporte de conversión   ·   épica E-02   ·   5 pts
**Como** consultora independiente o propietario de pyme, **quiero** saber qué
canal o publicación originó cada contacto que se convirtió en cliente, y
consultar un reporte por rango de fechas, **para** decidir dónde enfocar mi
esfuerzo de marketing en vez de hacerlo por intuición.

Criterios de aceptación (Gherkin):
- Dado que registro el origen de un contacto como texto libre (p. ej.
  "publicación X", "campaña Y", sugerido a partir de orígenes usados antes),
  cuando ese contacto pasa a estado cliente, entonces el sistema asocia esa
  conversión a ese origen tal como fue escrito.
- Dado un rango de fechas, cuando consulto el reporte, entonces veo cuántos
  contactos y cuántas conversiones hubo por cada origen (agrupando por el
  texto exacto del origen registrado).
- Dado que estoy registrando el origen de un nuevo contacto, cuando empiezo a
  escribir, entonces el sistema me sugiere orígenes ya usados anteriormente,
  sin obligarme a elegir de un catálogo cerrado.

Nota de refinamiento (decisión negociable del Developer, no un hecho del
inbox): `requisitos.md` y `user-stories.md` solo dan ejemplos de origen
("publicación X", "campaña Y") sin definir si debe ser texto libre o catálogo
predefinido. Se decide **texto libre con sugerencias basadas en orígenes ya
registrados**, sin catálogo cerrado, para no bloquear al usuario con
categorías que el inbox no validó. Si aparece evidencia de que se necesita un
catálogo cerrado, se reabre esta decisión.

Dependencias: US-01

Origen: us:US-03, requisito:R-06
