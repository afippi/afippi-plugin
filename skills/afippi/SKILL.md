---
name: afippi
description: Consulta la información de los clientes de un estudio contable guardada en Afippi. Usar cuando el usuario pregunta por información de un cliente de su estudio contable, o de un CUIT en particular.
---

# Afippi

El conector de Afippi sirve para ver la información que Afippi tiene de los
clientes guardados en la cuenta del usuario. `submit_feedback` le deja un
comentario al equipo de Afippi, y `leer_guia` devuelve esta guía y sus
referencias: con esta guía cargada no hace falta llamarla.

## Lo que ve el usuario

- Si pregunta de cuándo son los datos, responder con `syncedAt` ("datos al 17/11
  a las 9:40").
- Los mensajes de las herramientas son para el asistente: contarle al usuario el
  problema y qué hacer con palabras propias, salvo el de la suscripción.

## Elegir cómo consultar

1. Buscar al cliente con `listar_clientes` y `busqueda`: su apellido, nombre o
   razón social, o el CUIT si es lo que dio el usuario, entero o en parte, con
   guiones o sin guiones. Cada palabra tiene que aparecer en el nombre: ante la
   duda, buscar solo por el apellido. Es la única herramienta que busca por
   CUIT. Admite también filtros por etiquetas, monotributista, autónomo,
   categoría e impuestos (ver «Clientes inscriptos en un impuesto»). Cada
   cliente trae su `id` y su Sistema Registral en
   `sistemaRegistral` (monotributo, autónomo, categoría SIPER, mes de cierre,
   actividad principal e impuestos activos), o `null` si todavía no se leyó con
   éxito del Sistema Registral: en ese caso no se sabe su condición fiscal.
2. Si vuelve más de uno, preguntar cuál. Si se llaman igual, distinguirlos por su CUIT.
3. Llamar a la herramienta del servicio con ese `id` en `clienteId` y sus
   parámetros. Sirve para el resto de la conversación, sin buscarlo otra vez.
4. Si la búsqueda no devuelve ninguno, explicar que ese cliente no está en esta
   cuenta. Si buscó por CUIT, pedirle al usuario que lo revise.

Por ejemplo, si el usuario pregunta qué deuda tiene un cliente y solo da su CUIT:
`listar_clientes` con ese CUIT en `busqueda` y después `consultar_sct` con el `id`
del resultado.

Si el usuario da varios clientes, buscarlos en una sola llamada, no de a uno: los
CUITs, completos y todos juntos en `cuits`; los nombres, todos juntos en
`nombres`.

- `cuitsBuscados` dice, por cada CUIT, qué `cliente` es, o `null` si nadie en la
  cuenta lo tiene.
- `nombresBuscados` responde en el mismo orden los `clientes` que coinciden con
  cada nombre: vacío si no hay ninguno; si hay más de uno, preguntar cuál.
- Decirle al usuario cuáles de los que dio no están. Con los `id`, llamar al
  `resumir_*` del servicio con todos juntos en `clienteIds`; si no quedó ninguno,
  no llamarlo, porque sin `clienteIds` resume a todos los clientes.

- El `id` es para las herramientas: al usuario, nombrar al cliente por su nombre y,
  si hace falta, su CUIT. No inventar un `id` ni usar en su lugar el CUIT.
- Si dos clientes o dos contrapartes tienen el mismo nombre y distinto CUIT, son
  distintos: decirlo y no sumarlos juntos.

`listar_clientes` indica en `bloqueosSincronizacion` si Afippi pudo actualizar al
cliente. Si hay bloqueos, avisar al usuario y sugerirle que revise el estado en Afippi.

## Clientes inscriptos en un impuesto

Para "¿qué clientes tienen Bienes Personales?", "¿quiénes son responsables
inscriptos en IVA?" o "¿cuáles son empleadores?", llamar a `listar_clientes` con
`inscriptoEn`. No recorrer los `impuestos` de `sistemaRegistral` de todos los clientes ni
llamar a `consultar_sistema_registral` uno por uno: se pierden clientes.

- `inscriptoEn` es una lista de claves del enum: devuelve los clientes que tienen
  activo al menos uno de esos impuestos. El campo `total` de `pagination` es la cantidad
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
  por al menos uno. Pedir cada impuesto por separado y cruzar los resultados por `id`.
- Un cliente del que Afippi todavía no tiene el Sistema Registral no entra en el
  filtro: en `listar_clientes` sin filtro aparece con `sistemaRegistral: null`.
- `inscriptoEn` también sirve en los `resumir_*`, igual que `etiquetas`,
  `monotributista`, `autonomo` y `categoria`: por ejemplo, `resumir_ccma` con
  `inscriptoEn: ["autonomos"]`.

## Leer la respuesta

Toda `consultar_*` responde `syncedAt` y `data`.

Toda respuesta trae primero `resumen`: lo que la herramienta dice de esos datos,
como qué clientes se resumieron, cuáles no tienen datos y por qué. Leerlo antes que
el resto: explica lo que los datos solos no dicen.

- `syncedAt` es cuándo Afippi actualizó esos datos. Mencionarlo como fecha de
  los datos cuando la antigüedad importa, por ejemplo al informar una deuda.
- `data: null` con `syncedAt: null` significa que Afippi no tiene ese servicio
  para ese cliente. Si `resumen` dice que todavía está haciendo la primera
  sincronización, los datos van a estar cuando termine: probar de nuevo en unos
  minutos. Si no, el servicio no está disponible para ese cliente, por ejemplo la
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
un servicio por primera vez en la conversación, salvo `resumir_ccma`: alcanza con su
descripción y su `resumen`.

## Varios clientes: una llamada, no una por cliente

Una pregunta sobre varios clientes o sobre toda la cartera se responde con una o
dos llamadas a una herramienta que los abarca a todos. No recorrer clientes con
un `consultar_*` por cada uno, y no listar antes a los clientes con
`listar_clientes` si la pregunta es sobre toda la cuenta o sobre un grupo: los
filtros de grupo van en la misma llamada.

| La pregunta                                                                      | La llamada                                                                                                                              |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Quiénes deben, cuánto deben entre todos                                          | `resumir_sct` y `resumir_ccma`: `totales` suma toda la selección, sin recorrer páginas                                                  |
| Quiénes deben más de un importe                                                  | `deudaVencidaMinima` en `resumir_sct`, `saldoDeudorMinimo` en `resumir_ccma`                                                            |
| Quiénes tienen saldo en la CCMA, deudor o a favor                                | `resumir_ccma` con `conSaldo: "deudor"`, `"acreedor"` o `"cualquiera"`, y `monotributista: true` si pregunta por ellos                  |
| Qué declaraciones juradas faltan y a quiénes                                     | `resumir_sct` con `soloConFaltasDePresentacion: true`                                                                                   |
| Qué vence esta semana o este mes                                                 | `resumir_sct` con `vencenHasta`, y `listar_tareas` para lo que el estudio tiene en la Agenda                                            |
| Quiénes no presentaron el IVA o el Libro IVA de un mes                           | `resumir_iva` con `declaracionSinPresentar: "ddjj"` o `"libroIva"`                                                                      |
| Qué notificaciones llegaron, a quiénes, con cierto asunto o sin ver              | `listar_comunicaciones_dfe`                                                                                                             |
| Cuánto facturaron todos juntos, mes por mes                                      | `resumir_mis_comprobantes` con `soloTotales: true`                                                                                      |
| Quiénes facturan o compran más                                                   | `resumir_mis_comprobantes` con `ordenarPor: "ventas"` o `"compras"` y el `limit` que haga falta                                         |
| Quiénes le compraron o le vendieron a alguien                                    | `resumir_mis_comprobantes` con `contraparte`                                                                                            |
| Los principales clientes o proveedores de cada uno, o de uno solo en todo un año | `resumir_mis_comprobantes` con `principalesContrapartes`                                                                                |
| A quiénes les retuvo un agente o un banco, o quién les retuvo más                | `contraparte` o `principalesAgentes` en `resumir_mis_retenciones` y, de ingresos brutos, en `resumir_deducciones_convenio_multilateral` |
| Quiénes tienen cuotas impagas, y cuáles                                          | `resumir_mis_facilidades` con `soloConCuotasImpagas: true`                                                                              |
| Quiénes tienen planes de pago                                                    | `resumir_mis_facilidades` con `soloConPlanes: true`                                                                                     |
| Cómo están los monotributistas                                                   | `analizar_monotributo`                                                                                                                  |
| Categoría, impuestos, actividad o email de los clientes                          | `listar_clientes` con sus filtros                                                                                                       |
| En qué Tareas están uno o varios clientes, y si lo suyo está hecho               | `listar_tareas` con `clienteIds`                                                                                                        |
| A qué clientes les falta cada Tarea                                              | `listar_tareas` con `incluirClientes: true`                                                                                             |

Para varias condiciones a la vez, una llamada por condición y cruzar por `id`. Si
una ya redujo la lista, mandar esos `id` en `clienteIds` de la siguiente.

Libro IVA con sus comprobantes, movimientos de la CCMA, liquidaciones y el texto de
una comunicación solo salen de a un cliente. Si el usuario los pide para muchos,
reducir antes la lista con la tabla de arriba y, si quedan más de diez, decirle
cuántos son y preguntarle por cuáles empezar.

## Las `resumir_*`

Las herramientas `resumir_*` resumen un servicio de varios clientes guardados en
una sola llamada, con lo que Afippi sincronizó. Para un solo cliente, o para un
detalle que el resumen no trae, el `consultar_*` del mismo servicio.

| Herramienta                                 | Resume                                                                                            | Detalle                                       |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `resumir_mis_retenciones`                   | retenciones y percepciones por impuesto                                                           | `consultar_mis_retenciones`                   |
| `resumir_mis_comprobantes`                  | emitidos, recibidos y saldo técnico de IVA                                                        | `consultar_mis_comprobantes`                  |
| `resumir_sct`                               | deuda del SCT, faltas de presentación y vencimientos                                              | `consultar_sct`                               |
| `resumir_ccma`                              | saldos de la CCMA, último pago y último período devengado                                         | `consultar_ccma`                              |
| `resumir_dfe`                               | Notificaciones y Mensajes sin ver del DFE                                                         | `consultar_dfe`                               |
| `resumir_mis_facilidades`                   | Cuotas Impagas, débitos rechazados, próxima Cuota y caducidades recientes de los planes           | `consultar_mis_facilidades`                   |
| `resumir_iva`                               | DDJJ de IVA de un período (saldo a pagar y determinación) y si se presentó el Libro IVA           | `consultar_ddjj_iva`, `consultar_libro_iva`   |
| `resumir_deducciones_convenio_multilateral` | retenciones y percepciones de ingresos brutos de Convenio Multilateral por período y jurisdicción | `consultar_deducciones_convenio_multilateral` |

Todas funcionan igual:

- `clienteIds` elige los clientes por su `id`; sin enviarlo, entran todos los
  guardados. Los `resumir_*` no buscan por nombre ni por CUIT: buscar antes a los
  clientes con `listar_clientes` y mandar los `id`. Para toda la cartera o un grupo,
  no hace falta buscar: admiten `etiquetas`, `monotributista`, `autonomo`,
  `categoria` e `inscriptoEn`, y la paginación de `listar_clientes`: si el campo
  `total` de `pagination` supera lo devuelto, pedir la página siguiente con
  `offset`.
- Cada cliente de la página vuelve con su respuesta. `syncedAt` es la última
  lectura exitosa, no el último intento: decir esa fecha al informar los datos.
- Con `syncedAt: null` o con `errorSincronizacion`, el dato no se sabe y viene
  en `null` (`totales`, `deuda`, `cuenta`, `comunicaciones`, `planes` o `ddjj`), aunque haya datos de sincronizaciones
  anteriores: decirlo así, no como cero. Con `bloqueosSincronizacion`, Afippi no
  puede actualizarlo: los datos son los de la última sincronización que
  funcionó.
- Con `syncedAt: null`, `resumen` dice qué clientes todavía están en su primera
  sincronización: sus datos van a estar cuando termine. Con error
  o bloqueos, indicar qué datos faltan y sugerir revisar el estado en Afippi.
  No recomendar el `consultar_*` porque devolvería lo mismo.
- `noGuardados` son los `id` pedidos que no están en la cuenta.
  `excluidosPorFiltro` son los clientes pedidos (`id` y `nombre`) que están
  guardados pero no cumplen los filtros: mencionarlos para que el usuario sepa que no entraron.
  Las dos listas se repiten iguales en todas las páginas.

Las que resumen un rango de meses (`desde` y `hasta`, que no puede ser
posterior al mes actual) o de períodos (`periodoDesde` y `periodoHasta`):

- `datosDesde` y `datosHasta` son los días que Afippi tiene sincronizados.
  Los `totales` suman solo lo que hay. Dentro de `totales`, el campo
  `mesesSinDatos` indica los meses del rango
  fuera de lo sincronizado: presentarlos como período no disponible, no como
  meses en cero. `mesesParciales` indica los meses sincronizados solo hasta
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
con `clienteId`, el de uno solo.

- En los clientes que muestran apps, la respuesta se ve como un tablero: no
  repetir la lista en el chat. Debajo, contar en pocas palabras qué hay que
  resolver primero y quiénes quedaron afuera por `sinDatos`, con su motivo.
- Si el cliente no muestra apps, responder con la lista de la respuesta:
  cada monotributista con sus accionables y alertas, del más grave al
  menos grave, y después los de `sinDatos`.
- Al terminar, ofrecer avisarles por mail con el conector de email que tenga el
  usuario. Si acepta, buscar los emails con `listar_clientes`, preguntar si quiere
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
- Mostrar el borrador y, debajo, un enlace para abrir el chat de WhatsApp
  con el número recibido y el texto precargado. Codificar el texto como
  parámetro de la URL. Dejar que el usuario revise el mensaje y lo envíe.

## La Agenda: `listar_tareas` y `ver_tarea`

Las Tareas del estudio, con su fecha, estado, colaborador y clientes, salen de la
Agenda de Afippi: `listar_tareas` las lista y `ver_tarea` muestra una con sus
clientes. "Vencida" no es un estado sino una fecha pasada sin completar, y el
estado de cada cliente no depende del de la Tarea. Leer
[references/agenda.md](references/agenda.md) antes de usarlas por primera vez
en la conversación.

## Alcance del conector

- El conector consulta los datos ya sincronizados del estudio. No ejecuta
  sincronizaciones.
- Nunca pedir, usar ni repetir secretos que el usuario comparta en el chat.
- No hablar de precios ni de planes: si pregunta, remitirlo a su cuenta de
  Afippi.

## Agregar, editar o eliminar un cliente

Agregar, editar o eliminar un cliente lo hace el usuario, por su cuenta, en la
aplicación de Afippi.

## Parámetros de cada herramienta

Todo `consultar_*` lleva además el `clienteId`. Los filtros de grupo son `etiquetas`, `monotributista`,
`autonomo`, `categoria` e `inscriptoEn`; la paginación, `limit` y `offset`.

| Herramienta                                   | Parámetros propios                                                                                                                                                                                  | Tope                          |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| `consultar_mis_comprobantes`                  | `from`, `to` (AAAA-MM-DD), `contraparte` (nombre o CUIT)                                                                                                                                            | 3 meses; 12 con `contraparte` |
| `consultar_mis_retenciones`                   | `from`, `to`, `contraparte` (nombre o CUIT)                                                                                                                                                         | 12 meses                      |
| `resumir_mis_retenciones`                     | `desde`, `hasta` (AAAA-MM, hasta el mes actual), `clienteIds`, `impuestos`, `contraparte` (nombre o CUIT), `principalesAgentes`, `incluirMeses`, filtros de grupo y paginación                      | 12 meses                      |
| `resumir_mis_comprobantes`                    | `desde`, `hasta` (AAAA-MM, hasta el mes actual), `clienteIds`, `contraparte` (nombre o CUIT), `principalesContrapartes`, `soloTotales`, `ordenarPor`, `incluirMeses`, filtros de grupo y paginación | 12 meses                      |
| `resumir_sct`                                 | `clienteIds`, `deudaVencidaMinima`, `soloConFaltasDePresentacion`, `vencenHasta` (AAAA-MM-DD), filtros de grupo y paginación                                                                        |                               |
| `resumir_ccma`                                | `clienteIds`, `saldoDeudorMinimo`, `conSaldo` (`deudor`, `acreedor` o `cualquiera`), filtros de grupo y paginación                                                                                  |                               |
| `resumir_dfe`                                 | `clienteIds`, `soloConNotificacionesSinVer`, filtros de grupo y paginación                                                                                                                          |                               |
| `listar_comunicaciones_dfe`                   | `desde`, `hasta` (AAAA-MM-DD), `asunto`, `tipo`, `soloSinVer`, `clienteIds`, filtros de grupo y paginación                                                                                          |                               |
| `resumir_mis_facilidades`                     | `clienteIds`, `soloConCuotasImpagas`, `soloConPlanes`, filtros de grupo y paginación                                                                                                                |                               |
| `resumir_iva`                                 | `periodo` (AAAAMM, número; por defecto el mes anterior), `clienteIds`, `saldoAPagarMinimo`, `declaracionSinPresentar` (`ddjj` o `libroIva`), filtros de grupo y paginación                          | 23 períodos cerrados          |
| `resumir_deducciones_convenio_multilateral`   | `periodoDesde`, `periodoHasta` (AAAAMM, número; hasta el mes actual), `clienteIds`, `contraparte` (nombre o CUIT), `principalesAgentes`, filtros de grupo y paginación                              | 12 períodos                   |
| `analizar_monotributo`                        | `clienteId`, opcional: un solo monotributista                                                                                                                                                       |                               |
| `listar_tareas`                               | `situacion`, `desde`, `hasta` (AAAA-MM-DD), `origen`, `clienteIds`, `incluirClientes`, `colaborador`, `etiqueta`, `limit`, `offset`                                                                 |                               |
| `ver_tarea`                                   | `id` de la Tarea                                                                                                                                                                                    |                               |
| `consultar_liquidaciones_granos`              | `from`, `to`                                                                                                                                                                                        | 12 meses                      |
| `consultar_liquidaciones_hacienda`            | `from`, `to`                                                                                                                                                                                        | 12 meses                      |
| `consultar_libro_iva`                         | `periodFrom`, `periodTo` (AAAAMM, número)                                                                                                                                                           | 12 períodos                   |
| `consultar_ddjj_iva`                          | `periodFrom`, `periodTo`                                                                                                                                                                            | 12 períodos                   |
| `consultar_deducciones_convenio_multilateral` | `periodFrom`, `periodTo` (AAAAMM, número)                                                                                                                                                           | 12 períodos                   |
| `consultar_ccma`                              | ninguno                                                                                                                                                                                             |                               |
| `consultar_sct`                               | ninguno                                                                                                                                                                                             |                               |
| `consultar_sistema_registral`                 | ninguno                                                                                                                                                                                             |                               |
| `consultar_dfe`                               | ninguno                                                                                                                                                                                             |                               |
| `consultar_dfe_contenido`                     | `id` de la comunicación                                                                                                                                                                             |                               |
| `consultar_mis_facilidades`                   | `planes`, opcional: números de plan                                                                                                                                                                 |                               |

Para un período más largo que el tope, partirlo en varias llamadas. Las
respuestas no se paginan: Mis Comprobantes y Libro IVA devuelven hasta 5000
comprobantes por llamada, y Convenio Multilateral hasta 5000 deducciones, así que conviene empezar por el rango más chico que
responde la pregunta.

Abrir una comunicación con `consultar_dfe_contenido` la deja marcada como leída
en Afippi. Una notificación que todavía no se dio por notificada no se abre.

## Cuando algo falla

| La herramienta dice                                     | Qué hacer                                                                                 |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| No hay un cliente con ese id                            | Buscarlo de nuevo con `listar_clientes`. Si no aparece, no está en esta cuenta            |
| Afippi todavía está haciendo la primera sincronización  | Probar de nuevo en unos minutos                                                           |
| Falló la sincronización                                 | Indicar qué datos faltan y sugerir revisar el estado del cliente en Afippi                |
| Hay más comprobantes de los que entran en una respuesta | Repetir con un rango más chico                                                            |
| Servicio no adherido                                    | Afippi no puede adherirlo: indicar que hay que adherirlo y revisar al cliente en Afippi   |
| Afippi no tiene acceso a este servicio                  | No reintentar: indicar qué datos faltan y sugerir revisar el estado del cliente en Afippi |
| La suscripción no está activa o está pausada            | Transmitir el mensaje tal cual                                                            |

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
- Sin CUITs, nombres, montos ni otros datos de los clientes: describir
  el problema, no el caso.
- Los mensajes esperables de las herramientas, como un cliente que no está
  guardado o una sincronización fallida, no son un problema del conector.

## Tareas frecuentes

Para armar el estado de deuda de un cliente, la posición de IVA de un mes, el
control de notificaciones, el control de facturación de un monotributista, la
conciliación de cobros y pagos de un cliente, la facturación, las retenciones o
la deuda de una cartera de clientes, seguir [references/tareas.md](references/tareas.md).

Afippi entrega datos. Las conclusiones fiscales son del asistente y del
contador: presentar los números con el servicio del que salen y su fecha, y
marcar como estimación lo que no surge directo de los datos.
