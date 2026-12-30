# Datos de cada servicio

Lo que trae `data` en cada `consultar_*` y en cada `resumir_*`. Los nombres de los campos son los que
devuelve la herramienta. Las fechas vienen en formato ISO 8601 y los importes
como números.

Los clientes vienen con su `id`, `cuit` (sin guiones), `nombre`, `tipo`, `email` y `telefono`. Si la denominación de una contraparte o de un
agente viene en `null`, identificarlo por su CUIT o su número de documento.

## Contenido

- [Mis Comprobantes](#mis-comprobantes)
- [Libro IVA Digital](#libro-iva-digital)
- [DDJJ de IVA](#ddjj-de-iva)
- [Mis Retenciones](#mis-retenciones)
- [Convenio Multilateral](#convenio-multilateral)
- [CCMA](#ccma)
- [Sistema de Cuentas Tributarias](#sistema-de-cuentas-tributarias)
- [Mis Facilidades](#mis-facilidades)
- [Sistema Registral](#sistema-registral)
- [Domicilio Fiscal Electrónico](#domicilio-fiscal-electrónico)
- [Liquidaciones de granos](#liquidaciones-de-granos)
- [Liquidaciones de hacienda](#liquidaciones-de-hacienda)
- [PDF de una liquidación](#pdf-de-una-liquidación)

## Mis Comprobantes

`consultar_mis_comprobantes` → `{ recibidos, emitidos }`. El rango filtra por
fecha de emisión y no puede superar 3 meses. Con `contraparte`, solo los
recibidos de ese emisor y los emitidos a ese receptor, en un rango de hasta 12
meses. Si se sabe el CUIT, mandarlo completo: trae solo a esa contraparte. Si no, el
nombre: cada palabra tiene que aparecer en la denominación, sin importar mayúsculas
ni acentos. Por nombre puede traer más de una con nombres parecidos, y el CUIT de
cada comprobante dice cuál es, y no trae los que no tienen denominación.

Campos de cada comprobante:

- `fechaDeEmision`, `tipo` (código de comprobante), `puntoDeVenta`,
  `numeroDesde`, `numeroHasta`, `codigoAutorizacion` (CAE).
- `moneda`, `tipoCambio`, `impTotal` (en la moneda del comprobante, no en
  pesos) e `impTotalPesos` (el total en pesos). Para sumar o comparar con
  importes en pesos, usar `impTotalPesos`.
- `impNetoGravadoTotal`, `impNetoNoGravado`, `impOpExentas`, `otrosTributos`,
  `iva` (total de IVA).
- Apertura por alícuota: `impNetoGravadoIva0`, `impNetoGravadoIva2,5`, `iva25`,
  `impNetoGravadoIva5`, `iva5`, `impNetoGravadoIva10,5`, `iva10,5`,
  `impNetoGravadoIva21`, `iva21`, `impNetoGravadoIva27`, `iva27`.
- En recibidos: `tipoDocEmisor`, `nroDocEmisor`, `denominacionEmisor`,
  `tipoDocReceptor`, `nroDocReceptor`.
- En emitidos: `tipoDocReceptor`, `nroDocReceptor`, `denominacionReceptor`.

Lo que Afippi no guarda:

- Vienen en `null` el CAE, toda la apertura por alícuota y, en recibidos,
  `tipoDocEmisor`, `tipoDocReceptor` y `nroDocReceptor`. Para la apertura por
  alícuota usar el Libro IVA.
- `moneda` viene normalizada (`ARS`, `USD`, `EUR`…), no con el código original
  (`PES`, `DOL`, `$`…).
- Las notas de crédito figuran con importe positivo: el signo lo da `tipo`.

`resumir_mis_comprobantes` → `{ data, noGuardados, excluidosPorFiltro, pagination }`, una entrada de
`data` por cliente con sus datos (`id`, `cuit`, `nombre`…), `syncedAt` (última lectura
exitosa), `errorSincronizacion`, `bloqueosSincronizacion`, `datosDesde` y
`datosHasta` (AAAA-MM-DD, los días que Afippi tiene sincronizados), `totales` y,
con `incluirMeses`, `meses`. Todos los importes en pesos, con las notas de
crédito restadas.

- `ordenarPor`: `ventas` o `compras` ordena por el `bruto` de los emitidos o los
  recibidos del rango, de mayor a menor, con los clientes sin dato al final.
- `soloTotales`: `data` viene vacío y `totalesSeleccion` trae la suma de todos los
  clientes elegidos: `syncedAt` (la actualización más antigua entre los que tienen
  datos), `clientesConDatos`, `clientesSinDatos`, `emitidos`,
  `recibidos` y `meses`, donde `clientesSinDatos` y `clientesParciales` dicen
  cuántos no suman o suman solo una parte de ese mes: no comparar un mes parcial con
  uno completo sin aclararlo.
- `principalesContrapartes` agrega `contrapartes` a cada cliente: en `emitidos`, a
  quién le vendió; en `recibidos`, a quién le compró. Cada lado trae la `cantidad`
  total y las `principales` por `bruto`, con `nombre`, `nroDoc` (su CUIT u otro
  documento), `cantidadComprobantes`,
  `neto` y `bruto`.
- `contraparte` deja solo los clientes que operaron con ella en el rango, y todos los
  importes son solo de esos comprobantes. Vuelven también los clientes sin dato y
  los que no tienen datos de algún mes del rango (`mesesSinDatos`): de ellos no se
  sabe si operaron con ella.

Dentro de `totales` se informan estos campos.

- `emitidos` y `recibidos`: `cantidad` (notas de crédito
  incluidas), `cantidadNotasCredito`, `enMonedaExtranjera` (cuántos
  comprobantes se convirtieron con su tipo de cambio), `netoGravado`,
  `netoNoGravado`, `exento`, `neto` (la suma de esos tres), `otrosTributos`,
  `iva` y `bruto` (el total como lo informa el servicio; en facturas C, lo único
  informado).
- `ivaDebito` (IVA de los emitidos), `ivaCredito` (IVA
  discriminado en los recibidos) y `ivaSaldoTecnico` (débito menos
  crédito), sumados solo de los meses con datos.
- `mesesSinDatos` (meses del rango fuera de `datosDesde`–`datosHasta`)
  y `mesesParciales` (meses sincronizados solo hasta `datosHasta`).

Si se pidió el detalle mensual, leer `meses` por separado.

- Cada mes de `meses`: `mes` (AAAA-MM, por fecha de emisión), `estado`
  (`completo`, `parcial` o `sinDatos`), `emitidos` y `recibidos` con `neto`,
  `iva`, `otrosTributos` y `bruto`, e `ivaSaldoTecnico`. Trae todos los meses
  del rango: en cero los que no tienen comprobantes y en `null` los `sinDatos`;
  viene vacío cuando `totales` es `null`.
- `bruto` puede no coincidir con `neto + iva + otrosTributos`. Las facturas B y
  C recibidas llegan sin IVA discriminado: suman a `bruto` pero no a `neto` ni
  a `iva`. Las liquidaciones de servicios públicos traen bonificaciones o
  subsidios que dejan `bruto` por debajo de la suma de sus partes. No presentar
  esa diferencia como un error.
- Lo que factura un monotributista está en `bruto`, no en `neto`: las facturas
  C no informan neto. `bruto` de un mes puede ser negativo si las notas de
  crédito superan lo facturado.
- `ivaSaldoTecnico` no es el crédito fiscal computable ni el saldo de la DDJJ,
  que arrastra saldos de períodos anteriores: presentarlo como una estimación
  desde comprobantes. Para el saldo declarado, `consultar_ddjj_iva` de cada
  cliente. En un monotributista no tiene sentido: no presentarlo.

## Libro IVA Digital

`consultar_libro_iva` → `{ presentaciones }`. Cada elemento es una presentación
del Libro IVA (F. 2083 o F. 2084) de un período:

- `presentacion`: `periodoFiscal` (AAAAMM), `secuencia` (cada rectificativa
  toma la siguiente), `formulario`, `version`, `nroTransaccion`,
  `fechaPresentacion` y los totales: `ventasNetoGravado`,
  `ventasExentoNoGravado`, `ventasDebitoFiscal`, `comprasNetoGravado`,
  `comprasExentoNoGravado`, `comprasCreditoFiscal`, los mismos para notas de
  crédito (`notasCreditoVentas…`, `notasCreditoCompras…`),
  `operacionesExportacion`, `ajustesDebitoFiscal`, `ajustesCreditoFiscal`,
  `operacionesSinCreditoFiscal`, `creditoFiscalComputable`.
- `ventas`, `ventasAnuladas`, `compras`, `comprasAnuladas`: los comprobantes de
  la presentación, con fecha, tipo, punto de venta, número, contraparte, importe
  total y netos e IVA por alícuota.

Para un período con rectificativas vale la de `secuencia` más alta. Una
presentación que no se puede abrir (F. 2084, o una que da error)
trae los datos de la presentación sin totales ni comprobantes.

## DDJJ de IVA

`consultar_ddjj_iva` → `{ presentaciones }`, una por declaración jurada
presentada (F. 2051, o F. 2002 con solo sus datos de presentación):

- Identificación: `periodoFiscal`, `secuencia`, `formulario`, `version`,
  `nroTransaccion`, `fechaPresentacion`.
- Determinación: `totalDebitoFiscal`, `totalCreditoFiscal`,
  `saldoTecnicoPeriodoAnterior`, `saldoTecnicoAFavorContribuyente`,
  `saldoTecnicoAFavorArca`.
- Ingresos directos: `totalRetenciones`, `totalPercepcionesImpositivas`,
  `totalPercepcionesAduaneras`, `pagosACuenta`,
  `restitucionesRetencionesPercepciones`,
  `saldoLibreDisponibilidadPeriodoAnterior`,
  `saldoLibreDisponibilidadAFavorContribuyente`.
- Resultado: `saldoAPagar`.

El resto son casilleros del formulario con su número en el nombre
(`saldoTecnicoContribuyenteC4_13`…). Para un período con rectificativas vale la
de `secuencia` más alta.

`resumir_iva` → `{ periodo, totales, data, noGuardados, excluidosPorFiltro,
pagination }`: la DDJJ de IVA de un período para varios clientes. Sin `periodo`,
es el mes anterior al actual, el que se presenta y se paga este mes. Solo
acepta los 23 períodos cerrados más recientes, que es lo que Afippi
sincroniza.

- `totales`: `saldoAPagar`, la suma de los clientes que la presentaron, y
  `cuitsPorEstado`. Abarca todos los clientes elegidos, no solo la página. Los
  saldos a favor no se restan: no presentar `saldoAPagar` como un neto.
  `presentadasSinSaldoAPagar` cuenta las presentadas cuyo saldo no se sabe
  (una F. 2002, que no trae la determinación, o un casillero sin
  informar): el total no las incluye, decirlo.
- Cada entrada de `data` trae los datos del cliente, `estado`, `syncedAt`,
  `errorSincronizacion`, `bloqueosSincronizacion` y `ddjj`, la presentación de
  `secuencia` más alta del período en cualquier formulario: `secuencia` (0 es
  la original), `formulario`, `fechaPresentacion`, `debitoFiscal`, `creditoFiscal`,
  `saldoTecnicoAFavorContribuyente`, `saldoTecnicoAFavorArca`,
  `retencionesPercepcionesPagosACuenta`, `saldoLibreDisponibilidad` y
  `saldoAPagar`. En un formulario que no es el 2051, los importes vienen en
  `null`.
- `estado`: `presentada`; `sinPresentar`, que no la había presentado al
  `syncedAt` (decir esa fecha: pudo presentarla después); `noCorresponde`, que
  hoy no liquida IVA, como un monotributista (es su condición actual: para un
  período viejo pudo ser otra); `sinDatos`, que Afippi no la tiene, con el
  motivo en el texto de la respuesta. `ddjj` viene solo en `presentada`.
- `data` viene ordenado por `saldoAPagar`, de mayor a menor, y después los
  `sinPresentar`, los `noCorresponde` y los `sinDatos`. Con
  `saldoAPagarMinimo`, que incluye el importe exacto, los que pagan menos, los
  `sinPresentar` y los `noCorresponde` pasan a `excluidosPorFiltro`; los
  `sinDatos` y las presentadas sin saldo vuelven siempre.
- `libroIva`: el Libro IVA Digital del mismo período, con su propio `estado` (los
  mismos valores), `fechaPresentacion`, `secuencia` y `syncedAt`. Un cliente puede
  tener presentado uno y no el otro. `cuitsPorEstadoLibroIva` de `totales` cuenta a
  todos los elegidos.
- El parámetro `declaracionSinPresentar`, con `ddjj` o `libroIva`, deja a los que no presentaron esa declaración y
  a los `sinDatos`. `totales` cuenta entonces solo a esos.
- No trae los comprobantes del Libro IVA: para cruzar la DDJJ con ellos,
  `consultar_libro_iva` de a un cliente.

## Mis Retenciones

`consultar_mis_retenciones` → `{ retencionesPercepciones }`. El rango filtra por
fecha de la retención; con `contraparte`, solo las de ese agente
(por nombre o por CUIT, como en Mis Comprobantes). Cada una:

- `cuitAgente`, `denominacionAgente` (quien retuvo o percibió).
- `tipoImpuesto` (impositivas, seguridad social o aduaneras), `codigoImpuesto`,
  `regimen`, `tipoOperacion` (retención o percepción).
- `fechaRetencion`, `numeroCertificado`, `importe`.
- Del comprobante que la originó, cuando se informa: `codigoComprobante`,
  `numeroComprobante`, `fechaComprobante`, `importeComprobante`, `importeBase`.

`resumir_mis_retenciones` → `{ data, noGuardados, excluidosPorFiltro, pagination }`, una entrada de
`data` por cliente con sus datos (`id`, `cuit`, `nombre`…), `syncedAt`,
`errorSincronizacion`, `bloqueosSincronizacion`, `datosDesde` y `datosHasta`
(AAAA-MM-DD, lo sincronizado), `totales` y, con `incluirMeses`, `meses`.

- `totales` (`null` sin dato): `porImpuesto`, la suma de los meses con datos, y
  `mesesSinDatos` y `mesesParciales` (AAAA-MM).
- `meses`: cada mes del rango (AAAA-MM, por fecha de retención) con `estado`
  (`completo`, `parcial` o `sinDatos`) y su `porImpuesto`, `null` si es
  `sinDatos`. El mes es el de la retención, no el de la declaración del agente:
  un mes pasado puede crecer cuando un agente presenta tarde.
- Cada elemento de `porImpuesto`: `tipoImpuesto` (`imp`, `ss` o `adu`),
  `codigoImpuesto` e `impuesto`, su nombre (el código solo no alcanza: 217 es
  impositivo y aduanero), `tipoOperacion` (`retencion` o `percepcion`),
  `importe` y `cantidadComprobantes`.
- `principalesAgentes` agrega `agentes` a cada cliente: `cantidad`, cuántos hay en
  total, y `principales`, los de mayor importe (`nombre`, `cuitAgente`, `tipoOperacion`,
  `importe` y `cantidadComprobantes`). Un agente que retuvo y percibió cuenta una
  vez, se ordena por la suma y viene en dos renglones seguidos.
- Con `contraparte`, solo los clientes a los que les retuvo o percibió ese agente (y
  los que no tienen dato, del todo o de algún mes del rango), con todos los importes
  solo de él y sus `agentes`.

## Convenio Multilateral

Las retenciones y percepciones de ingresos brutos de Convenio Multilateral que le
practicaron al cliente (sus deducciones), por período. Son cuatro regímenes:

- Retenciones bancarias (SIRCREB y SIRCUPA): las de bancos y billeteras sobre
  una cuenta. No se informan por jurisdicción.
- Retenciones SIRTAC: las de las plataformas de pago y cobro.
- Percepciones SIRPEI: las de la Aduana en una importación.
- Retenciones y percepciones SIRCAR: las de los agentes de recaudación de las
  jurisdicciones.

Afippi lee las deducciones desde enero del año anterior a su primera
sincronización, y los períodos recientes se actualizan todos los días: un agente
que informa tarde agrega deducciones a un período ya cerrado. Un cliente que no
figura adherido a Convenio Multilateral no tiene deducciones.

`consultar_deducciones_convenio_multilateral` → `{ retencionesBancarias,
retencionesSirtac, percepcionesSirpei, deduccionesSircar }`, entre
`periodFrom` y `periodTo` (AAAAMM). Toda deducción trae su `periodo` (AAAAMM) y
las que tienen jurisdicción, su `jurisdiccion` (código 901 a 924) y
`jurisdiccionNombre`. Nombrar la jurisdicción, nunca el código.

- `retencionesBancarias`: `cuitAgente`, `denominacionAgente` (el banco o la
  billetera), `cbuCvu` e `importeRetenido`, uno por agente, cuenta y período.
- `retencionesSirtac`: `cuitAgente`, `denominacionAgente`, `fechaRetencion`,
  `ddjj` del agente, `codigoRegistro` (1 retención, 2 informativo, siempre en
  cero, 5 sobretasa) e `importeRetenido`. `jurisdiccion` 0, con
  `jurisdiccionNombre` `null`, es una operación que el agente informó sin
  jurisdicción.
- `percepcionesSirpei`: `idExterno` del despacho, `fechaDespacho` (`null`
  cuando el despacho figura sin fecha) e `importePercibido`, una por despacho
  y jurisdicción.
- `deduccionesSircar`: `tipo` (`retencion` o `percepcion`), `cuitAgente`,
  `denominacionAgente`, `ddjj` y `rectificativa` del agente, el comprobante
  (`nroComprobante`, `tipoComprobante`, `letraComprobante`), `regimen` y
  `regimenDescripcion`, `montoSujeto`, `alicuota` (porcentaje, como texto),
  `importe`, `fecha` y, en las retenciones, la constancia (`fechaConstancia`,
  `nroConstancia`). Dos filas iguales son dos deducciones.

Un importe negativo es una devolución o anulación del agente.

`resumir_deducciones_convenio_multilateral` → `{ data, noGuardados,
excluidosPorFiltro, noAdheridos, pagination }`, entre `periodoDesde` y
`periodoHasta` (AAAAMM, hasta el mes actual). Una entrada de `data` por cliente con
sus datos (`id`, `cuit`, `nombre`…), `syncedAt`, `errorSincronizacion`,
`bloqueosSincronizacion`, `datosDesde` y `datosHasta` (AAAA-MM-DD, lo
sincronizado), `totales` y `periodos`.

- `totales` (`null` sin dato): `importe`, `porJurisdiccion` (la suma de los
  períodos con datos) y `periodosSinDatos` y `periodosParciales` (AAAAMM). Se
  leen como `mesesSinDatos` y `mesesParciales` en los resúmenes por mes.
- `periodos`: cada período del rango con `estado` (`completo`, `parcial` o
  `sinDatos`), `importe` y `porJurisdiccion`, que vienen en `null` si es
  `sinDatos`.
- Cada elemento de `porJurisdiccion`: `jurisdiccion` (el nombre),
  `codigoJurisdiccion`, `importe` y `porRegimen`, con `regimen` (`bancaria`,
  `sirtac`, `sirpei` o `sircar`), `tipo` (`retencion` o `percepcion`),
  `importe` y `cantidad`. La jurisdicción `null` junta las retenciones
  bancarias y las SIRTAC sin jurisdicción: presentarla como "sin jurisdicción",
  no como una provincia.
- `principalesAgentes` agrega `agentes`, los agentes o bancos que más le retuvieron o
  percibieron a cada cliente: `cantidad` y `principales` (`nombre`, `cuitAgente`, `regimen`, `tipo`,
  `importe` y `cantidad`), con un renglón por régimen y tipo, los de un mismo agente
  seguidos. Con `contraparte`, solo los clientes a los que les retuvo o percibió ese
  agente o banco (y los que no tienen dato, del todo o de algún período del rango),
  con todos los importes solo de él. SIRPEI no informa agente: queda afuera de las dos.
- `noAdheridos` son los clientes elegidos que no figuran adheridos a Convenio
  Multilateral: no se resumen ni cuentan en el campo `total` de `pagination`. No son clientes
  sin datos: decir que no están en Convenio Multilateral.

## CCMA

`consultar_ccma` → `{ saldos, movimientos }`. Es la cuenta corriente de
monotributistas y autónomos; Afippi solo la sincroniza para personas físicas.

- `saldos`: `debitBalance` (saldo deudor), `creditBalance` (saldo acreedor) y la
  apertura de cada uno en obligación mensual y accesorios
  (`debitObligacionMensual`, `debitAccesorios`, `creditObligacionMensual`,
  `creditAccesorios`).
- `movimientos`: toda la cuenta, en el orden original (`orden`):
  `periodo`,
  `impuesto`, `concepto`, `subconcepto`, `descripcion`, `fechaMovimiento`,
  `debe`, `haber`, `saldo`.

`resumir_ccma` → `{ totales, data, noGuardados, invalidos, excluidosPorFiltro, pagination }`, una
entrada de `data` por cliente con sus datos (`id`, `cuit`, `nombre`…), `syncedAt`,
`errorSincronizacion`, `bloqueosSincronizacion` y `cuenta`, a la fecha de
`syncedAt` (`null` si nunca se sincronizó o si la última sincronización falló).
Solo entran personas físicas: una persona jurídica pedida en `clienteIds` vuelve en
`invalidos`, porque no tiene CCMA.

- `totales`: `saldoDeudor`, `saldoAcreedor`, `clientesConSaldoDeudor` y
  `clientesSinDatos` de todos los clientes elegidos, no solo de la página.
- `saldoDeudor` y `saldoAcreedor`, como los informa el servicio, con su apertura en
  `deudor` y `acreedor`: `obligacionMensual` y `accesorios`. Es la deuda de la
  cuenta: no reconstruirla sumando movimientos.
- `ultimoPago`: `fecha` en que pagó e `importe`, todo lo pagado ese día. No
  cuenta planes de pago ni moratorias.
- `ultimoPeriodoDevengado`: `periodo` (AAAA-MM) y `vencimiento` de la última
  obligación mensual. Casi siempre es el mes en curso y no venció: no
  presentarlo como deuda.
- Si el texto dice que Afippi no tiene los movimientos de un cliente, su
  `ultimoPago` y `ultimoPeriodoDevengado` vienen en `null` porque no se saben:
  decirlo así, no "sin pagos". Para esos datos, `consultar_ccma`.
- `data` viene ordenado por `saldoDeudor`, de mayor a menor, con los clientes sin
  dato al final. Con `saldoDeudorMinimo`, los que deben menos pasan a
  `excluidosPorFiltro` y los clientes sin dato vuelven siempre.
- Con `conSaldo` (`deudor`, `acreedor` o `cualquiera`) quedan solo los que tienen
  ese saldo mayor a 0, y los clientes sin dato: contarlos aparte, con
  `clientesSinDatos`. Un cliente puede tener saldo deudor y acreedor a la vez.
- El detalle por período o por impuesto no está en el resumen: es de
  `consultar_ccma`.

## Sistema de Cuentas Tributarias

`consultar_sct` → `{ deudas, vencimientos, faltasDePresentacion }`.

- `deudas`: `impuesto`, `concepto`, `subconcepto`, `periodo`, `antCuota`,
  `establecimiento`, `vencimiento`, `saldo`, `intResarcitorios`,
  `intPunitorios`. `saldo` es solo el capital: el total de una fila es `saldo`
  más `intResarcitorios` más `intPunitorios`.
- `vencimientos`: los próximos, con `impuesto`, `periodo`, `vencimiento` y
  `detalle`.
- `faltasDePresentacion`: declaraciones juradas vencidas que no se presentaron,
  con `impuesto`, `periodo` y `vencimiento`.

`resumir_sct` → `{ totales, data, noGuardados, excluidosPorFiltro, pagination }`, una
entrada de `data` por cliente con sus datos (`id`, `cuit`, `nombre`…), `syncedAt`,
`errorSincronizacion`, `bloqueosSincronizacion` y, a la fecha de `syncedAt`
(`null` si nunca se sincronizó o si la última sincronización falló):

- `totales`: los importes de `deuda` sumados y `clientesConDeudaVencida`,
  `clientesConFaltasDePresentacion`, `clientesAlDia` (sin una cosa ni la otra) y
  `clientesSinDatos`, de todos los clientes elegidos, no solo de la página.
- `deuda`: `deudaVencida` (capital vencido más intereses), `capitalVencido`,
  `interesesResarcitorios`, `interesesPunitorios`, `capitalNoVencido` (incluye
  las deudas sin vencimiento), `total` (deuda vencida más capital no vencido),
  `cantidad`, `vencimientoMasAntiguo` y `porImpuesto`: `impuesto`,
  `deudaVencida`, `capitalNoVencido` y `cantidad`, de mayor a menor deuda
  vencida.
- `faltasDePresentacion`: `cantidad` y `porImpuesto`, los `periodos` sin presentar de
  cada `impuesto`. No hace falta `consultar_sct` para saber cuáles son.
- `vencimientos`, solo con `vencenHasta`: todo lo que vence desde hoy hasta ese día,
  con los campos de `proximoVencimiento`. Es lo que se informaba a `syncedAt`: no
  dice si después se pagó o se presentó.
- `proximoVencimiento`: el primero desde el día de `syncedAt`, con `impuesto`,
  `concepto`, `periodo`, `vencimiento` y `detalle` (pago, presentación o
  ambos); `null` si no había ninguno. Si un `vencimiento` ya pasó respecto de
  hoy, decirlo: esa deuda puede estar vencida o pagada desde entonces.
- `data` viene ordenado por `deudaVencida`, de mayor a menor, con los clientes sin
  dato al final. Con `deudaVencidaMinima`, `soloConFaltasDePresentacion` o
  `vencenHasta`, los que no cumplen pasan a `excluidosPorFiltro` y los clientes sin
  dato vuelven siempre.

## Mis Facilidades

`consultar_mis_facilidades` → `{ planes, detalle, planesNoListados }`.

- `planes`: resumen de todos los planes: `numero`, `fechaPresentacion`, `tipo`,
  `cantidadCuotas`, `consolidado` (deuda consolidada), `estadoPresentacion`,
  `situacion` (Vigente, Cancelado, Caduco…).
- `detalle`: el plan completo de los pedidos en `planes` o, si no se pidió
  ninguno, de los que están en situación Vigente. Suma `tipoPlanCodigo`,
  `fechaConsolidacion`, `cbu`, `causalCaducidad`, `fechaCaducidad` y:
  - `cuotas`: `numero` (0 es el pago a cuenta), `capital`, `interesFinanciero`,
    `total`, `estadoCuota` y sus `vencimientos` (`fecha`, `interesResarcitorio`,
    `total`, `resultado` del débito, `motivoRechazo`).
  - `obligaciones`: lo que el plan regulariza: `impuesto`, `concepto`,
    `subconcepto`, `anio`, `mes`, `montoObligacion`, `totalPagosImputados`,
    `saldoACancelar`.
- `planesNoListados`: números pedidos que no figuran para ese cliente.

Una cuota puede tener más de un vencimiento: mirar el `resultado` de cada uno
para saber si se debitó.

`resumir_mis_facilidades` → `{ data, noGuardados, excluidosPorFiltro, pagination }`,
una entrada de `data` por cliente con sus datos (`id`, `cuit`, `nombre`…), `syncedAt`,
`errorSincronizacion`, `bloqueosSincronizacion` y `planes`, a la fecha de
`syncedAt` (`null` si nunca se sincronizó o si la última sincronización falló;
`[]` si no tiene planes vigentes ni caducos recientes):

- Cada Plan con `situacion` `Vigente`: `numero`, `tipo`, `cuotas` (`pagadas`
  sobre `total`, con el pago a cuenta o pago contado), `cuotasImpagas` (`cantidad`,
  `total`, sin el interés resarcitorio, y `detalle`: `numero`, `vencimiento` y
  `total` de cada una), `cuotasConDebitoRechazado`
  (`cantidad` de cuotas todavía sin estado con un débito rechazado, que se sigue
  reintentando, y `ultimoMotivo`) y `proximaCuota` (`numero`, `vencimiento` y
  `total`, que no incluye el interés resarcitorio de los reintentos).
- Cada Plan con `situacion` `Plan Caduco` cuya Fecha de Caducidad cae en los
  últimos 60 días: `numero`, `tipo`, `fechaCaducidad`, `causal` y
  `fechaLiquidacion`, sin cuotas. Los cancelados y los caducos anteriores no
  vienen.
- Los estados de las cuotas son los informados a `syncedAt`, pero
  `proximaCuota` y los caducos de los últimos 60 días se eligen con la fecha de
  hoy: una cuota que venció después de `syncedAt` ya no es la próxima, aunque
  todavía no se haya informado si se pagó.
- No trae saldo pendiente del plan ni consolidado, y ninguna herramienta da ese
  saldo: no calcularlo sumando cuotas ni presentar el consolidado o el
  `saldoACancelar` de una obligación como lo que se debe del plan.
- `data` viene ordenado: primero los clientes con Cuotas Impagas, después los que
  tienen un Plan caduco reciente, después los que tienen débitos rechazados,
  después los que están al día y al final los clientes sin dato. Con
  `soloConCuotasImpagas`, los que no tienen Cuotas Impagas pasan a
  `excluidosPorFiltro` y los clientes sin dato vuelven siempre. `soloConPlanes`
  hace lo mismo con los que no tienen un Plan vigente ni uno caduco reciente.

## Sistema Registral

`consultar_sistema_registral` → `monotributista`, `autonomo`, `impuestos` (cada
uno con `codigo`, `descripcion`, `estado`, `periodo` de alta) y `padron`
(`mesCierre` del ejercicio y `actividadPrincipal`). Si es monotributista suma
`monotributoCategory` (la letra) y `monotributoType`.

Afippi lo sincroniza una vez por semana.

## Domicilio Fiscal Electrónico

`consultar_dfe` → `{ comunicaciones }`. Cada una: `id`, `title` (asunto),
`organism`, `type`, `communicationType` (1 es un mensaje; cualquier otro, una
notificación), `receivedDate`, `notificationDate`, `arcaStatus` (2 es leída en el
organismo),
`hasAttachment`, `mailboxExpirationDate`, `priority`, `seen` y
`contentAvailable`, que dice si se puede abrir con `consultar_dfe_contenido`.

- `seen` dice si el usuario ya la leyó en Afippi (o ya estaba leída cuando
  llegó). `arcaStatus` no sirve para eso: Afippi la marca leída en el organismo al
  descargar su contenido.

- Trae todas las que Afippi vio alguna vez.
- `publishedAt` viene en `null`.

`resumir_dfe` → `{ data, noGuardados, excluidosPorFiltro, pagination }`, una
entrada de `data` por cliente con sus datos (`id`, `cuit`, `nombre`…), `syncedAt`,
`errorSincronizacion`, `bloqueosSincronizacion`, `datosDesde`, `datosHasta` y
`comunicaciones` (`null` si nunca se sincronizó o si la última sincronización
falló):

- `notificacionesSinVer` y `mensajesSinVer`: las de `seen` falso en
  `consultar_dfe`. Las ya leídas en el organismo cuando Afippi empezó a sincronizar
  entran como vistas aunque nadie de la cuenta las haya abierto. No es el estado
  original de la comunicación: no decir "sin leer" a secas, sino "sin ver en Afippi".
- `notificacionSinVerMasAntigua`: fecha de recepción de la Notificación sin ver
  más vieja; `ultimaRecibida`: la de la comunicación más reciente, vista o no.
- Las comunicaciones son las recibidas hasta `syncedAt`; lo visto es el estado
  de hoy en Afippi. `datosDesde` es el día desde el que Afippi sincroniza el
  DFE: antes puede faltar alguna, pero las sin ver anteriores se cuentan igual.
  El Domicilio Fiscal Electrónico lista solo unos dos meses, así que si las sincronizaciones se cortaron
  más que eso (por ejemplo, por bloqueos), puede faltar alguna de ese hueco.
  Con `datosDesde: null` y `syncedAt` presente, Afippi no sabe desde cuándo
  sincroniza.
- `data` viene ordenado por Notificaciones sin ver, después por Mensajes sin
  ver y después por la Notificación sin ver más antigua, con los clientes sin dato
  al final. Con `soloConNotificacionesSinVer`, los que no tienen Notificaciones
  sin ver pasan a `excluidosPorFiltro` y los clientes sin dato vuelven siempre.
- Para ver las comunicaciones de varios clientes, `listar_comunicaciones_dfe`; las de
  uno, `consultar_dfe`. Ninguna marca nada como visto: solo
  `consultar_dfe_contenido` lo hace.

`listar_comunicaciones_dfe` → `{ comunicaciones, clientes, syncedAt,
clientesSinDatos, noGuardados, pagination }`: las comunicaciones de todos los clientes elegidos, de
la más nueva a la más vieja.

- Cada una trae su `cliente` (`id`, `cuit` y `nombre`), `id`, `asunto`, `organismo`, `tipo`
  (`notificacion` o `mensaje`), `recibida`, `notificada`, `vista` (lo mismo que
  `seen`) y `contenidoDisponible`. Para abrirla, `consultar_dfe_contenido` con ese
  `id` y el `id` del cliente en `clienteId`.
- `desde` y `hasta` filtran por la fecha de recepción. `asunto` busca palabras en el
  asunto, no en el contenido.
- `clientes` cuenta los clientes con comunicaciones que cumplen el filtro, y
  `pagination` cuenta comunicaciones, no clientes.
- `syncedAt` es la actualización más antigua entre los clientes elegidos: de todos se
  sabe lo recibido hasta esa fecha.
- `clientesSinDatos` son los clientes cuyo DFE no se sabe, con su
  `errorSincronizacion`: no figuran en `comunicaciones`, y no es que no tengan.

`consultar_dfe_contenido` con el `id` → `{ comunicacion, contenido }`, donde
`contenido` trae `body` (el texto; `null` si la comunicación es solo un
adjunto), `notificationDate` y `attachments` (`filename` y `md5` de cada
adjunto, sin el archivo).

## Liquidaciones de granos

`consultar_liquidaciones_granos` → `{ primariasEmitidas, primariasRecibidas,
secundariasEmitidas, secundariasRecibidas }`. Solo para clientes inscriptos en el
SISA. Cada liquidación trae `coe`, `fecha`, `tipoOperacion`, `estado`, el CUIT y
la denominación de la contraparte (`cuitVendedor` y `denominacionVendedor`, o
`cuitEmisor` y `denominacionEmisor`), si un ajuste posterior la anuló,
`contraDocumentoCoe` con el COE de ese ajuste, y `pdfUrl` (ver
[PDF de una liquidación](#pdf-de-una-liquidación)). `pdfUrl` es `null` cuando
es una LPG en proceso de anulación, que figura sin PDF.

## Liquidaciones de hacienda

`consultar_liquidaciones_hacienda` → `{ emitidas, recibidas }`. El rango filtra
por fecha del comprobante. Cada una: `tipoLiquidacion`, `tipoComprobante`,
`numeroComprobante`, `fechaComprobante`, `fechaEmision` y la contraparte
(`cuitReceptor` y `denominacionReceptor` en emitidas, `cuitEmisor` y
`denominacionEmisor` en recibidas) y `pdfUrl` (ver
[PDF de una liquidación](#pdf-de-una-liquidación)).

## PDF de una liquidación

`pdfUrl` es un link a la App de Afippi para que el usuario vea el PDF en su
navegador, donde ya inició sesión. Dáselo tal cual para que lo abra él: no lo
abras ni lo descargues, porque pide la sesión del usuario y a vos no te
devuelve el PDF.
