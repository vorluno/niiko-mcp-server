# niiko-mcp-server

El servidor MCP remoto de [niiko](https://niiko.org). **El código vive en el monorepo** (`apps/web/app/api/mcp`):
el token lo valida el mismo sistema de identidad de la aplicación, y un servidor en otro proceso convertiría
una frontera de permiso en una llamada de red. Este repositorio es la puerta: cómo conectarse, qué herramientas
hay, y dónde reportar algo. Se genera del mismo plan que los SDK (plan `9a8b80d285ff`).

## Conectar

- **URL:** `https://niiko.org/api/mcp` (MCP sobre HTTP, protocolo `2025-06-18`).
- **Autenticación:** OAuth 2.1 con registro dinámico de clientes y PKCE. El descubrimiento está en
  `https://niiko.org/.well-known/oauth-authorization-server`. Cualquier cliente MCP que hable OAuth (Claude,
  entre otros) se registra solo.
- **La autorización pasa SIEMPRE por una pantalla de niiko** donde la persona elige **un workspace** y **qué
  acciones** concede, una por una y ninguna marcada de entrada. Un token vale para una persona × un workspace ×
  las acciones marcadas. Lo que el cliente pida en `scope` es informativo; lo que recibe es lo marcado.
- Además de la autorización, **cada acción necesita que el dueño del workspace la haya encendido** en
  Administración → Permisos. Autorizar no enciende nada.
- Un acceso se retira desde Administración → Seguridad → Aplicaciones conectadas.

## Cómo contesta

Cada herramienta devuelve texto JSON con **uno de tres** desenlaces: `done` (con `output`), `refused`
(con `reason` y `detail.message` diciendo qué hacer — los candidatos de un nombre ambiguo, las etapas que
sí hay, por qué una plantilla no vale) y `pending_approval` (espera una firma humana; no se reintenta).
Este servidor **expone verbos, no filas**: no hay forma de listar clientes ni de leer facturas.

## Las herramientas de hoy (13)

- **`miira_lead_create`** — Crea un lead nuevo en el CRM del workspace a partir de sus datos de contacto. Si ya existe uno que encaja, no lo duplica: contesta `ambiguous` con los candidatos.
- **`crm_call_logged`** — Anota en la ficha de un cliente, dicho por su nombre, lo que se habló en una llamada; opcionalmente deja creado el seguimiento con su fecha. No lee nada ni llama a nadie.
- **`crm_owner_assigned`** — Cambia de quién es un cliente, diciendo el nombre del cliente y el nombre (o correo) del miembro del equipo. Si alguno de los dos es ambiguo, se niega con la lista.
- **`crm_stage_moved`** — Mueve el negocio abierto de un cliente a otra etapa del pipeline, diciendo el nombre del cliente y el de la etapa. No crea negocios: sin uno abierto se niega, y con varios se niega con la lista.
- **`kiipu_invoice_proposed`** — Deja preparada una factura como BORRADOR para un cliente dicho por su nombre, con sus líneas e impuestos. NO la emite, NO la numera y NO cuenta como deuda: una persona la revisa y la emite en Kiipu. No crea el cliente si no existe.
- **`crm_task_created`** — Crea un recordatorio (tarea con fecha y hora) sobre un cliente dicho por su nombre. No anota una llamada: para eso está crm.call_logged. No crea el cliente si no existe.
- **`crm_deal_created`** — Abre un negocio nuevo en el pipeline para un cliente dicho por su nombre, con título, valor opcional en USD, etapa opcional (por nombre; sin ella, la primera) y responsable opcional. No comprueba si ya tiene otros abiertos: devuelve cuántos quedan para que se vea un duplicado. No lo gana ni lo pierde: eso es crm.stage_moved.
- **`crm_note_added`** — Guarda una nota en la ficha de un cliente dicho por su nombre: algo que hay que saber la próxima vez, sin llamada ni fecha. Para una llamada está crm.call_logged; para un recordatorio con fecha, crm.task_created.
- **`crm_contact_added`** — Añade una persona (nombre, y opcionalmente correo, teléfono y cargo) a la ficha de un cliente dicho por su nombre. No la hace contacto principal ni crea el cliente. Si ya había alguien con ese correo o teléfono, lo dice en la respuesta pero no lo impide.
- **`miira_broadcast_quoted`** — Presupuesta mandar el MISMO mensaje de WhatsApp a varios clientes dichos por su nombre (hasta 50). NO envía nada: dice, por cliente, si le llega el texto tal cual (ventana de 24 h abierta, gratis), si hace falta una plantilla aprobada y cuánto cuesta, o por qué no se le puede escribir. Devuelve un presupuesto firmado que vale 15 minutos; para enviar, llama a miira.broadcast_sent con él. Enséñale el presupuesto a la persona antes.
- **`miira_broadcast_sent`** — Envía la difusión de WhatsApp presupuestada por miira.broadcast_quoted, exactamente a quienes y como dijo el presupuesto. Si algo cambió (ventana, consentimiento, tarifa) se niega con el presupuesto nuevo para confirmarlo otra vez. Cuesta dinero cuando hay plantillas: no lo llames sin que la persona haya visto el coste.
- **`kiipu_draft_voided`** — Anula un BORRADOR de factura (uno creado con kiipu.invoice_proposed y todavía no emitido), por su id o por el nombre del cliente si es su único borrador. No anula facturas emitidas: eso es de una persona en Kiipu.
- **`kiipu_payment_reported`** — Deja en la cola de aprobación de Kiipu el aviso de que un cliente (por su nombre) pagó cierto monto de una factura abierta. NO aplica el pago ni toca saldos: una persona lo revisa contra el banco y lo aplica. Si el cliente tiene varias facturas abiertas hay que decir el número.

El catálogo completo, con el esquema de entrada de cada una, está en [`tools.json`](./tools.json). La
referencia de la API que hay detrás: https://developers.niiko.org

## Reportar algo

Los issues de este repositorio están **abiertos**: es el sitio para lo que pase al conectar un cliente MCP.
Lo que sea del contrato de una acción se arregla en el monorepo, y desde aquí se enlaza.
