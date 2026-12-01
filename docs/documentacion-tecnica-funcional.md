# Documentación técnica, lógica y funcional — Tablero EHS 2026

Este documento reúne, en un solo lugar, cómo está construido el tablero EHS
(Environment, Health & Safety) de EssilorLuxottica Colombia: qué problema
resuelve, cómo se organiza el dato, qué reglas de negocio gobiernan cada
cálculo, cómo funciona cada pantalla, y cómo se despliega. Está pensado para
servir de base a informes educativos o de rendición de cuentas: cada sección
puede extraerse o resumirse por separado sin perder sentido.

URL de producción: https://ehs-tablero.vercel.app/

---

## 1. Qué problema resuelve

El área de EHS mide, mes a mes, el desempeño ambiental (agua, energía,
residuos) y de seguridad (accidentalidad) de la operación de lentes de
EssilorLuxottica en Colombia y, desde noviembre de 2026, de diez países más
de Latinoamérica. Antes del tablero, esa medición vivía en un libro de Excel
mantenido a mano, con fórmulas copiadas entre hojas mes a mes — un mecanismo
frágil: bastaba una celda pegada encima de una fórmula para que un KPI
completo quedara mal calculado durante meses sin que nadie lo notara (ver
sección 8).

El tablero reemplaza ese libro por:

- Una base de datos donde el dato crudo se escribe una sola vez.
- Un cálculo de cada indicador hecho una sola vez, en la base de datos, nunca
  copiado ni repetido en el código de cada pantalla.
- Una interfaz web para capturar datos nuevos, corregir datos pasados, y
  visualizar el resultado — todo contra esa misma base.

La idea central es que **el número que ve un gerente en el tablero y el
número que un analista usa para reportar a corporativo salgan siempre del
mismo cálculo**, nunca de dos fórmulas parecidas que un día dejan de
coincidir.

---

## 2. Arquitectura técnica

### 2.1 Las tres capas

```
Postgres (Neon)  →  Node.js (Express-like, sin framework)  →  HTML/EJS + JS vanilla + ECharts
   el dato            la API y las reglas de negocio              lo que ve el usuario
```

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| Base de datos | PostgreSQL, alojado en **Neon** (serverless Postgres) | Guarda el dato crudo y calcula cada indicador mediante **vistas SQL** — nunca JavaScript. |
| Servidor | **Node.js**, desplegado como funciones serverless en **Vercel** | Expone 9 endpoints `GET /api/ehs/*` de solo lectura más los de captura/corrección; valida parámetros; nunca calcula un indicador, solo da forma a la respuesta. |
| Front-end | HTML servido con plantillas **EJS**, JavaScript sin framework (`public/js/*.js`), gráficas con **ECharts** | Dibuja el tablero, las pantallas de captura/corrección y el reporte descargable. |

No hay React, Vue ni build step de front-end: cada página es un archivo
`.ejs` que el servidor rellena, y el JavaScript del navegador es el mismo
código fuente que corre, sin transpilar.

### 2.2 Por qué dos adaptadores de base de datos

El proyecto nació sobre SQL Server (motor corporativo de EssilorLuxottica) y
se portó a Postgres/Neon para la fase de entrega sin depender de que IT
habilitara un servidor. Por eso conviven dos archivos con la misma lógica:

- `src/datos/adaptador_sql.js` — el original, contra SQL Server (`mssql`).
- `src/datos/adaptador_pg.js` — el que corre hoy en producción, contra
  Postgres (`pg`). Es un **puerto mecánico**: misma lógica de negocio, mismas
  claves de respuesta, solo cambia la sintaxis SQL (`ISNULL`→`COALESCE`,
  parámetros con nombre → `$1,$2,...` posicionales, etc.).

`src/datos/index.js` elige cuál de los dos usar. Hoy, en producción, el modo
activo es `pg` (confirmable en vivo contra `GET /api/ehs/salud`).

### 2.3 Flujo de una petición

1. El navegador pide, por ejemplo, `GET /api/ehs/panorama?ambito=nacional`.
2. `src/rutas_api.js` valida que `nacional` sea un ámbito conocido y que el
   parámetro `kpi` (si aplica) exista en la lista de KPI válidos.
3. Llama a `datos.panorama({ anio, mes, ambito })`.
4. `adaptador_pg.js` arma una o varias consultas SQL contra las **vistas**
   del esquema `ehs` (nunca contra las tablas crudas directamente para
   cálculos), y da forma al resultado en JSON.
5. El front-end (`public/js/tablero.js`) recibe ese JSON y pinta la pantalla.

Ninguna fórmula de negocio (agua por lente, frequency rate, etc.) existe más
de una vez: vive en las vistas SQL (`postgres/02_vistas.sql`), y tanto el
tablero como el reporte descargable como la vista "Datos" leen de ahí.

---

## 3. Modelo de datos

### 3.1 Las nueve magnitudes crudas

Todo se deriva de nueve números que se capturan por **sitio** y por **mes**:

| Magnitud | Unidad |
|---|---|
| Residuos peligrosos | kg |
| Residuos aprovechables | kg |
| Residuos ordinarios | kg |
| Agua | m³ |
| Energía | kWh |
| Accidentes con días perdidos | conteo |
| Unidades buenas producidas (lentes) | lentes |
| Horas-hombre personal fijo | horas |
| Horas-hombre personal temporal | horas |

Perú y los países LATAM nuevos reportan el residuo como un solo total (sin
desglose peligroso/aprovechable/ordinario) — una décima magnitud,
`residuo_total_kg`, tratada como un numerador más, no como un caso especial
en el código.

### 3.2 Sitios y ámbitos

- **Sitio**: una ubicación física real que reporta datos — un laboratorio
  (`celta`, `brasil_sumare`, ...) o una agencia (`chile_megalux_ag`, ...).
  Vive en la tabla `ref.dim_sitio`.
- **Ámbito**: cualquier cosa que se pueda seleccionar en el tablero y tenga
  su propio corte de mes y su propia meta: un sitio individual, un país
  (`mexico`), una región (`latam`, `andina`), o un agregado histórico de
  Colombia (`nacional`, `colombia_peru`). Un ámbito "es" uno o varios sitios
  sumados, nunca un cálculo propio.
- **Puente** (`ref.bridge_ambito_sitio`): la tabla que dice qué sitios
  componen cada ámbito agregado. Sumar una fila aquí es lo único que hace
  falta para que un sitio nuevo entre a contar en su país y en LATAM.

### 3.3 Los agregados de Colombia (el patrón original)

```
Nacional Labs         = Celta + Estrella
Colombia ("nacional") = Celta + Estrella + Agencias
Colombia + Perú       = Celta + Estrella + Agencias + Perú
```

"Agencias" en Colombia es, hoy, un único sitio ya consolidado en el Excel
original — no una suma de varias agencias individuales. Ese mismo patrón
("un solo valor de Agencias por país") es el que se extendió a los demás
países LATAM en noviembre de 2026 (sección 7).

---

## 4. Las tres reglas de negocio no negociables

Viven documentadas en `ehs/CLAUDE.md` y se implementan **una sola vez**, en
las vistas SQL — nunca se repiten a mano en el código de una pantalla.

### Regla 1 — YTD = suma de numeradores ÷ suma de denominadores

El acumulado del año (year-to-date) nunca es un promedio de los ratios
mensuales. Es la suma de todo lo crudo de enero al mes en curso, dividida al
final. Esto hace que un mes de baja producción no distorsione el acumulado
con el mismo peso que un mes de producción normal.

### Regla 2 — Los agregados se construyen sumando magnitudes crudas

```
✓  agua_nacional / lentes_nacional
✗  (agua_celta/lentes_celta + agua_estrella/lentes_estrella) / 2
```

El ratio de un país nunca es el promedio de los ratios de sus sitios. Es la
suma del agua de todos sus sitios, dividida entre la suma de lentes de
todos sus sitios.

### Regla 3 — Un mes cuenta para un ámbito solo si TODOS sus sitios reportantes lo reportaron

Se mira "todos los sitios del ámbito que ya han reportado alguna vez", no
"todos los sitios que existen en el mundo". Así, si Colombia ya reportó
agosto pero Perú todavía no, "Colombia + Perú" se queda en julio (el último
mes que ambos tienen) mientras Colombia sola sigue avanzando a agosto — cada
ámbito muestra su propio corte, y ninguno finge estar más adelantado de lo
que realmente está.

**Consecuencia práctica de esta regla**: dar de alta un sitio nuevo y
cargarle solo un mes suelto (por ejemplo, diciembre) hace que los meses
anteriores de su país dejen de contar para el agregado — no porque se borre
nada, sino porque ese sitio ahora también exige reportar y no lo hizo. Por
eso la recomendación operativa es cargar el año completo de una vez, o
esperar a tenerlo.

---

## 5. Los cinco indicadores (KPI)

```
agua_por_lente      = agua_m3 × 1000 / lentes                     [litros/lente]
energia_por_lente    = energia_kwh / lentes                        [kWh/lente]
residuos_por_lente   = (peligroso+aprovechable+ordinario) × 1000 / lentes   [gramos/lente]
frequency_rate       = accidentes_dafw / horas_hombre × 1 000 000
accidentes_dafw      = conteo acumulado del año
```

Todas las metas son **techo**: cumplir es quedar por debajo del número.
Cada ámbito tiene su propia meta — nunca hereda la de un ámbito más amplio.
Las metas de Colombia vienen del scorecard corporativo 2026; las de los
países LATAM nuevos, de la hoja "TARGETS" del libro `EHS BD LATAM.xlsx`.

Presentación: máximo 2 decimales en todo el tablero y el reporte, salvo en
la vista "06 Datos" y en la pantalla de Captura, donde se muestra la
lectura cruda sin redondear a propósito — ahí la cifra es el dato de
auditoría, no el indicador reportado.

---

## 6. Las pantallas y su función

| Pantalla | Para qué sirve |
|---|---|
| **00 Mapa general** | Resumen de los 12 países de un vistazo: quién está al día y quién va rezagado. |
| **01 Panorama** | Los 5 KPI de un ámbito elegido, al corte del mes, con su meta y su estado (cumple/riesgo/incumple/sin meta/sin dato). |
| **02 Agua y Energía / 03 Ambiental / 04 Seguridad** | El detalle mensual y la serie histórica de cada familia de KPI. |
| **05 Calidad del dato** | Avisos automáticos sobre datos sospechosos o ausentes. |
| **06 Datos** | La tabla cruda, mes a mes, sitio por sitio — la vista de auditoría. |
| **Capturar mes** | Donde se escribe el dato de un mes nuevo, sitio por sitio. |
| **Consultar y corregir** | Donde se corrige un dato ya publicado, con motivo obligatorio. |
| **Descargar reporte** | Exporta el detalle a CSV/Excel. |

El selector de ámbito (cabecera del tablero) agrupa las opciones en
Consolidados, Laboratorios, Agencias y Países — la misma jerarquía
País → Laboratorio individual / Agencias-país-consolidado se repite en
Capturar y en Corregir, para que elegir un sitio se sienta igual en
cualquier pantalla.

---

## 7. La expansión LATAM y las "Agencias por país" (noviembre 2026)

En noviembre de 2026 el tablero pasó de cubrir solo Colombia y Perú a cubrir
11 países de Latinoamérica más Estados Unidos (luego retirado por falta de
dato real). Esto se hizo en capas, cada una documentada en su propio script
SQL dentro de `postgres/`:

1. `06_paises_latam.sql` — da de alta los países, regiones (Andina,
   Centroamérica y Caribe) y sus puentes.
2. `07_meta_colombia.sql` / `08_lecturas_latam.sql` — cargan las metas 2026
   y las lecturas reales enero-octubre de cada país nuevo.
3. `10_agencias_pais_estructura.sql` (24-nov-2026) — da de alta un sitio
   "Agencias `<País>`" genérico para los 7 países que todavía no tenían
   ninguna agencia individual (México, Argentina, Costa Rica, Nicaragua,
   Rep. Dominicana, Guatemala, Ecuador), replicando el mismo patrón que ya
   existía para Colombia y para las 4 agencias reales (Chile, Honduras,
   2 de Brasil). Cada una queda puenteada a su país y a `latam`, **sin**
   ninguna lectura ni meta todavía — se dejan "sin dato" hasta que el área
   entregue el número real, nunca se inventa un cero.

### 7.1 El bug descubierto y corregido el mismo día de este documento

Al dar de alta esas 7 agencias nuevas sin ninguna lectura (ni siquiera en
cero), tres endpoints de la API (`panorama`, `serie-mensual`, `datos`)
devolvían **404** en vez de mostrar "sin dato": su lógica interna no sabía
calcular "el último mes con dato" cuando no existía ningún mes con dato, y
trataba esa ausencia total como si el ámbito no existiera. En el navegador
esto se veía como la pantalla de Panorama quedando congelada al elegir
cualquiera de esas 7 agencias.

**La corrección** (`src/datos/adaptador_pg.js`, commit `36fe8bc`): los tres
endpoints ahora distinguen explícitamente entre "ámbito inválido" (sigue
siendo error) y "ámbito válido sin ninguna lectura todavía" (ahora responde
200, con todos los KPI en estado `sin_dato`). Se verificó en producción
contra los tres endpoints antes y después del despliegue.

Este caso es un buen ejemplo educativo de una clase de error común en
software de datos: **el camino feliz (hay al menos un dato) se prueba
siempre; el camino de "cero datos, nunca ninguno" solo aparece la primera
vez que un ámbito genuinamente nuevo lo atraviesa.**

---

## 8. Los errores heredados del Excel original (por qué el tablero existe)

Auditado en agosto de 2026, el libro `KPI's EHS 2026.xlsx` tenía errores que
alteraban números ya reportados a corporativo — documentados en detalle en
`ehs/CLAUDE.md`. El más grave: la celda de accidentes con días perdidos de
Celta en mayo estaba escrita a mano como `0`, sobrescribiendo una fórmula, y
eso hacía que el frequency rate de todo el año se calculara sobre 1
accidente en vez de 2. El patrón común a casi todos los errores: **una
celda escrita a mano donde debía haber una fórmula** — el riesgo estructural
de cualquier proceso que depende de copiar números a mano entre hojas cada
mes. El tablero elimina ese riesgo porque cada número se escribe una sola
vez, en un solo lugar, y el cálculo nunca se copia.

---

## 9. Infraestructura y despliegue

| Pieza | Qué es |
|---|---|
| **Neon** | Postgres serverless donde vive la base `ehs-tablero-neon`, rama `main`. Las migraciones se aplican manualmente vía su consola web SQL (no hay variables de entorno locales que permitan conectarse desde la máquina de desarrollo). |
| **Vercel** | Aloja el servidor Node como funciones serverless. Despliega **automáticamente** con cada `git push` a `main` — no hace falta un paso manual de "subir a producción". |
| **GitHub** | `github.com/samuessilor/ehs-tablero`, repositorio limpio: solo el contenido de `app/` llega al remoto, sin rastro de herramientas de asistencia (regla del área). |

Flujo de un cambio: editar código → comitear → `git push origin main` →
Vercel construye y despliega en minutos. Un cambio de **estructura de base
de datos** (una tabla o columna nueva) es un paso aparte, manual, contra la
consola de Neon — el código y la base de datos no se despliegan juntos
automáticamente.

---

## 10. Glosario rápido

| Término | Significado |
|---|---|
| **Ámbito** | Cualquier cosa seleccionable con su propio corte y meta: un sitio, un país, una región, un agregado de Colombia. |
| **Corte** | El último mes que un ámbito tiene publicado — nunca es el mismo para todos los ámbitos a la vez (Regla 3). |
| **YTD** | Year-to-date: acumulado de enero al mes del corte. |
| **Vigente** | Una meta puede tener varias filas históricas; solo una está marcada `vigente = true` por ámbito/KPI/año — esa es la que se usa. |
| **Sin meta** | El ámbito tiene dato real pero nadie ha fijado todavía su objetivo. |
| **Sin dato** | El ámbito no tiene ninguna lectura capturada todavía para ese mes/año. |
| **Bitácora** | El registro de quién corrigió qué y por qué (R.5.3.4) — hoy sin exigir el nombre de quien captura, pendiente de un sistema de login futuro. |

---

*Documento generado a partir del código y la configuración vigentes del
proyecto en `C:\Users\samuel\EssilorLuxottica\ehs\entrega-reunion\app` al
1 de diciembre de 2026. Para el detalle exhaustivo de las correcciones del
Excel original, ver `ehs/CLAUDE.md`; para la migración de agencias por país,
ver `postgres/10_agencias_pais_estructura.sql` y
`postgres/DATOS-FALTANTES-LATAM.md`.*
