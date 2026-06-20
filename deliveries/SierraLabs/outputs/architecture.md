# Arquitectura — SierraLabs

Fuente única: `inbox/mvp-canvas.md`, `inbox/personas.md`, `outputs/epics.md`,
`outputs/backlog.json`, `outputs/stories.md` (US-01, US-02, US-03). Esta
arquitectura sostiene exactamente las 3 historias en Definition of Ready, ni
una funcionalidad más.

## Restricciones que gobiernan el diseño (citadas, no inventadas)

- **Usuario único, no técnico:** las personas primarias son "Consultora
  Independiente" y "Propietario de Pyme" (`personas.md`), ambas personas que
  operan solas o casi solas su negocio — no hay evidencia de un equipo de TI,
  de múltiples sedes ni de necesidad de alta concurrencia.
- **Registro manual, no integración con WhatsApp:** `mvp-canvas.md` declara
  explícitamente como riesgo/supuesto que "los usuarios registrarán
  manualmente sus contactos en el sistema — no hay evidencia de integración
  automática con WhatsApp" y lo marca fuera de alcance. No se diseña ningún
  conector ni webhook de mensajería.
- **Volumen bajo:** ninguna entrevista (`personas.md`, `evidence-map.json`)
  menciona volumen de contactos, picos de tráfico ni necesidad de escalar
  horizontalmente. No hay fuerza que justifique microservicios, colas de
  mensajería ni bases de datos distribuidas.
- **Tres capacidades funcionales concretas** (US-01, US-02, US-03): registrar
  contacto con estado, recordar seguimiento por inactividad configurable, y
  reportar conversión por origen (texto libre con sugerencias) en un rango de
  fechas.

Con estas restricciones, la arquitectura "más simple que funciona" es una
**aplicación web monolítica de tres capas** (cliente, API/backend, base de
datos relacional), sin colas, sin microservicios, sin servicios externos de
notificación push obligatorios.

## Diagrama de componentes

```mermaid
flowchart TB
  classDef ui fill:#0d9488,color:#fff,stroke:#0f766e,stroke-width:2px;
  classDef api fill:#1A4E8A,color:#fff,stroke:#123A68,stroke-width:2px;
  classDef data fill:#7c3aed,color:#fff,stroke:#5b21b6,stroke-width:2px;
  classDef ext fill:#E89B0C,color:#0E1A26,stroke:#9A6605,stroke-width:1px,stroke-dasharray: 4 3;

  U[Usuario: consultora / propietario de pyme<br/>navegador o app móvil]:::ui --> WEB

  subgraph APP[Aplicación SierraLabs - monolito]
    WEB[Cliente web<br/>formulario de contacto, lista de estado,<br/>panel de recordatorios, reporte por origen]:::ui --> API
    API[API / backend<br/>módulo Contactos · módulo Recordatorios · módulo Reportes]:::api
    API --> DB[(Base de datos relacional<br/>tabla contactos · tabla eventos_seguimiento<br/>tabla configuracion_usuario)]:::data
  end

  API -. "consulta al cargar la lista<br/>(no hay job en background)" .-> DB
  WEB -. "notificación in-app<br/>(badge / listado 'requieren seguimiento')" .-> U

  EXT[Fuera de alcance todavía:<br/>WhatsApp Business API / push / email]:::ext
  APP -. "no implementado en este MVP" .-> EXT
```

## Justificación de simplicidad (por qué no más, por qué no menos)

1. **Un solo backend, no microservicios.** Las tres historias comparten el
   mismo dato raíz (`contacto`): US-01 lo crea, US-02 lo lee para decidir si
   alertar, US-03 lo lee para agrupar por origen. Separar esto en servicios
   independientes añadiría una red de llamadas y despliegues donde hoy hay un
   solo dueño de los datos y un solo equipo de desarrollo. No hay fuerza en el
   inbox (volumen, equipos distintos, despliegue independiente) que pague ese
   costo. Ver ADR-0001.

2. **Recordatorio calculado al consultar, no job/cron en background.** US-02
   solo exige que el sistema "me notifique" cuando se cumple el plazo de
   inactividad; no exige que la notificación llegue sin que el usuario abra
   la aplicación (no hay historia de push/email/SMS en el backlog). La
   implementación más simple es calcular en cada consulta si un contacto
   superó el umbral configurado, igual que cualquier filtro de lista. Ver
   ADR-0002.

3. **Origen como columna de texto, no catálogo/tabla maestra.** El Developer
   ya decidió en `stories.md` (nota de refinamiento de US-03) que el origen
   es texto libre con sugerencias, no un catálogo cerrado. Eso tiene una
   implicación de modelado: no existe una tabla `origenes` con relación
   foránea; el reporte agrupa por el texto exacto guardado en cada contacto.
   Ver ADR-0003.

4. **Base de datos relacional única, sin réplicas ni particionado.** El
   reporte de US-03 es una agregación (`GROUP BY origen` con filtro de
   fechas) — el caso de uso canónico de SQL sobre una tabla. No hay evidencia
   de volumen que justifique un motor analítico separado.

5. **Cliente web simple, no apps nativas separadas por plataforma.** Ninguna
   persona (`personas.md`) exige uso offline ni acceso a hardware nativo
   (cámara, GPS). Un cliente web responsivo cubre "registrar desde el
   celular mientras atiendo WhatsApp" sin el costo de mantener dos código
   base (iOS/Android) que el inbox no respalda.

## Qué se decide NO hacer todavía (open questions de arquitectura)

- **Integración automática con WhatsApp / redes sociales.** `mvp-canvas.md`
  lo declara explícitamente fuera de alcance por falta de evidencia y por
  aprendizaje más rápido/barato con registro manual. No se diseña ningún
  conector, webhook ni cola de mensajes para esto. Si en una iteración futura
  se valida esta necesidad, se revisita como nuevo ADR (probablemente
  agregando un componente de integración desacoplado del monolito actual,
  no una reescritura).
- **Notificaciones push/email/SMS para el recordatorio de US-02.** El
  criterio de aceptación de US-02 dice "el sistema me notifica"; no especifica
  canal fuera de la propia aplicación. No se contrata ni diseña ningún
  proveedor de notificaciones externas (ej. servicio de email transaccional)
  hasta que el inbox o una historia futura lo exija explícitamente.
- **Multiusuario/multi-tenant con roles y permisos.** Las tres personas
  primarias operan su propio negocio; no hay evidencia de que varias personas
  compartan o necesiten compartir la misma cuenta con permisos diferenciados
  (eso sí aparece para el Coordinador Administrativo en R-01, pero ese dolor
  está fuera del MVP). Se modela una cuenta por usuario, sin sistema de roles,
  hasta que aparezca esa evidencia.
- **Catálogo cerrado / normalización de "origen".** Ver ADR-0003: se deja
  como texto libre. Si en el futuro se necesita normalizar variantes del
  mismo origen escritas distinto (ej. "Instagram" vs "instagram") para que el
  reporte no las separe incorrectamente, esa normalización es una decisión
  pendiente, no resuelta por el inbox actual.
- **Escalamiento, alta disponibilidad y particionado de datos.** Ninguna
  persona ni requisito menciona volumen o crecimiento esperado. No se
  diseña para escala que no está pedida; se revisita si aparece evidencia de
  múltiples usuarios concurrentes de alto volumen.
