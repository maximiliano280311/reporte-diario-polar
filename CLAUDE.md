# Reporte Diario Polar — contexto del proyecto

App web para **Retrabajos Industriales y Limpiezas Especializadas Polar**: los encargados de planta llenan el reporte diario
**PL-FOR-26 (rev. 06) "Reporte diario de operación e incidencias"** y los administradores lo revisan, lo imprimen y ven un resumen semanal.

## Reglas que siempre aplican
- **Todo el texto de la app va en español (es-MX).** Fechas en hora de México (`America/Mexico_City`).
- Solo hay **dos plantas: Querétaro y Silao** (constante `PLANTS` en `app.mjs` y en `public/app.js`; si cambian, cambiar ambas).
- Diseño: proyecto de Google Stitch **"Remix of Daily Form Dashboard"** (id `12341384296751765826`, design system "Sapphire Pulse").
  Usar solo ese proyecto. El dashboard (`views.inicio` en `public/app.js`) viene de su pantalla "Dashboard Principal";
  los tokens de Tailwind de `public/app.js` son los de ese design system.
- Estilo de código: mínimo y directo, sin dependencias nuevas (no hay `package.json`; solo Node 24 y `npx wrangler`).

## Producción
- **URL:** https://reporte-diario-polar.maxelpiloto3.workers.dev (panel admin en `/admin`).
- Corre en **Cloudflare Workers** (`worker.mjs`) con base **Cloudflare D1** `reporte-diario-polar`
  (id `78c10631-073e-452f-9170-d3cef3c9484d`). **Los datos reales viven en D1**, no en `data.db`.
- Plan: Workers Paid ($5/mes) — el hash de contraseñas (scrypt) necesita más CPU que el plan gratis.
- Fotos en **R2**, bucket `reporte-diario-polar-fotos` (binding `FILES`); en la compu van a `uploads/`.
- Secretos: `AI_API_KEY` es un *secret* del Worker (`npx wrangler secret put AI_API_KEY`); el resto de la configuración está en `vars` de `wrangler.jsonc`.
- Publicar: `npx wrangler deploy`. Cambios de esquema: editar `schema.sql` y aplicarlos a D1 con
  `npx wrangler d1 execute reporte-diario-polar --remote --command "ALTER TABLE ..."` (D1 no reaplica `schema.sql` solo).
- Probar antes de publicar: `npx wrangler d1 execute reporte-diario-polar --local --file schema.sql` y `npx wrangler dev --local`.

## Arquitectura
| Archivo | Qué es |
|---|---|
| `app.mjs` | Toda la lógica y la API (`/api/*`). Esquema del formulario `FORM`, validación, cálculos, IA. Recibe un adaptador de base async `{ get, all, run }` y uno de fotos `{ put, get }`. |
| `worker.mjs` | Arranque en Cloudflare: adaptadores D1 y R2 + archivos de `public/` (vía `ASSETS`). |
| `server.mjs` | Arranque local: Node + SQLite (`data.db`), puertos 3000 (app) y 3001 (admin). Útil para desarrollo. |
| `schema.sql` | Tablas: users, sessions (vencen a los 30 días), reports, weekly, trucks, settings, login_fails; Calidad: qrecords, lots, counters, alerts. |
| `test.mjs` | Prueba de la API y los cálculos con SQLite en memoria: `node test.mjs`. |
| `public/app.js` | Toda la interfaz (SPA con hash routing, Tailwind por CDN). La comparten `index.html` (app/teléfono) y `admin.html` (panel web). |

## Funcionalidad clave
- **Formulario PL-FOR-26** (12 secciones: la **9, visitas, salió** el 2026-11-08 y ahora es el Registro de visitantes; se dejó el hueco
  en la numeración para no mover la configuración del formulario, que va por número de sección) definido en `FORM` (`app.mjs`).
  Los reportes viejos con visitas las siguen imprimiendo (`plDoc` / `VISITAS_ANT`) y al corregirlos se conservan.
  **Sección 14 "Domingo: actividades y novedades"** (`lunes: true`, pedido del 2026-11-08): solo existe en reportes de **lunes**
  (`formDelDia` / `esLunes` en el servidor, `seccionesDel` en la app; se ve, se valida, se califica con IA y se imprime solo ese día).
  Lo que el personal le comunicó al encargado: ¿hubo algo? → actividades / novedades (al menos una) y quién lo comunicó.
  **Sección 2, tipo de cada persona** (pedido del 2026-11-14): palabra completa — Falta, Permiso, Vacaciones, **Incapacidad** (nueva), Reporte;
  también se agregó el contador "Incapacidades" (`incapacidades`) junto a Faltas, Permisos y Vacaciones.
  Los reportes viejos traen letras (F/P/V/R): la columna lleva `antes` (letra → palabra) y `valDe` (servidor y app) las muestra, imprime,
  exporta y corrige con la palabra. Campos `auto: true` los calcula el servidor:
  - Vehículos: km inicial = km final anterior de la unidad; recorrido = final − inicial. Solo se aceptan **camiones registrados de la planta**.
  - Gas: casillas N/A (tanque que no aplica / "no hubo carga") vía `disables`.
  - Material (sección 7): **recibido y entregado del día salen de Calidad** (REC y entregas de LIB, `movimientos()`), no se capturan;
    el encargado solo anota lo procesado. Saldo en planta = saldo anterior + recibido − entregado; pendientes por procesar =
    pendientes anteriores + recibido − procesado (se arrastran por planta + cliente + pieza). Los movimientos del día cuentan solo
    en el primer reporte de la planta ese día.
  - Mantenimiento: los pendientes abiertos del último reporte de la planta se copian solos.
  - Totales de hornos/ciclos, gastos y gas; químicos PT/A pasan a "químicos que hay que pedir".
  - Fotos (`type: 'photos'`, en gas, visitas, incidencias y gastos): el teléfono las reduce a JPEG ≤1600 px, se suben a `/api/upload`
    y el reporte guarda solo sus claves; el PL-FOR-26 las imprime como "Anexos".
- **Borrador**: el formulario se guarda en `localStorage` mientras se llena (uno por día) y se recupera si se cierra la página.
- **Corregir un reporte**: el encargado, el suyo de hoy; **el admin, cualquiera** (regla: todo reporte y formato nuevo debe poder
  corregirlo el admin). Se recalcula contra los reportes anteriores (`carry(plant, before)`) y después se vuelven a calcular los
  saldos de material de los siguientes de la planta (`saldar`); se vuelve a calificar. Check lists, plática y mantenimiento:
  el admin los corrige desde el registro (`#/fmtedit/FOLIO`, `POST /api/calidad/formato/editar`, mismo folio). REC y LIB no se
  corrigen (mueven lotes); el NC se actualiza mientras está abierto.
- **Reportes del admin**: filtros por planta y fechas (`GET /api/reports?planta=&desde=&hasta=&id=`) y exportar a CSV para Excel.
- **Personalización del formulario** (pestaña Formulario, solo admin, **control total**): renombrar, quitar (ocultar) cualquier sección o pregunta,
  hacerla obligatoria o no (`fields[k].required`), agregar preguntas propias (`x_...`) y **subpreguntas** (`padre` + `cuando` opcional: van
  adentro de otra pregunta de la sección y solo se ven/exigen con esa respuesta; `syncSubs` en la app, `clean` en el servidor). Los campos de
  `PROTECTED` los usa un cálculo: si se quitan, ese cálculo queda vacío. Solo la 1ª columna de una tabla fija no se quita (`canHide`). La config va en
  `settings.form` y se valida con `cleanConfig`. **Con IA**: la IA solo *propone* y el admin aplica o descarta.
- **IA** (proveedor compatible con OpenAI, `AI_BASE_URL`): califica cada reporte (resumen, calidad 0-100, retroalimentación), resumen semanal,
  propuestas del formulario. Modelo **claude-haiku-5.5** (más listo que deepseek-v4-flash y casi igual de barato; gpt-oss-120b tardaba ~1 min). Al reporte solo se le mandan las respuestas con valor (`formatAnswers`) para gastar menos tokens. Si la IA falla, el reporte se guarda
  igual como "Sin evaluar".
- **Cuentas**: autoregistro queda *pendiente* hasta que un admin lo aprueba con planta; el admin también crea cuentas, cambia roles
  (encargado ↔ admin ↔ líder; no el propio) y elimina (quita acceso, conserva reportes). `ADMIN_EMAIL` entra directo como admin.
  Roles en la base: `admin`, `colaborador` (se muestra como "Encargado") y `lider` (líder de grupo).
  El admin pone contraseña nueva a otra cuenta; cada quien cambia la suya en "Mi cuenta" (`#/cuenta`, pide la actual).
  5 intentos fallidos de inicio de sesión bloquean ese correo 15 minutos.
- **Solo admin** ve el PL-FOR-26 armado (imprimible) — el encargado ve su calificación y retroalimentación.
- Vista de **computadora** (≥1024px): menú lateral y más columnas, con clases `lg:` + `WIDE` en `public/app.js`; teléfono sin cambios.

- **Nómina** (`#/nomina/<pestaña>`, antes el artefacto "Nómina POLAR"): tablas `nom_emps`, `nom_incs`, `nom_cierres`; config en `settings.nomina`.
  El admin ve todo (pestaña Nómina con totales, cierres, sueldos y parámetros). Todo encargado nuevo trae acceso; el admin lo quita o lo da con la casilla "Nómina" en Cuentas
  (`users.nomina`) y ve Capturar, Incidencias, Bonos, Vacaciones y Empleados **de su planta y sin montos**: el servidor quita sueldos y la cantidad
  de bonos/descuentos (`empOut` / `incOut`). Áreas: Querétaro, Silao y Administración. El cálculo de la semana lo hace el panel del admin.
  **Periodo de pago por planta** (Parámetros, `settings.nomina`): día de inicio de la semana (`inicio`) y `desfase` (−1 = semana en curso,
  0 = última completa, 1-2 = semanas de atraso; p. ej. Querétaro paga del 26 al 1 y Silao del 19 al 25 el mismo sábado) — `periodo()`.
  **Cada incidencia guarda su periodo** (`data.payday`, lo calcula el servidor con `paydayDe` al capturar o al cambiarle fecha/empleado; las viejas sin él se calculan con `paydayOf`):
  se queda en ese periodo aunque cambien los parámetros y no se acumula a la siguiente (solo lo "pagar después" / diferido pasa).
  **Capturadas después del cierre** (pedido del 2026-12-05: la semana 49 se cerró el 29 de nov., 6 días antes de su pago, y lo capturado
  después no salía en la nómina): una incidencia sin pagar cuya semana ya está cerrada entra en la **siguiente nómina abierta**
  (`incPay` = `abiertaDesde(incPay0)`; `incPay0` = su periodo natural; solo el admin recibe cierres). Si se reabre la semana, regresa a ella.
  La semana cerrada avisa cuáles quedaron fuera (`trasCierre`), la nueva las marca ("capturada después de cerrar…") y Capturar /
  Incidencias siguen listando por su periodo natural. Al cerrar, `cierreAvisos()` advierte si aún no llega el día de pago o si la semana
  anterior sigue abierta; la vista de una semana abierta avisa si la anterior no se cerró.
  **Incidencias repetidas** (pedido del 2026-12-05: una incapacidad se capturó 3 veces y se descontó triple): al capturar o al cambiarle
  tipo/fecha/empleado, el servidor revisa si el mismo empleado ya tiene ese día una del **mismo tipo** o, si las dos son **ausencias**
  (`AUSENCIAS`: falta, permisos, incapacidad, vacaciones, sanción), otra ausencia (`revisaDuplicados` / `chocaInc` en `app.mjs`). Si hay,
  responde 409 con `duplicados` y la app pregunta "Esto ya está capturado" → "No guardar" / "Sí es otra, guardar de todos modos"
  (reenvía con `duplicar: true`; `nomSave`, caja `#dup`, sin redibujar para no perder lo escrito). Las repetidas que ya estaban
  (`repetidas()` en `public/app.js`: todas menos la primera capturada) salen con aviso rojo en la semana de Nómina y chip en Incidencias.
  Capturar e Incidencias tienen selector de periodo de pago para todos (`perNav`: flechas + lista con cuántas incidencias tiene cada periodo; el encargado recibe solo `inicio`/`desfase` de la config, sin montos).
  **Asistente IA** (pestaña solo admin, `POST /api/nomina/ai`): chat que acepta Excel .xlsx o CSV (se leen en el navegador sin librerías,
  `leerArchivo`) y **solo propone** altas/cambios de empleados e incidencias (`cleanNomCambios`); el admin edita o quita cada propuesta y
  "Aplicar" las guarda con las rutas normales (`nomAplicar`). Las pestañas de captura manual siguen igual Botón "Limpiar historial" del chat.
  **Pago del domingo** (`domingo`, pedido del 2026-11-14, para los que solo vienen sábado y domingo con un pago distinto cada día): solo con
  pago "Por día"; lo pone y lo ve solo el admin (está en `NOM_MONEY`). Base = sueldo × (días − 1) + domingo; una falta, permiso sin goce,
  incapacidad, día extra u hora extra con fecha de domingo usa el pago del domingo (`salDiario(e, fecha)` / `pagoDom` en `public/app.js`).
  **Domingo de los de planta** (pedido del 2026-11-21): a los de contrato `planta` con sueldo semanal (el domingo es su descanso), un
  "Día extra / domingo" con fecha de domingo se paga **fijo** (`domingoPlanta` en Parámetros, $1,000 de inicio; 0 = su sueldo diario), no con
  el sueldo diario (`domFijo` en `amountOf`, `public/app.js`). Provisionales y de confianza siguen con su sueldo diario. Si además se le da un
  bono, se captura aparte como Bono. La hora extra de ese domingo no cambia.
  **A los de pago "Por día" (fin de semana) no les aplica la LFT** (pedido del 2026-11-14; se eligió solo esto): hora extra **sencilla**
  (`facTE`, el factor de Parámetros no les aplica; la tarifa propia sí) y **no se les capturan vacaciones ni permiso con goce** (`NO_POR_DIA`
  en `app.mjs` y `public/app.js`; `sinLft` en el servidor al capturar o al cambiar tipo/empleado; Capturar los deja en gris). Ya no salían en
  Vacaciones ni en bono de puntualidad. Se decidió conservar el expediente y los avisos de menores.
  **Incapacidad de varios días** (pedido del 2026-11-14): en Capturar se elige **del día al día** (campos Del / Al y un calendario del mes,
  `incCal`: se toca el primer día y luego el último; azul fuerte = se descuenta, claro = no le tocaba trabajar; estado `N.cap.hasta`,
  `calMes`, `pick`, `syncIncap`). La app manda a la API el primer día y cuántos días son (enteros, 1-90; la API y el asistente IA siguen así) y el
  servidor guarda **una incidencia por cada día que le tocaba trabajar** (`diasIncap` en `app.mjs` y `public/app.js`), con cantidad 1,
  `data.incap = { desde, dias }` y su propio periodo de pago. Sueldo semanal: todos los días menos el domingo (descanso; con el ÷6 una semana
  completa descuenta la semana y no más). Por día (fin de semana): solo sábado y domingo. Si no queda ningún día, error. Editar una sigue
  siendo de una sola incidencia.
  **¿Trae comprobante?** (pedido del 2026-11-14): toda incapacidad nueva lleva `data.comprobante` = "Sí" (el día se paga al 50 %: se
  descuenta la mitad, `amountOf`) o "No" (no se paga, se descuenta completo). Obligatorio al capturar (`cleanInc`, también por el asistente IA);
  al corregir se puede cambiar (si lo trae después). Las de antes sin dato se quedan como "no se paga".
  **Bono de puntualidad por aplicar** (pedido del 2026-11-14): `bonosPendientes()` = meses ya terminados (los últimos 3, y solo desde la
  primera incidencia registrada) en que le toca (sin falta, retardo, permiso sin goce ni incapacidad) y aún no se aplica. Salen arriba en
  Bonos con "Aplicar bono" / "Aplicar los N", en el aviso de la pestaña Nómina y en el contador de la pestaña; **siguen avisando hasta
  aplicarlos** (a veces no se paga el día que toca por flujo). "No le toca" dice por qué ("Tuvo retardo el …, falta el …"). Aplicar = la ruta
  de siempre (`POST /api/nomina/bono` con su mes). **Entra de inmediato a la nómina de esta semana** (pedido del 2026-11-14): el servidor
  le pone `payday` = sábado de pago de hoy (si ya se cerró, el siguiente abierto), no el periodo de la fecha de su planta (en Silao caía a la
  semana siguiente). Si ya estaba aplicado sin pagar en otra semana o "para pagar después", volver a aplicarlo lo pasa a esta
  (botón "Pasar a esta nómina"). La app avisa en qué nómina entró y el admin queda viendo esa semana.
  **Sanción** (pedido del 2026-12-05): tipo `sancion`, botón "Sanción" en Capturar (todos los que capturan). Es una **suspensión sin goce
  de sueldo** por falta de disciplina, de **1 a 8 días** (LFT art. 423 fr. X; `SANCION_MAX` en `app.mjs` y `public/app.js`), **motivo
  obligatorio** (`cleanInc`, también al corregir). Se captura **del día al día** (mismo calendario que la incapacidad, `RANGO`): los días
  sin goce son los que le tocaba trabajar en ese rango (`diasSancion` / `diasSanc`, mismo criterio que `diasIncap`: el domingo es
  descanso). Se guarda UNA incidencia por empleado: `fecha` = primer día, `data.hasta` = último día, `cantidad` = esos días. Se descuenta
  completa en una sola nómina (la del primer día o la semana elegida; sueldo de cada día, columna Faltas) y quita el bono de puntualidad de
  los meses que toca (`quita`). Las repetidas revisan todo el rango. Sin `hasta` (asistente IA, capturas de antes) son `cantidad` días de
  trabajo desde la fecha. No hay sanción en dinero (la LFT prohíbe multas, art. 107).
  **Semana de nómina elegida** (pedido del 2026-12-05, primero en la sanción y luego en todas las incidencias): en Capturar y en Editar
  hay un select "Semana de nómina en que se descuenta / se paga / se aplica" (`capSem`, `semOpts`, `semSelect`). Opción '' = la de su
  fecha (como siempre: `paydayDe`; cada día de una incapacidad en la suya; si ya se cerró, la siguiente abierta). Elegir otra guarda
  `data.payday` = esa semana y `data.semElegida = true` (todos los empleados y todos los días de esa captura). Rango: de `SEM_ANTES` (2)
  semanas antes de la de su primer día a `SEM_DESPUES` (4) después de la de su último día, que no esté cerrada (`semanaPago` en
  `app.mjs`; con varias plantas la app solo ofrece las que sirven para todas). Al corregir: `payday` = una semana (se revisa si cambió
  ella, la fecha o el empleado), '' = regresa a la de su fecha; sin el campo (asistente IA, API) se conserva. Lo pagado en efectivo no
  lleva semana. `GET /api/nomina` manda `cerradas` (solo las fechas de las semanas cerradas) a todos, para que el encargado tampoco vea
  semanas cerradas y sepa cuando algo pasa a la siguiente.
  **Aguinaldo** (pedido del 2026-11-29): botón "Calcular aguinaldo" en la pestaña Nómina (solo admin; `aguinaldoView` / `calcAguinaldo`
  en `public/app.js`, estado `N.agui`). Solo calcula (no crea incidencias ni toca la base): **15 días** de sueldo (se cambia en la pantalla),
  proporcional a los días del año desde su ingreso (si entró ese año) hasta el 31 de diciembre. Sueldo diario = pago de la semana (`pagoSemana`;
  por día = sueldo × días + domingo) **÷ 7 (LFT)** de inicio, o ÷ el divisor de la nómina. Solo empleados activos (los dados de baja van en su
  finiquito); las faltas no se restan; sin fecha de ingreso = año completo con aviso. Descarga CSV.
  **Tipo de empleado** (`contrato`, `CONTRATOS`): de planta, provisional (temporales: albañiles…) o de confianza (jefes). Los de confianza y sus
  incidencias solo los ve el admin: `nomEmp` / `GET /api/nomina` no se los dan a nadie más (tampoco salen en la plática PL-FOR-25).
  **Dar de baja / Reactivar** (todos los que capturan nómina): pone o quita la fecha de baja; los dados de baja van en su propia lista.
  **Borrar empleado**: cualquier admin; se borran también sus incidencias sin pagar.
  **CURP y fecha de nacimiento** (pedido del 2026-11-10): obligatorias al dar de alta (`POST /api/nomina/emp`); la CURP se valida con
  `CURP_RE` y la fecha tiene que ser la que trae la CURP (`curpNacimiento`: posiciones 5-10 y siglo en la 17). La app llena la fecha sola al
  escribir la CURP. Con fecha de nacimiento, "menor de edad" se calcula solo (`esMenor`). Los de antes sin CURP salen con aviso en Empleados.
  Si un cambio no trae CURP / nacimiento / docs, se conservan los que tenía. **Expediente** (`DOCS_EMP`, en `app.mjs` y `public/app.js`):
  check list de documentos que se marca con X (acta, NSS, comprobante de domicilio, solicitud de empleo, contrato, RFC, INE si aplica,
  fotografía); la INE no cuenta como faltante.

- **Registro de visitantes** (`#/visitas`, en el menú de encargado, líder y admin; pedido del 2026-11-08): formato `VIS` en `FORMATOS`
  (código `REG-VIS` mientras no tenga número de control oficial), uno por visita, en `qrecords`; folio `VIS-0001`. Lista `GET /api/visitas`
  (su planta; admin todas o `?planta=`, últimos 60 días). Dependencia de gobierno → alerta a gerencia. No es obligatorio por semana ni sale en
  los registros de Calidad. El admin lo corrige (`#/fmtedit/VIS-…`).
- **Check list del líder de grupo PL-FOR-43 (MOD-009)**: rol `lider` (Cuentas, siempre con planta); el servidor solo le deja las rutas de
  `LIDER_OK` (se valida en `handleApi`, no solo en la interfaz): su check list y el Registro de visitantes (en `GET /api/calidad/form` y
  `/registro` solo le da `VIS`). Pantalla `#/cll` (SÍ / NO / N/A; NO pide observación y foto en los puntos 📷;
  avance en `localStorage`). Uno por planta al día en `qrecords` (kind `CLL`, folio `CLL-QRO-AAAAMMDD-T1`, no se edita). Resultado automático
  (`CLL_RES`; NO en punto crítico → URGENTE + alerta). Catálogo editable por el admin en `settings.cll` (`cleanCll`, inicial `CLL_INI`, horas de aviso).
  Se ve arriba del reporte del encargado de esa planta y fecha (`cllPanel`), que marca cada NO / incidencia ATENDIDO o PENDIENTE (`/api/cll/atender`);
  lo no atendido sale como pendiente del día siguiente (`pendientesCll`); NO en puntos `mant` abre pendiente de mantenimiento (`pendientesAbiertos`);
  el PL-FOR-26 imprime el PL-FOR-43 como anexo. Avisos 19:00 / 20:00 y urgentes solo dentro de la app (`avisosCll`; sin notificaciones al celular).

## Cómo probar
`node test.mjs` (base en memoria, sin IA) cubre cálculos, permisos, edición, fotos, login y el flujo de Calidad (REC → LIB → NC). Además: scripts de Node contra la API
(`fetch`) usando cuentas temporales `tmp*@polar.test` que se borran al final, y el navegador. Nunca dejar datos de prueba en producción.

## Calidad ISO 9001 (etapa 1)
Especificación: `Modificaciones App Polar/MOD_APP_POLAR_SGC_ISO9001.md` (pedido de Rodrigo, con etapas 1-3 y criterios de aceptación).
- Formatos `QFORMS` en `app.mjs` (mismo esquema que `FORM`): **PL-FOR-28 Recepción (REC)**, **PL-FOR-29 Inspección y liberación (LIB)**,
  **PL-FOR-30 No conforme (NC)**. Folios `REC-0001`… consecutivos por tipo (`counters`, `INSERT … RETURNING`), no editables.
- **Cada remisión (REC) es UN lote POLAR** `QRO|SIL-AAAAMMDD-NN` (tabla `lots`) con todos sus modelos de rack (partidas); `lots.part` y
  `lots.proceso` llevan la lista y `qty` el total. Antes del 2026-11-11 cada partida era un lote (esos se quedan así). Estados:
  EN PLANTA → LIBERADO / RETENIDO → ENTREGADO. Los modelos de un lote salen de las partidas de su recepción (`modelosDe`).
  El PL-FOR-29 elige el lote solo al escoger la remisión y captura **piezas por modelo** (tabla `modelos`, ya llena con lo que falta liberar);
  el servidor suma los totales `inspeccionadas` / `aceptadas`. El avance se lleva por lote y por modelo (`avanceLotes().modelos`,
  `libModelos` para las liberaciones viejas) y la sección 7 cuenta lo entregado en cada modelo. Un lote de un solo modelo también
  acepta los totales sin tabla (API / pruebas).
- **Remisión del lote**: todo lote está ligado a la remisión del cliente de su recepción (`lots.rec` → `remision` del REC, consulta `LOT_SQL`;
  no hay columna en `lots`). El PL-FOR-29 pide primero la **remisión** (solo aparecen sus lotes EN PLANTA) y el servidor guarda en la liberación la
  remisión del lote (si mandan otra, error). Se ve en la lista de lotes de Calidad, en el dato del lote y en el PL-FOR-29 impreso
  (las liberaciones viejas la toman del lote al abrirlas). Pedido del 2026-11-08.
- **Entregas parciales**: un lote se libera y se entrega por partes (cada PL-FOR-29 inspecciona una parte; no más de lo que queda).
  El lote sigue EN PLANTA mientras le falten piezas por liberar (`avanceLotes` / `estadoLote`). La recepción PL-FOR-28 queda
  **abierta** hasta entregar todo lo recibido (lo rechazado no cuenta): `recepcionesAbiertas`, lista "Piezas pendientes por entregar"
  en Calidad, chip "Abierta" en registros, renglón "Entrega" del documento y luz en el semáforo del admin. Lo entregado del día
  (sección 7) sale de cada PL-FOR-29 entregado (`movimientos`).
- Reglas: REC con diferencia o algún "No" → aviso + botón "Crear no conforme" precargado.
- **PL-FOR-29 apegado a ISO 9001 8.6 / 8.7** (pedido del 2026-11-08): un criterio **NOK** abre y exige piezas no OK, "¿Se corrigió y se volvió a
  revisar OK?" y "¿Qué se va a hacer?" (columnas `nok: true`). Aceptadas = OK + corregidas; **no conformes** = inspeccionadas − aceptadas
  (`rechazadas`, la calcula el servidor). Disposición:
  - **LIBERADO**: sin NOK sin corregir y sin no conformes.
  - **LIBERADO PARCIAL** (`PARCIAL`): hay NOK sin corregir; salen las aceptadas y las no conformes quedan **retenidas** (`avanceLotes().retenidas`)
    hasta cerrar su PL-FOR-30 (origen = folio LIB). Al cerrarlo con Retrabajo / Usar como está regresan a liberarse con otro PL-FOR-29; con
    Desecho / Reposición (`NC_BAJA`) salen como rechazadas. Ese NC **no retiene todo el lote** (`syncLots` lo excluye); el lote queda RETENIDO
    solo si ya no le queda otra cosa que las retenidas (`estadoLote`). Alerta si un parcial no tiene su NC.
  - **CON DESVIACIÓN**: concesión del cliente (quién autorizó); se aceptan todas las inspeccionadas.
  - **RETENIDO / NO CONFORME**: lote RETENIDO y pide NC. **RETRABAJO INTERNO**: se reprocesa y se vuelve a inspeccionar (sin NC).
- **Entrega** (sección 5): POLAR puede entregar lotes incompletos. **Aviso al cliente opcional** (pedido del 2026-11-11, quitó el aviso
  obligatorio de entrega incompleta): "¿Se le tiene que dar aviso al cliente?" (`aviso_requiere`) y, con "Sí", "¿A quién?" (`aviso_quien`,
  `cond: 'aviso'`; `entregaDe` lo exige). Los registros de antes conservan `aviso_contacto` / `aviso_fecha` / `aviso_medio` y se imprimen.
  No se entrega sin LIBERADO.
- NC abierto (que no sea de un parcial) retiene sus lotes; al cerrarlo (con fecha) vuelven a EN PLANTA (`syncLots`). 8D sugerido: lo detectó
  el cliente, >1 lote, daño con costo, o mismo cliente + tipo en 90 días.
- Alertas dentro de la app (`alerts`, solo gerencia/admin, insignia en el menú "Calidad"): nuevo NC; además se calculan: lote > 7 días
  EN PLANTA (`LOT_DAYS`), lote RETENIDO sin NC abierto y liberación parcial sin su NC.
- Catálogo de clientes por planta con especificación particular (criterio 7) y teléfono de gerencia (franja roja de emergencia):
  `settings.calidad`, se edita en Calidad (admin). Inicial: KH México y Mitchell (Querétaro), Summit Silao y Summit Guanajuato (Silao).
- Encargado: solo su planta; admin (= gerencia): todas. Documento imprimible de cada registro con pie "Documento controlado".
- Decisiones de las dudas del documento (sección 12), ajustables: lote `PLANTA-AAAAMMDD-consecutivo`, alerta a los 7 días, firma = usuario que guarda.
- **Formatos de operación** (`FORMATOS` en `app.mjs`, mismo motor y tabla `qrecords`): check lists PL-FOR-21 camión (CL21), 22 gas (CL22),
  23 horno (CL23), plática PL-FOR-25 (PLA, asistentes = empleados de Nómina) y mantenimiento PL-FOR-35 (MT: cierra el pendiente si queda
  FUNCIONANDO; un trabajo nuevo que NO FUNCIONA abre pendiente — ver `pendientesAbiertos`). **Obligatorios 1 vez por semana** (lunes a hoy)
  por planta; el PL-FOR-21 por cada unidad que no es montacargas (`GET /api/semana`, botones del inicio y semáforo del admin).
  El último check list de cada unidad sale solo del PL-FOR-21. Check list RECHAZADO → alerta a gerencia.
  **PL-FOR-21 (vehículos)**, pedido del 2026-11-11: cada punto es **OK / OK CON OBSERVACIONES / NOK** (sin N/A; `CHK_VEH`, `chkColsVeh`).
  Columnas con `cuando`: "Observaciones" con OK CON OBSERVACIONES o NOK, y "¿Qué hay que hacer?" (`accion`) solo con NOK; la app las muestra
  (`syncCuando`) y `saveFormato` las exige o las limpia. NOK es falla (no deja APROBADA). Los PL-FOR-22 / 23 siguen con sus opciones.
  Los PL-FOR-21 viejos traen BIEN / MAL / N/A: se imprimen igual, pero para corregirlos el admin tiene que volver a contestar los puntos.
  **PL-FOR-22 (gas)**, pedido del 2026-11-11: "Tanques sin golpes, corrosión o fugas" y "Cuerpo del tanque sin corrosión, golpes o daños en
  pintura" quedaron en un solo punto. **Puntos críticos** (`GAS_CRITICOS`: fugas, válvulas y presión; se marcan ⚠ en la app): si salen
  REQUIERE ATENCIÓN o FUERA DE SERVICIO piden **foto de evidencia** (columna `evidencia`, `type: 'photos'`, `cuando` + `soloCriticos`;
  `table.criticos`). Las fotos dentro de tablas las aceptan `clean` y `collect`, y `qDoc` las manda a los anexos con el nombre del punto.
- **Documentos**: PDF vigentes en `public/docs` (de la carpeta de Drive "Modificaciones App Polar"); solo con sesión (`worker.mjs` / `server.mjs`).
- **Pendiente (etapas 2 y 3):** quejas PL-FOR-31, PL-FOR-24 (no está en los archivos), calibración PL-FOR-36, tablero de
  indicadores, lista maestra de documentos (consulta de PDF), formatos de gerencia (8D, auditorías, proveedores, revisión por la dirección),
  correo a gerencia, rol "administración".

## Memoria del proyecto (decisiones y preferencias del dueño)
Lo que se fue decidiendo en las sesiones de trabajo; aplica a cualquier colaborador o asistente de IA.
- **El admin corrige todo**: cada reporte nuevo o formato nuevo debe traer desde el inicio su ruta de corrección para el admin (mismo folio,
  mismas validaciones, recalcular lo que dependa de él). Pedido del dueño el 2026-10-24.
- **Admins**: el dueño (maxelpiloto3@gmail.com) y **Rodrigo**, que es admin permanente; lo que puede hacer "el admin" lo puede hacer cualquier admin
  (no hay funciones solo para el dueño).
- **Publicar cada cambio sin preguntar** (pedido de sr.maseco el 2026-11-08; antes se esperaba el "publica" del dueño). Antes: `git pull`,
  `node test.mjs` y probar en el servidor local (`node server.mjs`); si las pruebas fallan, no se publica. Después de publicar: commit + push a `main`.
- **Nunca dejar datos de prueba en producción** ni crear cuentas directo en D1; para probar usar el servidor local.
- **Costos**: solo Workers Paid ($5/mes) + D1 + R2. Se quitó un worker de Containers (`ft-dryrun-freqtrade`) que encarecía la cuenta; no usar Containers.
- **IA**: modelo `claude-haiku-5.5` (en `wrangler.jsonc`). Si los reportes salen "Sin evaluar" seguido, regresar a `deepseek-v4-flash`.
- **Rama `formulario-google-forms`**: editor del Formulario estilo Google Forms, terminado pero **sin publicar** a petición del dueño. No juntarla con
  `main` hasta que él lo pida.
- **Pruebas de cliente (sección 8)**: las preguntas propias "Nombre del cliente", "Fecha de recepción", "Fecha de entrega", "Tipo de proceso",
  "Responsable" y "Comentarios" son subpreguntas de "Pruebas de cliente = Sí" (con "No" no se piden y el reporte se guarda). Se corrigió el
  2026-11-12 con un arreglo de una sola vez en `getConfig` (`migrarPruebas`, marca `mig:pruebas_cliente` en settings); lo que el admin
  cambie después en Formulario se respeta. Al agregar preguntas que dependen de otra, hacerlas subpreguntas en Formulario.
- **Periodo de pago** (configurado en Nómina → Empleados → Parámetros): Querétaro paga la semana en curso (lun–dom), Silao la última semana completa
  (lun–dom); el mismo sábado se pagan periodos desfasados una semana. No cambiar esos parámetros sin avisar: mueven las incidencias viejas sin periodo guardado.

## Trabajo en equipo (GitHub + Cloudflare)
- Código: https://github.com/maximiliano280311/reporte-diario-polar (rama `main` = lo publicado). Antes de empezar `git pull`; al terminar commit + push.
- Publicar: `npx wrangler login` con una cuenta que tenga acceso a la cuenta de Cloudflare del dueño (`account_id` en `wrangler.jsonc`) y `npx wrangler deploy`.
  Publicar siempre desde `main` ya actualizado (`git pull`), si no se borra lo que publicó el otro.
- Colaborador **sr.maseco@gmail.com**: publica con `wrangler` en la cuenta del dueño, pero **no puede consultar ni modificar D1**
  (`wrangler d1 execute` da error 7403). Un cambio de tablas lo tiene que aplicar el dueño o darle ese permiso en Cloudflare.
- `AGENTS.md` solo apunta a este archivo (para Codex u otros asistentes); el contexto vive aquí.

## Pendientes conocidos
- No existe "olvidé mi contraseña" por correo (el admin pone una nueva).
- No hay firma digital.
- Las fotos subidas que no se envían en un reporte quedan huérfanas en R2.
- El dashboard en Stitch aún dice "Proyectos activos"/"Bloqueos"; la app usa "Material por cliente"/"Incidencias del día".
