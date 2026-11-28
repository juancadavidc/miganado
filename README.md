# miganado 🐂

App fullstack para gestionar **ceba de ganado**: el dueño compra ganado en feria,
lo pone al cuidado de un cuidador en una finca, y registra el lote (compra,
animales, gastos y fotos). Incluye mapa de potreros y captura de la **planilla de
feria** por foto (OCR con IA). El `Lote` cubre el ciclo completo: la **compra**,
la **ceba en finca** (pesajes en el tiempo → **GMD**) y las **ventas** (una o
varias salidas, hasta cerrar el lote y ver la utilidad).

Inspirada en la planilla **Centro Comercial Ganadero SAS** (Buenavista, Córdoba).

**Manejo por chat:** los movimientos (compras, pesajes, gastos, fletes, ventas,
cambios de potrero) se registran hablándole a un **agente por Telegram**, y la app
web queda para **ver**: un mapa vivo con los potreros y el ganado caminando en cada
uno; al tocar un animal se abre su ficha. Ver [Agente por Telegram](#agente-por-telegram).

> ¿Hacia dónde va? Mira [`docs/roadmap.md`](docs/roadmap.md) para la priorización
> de las próximas funcionalidades (rotación de potreros, sanidad, reportes de
> rentabilidad).

## Stack

- **Frontend:** Vite + React + TypeScript + React Router. **PWA** instalable
  (vite-plugin-pwa).
- **Backend:** Express + TypeScript + Prisma + JWT + Multer + Zod.
- **DB:** PostgreSQL 16 (en docker-compose).
- **Almacenamiento de fotos:** Cloudflare R2 (S3-compatible, AWS SDK).
- **IA:** Anthropic Claude (Vision) para extraer la tabla de la planilla de feria.

## Estructura

```
miganado/
├── docker-compose.yml      # Postgres 16
├── backend/                # API Express
│   ├── prisma/             # esquema y migraciones
│   ├── src/
│   │   ├── server.ts
│   │   ├── routes/         # auth, fincas, potreros, lotes, lotesImport,
│   │   │                   #   animales, gastos, pesajes, fotos, anotaciones,
│   │   │                   #   traslados, bulk
│   │   ├── telegram/       # bot (long polling), agente Claude y sus tools
│   │   ├── middleware/auth.ts
│   │   └── lib/            # prisma, env, r2 (Cloudflare), fincaAccess (permisos)
│   └── uploads/            # (legado; las fotos hoy van a R2)
└── frontend/               # SPA Vite + React (PWA)
    └── src/
        ├── pages/          # Login, Registro, Mapa, Dashboard, Fincas, FincaDetalle,
        │                   #   LoteForm, LoteImport, LoteDetalle, Traslados, Bulk
        ├── components/      # Navbar, PotreroMapa, Anotaciones, Prenez, SexoBadge, ...
        ├── auth/           # contexto auth
        ├── api/            # cliente fetch + manejo token
        └── lib/format.ts   # formato dinero/peso/fecha
```

## Setup local

### 1. Levantar PostgreSQL

```bash
docker compose up -d
```

Postgres queda en `localhost:5433` (puerto **5433** para no chocar con otras
instancias locales).

### 2. Backend

```bash
cd backend
cp .env.example .env       # ajusta JWT_SECRET y, si usarás OCR/fotos, las claves de Anthropic y R2
npm install
npx prisma migrate deploy  # aplica las migraciones existentes
npm run dev                # http://localhost:4000
```

Variables de entorno (ver `backend/.env.example`):

| Variable | Para qué |
|----------|----------|
| `DATABASE_URL` | conexión a Postgres |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | firma/expiración del token |
| `CORS_ORIGIN` | origen permitido del frontend |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL` | OCR de planillas con Claude Vision |
| `TELEGRAM_TOKEN_KEY` | llave para cifrar el token del bot de Telegram de cada cuenta; vacía = Telegram deshabilitado |
| `AGENTE_MODEL` | modelo del agente del chat (default `claude-opus-5-5`; usa `ANTHROPIC_API_KEY`) |
| `OPENAI_API_KEY` | transcripción de las notas de voz del bot (`gpt-4o-mini-transcribe`); vacía = el bot no entiende voz |
| `APP_URL` | URL pública de la app web, para los links al mapa que comparte el agente |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`, `R2_PUBLIC_URL` | almacenamiento de fotos en Cloudflare R2 |

### Endpoints REST

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET  | `/api/health`        | health check |
| GET  | `/api/telegram`      | estado del bot de Telegram de la cuenta (configurado, `@usuario`, chat vinculado) |
| PUT  | `/api/telegram`      | conectar el bot de la cuenta (`token` de @BotFather; se valida con Telegram y se guarda cifrado) |
| DELETE | `/api/telegram`    | quitar el bot de la cuenta |
| POST | `/api/telegram/codigo` | link de un solo uso (15 min) `t.me/<bot>?start=<código>` para vincular el chat |
| POST | `/api/auth/register` | registrar (documento, nombre, password) |
| POST | `/api/auth/login`    | login con documento |
| GET  | `/api/auth/me`       | usuario actual |
| GET  | `/api/fincas`        | listar fincas (propias, que cuido y compartidas conmigo), cada una con `miRol` (`DUENO`/`CUIDADOR`/`LECTOR`) |
| GET  | `/api/fincas/:id`    | detalle de finca + `miRol`, lectores y traslados pendientes (estos dos vacíos para un lector) |
| POST | `/api/fincas`        | crear finca |
| PUT  | `/api/fincas/:id`    | editar nombre/propiedades |
| DELETE | `/api/fincas/:id`  | eliminar finca (solo dueño) |
| POST | `/api/fincas/:id/cuidador` | asignar/cambiar cuidador |
| DELETE | `/api/fincas/:id/cuidador` | quitar cuidador |
| POST | `/api/fincas/:id/lectores` | compartir la finca en solo lectura con un usuario registrado (`documento`); acceso inmediato — solo dueño |
| DELETE | `/api/fincas/:id/lectores/:userId` | dejar de compartir: lo hace el dueño, o el mismo lector para salirse |
| POST | `/api/fincas/:id/dueno` | transferir propiedad (requiere aceptación) |
| GET  | `/api/potreros?fincaId=` | listar potreros de una finca |
| POST | `/api/potreros`      | crear potrero |
| PUT  | `/api/potreros/:id`  | editar (nombre, notas, metadatos, ocupado, grid) |
| DELETE | `/api/potreros/:id`| eliminar potrero |
| GET  | `/api/lotes`         | listar mis lotes (con `cantidadVendida`, `ingresosVentas`, `gastosTotal` y `gastosPendiente` por tipo para el dashboard) |
| GET  | `/api/lotes/:id`     | detalle de un lote (animales, gastos, pesajes, ventas, fotos, anotaciones) |
| POST | `/api/lotes`         | crear lote |
| PUT  | `/api/lotes/:id`     | editar lote (campos según rol dueño/cuidador) |
| DELETE | `/api/lotes/:id`   | eliminar lote (solo dueño) |
| POST | `/api/lotes/:id/mover` | mover el lote a un potrero de su finca (`potreroId`, o `null` para sacarlo); el potrero que recibe queda ocupado y el que se vacía pasa a descanso |
| GET  | `/api/mapa?fincaId=` | mapa vivo: potreros de la finca + lotes que siguen en finca (cabezas, peso actual, potrero, animales individuales sin vender) |
| POST | `/api/lotes/extract` | OCR: extraer lotes de una foto de planilla (no guarda) |
| POST | `/api/lotes/bulk`    | guardar varios lotes de una vez |
| POST | `/api/animales`      | crear animal individual en un lote |
| PUT  | `/api/animales/:id`  | editar animal |
| DELETE | `/api/animales/:id`| eliminar animal |
| POST | `/api/animales/:id/separar-cria` | separar la cría de una VP: pide el peso de la madre (pasa a HV) y crea la cría (HL/ML) ligada a ella |
| GET  | `/api/crias?fincaId=&loteId=` | crías al pie con madre, lote, nacimiento y estado (`AL_PIE`, `DESTETADA`, `VENDIDA`, `MUERTA`) |
| POST | `/api/crias`         | registrar una cría al pie de una vaca (`madreId`) o del lote: sexo, nacimiento/llegada, si vino con la vaca, peso opcional |
| PATCH | `/api/crias/:id`    | actualizar cría: peso, marca, destete (`destetadoAt`) o muerte (`muerteFecha` + nota, también anotada en la madre) |
| POST | `/api/crias/venta`   | vender varias crías en una salida (solo dueño): una `Venta` por cría; precio por cría, total repartido parejo o al kilo; la deducción se reparte según la plata de cada cría. Devuelve el reparto por lote y las madres que quedaron sin cría al pie |
| POST | `/api/prenez`        | registrar preñez de una vaca (VP) |
| PUT  | `/api/prenez/:id`    | completar/editar evento (parto + crías, o aborto) |
| DELETE | `/api/prenez/:id`  | eliminar evento de preñez |
| POST | `/api/gastos`        | crear gasto (`tipo` del catálogo, `monto`, `pagado`; `descripcion` opcional salvo en `OTRO`) |
| PATCH | `/api/gastos/:id`   | marcar un gasto como pagado / pendiente (`pagado`) — solo dueño |
| DELETE | `/api/gastos/:id`  | eliminar gasto |
| POST | `/api/bulk/gastos-transporte` | repartir el flete de un viaje entre varios lotes (un `Gasto` `TRANSPORTE` por lote, prorrateado por cabeza) |
| POST | `/api/pesajes`       | registrar pesaje del grupo (fecha, cabezas, peso total) |
| DELETE | `/api/pesajes/:id` | eliminar pesaje |
| POST | `/api/ventas`        | registrar una salida del lote (total o parcial; con `animalId` vende ese animal) — solo dueño |
| DELETE | `/api/ventas/:id`  | eliminar venta (las cabezas vuelven a contar como en finca) — solo dueño |
| POST | `/api/fotos`         | subir foto (form-data: `foto`, `loteId` o `animalId`) → R2 |
| DELETE | `/api/fotos/:id`   | eliminar foto |
| POST | `/api/anotaciones`   | crear anotación (en `loteId`, `animalId` o `gastoId`) |
| PUT  | `/api/anotaciones/:id` | editar anotación |
| DELETE | `/api/anotaciones/:id` | eliminar anotación |
| GET  | `/api/traslados`     | traslados recibidos y enviados |
| POST | `/api/traslados/:id/aceptar`  | aceptar traslado (destinatario) |
| POST | `/api/traslados/:id/rechazar` | rechazar traslado (destinatario) |
| POST | `/api/traslados/:id/cancelar` | cancelar traslado (quien lo creó) |

Las fotos se almacenan en Cloudflare R2 y se sirven mediante `R2_PUBLIC_URL`.

### 3. (Opcional) Cargar datos de prueba

```bash
cd backend
npm run seed
```

Crea (o resetea) un usuario demo y lotes de muestra basados en la planilla real.

- **Documento:** `1234`
- **Contraseña:** `miganado`

El script borra los datos previos del usuario demo antes de recrearlos, así que
se puede ejecutar tantas veces como quieras — los datos quedan en un estado
conocido.

### 4. Frontend

```bash
cd frontend
npm install
npm run dev                # http://localhost:5173
```

El dev server tiene proxy a `/api` hacia `localhost:4000`.

### 5. Build de producción

```bash
cd frontend && npm run build   # dist/ (genera además los assets PWA)
cd backend && npm run build    # dist/
```

## Modelo de datos

- **User** — login con número de documento de identidad. Puede ser dueño y/o
  cuidador de varias fincas. Puede conectar **su propio bot de Telegram**
  (`telegramBotToken` cifrado, `telegramBotId`, `telegramBotUsername`) y el chat
  vinculado a ese bot (`telegramChatId`, vía código de un solo uso
  `telegramCodigo`/`telegramCodigoExpira`).
- **Finca** — unidad de propiedad y pastoreo. Tiene un **dueño** y, opcional, un
  **cuidador**. Capacidad fija (ancho del mapa: 16/32/64 columnas) y
  `propiedades` libres (clave-valor: ubicación, municipio, vereda, etc.). Todo lo
  que vive en la finca (potreros y lotes) hereda quién la posee y la cuida.
- **FincaLector** — usuario con quien el dueño comparte una finca en **solo
  lectura** (socio, contador). Clave `(fincaId, userId)`.
- **Potrero** — zona de pastoreo dentro de una finca. Estado *Ocupado* / *En
  descanso* (manual, o automático al mover un lote) con fecha, `metadatos` libres (área, tipo de pasto, aforo,
  agua…) y posición/tamaño en el mapa visual (`gridX/Y/W/H`).
- **Lote** — **compra** de un lote de ganado en feria/subasta (la unidad principal;
  nace al comprar, antes de cebarlo): fecha, n° feria, n° lote, sexo,
  cantidad, peso total/promedio, valor final ($/kg), valor total, deducción,
  referencia, valor a pagar (lo que se paga al comprar), notas. `cantidad` es
  siempre **lo comprado** y no cambia al vender: las cabezas que quedan en finca
  salen de restarle las ventas. Opcionalmente apunta al **potrero** donde pasta hoy
  (`potreroId`, con `potreroDesde`); sin historial de rotaciones todavía.
- **Pesaje** — pesaje del lote completo en el tiempo (manejo **por grupo**): fecha,
  cabezas pesadas y peso total. La app calcula el promedio por cabeza y la
  **ganancia media diaria (GMD)** entre pesajes consecutivos; si la compra tiene
  peso de entrada, la GMD arranca desde ahí.
- **Venta** — **salida** de ganado del lote: fecha, cabezas, peso de salida,
  valor de la venta, deducción (comisión, báscula) y valor recibido; opcionalmente
  comprador y nota. El ganado se vende **al kilo**: el formulario pide peso de
  salida y precio por kilo, y calcula el valor (kilos × $/kg). En la base el peso
  sigue siendo opcional para no romper ventas viejas.
  Un lote tiene **1 entrada y N salidas**: se venden las cabezas que ya están
  listas y el resto sigue cebándose, así que la **venta parcial es la norma**. El
  lote se cierra cuando la suma de cabezas vendidas iguala la comprada, y ahí se
  muestra la **utilidad neta** (ingresos − compra − gastos). Si la salida es de un
  `Animal` registrado individualmente, la venta lo apunta y ese animal queda
  marcado como vendido (una sola vez).
  El **dashboard** suma en la card **Utilidad** lo ganado con lo ya vendido, también
  en ventas parciales: ingresos − (compra + gastos) prorrateados por las cabezas
  vendidas (`utilidadVendido` en `frontend/src/lib/ventas.ts`). En un lote cerrado
  coincide con su utilidad neta; en uno parcial es un estimado (asume el mismo costo
  por cabeza).
  En la tabla del dashboard, la columna **Vendido en** muestra lo recibido por cada
  lote, y al tocar un lote su detalle completo se abre en un **modal** sin salir del
  dashboard (la ruta `/lotes/:id` sigue funcionando).
  La card **Valor a pagar** del dashboard cuenta solo lo que queda en finca (la
  compra prorrateada por las cabezas sin vender) y la card **Vendido** suma lo
  recibido en todas las ventas, con las cabezas vendidas.
- **Animal** — animales individuales dentro de un lote, con su propio peso / sexo
  / identificador. Se puede marcar vendido uno solo, sin tocar el resto del lote.
  **Separar cría:** una VP se compra como una sola cabeza (vaca + cría al pie). Al
  separarla se pesa la madre (obligatorio) y pasa a **HV**; la cría queda como
  animal aparte (**HL** hembra / **ML** macho) con `madreId` apuntando a la madre,
  para venderla sola con trazabilidad. Como la cría no fue una cabeza comprada, su
  venta queda con `cantidad = 0`: suma a los ingresos del lote pero no descuenta
  cabezas, y su plata entra en la utilidad cuando se venda la madre.
- **Crías** — una cría al pie es un `Animal` con `esCria`: no fue una cabeza
  comprada, así que su venta suma plata al lote sin descontarle cabezas. Va pegada
  a su madre (`madreId`) o solo al lote cuando las vacas no están registradas una
  por una; una vaca puede tener más de una (mellizos). Guarda `nacimiento` (o la
  fecha de llegada si `vinoConMadre`), peso opcional y su estado: al pie, destetada
  (`destetadoAt`: queda de levante en el lote), vendida (tiene `Venta`) o muerta
  (`muerteFecha`; sale del mapa y deja una anotación en la madre). Cuando una vaca
  se queda sin crías al pie, la app **no** la pasa sola de VP a HV: el agente le
  pregunta al dueño (una vaca que vende o pierde la cría puede seguir siendo de
  cría). La **venta de crías** reparte la plata entre los lotes de las crías: por
  precio de cada una, el total parejo cuando no hubo precios exactos, o al kilo.
- **Prenez** — evento reproductivo de una **vaca parida (VP)**: arranca cuando se
  confirma la preñez (fecha de diagnóstico) y se completa al parir (fecha de parto
  + cuántas crías macho/hembra) o al abortar. Una vaca acumula varios → es su
  histórico de partos. Las crías se **cuentan**, no se crean como animales aparte
  (salvo al **separar la cría** de una VP, ver `Animal`).
- **Gasto** — gastos asociados al lote. Cada uno tiene un **tipo** de un catálogo
  fijo (para poder filtrar y sumar por tipo), un detalle opcional y un estado
  **pagado / pendiente**: la comisión del cuidador, por ejemplo, a veces se paga en
  la venta y hasta entonces se debe. El lote muestra "Por pagar" con lo pendiente;
  solo el dueño marca un gasto como pagado. El dashboard suma lo pendiente de todos
  los lotes en la card **Por pagar** (con el desglose por tipo; solo aparece si se
  debe algo). Ver el catálogo abajo.
- **Foto** — fotos pegadas a un lote o a un animal (almacenadas en R2).
- **Anotacion** — comentario de texto libre pegado a un lote, un animal o un
  gasto.
- **Traslado** — solicitud de transferir el **rol** de una finca (DUENO o
  CUIDADOR) a otro usuario; queda PENDIENTE hasta que el destinatario la
  acepte/rechace (o el creador la cancele).

### Roles por finca (dueño vs cuidador)

- **Dueño:** crea/edita/elimina la finca, transfiere propiedad/cuidado, y edita
  los **valores comerciales de la compra** del lote (n° feria, n° lote, valor
  final/total, deducción, referencia, valor a pagar). Las **ventas** también son
  suyas: solo el dueño las registra y las elimina. Solo el dueño puede eliminar
  lotes.
- **Cuidador:** hace el trabajo del día — potreros, animales, gastos, fotos,
  anotaciones — y edita los **datos operativos** del lote (fecha, sexo, cantidad,
  peso, notas, crías). Ve las ventas, pero no las registra.
- **Lector (solo lectura):** el dueño le comparte la finca por documento desde
  el detalle de la finca. Ve todo lo de la finca, también la plata (compra,
  gastos, ventas, utilidad), en la lista de fincas, el dashboard, el mapa y el
  detalle de cada lote, pero no puede registrar ni editar nada: la UI esconde los
  controles y el backend responde 404 a cualquier escritura. Las rutas GET usan
  `fincasLegiblesWhere` y las que escriben siguen usando `fincasVisiblesWhere`
  (solo dueño/cuidador). Su bot de Telegram no ve las fincas compartidas. Se
  puede salir cuando quiera.

### Catálogo de tipos de gasto

`TRANSPORTE`, `COMISION_CUIDADOR`, `VACUNAS`, `DESPARASITANTE`, `MEDICAMENTOS`
(tratamientos, vitaminas, veterinario), `ALIMENTACION` (sal, melaza, concentrado),
`ARRIENDO_PASTO`, `JORNALES`, `DOCUMENTOS` (guía de movilización, ICA, aretes) y
`OTRO` (pide detalle). La comisión de feria no es un gasto: ya va en la
`deduccion` de la compra.

### Catálogo de sexos

| Código | Significado |
|--------|-------------|
| VP | Vaca parida (con cría) |
| HV | Hembra de vientre / novilla |
| HL | Hembra de levante / ternera |
| ML | Macho de levante / ternero |
| MC | Macho de ceba (machos más grandes) |
| TO | Toro |

Cuando el lote es **VP**, se registran `criasMacho` y `criasHembra` (cantidad por
sexo de cría). Cuando un animal individual es **VP**, puede registrar el sexo de
su cría (M/H).

> Nota de alcance: el negocio actual es **ceba pura** (ver `docs/roadmap.md`). En
> la compra de engorde solo entran `ML` y `MC`; los códigos `VP`/`HV`/`TO` y la
> lógica de crías existen en el esquema pero no aplican a ceba.

## Agente por Telegram

**Cada cuenta conecta su propio bot** (dueño o cuidador, cada uno el suyo). En la
app, menú de usuario → **Telegram**: se crea el bot en @BotFather, se pega el
token (la app lo valida con Telegram y lo guarda cifrado con `TELEGRAM_TOKEN_KEY`)
y se toca **Vincular mi Telegram**, que abre `t.me/<bot>?start=<código>`; ese chat
queda como el único al que el bot le responde. Desde ahí un agente (Claude con
tools) registra lo que le cuentan, actuando como esa cuenta. El backend escucha
todos los bots por long polling (sin webhook) y los prende o apaga al guardar o
quitar el token, sin redeploy. La llave de Anthropic es una sola para todas las
cuentas.

En el chat: `/nuevo` olvida la conversación y `/desvincular` suelta el chat.

El bot entiende **texto, notas de voz y fotos**. Las notas de voz se transcriben
con OpenAI (`OPENAI_API_KEY`) porque Claude no recibe audio, y el agente recibe el
texto marcado como `[nota de voz]` para que pregunte si una cifra no cuadra. Las
fotos (báscula, factura, tablilla de pesaje), con su texto si lo traen, van
directo a Claude; el agente muestra lo que leyó y espera un "sí" antes de
registrarlo.

Las tools del agente (`backend/src/telegram/tools.ts`) **no tocan la base**: llaman
a la misma API REST firmando un token del usuario vinculado, así heredan
validaciones y permisos (p. ej. solo el dueño registra ventas). Cubren: listar
fincas y lotes, ver una finca (potreros + ganado) y un lote, crear y **corregir
lote** (solo los campos que cambian; recalcula $/kg ↔ bruto y valor a pagar =
bruto − deducción), registrar
pesaje, gasto, **flete compartido** entre varios lotes (reparto por cabeza),
marcar gasto pagado, venta, mover lote de potrero, crear potrero, registrar y
corregir animales, **crías** (registrar, listar, destete/muerte y **venta de
varias crías** con reparto entre lotes), anotar y borrar registros (un lote solo
se borra si no tiene pesajes, gastos ni ventas; pide confirmación antes de vender
o borrar).
La conversación vive en memoria por chat (se pierde al reiniciar el backend).

## Mapa vivo (`/mapa`)

La página `/mapa/:fincaId` muestra cada potrero como un campo con su ganado
caminando (🐂 machos, 🐄 hembras; las crías más pequeñas; punto naranja = animal
registrado individualmente). Los lotes sin potrero aparecen en "Sin potrero".
Tocar un animal abre su ficha: peso, último pesaje, kilos ganados, días desde la
compra y en el potrero. Se refresca sola cada 20 s para mostrar lo que el agente
va registrando.

## Importar planilla de feria por foto (OCR)

`POST /api/lotes/extract` recibe la **foto de la planilla CXC de la compra**
("Relación de Cuentas por Cobrar / ENTREGAS - CXC" del centro ganadero) y usa
Claude Vision para extraer la tabla de lotes (fecha, n° feria, n° lote, sexo,
cantidad, peso, valores…). El frontend (`/lotes/importar`) muestra el resultado en
una tabla editable, recalcula peso promedio / valor total / valor a pagar, y
guarda todo en una finca con `POST /api/lotes/bulk`.

## Operaciones masivas (sección Bulk)

La sección **Bulk** (`/bulk`) agrupa acciones que tocan varios lotes a la vez.
Hoy tiene una: **agregar gastos de transporte**. Un viaje normalmente sube al
camión varios lotes, así que el flete pertenece al *viaje*, no a un lote: en la
modal marcas los lotes que viajaron e ingresas el monto total del flete + la
fecha. La app reparte el costo **por cabeza** (partes iguales sobre la suma de
`cantidad` de los lotes seleccionados, con reparto exacto en centavos) y crea un
`Gasto` "Transporte" por lote con la parte que le toca. Así, cuando se venda,
cada lote ya carga su flete prorrateado. La sección está pensada para sumar más
acciones masivas con el tiempo.

## Notas

- Las contraseñas se almacenan con `bcrypt`. El `JWT_SECRET` del `.env.example`
  es solo para dev — **cámbialo en producción**.
- Las fotos subidas se guardan en Cloudflare R2; tamaño máximo por foto: 10 MB.
- La app es una **PWA instalable**. Las notificaciones (planeadas) serán **push
  en la PWA** y, por cliente, vía **Telegram** — ver `docs/roadmap.md`.
```
