# Agencias por país + arreglos de Mapa general

## Intención y por qué

Samuel pidió dos cosas en la misma conversación:

1. Dejar lista la estructura para que cada país LATAM pueda tener su propio
   consolidado de "Agencias `<País>`" (un solo número por mes, igual que hace
   Colombia hoy con `agencias`), con metas independientes en 3 niveles
   (laboratorio individual / agencias-país / país total). Los datos llegan
   después, país por país.
2. Tres arreglos puntuales en Mapa general: el mes elegido queda "pegado" al
   volver desde un país; un país rezagado (ej. Brasil, corte septiembre) no se
   distingue con claridad de "ya está al día"; y no existe forma de elegir un
   mes específico para comparar los 12 países recortados a ese mes.

## Goals

- Agregar el sitio "Agencias `<País>`" para los 7 países que todavía no lo
  tienen (Mexico, Argentina, Costa Rica, Nicaragua, Rep. Dominicana,
  Guatemala, Ecuador), sin cargar ninguna lectura ni meta todavía.
- Que el selector ya ofrezca esas 7 opciones nuevas en el desplegable
  "Agencias", igual que ya pasa con Chile/Honduras/Brasil-Unilab.
- Arreglar los 3 puntos de Mapa general.
- Verificar en producción (navegador) que selector, captura, corrección y
  Mapa general siguen funcionando para todos los países tras el cambio.

## Non-goals

- No cargar lecturas ni metas 2026 de agencias para los 7 países nuevos (no
  existen todavía).
- No tocar Perú (caso especial: un solo sitio = el país, sin desglose).
- No rediseñar el selector ni unificar sus 3 grupos (Laboratorios / Agencias /
  Países) en uno solo: el patrón actual ya resuelve "país general / laboratorio
  individual / agencias del país" para Colombia y para los países que ya
  tienen agencias cargadas; solo falta extenderlo, no rehacerlo.

## Restricciones

- Reglas de negocio de `ehs/CLAUDE.md`: YTD = suma de numeradores / suma de
  denominadores, nunca promediar razones; un mes cuenta para un ámbito solo si
  todos sus sitios reportantes lo reportaron.
- `ehs/entrega-reunion/app` es el repo que se versiona; el seed SQL en
  `postgres/` es idempotente (`insert ... on conflict ... do update`).
- Producción (Neon) se opera desde la consola web de Neon en Chrome, cuenta
  "Vercel: essilor produccion" ya confirmada en esta sesión — no hay
  credenciales locales ni Vercel CLI instalado.
- Deploy es automático al hacer `git push` a `main` (Vercel + GitHub ya
  enlazados). Las migraciones SQL (seed `postgres/`) se aplican a mano contra
  Neon, igual que se hizo hoy para quitar EUA.

## Approaches

Para los dos bloques de trabajo ya existe un patrón idéntico implementado y
funcionando en el propio código (agencias de Chile/Honduras/Brasil-Unilab; el
reset de ámbito al volver a Mapa general del commit `ace90df` de hoy), así
que no hay varias formas razonables de construirlo — replicar el patrón ya
probado es la única opción sensata; inventar una estructura distinta
introduciría riesgo sin ningún beneficio.

## Lo decidido

### 1. Agencias por país (estructura, sin datos)

Por cada uno de los 7 países sin agencias todavía, agregar (mismo patrón que
`chile_megalux_ag` / `honduras_popular_ag` / `brasil_unilab_ag`):

- Un sitio nuevo en `ref.dim_sitio`, `tipo='Agencia'`, id genérico
  `<pais>_agencias` (no hay un nombre de operador real que fijar, a diferencia
  de Megalux/Óptica Popular/Unilab) — ej. `mexico_agencias`,
  `argentina_agencias`, `costa_rica_agencias`, `nicaragua_agencias`,
  `rd_agencias`, `guatemala_agencias`, `ecuador_agencias`.
- Puente en `ref.bridge_ambito_sitio` hacia `<pais>` y hacia `latam`, igual
  que los 3 existentes.
- Alta en `AMBITOS_PRINCIPALES` (`src/rutas_api.js`) para que el servidor lo
  acepte como ámbito propio seleccionable (mismo mecanismo que cualquier sitio
  LATAM individual).
- Una entrada nueva en el grupo "Agencias" del selector
  (`public/js/tablero.js`, `GRUPOS_AMBITO`), bajo el país correspondiente.
- **Sin filas en `ehs.meta` ni en `ehs.hecho_lectura_mensual`** para estos 7
  sitios: aparecerán como "Sin dato" / `sin_meta` hasta que lleguen, igual que
  cualquier sitio LATAM nuevo hoy.
- Esto se aplica como un archivo SQL nuevo (idempotente) en `postgres/`
  (numeración siguiente, ej. `10_agencias_pais_estructura.sql`) — no se edita
  `06_paises_latam.sql` ni `08_lecturas_latam.sql` a mano en Neon, ya
  aplicados; se corre el archivo nuevo contra producción vía consola Neon,
  igual que hoy.

### 2. Mapa general — resetear el mes al volver

El clic en la pestaña "Mapa general" ya resetea el ámbito seleccionado (hoy,
commit `ace90df`). Se agrega: si la vista anterior no era `mapa` y la nueva sí,
`S.mes = null` antes de redibujar — mismo lugar donde hoy se resetea el
ámbito, mismo criterio. Elegir un mes *mientras ya se está* en Mapa general
(punto 4) no dispara este reset, porque no hay cambio de vista.

### 3. Mapa general — nombrar el mes que falta

El aviso ⚠ ya existe (`pintarMapa`, compara contra el corte máximo del
grupo) pero no dice cuál es el mes pendiente. Se cambia el texto para nombrar
el mes inmediatamente siguiente al propio corte del país (`corte.mes + 1`),
no el corte máximo del grupo: para Brasil en septiembre, "Pendiente de
octubre", sin importar qué tan adelante esté el país que más reportó.

### 4. Mapa general — elegir un mes específico

Se agrega un selector de mes dentro del panel de Mapa general (mismo patrón
visual que el selector de mes ya usado en Panorama/Captura). Al elegir un mes
M: `pintarMapa()` pide `panorama` con `mes: M` para los 12 países; el país
cuyo propio corte sea menor a M (la base ya lo rechaza con 404, mismo
mecanismo que resolvió el bug de Brasil/octubre de hoy) se reintenta sin
`mes` (su propio corte) y se pinta con el mismo aviso ⚠ "Pendiente de `M`"
en vez de "Sin dato" — nunca se confunde un país rezagado con un país sin
ninguna lectura.

## QA final (navegador, producción)

Tras desplegar: recorrer los 12 países del selector en Mapa general y en
Panorama, Capturar mes y Consultar/corregir; confirmar que las 7 entradas
nuevas de Agencias aparecen y muestran "Sin dato" sin romper nada; repetir el
flujo exacto que reportó Samuel hoy (país → Mapa general → deselección) y el
flujo de elegir un mes dentro de Mapa general.

## Lo que queda al constructor

- Nombre exacto del archivo de migración SQL nueva (siguiente número libre
  en `postgres/`).
- Texto exacto de los rótulos nuevos del selector ("Agencias `<País>`" en
  español, sin tildes en el id).
- Estilo visual del selector de mes dentro de Mapa general (reutilizar CSS
  existente del selector de mes de Captura/Panorama).
