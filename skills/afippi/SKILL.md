---
name: afippi
description: Consulta la información de los clientes de un estudio contable guardada en Afippi. Usar cuando el usuario pregunta por información de un cliente de su estudio contable, o de un CUIT en particular.
---

# Afippi

El conector de Afippi sirve para ver la información que Afippi tiene de los
CUITs guardados en la cuenta del usuario. `submit_feedback` le deja un
comentario al equipo de Afippi, y `leer_guia` devuelve esta guía y sus
referencias: con esta guía cargada no hace falta llamarla.

## Lo que ve el usuario

- Si pregunta de cuándo son los datos, responder con `syncedAt` ("datos al 17/11
  a las 9:40").
- Los mensajes de las herramientas son para el asistente: contarle al usuario el
  problema y qué hacer con palabras propias, salvo el de la suscripción.

## Elegir cómo consultar

1. Si el usuario nombra a un cliente y no da el CUIT, buscarlo con
   `listar_cuits` y `busqueda`: su apellido, nombre o razón social, o parte del
   CUIT. Cada palabra tiene que aparecer en el nombre: ante la duda, buscar
   solo por el apellido. Si vuelve más de uno, preguntar cuál. Admite también
   filtros por etiquetas, monotributista, autónomo, categoría e impuestos (ver
   «Clientes inscriptos en un impuesto»). Cada CUIT trae su Sistema Registral en
   `sistemaRegistral` (monotributo, autónomo, categoría SIPER, mes de cierre,
   actividad principal e impuestos activos), o `null` si todavía no se leyó con
   éxito del Sistema Registral: en ese caso no se sabe su condición fiscal.
2. Llamar a la herramienta del servicio solo con `cuit` y sus parámetros. Si el
   CUIT está guardado, eso alcanza. Un CUIT cuyo dígito verificador no coincide
   se rechaza: pedirle al usuario que lo revise.
3. Si el CUIT no está guardado, la herramienta lo dice y responde el link de
   Afippi donde se agrega. Contárselo al usuario con ese link: se consulta acá
   una vez que Afippi lo sincronizó.

`listar_cuits` dice en `bloqueosSincronizacion` qué impide actualizar cada
CUIT, por ejemplo una clave fiscal rechazada. Si el usuario pregunta por
el estado de sus clientes, o por uno que tiene algo ahí, contárselo: se
resuelve en Afippi.

## Clientes inscriptos en un impuesto

Para "¿qué clientes tienen Bienes Personales?", "¿quiénes son responsables
inscriptos en IVA?" o "¿cuáles son empleadores?", llamar a `listar_cuits` con
`inscriptoEn`. No recorrer `sistemaRegistral.impuestos` de todos los CUITs ni
llamar a `consultar_sistema_registral` uno por uno: se pierden clientes.

- `inscriptoEn` es una lista de claves del enum: devuelve los CUITs que tienen
  activo al menos uno de esos impuestos. `pagination.total` es la cantidad
  exacta: si supera lo devuelto, pedir la página siguiente con `offset`.
- Si el usuario nombra un impuesto que abarca varias claves, mandarlas todas
  juntas en la misma llamada:

  | El usuario dice                  | `inscriptoEn`                                                                                                    |
  | -------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
  | Bienes Personales                | `bienes_personales` (si pregunta por acciones y participaciones, `bienes_personales_acciones_participaciones`)   |
  | Ganancias                        | `ganancias_personas_fisicas`, `ganancias_sociedades`                                                             |
  | IVA, responsable inscripto       | `iva` (exento: `iva_exento`)                                                                                     |
  | Monotributo                      | no usar `inscriptoEn`: filtrar con `monotributista: true`                                                        |
  | Autónomos                        | `autonomos`                                                                                                      |
  | Empleadores, cargas sociales     | `empleador_aportes_seguridad_social`                                                                             |
  | Ingresos Brutos, sin más detalle | todas las claves `iibb_*`                                                                                        |
  | Ingresos Brutos de una provincia | las claves `iibb_*` de esa provincia, más `iibb_convenio_multilateral` si también interesa Convenio Multilateral |
  | Convenio Multilateral            | `iibb_convenio_multilateral`                                                                                     |
  | Contribución municipal           | las claves `contribucion_municipal_*` de esa provincia                                                           |

- Para clientes inscriptos en **todos** los impuestos de una lista (por
  ejemplo, IVA y Ganancias a la vez), no alcanza con una llamada: el filtro es
  por al menos uno. Pedir cada impuesto por separado y cruzar los CUITs.
- Un CUIT del que Afippi todavía no tiene el Sistema Registral no entra en el
  filtro: en `listar_cuits` sin filtro aparece con `sistemaRegistral: null`.
- Los filtros de `listar_cuits` también sirven en los `resumir_*`: por ejemplo,
  `resumir_ccma` con `inscriptoEn: ["autonomos"]`.

## Leer la respuesta

Toda `consultar_*` responde `syncedAt` y `data`.

Toda respuesta trae primero `resumen`: lo que la herramienta dice de esos datos,
como qué CUITs se resumieron, cuáles no tienen datos y por qué. Leerlo antes que
el resto: explica lo que los datos solos no dicen.

- `syncedAt` es cuándo Afippi actualizó esos datos. Mencionarlo como fecha de
  los datos cuando la antigüedad importa, por ejemplo al informar una deuda.
- `data: null` con `syncedAt: null` significa que Afippi no tiene ese servicio
  para ese CUIT. Si `resumen` dice que todavía está haciendo la primera
  sincronización, los datos van a estar cuando termine: probar de nuevo en unos
  minutos. Si no, el servicio no está disponible para ese CUIT, por ejemplo la
  CCMA de una persona jurídica. No es lo mismo que "no tiene datos": decirlo
  así.
- Algunos campos vienen en `null` porque Afippi no los guarda. No
  interpretarlos como cero: si el usuario los pide, ese dato no está
  disponible. Están listados en
  [references/servicios.md](references/servicios.md).
- Un rango anterior a lo que Afippi sincroniza devuelve listas vacías. Si el
  usuario pide datos viejos y la lista viene vacía, aclarar que ese período
  puede no estar disponible, no que no hubo movimientos.

Los campos de `data` de cada servicio están en
[references/servicios.md](references/servicios.md). Leerlo antes de interpretar
un servicio por primera vez en la conversación.

## Varios clientes: `resumir_*`

Las herramientas `resumir_*` resumen un servicio de varios CUITs guardados en
una sola llamada, con lo que Afippi sincronizó. Usarlas cuando el usuario pide
el dato de varios clientes, de todos o de los de una etiqueta. Para un solo CUIT,
o para el detalle, el `consultar_*` del mismo servicio.

| Herramienta                                 | Resume                                                                                            | Detalle                                       |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `resumir_mis_retenciones`                   | retenciones y percepciones por impuesto                                                           | `consultar_mis_retenciones`                   |
| `resumir_mis_comprobantes`                  | emitidos, recibidos y saldo técnico de IVA                                                        | `consultar_mis_comprobantes`                  |
| `resumir_sct`                               | deuda del SCT                                                                                     | `consultar_sct`                               |
| `resumir_ccma`                              | saldos de la CCMA, último pago y último período devengado                                         | `consultar_ccma`                              |
| `resumir_dfe`                               | Notificaciones y Mensajes sin ver del DFE                                                         | `consultar_dfe`                               |
| `resumir_mis_facilidades`                   | Cuotas Impagas, débitos rechazados, próxima Cuota y caducidades recientes de los planes           | `consultar_mis_facilidades`                   |
| `resumir_iva`                               | DDJJ de IVA de un período: saldo a pagar y determinación                                          | `consultar_ddjj_iva`                          |
| `resumir_deducciones_convenio_multilateral` | retenciones y percepciones de ingresos brutos de Convenio Multilateral por período y jurisdicción | `consultar_deducciones_convenio_multilateral` |

Todas funcionan igual:

- `cuits` elige los CUITs; sin enviarlo, entran todos los guardados. Admiten los
  filtros de `listar_cuits`, `busqueda` incluida, y su paginación: si
  `pagination.total` supera lo devuelto, pedir la página siguiente con `offset`.
- Cada CUIT de la página vuelve con su respuesta. `syncedAt` es la última
  lectura exitosa, no el último intento: decir esa fecha al informar los datos.
- Con `syncedAt: null` o con `errorSincronizacion`, el dato no se sabe y viene
  en `null` (`totales`, `deuda`, `cuenta`, `comunicaciones`, `planes` o `ddjj`), aunque haya datos de sincronizaciones
  anteriores: decirlo así, no como cero. Con `bloqueosSincronizacion`, Afippi no
  puede actualizarlo: los datos son los de la última sincronización que
  funcionó.
- Con `syncedAt: null`, `resumen` dice qué CUITs todavía están en su primera
  sincronización: sus datos van a estar cuando termine. Con error
  o bloqueos, contarle al usuario la causa y cómo se resuelve, por ejemplo
  corregir la clave en Afippi. No recomendar el `consultar_*`: devolvería lo
  mismo.
- `noGuardados` son CUITs pedidos que no están en la cuenta: se agregan en
  Afippi. `excluidosPorFiltro` son CUITs pedidos que están guardados pero no
  cumplen los filtros: mencionarlos para que el usuario sepa que no entraron.
  Las dos listas se repiten iguales en todas las páginas.

Las que resumen un rango de meses (`desde` y `hasta`, que no puede ser
posterior al mes actual) o de períodos (`periodoDesde` y `periodoHasta`):

- `datosDesde` y `datosHasta` son los días que Afippi tiene sincronizados. Los
  `totales` suman solo lo que hay. `totales.mesesSinDatos` son meses del rango
  fuera de lo sincronizado: presentarlos como período no disponible, no como
  meses en cero. `totales.mesesParciales` son meses sincronizados solo hasta
  `datosHasta`, como el mes en curso: aclarar hasta qué día llegan. Con
  bloqueos, lo posterior a `datosHasta` aparece en esas listas. En los
  resúmenes por período son `periodosSinDatos` y `periodosParciales`.
- Con `incluirMeses: true`, cada mes de `meses` trae su `estado`: `completo`,
  `parcial` o `sinDatos`, que trae sus importes en `null`, igual que cada
  período de `periodos`, que viene siempre. Solo un mes o período `completo` en
  cero es uno sin movimientos; en Convenio Multilateral, además, con
  `porJurisdiccion` vacío (un período en cero puede tener registros SIRTAC
  informativos o devoluciones). `meses` multiplica el tamaño de
  la respuesta: pedirlo solo si el usuario quiere la apertura mensual, y con un
  `limit` más chico.

Los campos de cada `resumir_*` y cómo leerlos están en
[references/servicios.md](references/servicios.md), junto al `consultar_*` del
mismo servicio: leerlo antes de interpretar un resumen por primera vez en la
conversación.

## Monotributistas: `analizar_monotributo`

`analizar_monotributo` analiza los monotributistas guardados, con lo que Afippi
sincronizó: sus accionables (exclusión del monotributo, recategorización y deuda
en la CCMA) y sus alertas (90% del tope de su categoría o de la K). Usarlo
cuando el usuario pide el estado o un análisis del monotributo de sus clientes;
con `cuit`, el de uno solo.

- En los clientes que muestran apps, la respuesta se ve como un tablero: no
  repetir la lista en el chat. Debajo, contar en pocas palabras qué hay que
  resolver primero y quiénes quedaron afuera por `sinDatos`, con su motivo.
- Si el cliente no muestra apps, responder con la lista de la respuesta:
  cada monotributista con sus accionables y alertas, del más grave al
  menos grave, y después los de `sinDatos`.
- Al terminar, ofrecer avisarles por mail con el conector de email que tenga el
  usuario. Si acepta, buscar los emails con `listar_cuits`, preguntar si quiere
  borradores o enviarlos ya, y hacer borradores si no dice. Un mail por
  monotributista, solo con su situación. Si alguno no tiene email cargado,
  decirlo.
- Los topes son los de la escala vigente del monotributo y la categoría
  proyectada es una estimación al ritmo de los meses completos del período: presentarla así.

### Aviso por WhatsApp

El botón Avisar del tablero manda un mensaje como "Armá un mensaje de WhatsApp
para avisarle a <nombre> (CUIT …, categoría …, WhatsApp <número>) sobre su
monotributo:" seguido de una línea por accionable o alerta. Al recibirlo:

- Redactar el mensaje para el cliente, no para el contador: en español
  rioplatense, informal (de vos) y cordial, sin jerga técnica (decir "tu cuenta
  de monotributo", no "CCMA"; "pasás a Responsable Inscripto", no "exclusión").
- Saludar con el nombre de pila si se deduce del nombre (en "Pérez, Carla" es
  Carla); si es una razón social, con un "Hola" sin nombre.
- Una oración por cada punto de la lista, con los montos y categorías tal como
  vienen, y lo que tiene que hacer o qué pasa si no lo resuelve. No agregar
  datos que no estén en la lista.
- Cerrar invitando a escribir para resolverlo. Corto: que se lea entero en el
  celular, sin títulos ni markdown.
- Mostrar el mensaje y debajo el link
  `https://wa.me/<número>?text=<mensaje>`, con el número tal cual vino y el
  mensaje codificado como URL (espacios `%20`, saltos de línea `%0A`, comas
  `%2C`, `$` `%24`, tildes y ñ en UTF-8). No mandarlo por otro medio.

## La Agenda: `listar_tareas` y `ver_tarea`

Las Tareas del estudio, con su fecha, estado, colaborador y CUITs, salen de la
Agenda de Afippi: `listar_tareas` las lista y `ver_tarea` muestra una con sus
CUITs. "Vencida" no es un estado sino una fecha pasada sin completar, y el
estado de cada CUIT no depende del de la Tarea. Leer
[references/agenda.md](references/agenda.md) antes de usarlas por primera vez
en la conversación.

## La clave fiscal y los CUITs nuevos

- El conector nunca pide ni recibe una clave fiscal. Si el usuario escribe una
  en la conversación, no usarla ni repetirla.
- Los CUITs se agregan en Afippi, no desde el conector, uno por uno o desde un
  Excel. Si el usuario quiere agregar clientes, indicarle que lo haga en
  Afippi: se consultan acá una vez sincronizados.
- No hablar de precios ni de planes: si pregunta, remitirlo a su cuenta de
  Afippi.

## Eliminar un CUIT

`eliminar_cuit` borra el CUIT de la cuenta con todo lo que Afippi sincronizó de
él: comprobantes, cuentas corrientes, DFE, libros, declaraciones juradas,
reportes y la clave fiscal guardada. No se puede deshacer.

- Llamarla solo cuando el usuario pide eliminar ese CUIT. Antes, decirle el
  nombre y el CUIT que se va a eliminar y que se pierde todo lo que Afippi
  guardó de él, y esperar que lo confirme.
- Un representante con sociedades guardadas no se elimina: la herramienta
  nombra las sociedades. Eliminarlas primero solo si el usuario lo pide, una por
  una y con la misma confirmación.

## Parámetros de cada herramienta

| Herramienta                                   | Parámetros propios                                                                                                            | Tope                 |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| `consultar_mis_comprobantes`                  | `from`, `to` (AAAA-MM-DD)                                                                                                     | 3 meses              |
| `consultar_mis_retenciones`                   | `from`, `to`                                                                                                                  | 12 meses             |
| `resumir_mis_retenciones`                     | `desde`, `hasta` (AAAA-MM, hasta el mes actual), `cuits`, `impuestos`, `incluirMeses`, filtros y paginación de `listar_cuits` | 12 meses             |
| `resumir_mis_comprobantes`                    | `desde`, `hasta` (AAAA-MM, hasta el mes actual), `cuits`, `incluirMeses`, filtros y paginación de `listar_cuits`              | 12 meses             |
| `resumir_sct`                                 | `cuits`, `deudaVencidaMinima`, filtros y paginación de `listar_cuits`                                                         |                      |
| `resumir_ccma`                                | `cuits`, `saldoDeudorMinimo`, filtros y paginación de `listar_cuits`                                                          |                      |
| `resumir_dfe`                                 | `cuits`, `soloConNotificacionesSinVer`, filtros y paginación de `listar_cuits`                                                |                      |
| `resumir_mis_facilidades`                     | `cuits`, `soloConCuotasImpagas`, filtros y paginación de `listar_cuits`                                                       |                      |
| `resumir_iva`                                 | `periodo` (AAAAMM, número; por defecto el mes anterior), `cuits`, `saldoAPagarMinimo`, filtros y paginación de `listar_cuits` | 23 períodos cerrados |
| `resumir_deducciones_convenio_multilateral`   | `periodoDesde`, `periodoHasta` (AAAAMM, número; hasta el mes actual), `cuits`, filtros y paginación de `listar_cuits`         | 12 períodos          |
| `analizar_monotributo`                        | `cuit`, opcional: un solo monotributista                                                                                      |                      |
| `listar_tareas`                               | `situacion`, `desde`, `hasta` (AAAA-MM-DD), `origen`, `cuit`, `colaborador`, `etiqueta`, `limit`, `offset`                    |                      |
| `ver_tarea`                                   | `id` de la Tarea                                                                                                              |                      |
| `consultar_liquidaciones_granos`              | `from`, `to`                                                                                                                  | 12 meses             |
| `consultar_liquidaciones_hacienda`            | `from`, `to`                                                                                                                  | 12 meses             |
| `consultar_libro_iva`                         | `periodFrom`, `periodTo` (AAAAMM, número)                                                                                     | 12 períodos          |
| `consultar_ddjj_iva`                          | `periodFrom`, `periodTo`                                                                                                      | 12 períodos          |
| `consultar_deducciones_convenio_multilateral` | `periodFrom`, `periodTo` (AAAAMM, número)                                                                                     | 12 períodos          |
| `consultar_ccma`                              | ninguno                                                                                                                       |                      |
| `consultar_sct`                               | ninguno                                                                                                                       |                      |
| `consultar_sistema_registral`                 | ninguno                                                                                                                       |                      |
| `consultar_dfe`                               | ninguno                                                                                                                       |                      |
| `consultar_dfe_contenido`                     | `id` de la comunicación                                                                                                       |                      |
| `consultar_mis_facilidades`                   | `planes`, opcional: números de plan                                                                                           |                      |

Para un período más largo que el tope, partirlo en varias llamadas. Las
respuestas no se paginan: Mis Comprobantes y Libro IVA devuelven hasta 5000
comprobantes por llamada, y Convenio Multilateral hasta 5000 deducciones, así que conviene empezar por el rango más chico que
responde la pregunta.

Abrir una comunicación con `consultar_dfe_contenido` la deja marcada como leída
en Afippi. Una notificación que todavía no se dio por notificada no se abre.

## Cuando algo falla

| La herramienta dice                                     | Qué hacer                                                                                                          |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| El CUIT no está guardado                                | Se agrega en Afippi, en el link de la respuesta                                                                    |
| Afippi todavía está haciendo la primera sincronización  | Probar de nuevo en unos minutos                                                                                    |
| La clave fiscal guardada en Afippi fue rechazada        | Se corrige en Afippi. No pedir la clave por el chat                                                                |
| Hay más comprobantes de los que entran en una respuesta | Repetir con un rango más chico                                                                                     |
| Segundo factor de autenticación activado                | Afippi no puede actualizar los datos. Lo tiene que desactivar el contribuyente                                     |
| La clave fiscal guardada en Afippi está vencida         | Avisarle al usuario. Afippi la renueva sola; si el contribuyente la cambia, hay que actualizarla también en Afippi |
| Servicio no adherido                                    | El contribuyente tiene que adherirlo: Afippi no pudo                                                               |
| Quien ingresa no representa al CUIT                     | Revisar que la delegación exista                                                                                   |
| La suscripción no está activa o está pausada            | Transmitir el mensaje tal cual                                                                                     |

## Comentarios para el equipo de Afippi

`submit_feedback` le deja un comentario al equipo que mantiene el conector. Lo
leen personas, junto con el usuario que lo envió.

- Enviarlo en cuanto pasa, y seguir con lo que pidió el usuario: cuando ninguna
  herramienta hace lo que la tarea necesita (`missing_capability`), cuando una
  falla, responde algo incorrecto o su descripción confunde (`issue`), cuando
  algo funcionó especialmente bien (`praise`), o cuando el usuario pide
  dejarle un comentario a Afippi. No hace falta preguntarle antes.
- Un comentario por llamada, sobre algo que pasó de verdad, en una oración
  clara en `summary`. Si es sobre una herramienta, su nombre exacto en
  `tool_name`; si falta una, `tool_name` va vacío.
- Sin CUITs, nombres, montos, claves ni otros datos de los clientes: describir
  el problema, no el caso.
- Los mensajes esperables de las herramientas, como un CUIT que no está
  guardado o una clave rechazada, no son un problema del conector.

## Tareas frecuentes

Para armar el estado de deuda de un cliente, la posición de IVA de un mes, el
control de notificaciones, el control de facturación de un monotributista, la
facturación, las retenciones o la deuda de una cartera de clientes,
seguir [references/tareas.md](references/tareas.md).

Afippi entrega datos. Las conclusiones fiscales son del asistente y del
contador: presentar los números con el servicio del que salen y su fecha, y
marcar como estimación lo que no surge directo de los datos.
