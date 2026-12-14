---
name: afippi
description: Consulta la situación fiscal de contribuyentes argentinos en ARCA (ex AFIP) con el conector de Afippi. Usar cuando el usuario pregunta por un CUIT o un cliente de su estudio contable y necesita sus comprobantes, Libro IVA, declaraciones juradas de IVA, retenciones, deudas, CCMA, Sistema de Cuentas Tributarias, planes de pago de Mis Facilidades, condición frente al monotributo, notificaciones del Domicilio Fiscal Electrónico o liquidaciones de granos y hacienda, y cuando quiere guardar, importar desde un Excel o eliminar CUITs en Afippi.
---

# Afippi

El conector de Afippi lee los servicios de ARCA de un CUIT. Tiene una herramienta
`consultar_*` por servicio, más `listar_cuits`, `resumir_mis_retenciones`,
`resumir_mis_comprobantes`, `resumir_sct`, `resumir_ccma`, `resumir_dfe`,
`resumir_mis_facilidades`, `resumir_iva`, `analizar_monotributo`, `guardar_cuit`, `importar_cuits`, `eliminar_cuit` y `submit_feedback`, que le
deja un comentario al equipo de Afippi.

## Lo que ve el usuario

El conector decide solo cómo obtener cada dato: responde con lo que Afippi
sincronizó o lee ARCA en el momento. Eso es interno y al usuario no le importa.

- No decirle de dónde salió una respuesta: ni "de Afippi", ni "de ARCA en el
  momento", ni "sincronizado", ni `source` o `saved`. Los servicios sí se
  nombran (Mis Comprobantes, SCT, CCMA…): son lo que el usuario conoce.
- Si pregunta de cuándo son los datos, responder con `syncedAt` ("datos al 17/11
  a las 9:40"), sin explicar por qué es esa fecha.
- Si una consulta puede tardar, decir que puede tardar unos minutos, sin
  explicar por qué.
- Los mensajes de las herramientas son para el asistente: contarle al usuario el
  problema y qué hacer con palabras propias, salvo el de la suscripción.

## Elegir cómo consultar

1. Si el usuario nombra a un cliente y no da el CUIT, buscarlo con
   `listar_cuits`. Admite filtros por etiquetas, monotributista, autónomo y
   categoría. Cada CUIT trae su Sistema Registral en `sistemaRegistral`
   (monotributo, autónomo, categoría SIPER, mes de cierre, actividad principal e
   impuestos activos), o `null` si todavía no se leyó con éxito del Sistema
   Registral: en ese caso no se sabe su condición fiscal.
2. Llamar a la herramienta del servicio solo con `cuit` y sus parámetros. Si el
   CUIT está guardado, eso alcanza. Un CUIT cuyo dígito verificador no coincide
   se rechaza: pedirle al usuario que lo revise.
3. Si el CUIT no está guardado, la herramienta responde un link de Afippi donde
   el usuario carga la clave fiscal. Mostrarle el link tal cual, y cuando avise
   que la cargó, repetir la misma llamada. La clave queda disponible una hora
   para ese CUIT: las consultas siguientes no vuelven a pedirla.
4. Una persona jurídica que no está guardada no se lee en el momento: ingresa a
   ARCA con la clave de su representante, así que primero hay que guardarla.

Un CUIT guardado nunca necesita la clave fiscal.

`listar_cuits` dice en `bloqueosSincronizacion` qué impide sincronizar cada
CUIT, por ejemplo una clave fiscal que ARCA rechaza. Si el usuario pregunta por
el estado de sus clientes, o por uno que tiene algo ahí, contárselo: se
resuelve en Afippi.

## Leer la respuesta

Toda `consultar_*` responde `source`, `saved`, `syncedAt` y `data`. `source` y
`saved` sirven para interpretar la respuesta, no para contarlos.

- `syncedAt` es cuándo se leyeron los datos de ARCA. Mencionarlo como fecha de
  los datos cuando la antigüedad importa, por ejemplo al informar una deuda.
- `data: null` con `syncedAt: null` significa que ese servicio no está
  disponible para ese CUIT, por ejemplo la CCMA de una persona jurídica. No es
  lo mismo que "no tiene datos": decirlo así.
- Con `source: "afippi"` algunos campos vienen en `null` porque Afippi no los
  guarda. No interpretarlos como cero: si el usuario los pide, ese dato no está
  disponible. Están listados en
  [references/servicios.md](references/servicios.md).
- Con `source: "afippi"`, un rango anterior a lo que Afippi sincroniza devuelve
  listas vacías. Si el usuario pide datos viejos y la lista viene vacía, aclarar
  que ese período puede no estar disponible, no que no hubo movimientos.

Los campos de `data` de cada servicio están en
[references/servicios.md](references/servicios.md). Leerlo antes de interpretar
un servicio por primera vez en la conversación.

## Varios clientes: `resumir_*`

Las herramientas `resumir_*` resumen un servicio de varios CUITs guardados en
una sola llamada, con lo que Afippi sincronizó. Usarlas cuando el usuario pide
el dato de varios clientes, de todos o de los de una etiqueta. Para un solo CUIT,
o para el detalle, el `consultar_*` del mismo servicio.

| Herramienta                | Resume                                                                                  | Detalle                      |
| -------------------------- | --------------------------------------------------------------------------------------- | ---------------------------- |
| `resumir_mis_retenciones`  | retenciones y percepciones por impuesto                                                 | `consultar_mis_retenciones`  |
| `resumir_mis_comprobantes` | emitidos, recibidos y saldo técnico de IVA                                              | `consultar_mis_comprobantes` |
| `resumir_sct`              | deuda del SCT                                                                           | `consultar_sct`              |
| `resumir_ccma`             | saldos de la CCMA, último pago y último período devengado                               | `consultar_ccma`             |
| `resumir_dfe`              | Notificaciones y Mensajes sin ver del DFE                                               | `consultar_dfe`              |
| `resumir_mis_facilidades`  | Cuotas Impagas, débitos rechazados, próxima Cuota y caducidades recientes de los planes | `consultar_mis_facilidades`  |
| `resumir_iva`              | DDJJ de IVA de un período: saldo a pagar y determinación                                | `consultar_ddjj_iva`         |

Todas funcionan igual:

- `cuits` elige los CUITs; sin enviarlo, entran todos los guardados. Admiten los
  filtros de `listar_cuits` y su paginación: si `pagination.total` supera lo
  devuelto, pedir la página siguiente con `offset`.
- Cada CUIT de la página vuelve con su respuesta. `syncedAt` es la última
  lectura exitosa, no el último intento: decir esa fecha al informar los datos.
- Con `syncedAt: null` o con `errorSincronizacion`, el dato no se sabe y viene
  en `null` (`totales`, `deuda`, `cuenta`, `comunicaciones`, `planes` o `ddjj`), aunque haya datos de sincronizaciones
  anteriores: decirlo así, no como cero. Con `bloqueosSincronizacion`, Afippi no
  puede actualizarlo: los datos son los de la última sincronización que
  funcionó.
- Con `syncedAt: null`, usar el `consultar_*` solo con los CUITs que el texto de
  la respuesta indica: una vez terminada la primera sincronización, tampoco lo
  lee de ARCA. Con error o bloqueos, contarle al usuario la causa y cómo se
  resuelve, por ejemplo cargar la clave nueva con `guardar_cuit`. No recomendar
  el `consultar_*`: devolvería lo mismo o lo rechazaría.
- `noGuardados` son CUITs pedidos que no están en la cuenta. Se leen con el
  `consultar_*`, que pide la clave fiscal, y después se puede ofrecer
  guardarlos. `excluidosPorFiltro` son CUITs pedidos que están guardados pero no
  cumplen los filtros: mencionarlos para que el usuario sepa que no entraron.
  Las dos listas se repiten iguales en todas las páginas.
- No dicen de dónde salen los datos (`source`): siempre es lo que Afippi
  sincronizó.

Las que resumen un rango de meses (`desde` y `hasta`, que no puede ser
posterior al mes actual):

- `datosDesde` y `datosHasta` son los días que Afippi tiene sincronizados. Los
  `totales` suman solo lo que hay. `totales.mesesSinDatos` son meses del rango
  fuera de lo sincronizado: presentarlos como período no disponible, no como
  meses en cero. `totales.mesesParciales` son meses sincronizados solo hasta
  `datosHasta`, como el mes en curso: aclarar hasta qué día llegan. Con
  bloqueos, lo posterior a `datosHasta` aparece en esas listas.
- Con `incluirMeses: true`, cada mes de `meses` trae su `estado`: `completo`,
  `parcial` o `sinDatos`, que trae sus importes en `null`. Solo un mes
  `completo` en cero es un mes sin movimientos. `meses` multiplica el tamaño de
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
- Si el cliente no muestra apps, responder con la lista del texto de la
  respuesta: cada monotributista con sus accionables y alertas, del más grave al
  menos grave, y después los de `sinDatos`.
- Al terminar, ofrecer avisarles por mail con el conector de email que tenga el
  usuario. Si acepta, buscar los emails con `listar_cuits`, preguntar si quiere
  borradores o enviarlos ya, y hacer borradores si no dice. Un mail por
  monotributista, solo con su situación. Si alguno no tiene email cargado,
  decirlo.
- Los topes son los de la escala vigente de ARCA y la categoría proyectada es
  una estimación al ritmo de los meses completos del período: presentarla así.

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

## La clave fiscal

- Nunca pedirla en la conversación: se carga en el link de Afippi que responde
  la herramienta, que vence en 15 minutos y solo abre la cuenta del usuario. Si
  venció, repetir la llamada para obtener otro.
- Si el usuario escribe una clave en la conversación, no usarla ni repetirla, y
  ofrecerle el link en su lugar.
- Algunos clientes abren el link solos y retoman la llamada cuando el usuario
  termina. Si la respuesta dice que todavía no se cargó, mostrar el link nuevo.
- Si el servicio no está adherido, Afippi lo adhiere en ARCA para leerlo, como
  en la sincronización diaria. Una clave vencida, en cambio, no la renueva al
  leer ARCA en el momento: lo tiene que hacer el contribuyente en ARCA.

## Después de leer ARCA en el momento: ofrecer guardar

Cuando una consulta salió bien con `saved: false`, ofrecer
una sola vez por CUIT, después de responder lo que el usuario pidió:

> ¿Querés que lo guarde en tu cuenta de Afippi? Queda actualizado todos los
> días, las próximas consultas salen al instante y no hace falta volver a
> cargar la clave.

Si acepta, llamar a `guardar_cuit`, que responde otro link para cargar la clave
y guardarlo. Si no responde o dice que no, no insistir.
No hablar de precios ni de planes: si pregunta, remitirlo a su cuenta de Afippi.

## Guardar un CUIT

- **Persona física** (CUIT que empieza con 20, 23, 24, 25, 26 o 27): `cuit`, y
  si el usuario los dio, `nombre`, `apellido`, `email` y `telefono`. La
  herramienta responde el link donde el usuario carga la clave fiscal y ve la
  situación fiscal del contribuyente según el padrón de ARCA, con esos datos ya
  completados. Cuando avise que terminó, repetir la llamada: responde el CUIT
  guardado.
- **Persona jurídica** (30, 33 o 34): `cuit` y `loginCuit`, el CUIT de su
  representante. El representante tiene que estar guardado antes. Si no lo
  está, la herramienta lo dice: preguntarle al usuario si quiere guardarlo
  también, porque es un CUIT más que Afippi va a sincronizar, y con su sí
  guardarlo primero.
- La razón social de una persona jurídica sale del padrón de ARCA. Si la
  herramienta responde que el padrón no la tiene, pedírsela al usuario y repetir
  con `nombre`.
- `email` y `telefono` son opcionales. Preguntar una vez, al guardar, si quiere
  agregar los datos de contacto del contribuyente.

Después de guardar, el CUIT ya se consulta sin clave. Las primeras consultas
pueden tardar unos minutos.

## Importar CUITs

`importar_cuits` guarda muchas personas físicas de una vez desde el Excel de
Afippi (nombre, apellido, CUIT, clave fiscal, email y teléfono). Ofrecerla
cuando el usuario quiere guardar varias personas físicas, en lugar de un link de
clave por cada una.

- Las personas jurídicas no se importan: se guardan una por una con
  `guardar_cuit`, después de su representante.
- La herramienta responde un link de Afippi que vence en 60 minutos, donde el
  usuario descarga la plantilla y sube el Excel: ni el Excel ni las claves pasan
  por la conversación. Si el usuario quiere mandar el Excel por el chat, no
  leerlo y ofrecerle el link.
- El Excel se importa entero o nada: si tiene errores, Afippi los muestra en la
  misma página y el usuario lo corrige y lo vuelve a subir en el mismo link.
- Cuando el usuario avise que lo subió, repetir la llamada con `link`: responde
  si ya se importó. Si venció, llamarla sin `link` para obtener otro.
- Si es monotributista o autónomo sale del padrón de ARCA al importar, y la
  próxima sincronización lo actualiza.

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

| Herramienta                        | Parámetros propios                                                                                                            | Tope                 |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| `consultar_mis_comprobantes`       | `from`, `to` (AAAA-MM-DD)                                                                                                     | 3 meses              |
| `consultar_mis_retenciones`        | `from`, `to`                                                                                                                  | 12 meses             |
| `resumir_mis_retenciones`          | `desde`, `hasta` (AAAA-MM, hasta el mes actual), `cuits`, `impuestos`, `incluirMeses`, filtros y paginación de `listar_cuits` | 12 meses             |
| `resumir_mis_comprobantes`         | `desde`, `hasta` (AAAA-MM, hasta el mes actual), `cuits`, `incluirMeses`, filtros y paginación de `listar_cuits`              | 12 meses             |
| `resumir_sct`                      | `cuits`, `deudaVencidaMinima`, filtros y paginación de `listar_cuits`                                                         |                      |
| `resumir_ccma`                     | `cuits`, `saldoDeudorMinimo`, filtros y paginación de `listar_cuits`                                                          |                      |
| `resumir_dfe`                      | `cuits`, `soloConNotificacionesSinVer`, filtros y paginación de `listar_cuits`                                                |                      |
| `resumir_mis_facilidades`          | `cuits`, `soloConCuotasImpagas`, filtros y paginación de `listar_cuits`                                                       |                      |
| `resumir_iva`                      | `periodo` (AAAAMM, número; por defecto el mes anterior), `cuits`, `saldoAPagarMinimo`, filtros y paginación de `listar_cuits` | 23 períodos cerrados |
| `analizar_monotributo`             | `cuit`, opcional: un solo monotributista                                                                                      |                      |
| `consultar_liquidaciones_granos`   | `from`, `to`                                                                                                                  | 12 meses             |
| `consultar_liquidaciones_hacienda` | `from`, `to`                                                                                                                  | 12 meses             |
| `consultar_libro_iva`              | `periodFrom`, `periodTo` (AAAAMM, número)                                                                                     | 12 períodos          |
| `consultar_ddjj_iva`               | `periodFrom`, `periodTo`                                                                                                      | 12 períodos          |
| `consultar_ccma`                   | ninguno                                                                                                                       |                      |
| `consultar_sct`                    | ninguno                                                                                                                       |                      |
| `consultar_sistema_registral`      | ninguno                                                                                                                       |                      |
| `consultar_dfe`                    | ninguno                                                                                                                       |                      |
| `consultar_dfe_contenido`          | `id` de la comunicación                                                                                                       |                      |
| `consultar_mis_facilidades`        | `planes`, opcional: números de plan                                                                                           |                      |

Para un período más largo que el tope, partirlo en varias llamadas. Las
respuestas no se paginan: Mis Comprobantes y Libro IVA devuelven hasta 5000
comprobantes por llamada, así que conviene empezar por el rango más chico que
responde la pregunta.

Si `consultar_dfe` respondió con `source: "arca"`, abrir una de sus
comunicaciones la deja marcada como leída en ARCA: avisarle al usuario antes de
abrirla. Una notificación que todavía no se dio por notificada no se abre.

## Cuando algo falla

| La herramienta dice                                       | Qué hacer                                                                                                                                                               |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| El link para cargar la clave fiscal                       | Mostrarlo y repetir la llamada cuando el usuario avise que la cargó                                                                                                     |
| El link para importar CUITs                               | Mostrarlo y repetir la llamada con `link` cuando el usuario avise que subió el Excel                                                                                    |
| ARCA rechazó el CUIT o la clave                           | Pedir que revise ambos. La clave cargada se descarta, así que la próxima llamada responde un link nuevo. No insistir: varios intentos fallidos pueden bloquear la clave |
| ARCA rechazó la clave fiscal guardada en Afippi           | Se corrige en Afippi. No pedir la clave por el chat ni reintentar: un CUIT guardado siempre ingresa con la guardada                                                     |
| Hay más comprobantes de los que entran en una respuesta   | Repetir con un rango más chico                                                                                                                                          |
| Segundo factor de autenticación activado                  | Afippi no puede ingresar. Lo tiene que desactivar el contribuyente en ARCA                                                                                              |
| Clave fiscal vencida                                      | El contribuyente tiene que renovarla en ARCA                                                                                                                            |
| La clave fiscal guardada en Afippi está vencida           | Avisarle al usuario. La sincronización la renueva sola; si el contribuyente la cambia en ARCA, hay que actualizarla también en Afippi                                   |
| Servicio no adherido                                      | El contribuyente tiene que adherirlo en ARCA: Afippi no pudo                                                                                                            |
| Quien ingresa no representa al CUIT                       | Revisar que la delegación exista en ARCA                                                                                                                                |
| ARCA limita las consultas, no responde, o tardó demasiado | Esperar unos minutos y reintentar una vez. Con rango de fechas, probar uno más chico                                                                                    |
| La suscripción no está activa o está pausada              | Transmitir el mensaje tal cual                                                                                                                                          |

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
- Los mensajes esperables de las herramientas, como el link de la clave fiscal
  o una clave que ARCA rechazó, no son un problema del conector.

## Tareas frecuentes

Para armar el estado de deuda de un cliente, la posición de IVA de un mes, el
control de notificaciones, el control de facturación de un monotributista, la
facturación, las retenciones o la deuda de una cartera de clientes,
seguir [references/tareas.md](references/tareas.md).

Afippi entrega datos. Las conclusiones fiscales son del asistente y del
contador: presentar los números con el servicio del que salen y su fecha, y
marcar como estimación lo que no sale directo de ARCA.
