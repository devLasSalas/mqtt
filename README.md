# pos-lazo-mqtt

Servicio puente MQTT ↔ PostgreSQL para el punto de venta Genexis. Reescritura en
Go de `co-genexis-pos-lazo-mqtt` (TypeScript / Node 14).

El objetivo declarado de esta reescritura es que **el servicio no vuelva a
morirse solo**. El análisis de las causas está en
[docs/ANALISIS-SERVICIO-ANTERIOR.md](docs/ANALISIS-SERVICIO-ANTERIOR.md).

---

## Arquitectura

Arquitectura hexagonal. La regla de dependencias apunta siempre hacia adentro:
el dominio no conoce ni MQTT, ni PostgreSQL, ni HTTP.

```
cmd/broker/                     punto de entrada: config, señales, arranque
│
└── internal/
    ├── app/                    composition root: el ÚNICO sitio que conoce
    │                           todas las implementaciones concretas
    │
    ├── domain/notification/    modelo de dominio. Cero dependencias externas.
    │   ├── code.go             códigos del contrato con el Head Office
    │   ├── notification.go     entidades e invariantes
    │   └── registry.go         Handler + Registry (sustituye al switch de 25 casos)
    │
    ├── service/                casos de uso
    │   ├── ingest/             MQTT crudo → notificación de dominio validada
    │   ├── dispatch/           pool acotado de trabajadores
    │   ├── sync/               catálogo declarativo de sincronizaciones
    │   ├── handlers/           wiring de código → handler
    │   └── equipo/             caché de la identidad del punto de venta
    │
    ├── adapter/                implementaciones concretas (puertos de salida)
    │   ├── broker/mqtt/        cliente paho
    │   ├── store/postgres/     pool pgx + repositorios
    │   ├── ho/                 cliente REST del Head Office
    │   ├── pos/                cliente de los servicios locales del POS
    │   └── httpapi/            servidor HTTP de administración
    │
    ├── platform/               infraestructura transversal
    │   ├── safe/               aislamiento de panics ← clave de la estabilidad
    │   ├── resilience/         reintentos + circuit breaker
    │   ├── crypto/             descifrado compatible con el ecosistema
    │   ├── health/             sondas de salud
    │   └── logging/            slog estructurado
    │
    └── config/                 configuración inmutable y validada
```

### Principios SOLID, en concreto

**SRP** — Cada paquete tiene una razón para cambiar. `ingest` traduce, `dispatch`
reparte, `sync` sincroniza. En el servicio anterior,
`notifications.controller.ts` tenía 851 líneas y 30 responsabilidades.

**OCP** — Añadir un tipo de notificación es añadir un `Spec` al catálogo
(`service/sync/catalog.go`) o un `Handler` en `service/handlers`. **No se
modifica ningún fichero existente.** Antes había que editar el `switch` de 25
casos *y* el mapa `notification: any` paralelo, y nada garantizaba que
coincidieran.

**LSP** — Los handlers son intercambiables tras `notification.Handler`. El
despachador no distingue entre uno declarativo y uno a medida.

**ISP** — Las interfaces se declaran del lado del consumidor y son mínimas:
`ingest.Broker` tiene dos métodos, `sync.Store` tiene dos. Nadie depende de un
cliente completo para usar una función.

**DIP** — Las dependencias concretas solo se construyen en `internal/app`. Todo
lo demás recibe interfaces. Por eso `ingest` se prueba entero sin broker, sin
base de datos y sin red.

---

## Cómo se garantiza que no se muere

| Mecanismo | Dónde | Prueba |
|---|---|---|
| Panic en un handler ⇒ una notificación degradada, no el proceso | `safe.Do` en el despachador | `TestPanicEnHandlerNoTumbaElServicio` |
| Panic en el callback de MQTT ⇒ contenido | `ingest.handleMessage` | `TestHandleMessageNuncaEntraEnPanic` |
| Panic en un handler HTTP ⇒ 500, no caída | `httpapi.recoverer` | — |
| Panic en un componente de larga vida ⇒ apagado ordenado | `safe.Group` | `TestGroupTrataElPanicComoFallo` |
| Imposible filtrar conexiones de base de datos | `pgxpool` | — |
| Cola acotada con contrapresión explícita | `dispatch` | `TestContrapresionRechazaEnVezDeAcumular` |
| Trabajo aceptado se completa al apagar | `dispatch.shutdown` | `TestApagadoDrenaLaCola` |
| Circuito que se abre sin poder forzarse a mano | `resilience.Breaker` | `TestBreakerAbreTrasElUmbral` |
| Sin fuga de listeners MQTT | enrutador por tópico de paho | `TestSuscripcionesDisjuntas` |
| Configuración inválida ⇒ no arranca | `Config.Validate` | `TestValidateExigeCamposObligatorios` |

---

## Ejecución

### Requisitos

- Go 1.24 o superior
- PostgreSQL accesible
- Broker MQTT accesible

### Configuración

Copiar `.env.example` y ajustar. No hay credenciales en el código.

```sh
cp .env.example .env
```

Variables obligatorias: `DATABASE_URL`, `MQTT_BROKER_URL`, `HO_BASE_URL`,
`CRYPTO_ENVELOPE_KEY`, `CRYPTO_PAYLOAD_PASSPHRASE`.

Al arrancar se lee el `.env` del directorio de trabajo, si existe, **sin pisar
ninguna variable ya presente en el entorno**. Esa precedencia es deliberada: el
fichero es una comodidad para desarrollo local y en producción el entorno real
siempre gana, aunque quede un `.env` olvidado junto al binario. Que no exista no
es un error.

### Comandos

```sh
make build      # compila a ./bin/
make test       # pruebas
make check      # fmt + vet + test  (esto es lo que debe pasar antes de un commit)
make run        # ejecuta en local
```

Compilación cruzada para los equipos POS:

```sh
make build-linux-amd64
make build-linux-arm64
make build-windows
```

El binario es estático y sin dependencias: se copia y se ejecuta. No hace falta
Node, ni `pkg`, ni ofuscador.

---

## Logs

Tres formatos, mismo contenido. Se elige con `LOG_FORMAT`:

| Formato | Para qué |
|---|---|
| `json` | Producción. Una línea JSON por evento, parseable por cualquier agregador. |
| `console` | Desarrollo. Columnas alineadas, color por nivel e hitos resaltados. |
| `text` | El `TextHandler` estándar de `slog`. |

En `console` el color se activa solo si la salida es un terminal; `LOG_COLOR` o
`NO_COLOR` lo fuerzan en cualquier sentido.

```
15:19:42.074  INFO  ingest    [52310001] notificacion aceptada      queue_id=90
15:19:42.074  INFO  dispatch  [52310001] procesando notificacion    handler=sync:estacion
15:19:42.074  DEBU  ho-client [52310001] llamando al Head Office    method=POST url=https://…
15:19:42.074  INFO  sync      [52310001] sincronizacion completada  sync=estacion duracion_ms=445
15:19:42.074  INFO  dispatch  [52310001] notificacion procesada     duracion_ms=461
```

### Seguir una notificación de principio a fin

Cada mensaje que entra por MQTT recibe un identificador de traza que lo
acompaña por la ingesta, el dispatcher, el cliente del Head Office y la
persistencia. Es el corchete de la salida de arriba, y en JSON es el campo
`trace`:

```sh
grep 52310001 servicio.log              # formato console
jq 'select(.trace=="52310001")' < s.log # formato json
```

Se genera en `internal/platform/logging` y viaja por el `context`, de modo que
añadir una capa nueva no exige tocar ninguna firma: basta con emitir a través
de `logging.Desde(ctx, log)`.

### Hitos

Las transiciones de estado —arranque, conexión y caída del broker, apertura del
circuito hacia el Head Office, fin de la sincronización inicial, apagado— se
marcan con `logging.Hito()`. En consola salen con el nivel en vídeo inverso; en
JSON llevan `"hito":true`, así que se aíslan con:

```sh
jq 'select(.hito)' < servicio.log
```

El nivel `debug` añade el detalle intermedio: mensaje recibido, payload
descifrado, URL final resuelta contra `HO_BASE_URL`, y el procedimiento
almacenado que se invoca.

---

## API HTTP

| Ruta | Descripción |
|---|---|
| `GET /livez` | ¿El proceso responde? Si falla → reiniciar. |
| `GET /readyz` | ¿Base de datos y broker operativos? 503 si no. |
| `GET /healthz` | Detalle por componente. |
| `GET /status` | Alias de `/readyz` (compatibilidad). |
| `GET /debug/info` | Métricas del despachador, MQTT, pool y handlers. |
| `GET /v1.0/mqtt/sync` | Sincronización completa. |
| `GET /v1.0/mqtt/sync/{nombre}` | Una sincronización concreta. |
| `GET /v1.0/mqtt/sync-catalog` | Nombres disponibles. |

---

## Añadir una notificación nueva

Caso habitual, "traer del Head Office y persistir": una entrada en
`internal/service/sync/catalog.go`.

```go
{
    Nombre:        "mi-entidad",
    Codigo:        notification.CodeMiEntidad,
    Path:          func(eq notification.Equipo, _ notification.Notification) string {
        return "pos/mi-entidad/" + i64(eq.EmpresaID)
    },
    Procedimiento: "CALL public.prc_sincronizar_mi_entidad($1::json)",
},
```

Se registra sola: `handlers.Build` recorre el catálogo. Si la lógica no encaja en
"traer y persistir", se añade un handler a medida en
`internal/service/handlers/handlers.go`.

En ambos casos, `TestWiringSinDuplicados` verifica que no colisiona con nada.

---

## Estado del port

**Completo y verificado:**

- Toda la infraestructura: MQTT, PostgreSQL, HTTP, cliente del Head Office,
  cliente del POS local, criptografía, resiliencia, salud, apagado ordenado.
- El mecanismo de despacho: registro de handlers, pool de trabajadores,
  ingesta, contrapresión.
- Compatibilidad criptográfica verificada contra un vector generado con OpenSSL
  (`TestDecryptPayloadCompatibleConCryptoJS`): este servicio lee exactamente los
  mismos mensajes que el TypeScript en producción.
- 31 notificaciones del contrato modeladas; handlers registrados para todas las
  que el servicio anterior atendía.

**Pendiente antes de producción — requiere trabajo en base de datos:**

Los nombres de procedimiento del catálogo (`prc_sincronizar_personas`,
`prc_sincronizar_productos`, etc.) son **la interfaz propuesta, no procedimientos
existentes**. Hay que crearlos.

El motivo es una decisión de diseño deliberada: el servicio anterior traía el
JSON del Head Office e insertaba **fila a fila desde Node**
(`notifications.service.ts`, 756 líneas de bucles con un `SELECT` + `INSERT` por
registro). Eso son miles de idas y vueltas por sincronización, sin transacción y
sin atomicidad: si fallaba a la mitad, la tabla quedaba inconsistente.

Pasar el JSON completo a un procedimiento que hace el upsert de forma conjunta
es una ida y vuelta, es atómico, y es el patrón que el propio equipo ya había
adoptado en las partes más recientes del código (`prc_actualizar_secuencias`,
`prc_insert_remisiones_sap`, `procedure_sincronizacion_datafonos`).

Los procedimientos que **sí existen** y se reutilizan tal cual:
`public.prc_procesar_notificacion`, `datafonos.prc_homologacion_medio_pago`,
`parametrizacion.prc_parametros_datafonos`, `parametrizacion.prc_parametros_rumbo`,
`public.prc_insertar_observaciones`, `sincronizacion.prc_insert_sm`,
`public.prc_create_tanque_virtual_urea`.

**Fuera de alcance de esta entrega** (estaban en el servicio anterior y hay que
decidir si se mantienen): la integración de remisiones SAP, el flujo de
autorización Rumbo, y el socket.io que notificaba al kiosco. Ninguno tiene
handler registrado todavía; el despachador los reporta como "sin handler,
descartada" en lugar de fallar.

---

## Decisiones de diseño que conviene conocer

**Por qué `OrderMatters=true` en paho.** Con `false`, paho lanza una goroutine
por mensaje: crecimiento sin límite ante una ráfaga. Con `true`, entrega en
serie, y nuestro callback solo encola (operación O(1)). La contrapresión ocurre
donde debe: en la cola del despachador, de forma medible.

**Por qué `context.WithoutCancel` en el despachador.** Durante el apagado, el
contexto padre ya está cancelado. Si el trabajo ya aceptado heredara esa
cancelación, se abortaría a medias: así es como se corrompen las
sincronizaciones parciales. Cada trabajo mantiene su propio `JobTimeout`.

**Por qué el arranque es secuencial.** El orden de `ordenArranque` refleja
dependencias reales entre tablas. El servicio anterior lanzaba cinco
`Promise.all` anidados y dependía de que las tablas se poblaran en el orden
correcto por casualidad.

**Por qué un códido desconocido no es un error.** Un `Code` sin handler
significa que el Head Office desplegó una versión más nueva. Se registra y se
descarta. El servicio anterior hacía `notification[+type](info)` sobre un mapa
`any`: un código no contemplado era un `TypeError` que mataba el proceso.
