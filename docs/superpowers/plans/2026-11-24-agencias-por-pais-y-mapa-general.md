# Agencias por país + arreglos de Mapa general — Plan de ejecución

> **For agentic workers:** REQUIRED SUB-SKILL: Ejecución elegida = **Native** (superpowers:executing-plans) — tareas secuenciales que tocan los mismos archivos compartidos (`tablero.js`, `adaptador_pg.js`), confirmado con Samuel el 2026-11-24. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dejar lista la estructura de "Agencias `<País>`" para los 7 países
LATAM que todavía no la tienen, arreglar los 3 problemas de Mapa general
(mes pegado, aviso de rezago poco claro, sin forma de elegir un mes), arreglar
el panel "Cada sitio contra su propia meta" para Colombia y Perú (cada uno
por aparte, sin mezclarse), y agregar desplegables País → Sitio en Capturar y
Corregir — sin cargar ninguna lectura ni meta nueva.

**Architecture:** Replicar exactamente el patrón ya existente para
Chile/Honduras/Brasil-Unilab (sitio tipo "Agencia" + puente a su país +
`latam`, alta en `AMBITOS_PRINCIPALES`, entrada en el `<select>` "Agencias").
Los 3 arreglos de Mapa general son cambios acotados dentro de
`public/js/tablero.js`, reutilizando el selector de mes que ya vive en la
cabecera compartida (`#segMes`) — no se agrega ningún elemento nuevo de UI.

**Tech Stack:** Node + EJS + CSS + JS vanilla (frontend), Postgres en Neon
(backend), Vercel (deploy automático al hacer push a `main`).

**Spec:** `docs/superpowers/specs/2026-11-24-agencias-por-pais-y-mapa-general-design.md`

## Global Constraints

- Los 7 sitios nuevos van SIN lecturas (`ehs.hecho_lectura_mensual`) ni metas
  (`ehs.meta`) — deben verse como "Sin dato" / `sin_meta`, igual que
  cualquier sitio LATAM nuevo hoy.
- Perú no se toca: sigue sin desglose de agencias.
- Todo el SQL nuevo es idempotente (`insert ... on conflict ... do update` /
  `do nothing`), igual que el resto de `postgres/`.
- No se edita `06_paises_latam.sql` ni `08_lecturas_latam.sql` (ya aplicados
  en producción) — el cambio va en un archivo nuevo.
- Aplicar contra producción (Neon) se hace desde la consola web de Neon en
  Chrome (cuenta "Vercel: essilor produccion", ya confirmada esta sesión) —
  no hay credenciales ni Vercel CLI local.
- El deploy es automático al hacer `git push` a `main` — no hace falta tocar
  Vercel directamente.
- Este repo no tiene suite de pruebas automatizadas (`package.json` solo
  define `lint`/`format`). El "test" de cada tarea es, según el tipo de
  cambio: (a) para SQL, una consulta `SELECT`/`count(*)` de verificación con
  el resultado exacto esperado, corrida en la consola de Neon; (b) para JS,
  `npm run lint` (salida esperada: vacío) más una comprobación en vivo contra
  producción con una URL exacta y el texto/estado exacto que debe verse,
  usando las herramientas de navegador ya disponibles en esta sesión.

## Review Focus

- Elegir un ambito de agencias nuevo (ej. `ecuador_agencias`, sin ninguna
  lectura) debe mostrar "Sin dato" sin romper la vista, igual que cualquier
  sitio LATAM nuevo (Tarea 2, paso de verificación en vivo).
- Elegir un mes en Mapa general que NINGÚN país tiene todavía (ej.
  diciembre) no debe vaciar la tabla entera: los 12 países deben caer a su
  propio corte y marcarse rezagados, no "Sin dato" (Tarea 6).
- El reset de `S.mes` al entrar a Mapa general no debe dispararse si ya se
  está en Mapa general y solo se cambia de mes ahí mismo (Tarea 4).
- El rótulo "Pendiente de `<mes>`" no debe romperse ni mostrar un mes
  inexistente cuando el corte de un país es diciembre (mes 12, sin mes 13
  que nombrar) (Tarea 5).
- Las 7 entradas nuevas de Agencias no deben chocar ni duplicar las 4 que ya
  existen (Colombia, Chile, Honduras, Brasil-Unilab), ni afectar a Perú o a
  Colombia (`nacional`) (Tarea 3).
- Perú y Colombia deben quedar como países completamente independientes en
  "Cada sitio contra su propia meta": elegir uno no debe traer sitios del
  otro (Tarea 0).
- Elegir un país en el desplegable nuevo de Capturar/Corregir y luego cambiar
  de país no debe dejar seleccionado un sitio del país anterior (Tarea 8).

---

## Task 0: Arreglar "Cada sitio contra su propia meta" para Colombia y Perú

**Files:**
- Modify: `src/datos/adaptador_pg.js:557-618` (`kpiPorSitio()`)

**Interfaces:**
- Consumes: `ambito` (string, ya recibido por la función).
- Produces: ningún cambio de firma; efecto observable: `sitios` del
  resultado cambia según `ambito`.

**Contexto del bug** (confirmado leyendo el código, no es especulación):
`individualColombia` hoy solo reconoce `celta`/`estrella`/`agencias`, no
`nacional` (el id interno de Colombia) ni `nacional_labs` — por eso ambos
caen al `where false` de respaldo y el panel queda vacío. `familiaColombiaPeru`
hoy incluye `peru`, así que elegir Perú trae los 4 sitios de Colombia+Perú en
vez de solo Perú/Topsa.

- [ ] **Step 1: Escribir la consulta de verificación ANTES del cambio**

```sql
-- Con el bug: 0 filas para 'nacional' y 'nacional_labs', y 4 filas (incluyendo
-- celta/estrella/agencias) para 'peru'. Correr contra Neon antes y después.
```
(Verificación real se hace llamando al endpoint, Step 4 — esta consulta es
para entender el estado de los datos, no hace falta correrla aparte si el
Step 4 ya lo confirma.)

- [ ] **Step 2: Cambiar las banderas de `kpiPorSitio()` (línea ~575-593)**

```js
const familiaColombiaPeru = ambito === 'colombia_peru';
const individualColombia =
  ambito === 'celta' || ambito === 'estrella' || ambito === 'agencias' || ambito === 'nacional';
const soloNacionalLabs = ambito === 'nacional_labs';
const soloPeru = ambito === 'peru';
```

Ajustar `whereSitios` para agregar las dos ramas nuevas antes del `where
false` final:

```js
const whereSitios = esLatam
  ? 'where s.activo'
  : familiaColombiaPeru
    ? 'where s.activo and s.en_colombia_peru'
    : individualColombia
      ? 'where s.activo and s.en_nacional'
      : soloNacionalLabs
        ? 'where s.activo and s.en_nacional_labs'
        : soloPeru
          ? 'where s.activo and s.sitio_id = $4'
          : 'where false';
```

Y `parametros` debe incluir `ambito` como `$4` también cuando `soloPeru` es
cierto, no solo cuando `esLatam`:

```js
const parametros = esLatam || soloPeru ? [anio, mes, kpi, ambito] : [anio, mes, kpi];
```

Actualizar el comentario de la línea 548-556 para que ya no diga que Perú se
muestra junto a Colombia — ahora es un país aparte, a propósito, para evitar
esta clase de error.

- [ ] **Step 3: `npm run lint`**

Esperado: sin salida.

- [ ] **Step 4: Verificación en vivo (tras el deploy de la Tarea 9), tres casos**

1. `https://ehs-tablero.vercel.app/?vista=panorama&sitio=nacional` → el panel
   "02 Cada sitio contra su propia meta" debe mostrar 3 filas (Celta,
   Estrella, Agencias), no vacío.
2. `https://ehs-tablero.vercel.app/?vista=panorama&sitio=peru` → el mismo
   panel debe mostrar exactamente 1 fila (Perú/Topsa), no las de Colombia.
3. `https://ehs-tablero.vercel.app/?vista=panorama&sitio=celta` → debe seguir
   mostrando las 3 de Colombia, igual que antes (no debe haber cambiado).

- [ ] **Step 5: Commit**

```bash
git add src/datos/adaptador_pg.js
git commit -m "Separar Colombia y Peru en el panel de cada sitio contra su meta"
```

---

## Task 1: Estructura SQL de Agencias por país

**Files:**
- Create: `postgres/10_agencias_pais_estructura.sql`

**Interfaces:**
- Produces: 7 filas nuevas en `ref.dim_sitio` (columnas: `sitio_id, sitio,
  sitio_corto, nombre_corporativo, tipo, ciudad, en_nacional_labs,
  en_nacional, en_colombia_peru, activo`, mismo orden que
  `postgres/08_lecturas_latam.sql:28-30`) y 14 filas nuevas en
  `ref.bridge_ambito_sitio` (cada sitio puenteado a su país y a `latam`,
  mismo shape que `postgres/08_lecturas_latam.sql:39-44`). Ids y rótulos
  exactos:

  | `sitio_id` | `sitio` / `nombre_corporativo` | `sitio_corto` | país (`ambito_id`) |
  |---|---|---|---|
  | `mexico_agencias` | Agencias México | Agencias | `mexico` |
  | `argentina_agencias` | Agencias Argentina | Agencias | `argentina` |
  | `costa_rica_agencias` | Agencias Costa Rica | Agencias | `costa_rica` |
  | `nicaragua_agencias` | Agencias Nicaragua | Agencias | `nicaragua` |
  | `rd_agencias` | Agencias República Dominicana | Agencias | `rep_dominicana` |
  | `guatemala_agencias` | Agencias Guatemala | Agencias | `guatemala` |
  | `ecuador_agencias` | Agencias Ecuador | Agencias | `ecuador` |

  Todas con `tipo='Agencia'`, `ciudad=null`,
  `en_nacional_labs=false, en_nacional=false, en_colombia_peru=false,
  activo=true` (mismos valores que las 3 filas existentes).

- [ ] **Step 1: Escribir la consulta de verificación ANTES de aplicar**

```sql
select sitio_id from ref.dim_sitio
where sitio_id in ('mexico_agencias','argentina_agencias','costa_rica_agencias',
  'nicaragua_agencias','rd_agencias','guatemala_agencias','ecuador_agencias');
```
Esperado: 0 filas (todavía no existen).

- [ ] **Step 2: Escribir `postgres/10_agencias_pais_estructura.sql`**

Cabecera de comentario explicando el propósito (igual estilo que los demás
archivos de `postgres/`), seguida de dos `insert` idempotentes: uno a
`ref.dim_sitio` (7 filas de la tabla de arriba, `on conflict (sitio_id) do
update set sitio = excluded.sitio, sitio_corto = excluded.sitio_corto,
nombre_corporativo = excluded.nombre_corporativo` — mismo patrón que
`06_paises_latam.sql:113-115`) y uno a `ref.bridge_ambito_sitio` (14 filas:
cada sitio con su país y con `latam`, `on conflict (ambito_id, sitio_id) do
nothing` — mismo patrón que `06_paises_latam.sql:206`). Envolver todo en
`begin; ... commit;`.

- [ ] **Step 3: Aplicar contra Neon (consola web, proyecto `ehs-tablero-neon`, cuenta "Vercel: essilor produccion")**

Pegar el contenido del archivo en el SQL Editor de Neon y ejecutarlo.
Resultado esperado en consola: `INSERT 0 7` y `INSERT 0 14` (o el conteo que
corresponda si alguna fila ya existía), `COMMIT`.

- [ ] **Step 4: Re-correr la consulta del Step 1 para confirmar**

Esperado ahora: 7 filas, una por cada `sitio_id` de la tabla.

- [ ] **Step 5: Commit**

```bash
git add postgres/10_agencias_pais_estructura.sql
git commit -m "Agregar estructura de Agencias por pais (7 paises, sin datos)"
```

---

## Task 2: Alta de los 7 ámbitos en el servidor

**Files:**
- Modify: `src/rutas_api.js` (lista `AMBITOS_PRINCIPALES`, mismo bloque
  donde ya están `chile_megalux_ag` (línea 42), `honduras_popular_ag`
  (línea 50), `brasil_unilab_ag` (línea 78))

**Interfaces:**
- Consumes: los 7 `sitio_id` de la Tarea 1 (ya existen en
  `ref.dim_sitio`/`ref.bridge_ambito_sitio`).
- Produces: el servidor acepta esos 7 ids como `ambito` válido en
  `/api/ehs/*` (mismo mecanismo que cualquier sitio LATAM individual).

- [ ] **Step 1: Agregar los 7 ids a `AMBITOS_PRINCIPALES` en `src/rutas_api.js`**

Insertar `'mexico_agencias'`, `'argentina_agencias'`, `'costa_rica_agencias'`,
`'nicaragua_agencias'`, `'rd_agencias'`, `'guatemala_agencias'`,
`'ecuador_agencias'` junto a los demás ids LATAM de la lista (orden no
importa, seguir el estilo ya usado: un id por línea).

- [ ] **Step 2: `npm run lint`**

Esperado: sin salida (pasa).

- [ ] **Step 3: Verificación en vivo (tras el deploy de la Tarea 7) contra producción**

`https://ehs-tablero.vercel.app/?vista=panorama&sitio=ecuador_agencias` — no
debe dar error de "ambito desconocido"; debe mostrar el estado normal de un
ámbito sin ninguna lectura capturada (mismo mensaje neutral que un sitio
LATAM nuevo).

- [ ] **Step 4: Commit**

```bash
git add src/rutas_api.js
git commit -m "Dar de alta los 7 ambitos nuevos de Agencias por pais"
```

---

## Task 3: Entradas nuevas en el selector (Agencias)

**Files:**
- Modify: `public/js/tablero.js` (`GRUPOS_AMBITO`, grupo `titulo: 'Agencias'`,
  líneas 106-115)

**Interfaces:**
- Consumes: los 7 `sitio_id` de la Tarea 1/2.
- Produces: 7 entradas nuevas en el `<select>` "Agencias", una por país,
  agrupadas con `<optgroup>` igual que las 4 ya existentes.

- [ ] **Step 1: Agregar 7 bloques `{ nombre: '<País>', items: [{ id: '<sitio_id>', rotulo: 'Agencias' }] }`**

Uno por país (México, Argentina, Costa Rica, Nicaragua, Rep. Dominicana,
Guatemala, Ecuador), mismo formato que las entradas existentes de Chile/
Honduras/Brasil (líneas 110-113). El rótulo visible es simplemente
`'Agencias'` (el país ya lo da el `<optgroup>`, igual que las 4 entradas
actuales).

- [ ] **Step 2: `npm run lint`**

Esperado: sin salida.

- [ ] **Step 3: Verificación en vivo (tras el deploy de la Tarea 7)**

`https://ehs-tablero.vercel.app/?vista=panorama` → abrir el `<select>`
"Agencias" → confirmar que aparecen 11 `<optgroup>` (los 4 que ya había más
los 7 nuevos) y que elegir "Ecuador → Agencias" navega a
`sitio=ecuador_agencias` sin romper nada.

- [ ] **Step 4: Commit**

```bash
git add public/js/tablero.js
git commit -m "Agregar las 7 agencias nuevas al selector Agencias"
```

---

## Task 4: Mapa general — resetear el mes al entrar desde otra vista

**Files:**
- Modify: `public/js/tablero.js:666` (manejador de clic `data-vista`, dentro
  del listener `document.body.addEventListener('click', ...)`)

**Interfaces:**
- Consumes: `S.vista`, `S.mes` (estado módulo, ya definidos).
- Produces: ningún cambio de firma; efecto observable: `S.mes` vuelve a
  `null` solo en la transición hacia `'mapa'` desde otra vista.

- [ ] **Step 1: Modificar el bloque `if (b.dataset.vista) S.vista = b.dataset.vista;` (línea 666)**

Antes de reasignar `S.vista`, si `b.dataset.vista === 'mapa'` y
`S.vista !== 'mapa'` (es decir, se viene de otra pestaña), poner
`S.mes = null`. Si ya se está en `'mapa'` (el clic fue sobre la propia
pestaña activa, o el cambio de mes vino de un botón `data-mes` en vez de
`data-vista`), no tocar `S.mes`.

- [ ] **Step 2: `npm run lint`**

Esperado: sin salida.

- [ ] **Step 3: Verificación en vivo (tras el deploy de la Tarea 7)**

Reproducir el flujo exacto reportado: navegar a
`https://ehs-tablero.vercel.app/?vista=mapa` → clic en "Argentina" (pasa a
Panorama, corte marzo, `mes=3` en la URL) → clic en la pestaña "Mapa
general". Confirmar que la URL queda `vista=mapa` con `mes` vacío o ausente
(no `mes=3`), y que ningún botón de mes aparece marcado.

- [ ] **Step 4: Commit**

```bash
git add public/js/tablero.js
git commit -m "Resetear el mes elegido al volver a Mapa general"
```

---

## Task 5: Mapa general — nombrar el mes pendiente

**Files:**
- Modify: `public/js/tablero.js:915-929` (bloque que arma el `<span
  class="mapa-atraso">` dentro de `pintarMapa()`)

**Interfaces:**
- Consumes: `pan.corte.mes` (entero 1-12, ya resuelto por fila), `corteMax`
  (ya calculado en la misma función, línea 868-870).
- Produces: el texto del aviso ⚠ nombra el mes siguiente al corte propio del
  país (`pan.corte.mes + 1`), no el corte máximo del grupo.

- [ ] **Step 1: Calcular `siguiente = pan.corte.mes < 12 ? Fmt.mesLargo[pan.corte.mes] : null` antes de armar el `<span>`**

(`Fmt.mesLargo` es un arreglo 0-indexado: el índice del mes siguiente al
corte es `pan.corte.mes`, sin restar 1 — ver Review Focus: corte.mes=12 no
tiene mes 13 que nombrar, en ese caso `siguiente` queda `null`).

- [ ] **Step 2: Cambiar el texto del aviso para usar `siguiente`**

Cuando `siguiente` no es `null`: `'Pendiente de ' + siguiente` (reemplaza el
texto actual "Su corte mas reciente es X; otros paises ya tienen Y"). Cuando
`siguiente` es `null`: mantener el texto genérico actual como respaldo (sin
nombrar un mes). La condición que decide si se muestra el aviso (`atrasado`,
línea 889) no cambia.

- [ ] **Step 3: `npm run lint`**

Esperado: sin salida.

- [ ] **Step 4: Verificación en vivo (tras el deploy de la Tarea 7)**

`https://ehs-tablero.vercel.app/?vista=mapa` → localizar la fila de Brasil
(corte septiembre) → confirmar que el aviso dice "Pendiente de octubre" (no
el texto genérico anterior).

- [ ] **Step 5: Commit**

```bash
git add public/js/tablero.js
git commit -m "Nombrar el mes pendiente en el aviso de rezago de Mapa general"
```

---

## Task 6: Mapa general — elegir un mes específico

**Files:**
- Modify: `public/js/tablero.js:530-547` (`pintarMeses()`)
- Modify: `public/js/tablero.js:847-934` (`pintarMapa()`)

**Interfaces:**
- Consumes: `S.vista`, `S.mes`, `api()` (función existente de peticiones).
- Produces: dentro de Mapa general, los botones de `#segMes` quedan todos
  habilitados (sin importar `mesesConDato`, que no aplica a "los 12 países a
  la vez"); `pintarMapa()` usa `S.mes` para pedir el mismo mes a los 12
  países, con reintento por país si no llega a ese mes.

- [ ] **Step 1: En `pintarMeses()`, habilitar todos los botones cuando `S.vista === 'mapa'`**

Agregar `var todosHabilitados = S.vista === 'mapa';` y cambiar la condición
de `hay` a `todosHabilitados || mesesConDato.indexOf(i + 1) >= 0` — el resto
de la función (rótulos, `data-mes`) no cambia.

- [ ] **Step 2: En `pintarMapa()`, cambiar el `Promise.all` de la línea 860-866 para pedir con mes y reintentar sin mes**

Por cada país: si `S.mes` tiene valor, pedir
`api('panorama', { ambito: p.id, mes: S.mes })`; si esa petición falla
(`.catch`), reintentar sin `mes` (`api('panorama', { ambito: p.id })`) y
marcar el resultado con una propiedad nueva, ej. `pan._rezagadoPorMes = true`
antes de devolverlo. Si `S.mes` es `null` (caso de hoy), pedir igual que
ahora, sin `mes` y sin la propiedad nueva.

- [ ] **Step 3: Incluir el caso `_rezagadoPorMes` en el cálculo de `atrasado` (línea 889) y en el texto del aviso (Tarea 5)**

`var atrasado = pan._rezagadoPorMes || (corteMax > 0 && pan.corte.mes <
corteMax);`. Cuando `pan._rezagadoPorMes` es cierto, el texto del aviso usa
`S.mes` en vez de `siguiente`: `'No llega a ' + Fmt.mesLargo[S.mes - 1] +
'; muestra su propio corte, ' + Fmt.mesLargo[pan.corte.mes - 1]`.

- [ ] **Step 4: `npm run lint`**

Esperado: sin salida.

- [ ] **Step 5: Verificación en vivo (tras el deploy de la Tarea 7), tres casos**

1. `https://ehs-tablero.vercel.app/?vista=mapa` → clic en el botón de mes
   "Jun" → los 12 países muestran valores a junio (o antes, si no llegan).
2. En el mismo estado, localizar Argentina (corte marzo): debe aparecer
   marcada como rezagada ("No llega a junio..."), mostrando sus valores de
   marzo, no "Sin dato".
3. Clic en el botón de mes "Dic" (ningún país tiene diciembre todavía):
   confirmar que la tabla NO queda vacía — los 12 países caen a su propio
   corte, todos marcados como rezagados (Review Focus, ítem 2).

- [ ] **Step 6: Commit**

```bash
git add public/js/tablero.js
git commit -m "Agregar selector de mes especifico dentro de Mapa general"
```

---

## Task 8: Desplegables País → Sitio en Capturar y Corregir

**Files:**
- Modify: `src/validacion.js` (`SITIOS`, agregar campo `pais` a cada entrada)
- Modify: `src/paginas.js:169,196` (agrupar `SITIOS` por país antes de pasarlo a las vistas)
- Modify: `views/corregir.ejs:67-74` (desplegable "País" antes de "Sitio")
- Modify: `views/captura.ejs:90-125` (desplegable "País" sobre la rejilla)
- Modify: `public/js/captura.js` y/o script inline (filtrado cliente de Sitio/rejilla según País elegido — revisar cuál de los dos archivos ya maneja `#cSitio`/`#fMes` antes de decidir dónde va)

**Interfaces:**
- Consumes: ninguna de otra tarea.
- Produces: `sitiosPorPais` (array `[{ pais, items: [{id, etiqueta}] }]`),
  disponible en `captura.ejs` y `corregir.ejs` vía `locals`.

**Nota:** los países van en el mismo agrupamiento que `GRUPOS_AMBITO` de
`public/js/tablero.js` (Colombia, Perú, México, Brasil, Argentina, Chile,
Costa Rica, Nicaragua, Rep. Dominicana, Guatemala, Honduras, Ecuador) — no se
inventa una agrupación nueva, se replica la ya usada en el selector
principal. Colombia agrupa `celta`/`estrella`/`agencias`; cada país LATAM
agrupa sus propios labs (y su agencia, donde ya exista); Perú agrupa solo
`peru`.

- [ ] **Step 1: Agregar `pais` a cada entrada de `SITIOS` en `validacion.js`**

Un string por entrada (`'Colombia'`, `'Perú'`, `'México'`, `'Brasil'`,
`'Argentina'`, `'Chile'`, `'Costa Rica'`, `'Nicaragua'`, `'Rep. Dominicana'`,
`'Guatemala'`, `'Honduras'`, `'Ecuador'`), mismo texto que los `nombre:` de
`GRUPOS_AMBITO` en `tablero.js` para que ambos lados digan lo mismo.

- [ ] **Step 2: `npm run lint`**

Esperado: sin salida (agregar un campo a un objeto no rompe nada que lo
consuma por `.id`/`.etiqueta`).

- [ ] **Step 3: Construir `sitiosPorPais` en `src/paginas.js`**

Función pequeña: agrupar `SITIOS` por `pais`, preservando el orden de
aparición de cada país (no alfabético — mismo orden que `GRUPOS_AMBITO`).
Pasarla como `sitiosPorPais` en los dos `render(...)` que ya pasan `sitios:
SITIOS` (líneas 169 y 196).

- [ ] **Step 4: `npm run lint`**

Esperado: sin salida.

- [ ] **Step 5: Agregar el `<select id="cPais">` en `corregir.ejs`, antes de `#cSitio`**

Opciones = un `<option>` por entrada de `sitiosPorPais`. `#cSitio` se sigue
renderizando igual (todas las opciones, con `data-pais="<%= s.pais %>"` en
cada `<option>`), y un script filtra qué opciones de `#cSitio` quedan
visibles/habilitadas según `#cPais` (mismo patrón que el filtrado cliente de
Agencias/Laboratorios en `tablero.js`, sin pedir nada al servidor). Al
cambiar `#cPais`, si el `#cSitio` actualmente elegido no es de ese país,
seleccionar el primero que sí lo sea.

- [ ] **Step 6: Igual en `captura.ejs`: agregar `<select id="fPais">` sobre la rejilla**

Cada `<th>`/columna de la rejilla ya tiene el `id` del sitio (`data-sitio`
en las celdas, línea 117) — agregar `data-pais="<%= s.pais %>"` a cada
`<th>` de cabecera y a cada `<tr>` de celdas no es necesario: basta con
agregar `data-pais` a la columna (el `<th>` y, por índice, ocultar/mostrar
las celdas correspondientes de cada fila) o, más simple, ocultar columnas
completas con CSS (`display:none` por `data-pais` no coincidente) en vez de
remover del DOM. Al cambiar `#fPais`, mostrar solo las columnas de ese país
(afecta la cabecera `<th>` y cada celda `<td>` de esa misma columna).

- [ ] **Step 7: `npm run lint`**

Esperado: sin salida.

- [ ] **Step 8: Verificación en vivo (tras el deploy de la Tarea 9)**

1. `https://ehs-tablero.vercel.app/corregir` → elegir país "Brasil" en el
   desplegable nuevo → "Sitio" debe mostrar solo los laboratorios (y agencia)
   de Brasil, no los 30+ de siempre.
2. `https://ehs-tablero.vercel.app/captura` → elegir país "Ecuador" → la
   rejilla debe mostrar solo las columnas de los sitios de Ecuador.
3. En ambas pantallas, cambiar de país debe actualizar la selección de sitio
   sin dejar seleccionado (ni visible) un sitio del país anterior.

- [ ] **Step 9: Commit**

```bash
git add src/validacion.js src/paginas.js views/corregir.ejs views/captura.ejs public/js/captura.js
git commit -m "Agregar desplegables Pais -> Sitio en Capturar y Corregir"
```

---

## Task 9: Push y verificación final en producción

**Files:**
- Ninguno (push de lo ya commiteado en las Tareas 0-8).

**Interfaces:**
- Consumes: todos los commits de las Tareas 0-8.
- Produces: deploy en producción (Vercel, automático al hacer push a
  `main`) y confirmación en vivo de que nada se rompió.

- [ ] **Step 1: `git push origin main`**

- [ ] **Step 2: Esperar el deploy y confirmar que el JS servido cambió**

`curl -s https://ehs-tablero.vercel.app/js/tablero.js | grep -c "ecuador_agencias"`
→ esperado: `1` o más (ya desplegado).

- [ ] **Step 3: Correr los pasos de verificación en vivo pendientes de las Tareas 0, 2, 3, 4, 5, 6 y 8** (listados arriba, ahora que ya hay deploy)

- [ ] **Step 4: Recorrido final — los 12 países, 4 vistas**

Para cada país del selector "Países" (Colombia, Perú, México, Brasil,
Argentina, Chile, Costa Rica, Nicaragua, Rep. Dominicana, Guatemala,
Honduras, Ecuador): abrir Mapa general → clic en el país → confirmar que
Panorama, "Capturar mes" y "Consultar y corregir" cargan sin error (acepta
"sin dato" como resultado válido para países LATAM nuevos). No hace falta
repetir Descargar reporte país por país: alcanza con Colombia y un país
LATAM (ya cubierto en sesiones previas).

- [ ] **Step 5: Reportar a Samuel el resultado del recorrido (qué se vio bien, qué quedó en "sin dato" por falta de datos reales — eso es esperado, no una falla)**
