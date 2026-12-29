# Tareas frecuentes

Cada tarea dice qué consultar y cómo presentarlo.

## Estado de deuda de un cliente

1. `consultar_sct`, agrupado por impuesto y período: la deuda vencida (filas
   de `deudas` con `vencimiento` anterior al día de `syncedAt`, con sus
   intereses) y, aparte, el capital por vencer. `saldo` es solo capital: el
   total de una fila es `saldo` + `intResarcitorios` + `intPunitorios`, y los
   intereses cuentan solo en las vencidas. Listar aparte las
   `faltasDePresentacion`.
2. Si es monotributista o autónomo, `consultar_ccma`: informar el saldo deudor
   con su apertura en obligación mensual y accesorios. Si hay saldo acreedor,
   mencionarlo.
3. `consultar_mis_facilidades`: para cada plan vigente, cuotas pagas, cuotas
   impagas y la próxima fecha de vencimiento. Un plan con cuotas rechazadas está
   en riesgo de caducar: decirlo.

Para varios clientes, `resumir_mis_facilidades` dice qué planes tienen Cuotas
Impagas, débitos rechazados o caducaron hace poco; con `soloConCuotasImpagas:
true` si el usuario pide solo los atrasados.

Presentar un total por servicio, no un único total sumado: una deuda del SCT
puede estar incluida en un plan de Mis Facilidades. Indicar la fecha de cada
dato.

## Posición de IVA de un mes

1. `consultar_ddjj_iva` con el período. Si hay declaración presentada, la
   posición es la de la `secuencia` más alta: débito, crédito, saldo técnico,
   retenciones y percepciones, saldo a pagar o a favor.
2. Si todavía no se presentó, `consultar_libro_iva` del mismo período: débito
   fiscal de ventas menos crédito fiscal computable de compras, con los totales
   de la presentación.
3. Si tampoco hay Libro IVA presentado, `consultar_mis_comprobantes` del mes:
   IVA de emitidos menos IVA de recibidos, restando las notas de crédito. Es una
   estimación: decirlo, porque no todo crédito fiscal es computable.
4. `consultar_mis_retenciones` del mes para las retenciones y percepciones de
   IVA sufridas, que bajan el saldo a pagar.

El saldo técnico a favor del período anterior sale de la declaración jurada del
mes previo.

## Control de notificaciones

1. `consultar_dfe` y mostrar todas, o las recibidas desde la fecha que diga el
   usuario, diciendo de cada una si ya se leyó (`seen`). Si pide solo las sin
   leer, quedarse con las de `seen` falso.
2. Ordenarlas por fecha de recepción, las notificaciones antes que los
   mensajes: una notificación corre plazos desde que se da por notificada.
3. Para leer una, `consultar_dfe_contenido` con su `id`, solo si
   `contentAvailable` es verdadero. Abrirla la marca como leída en Afippi.

Para varios clientes, `resumir_dfe` dice cuántas Notificaciones y Mensajes
sin ver tiene cada uno; con `soloConNotificacionesSinVer: true` si el usuario
pide solo los que tienen Notificaciones pendientes. Después, `consultar_dfe`
con los CUITs que el usuario quiera ver en detalle. Informar cuántos se
revisaron y cuáles no se pudieron leer.

## Control de facturación de un monotributista

Si está guardado, `analizar_monotributo` con su `cuit` responde todo esto junto:
lo facturado, el margen de su categoría, la categoría proyectada y la deuda en
la CCMA. Si no está guardado:

1. `consultar_sistema_registral`: categoría vigente (`monotributoCategory`).
2. `consultar_mis_comprobantes` de los últimos 12 meses, en llamadas de hasta 3
   meses: sumar `impTotalPesos` de emitidos mes a mes, restando las notas de
   crédito.
3. Comparar el acumulado de 12 meses con el tope de ingresos brutos de la
   categoría. Los topes cambian con cada actualización de la escala: si no se conoce
   el vigente, pedírselo al usuario o buscarlo, y no usar uno de memoria.
4. `consultar_ccma` para ver si adeuda cuotas.

Informar el acumulado, la categoría actual, cuánto falta para el tope y, si lo
supera, que corresponde recategorización o que hay riesgo de exclusión.

## Conciliación de cobros y pagos de un cliente

1. Para cada movimiento del extracto, identificar la contraparte y buscar su
   CUIT (en el extracto, en la descripción o preguntándole al usuario).
2. `consultar_mis_comprobantes` con `cuitContraparte`: los recibidos para un
   pago a un proveedor y los emitidos para un cobro de un cliente. Con
   `cuitContraparte` el rango llega a 12 meses: buscar desde unos meses antes
   del movimiento, porque se suele cobrar o pagar una factura de un mes
   anterior.
3. Comparar el importe del movimiento con `impTotalPesos`, no con `impTotal`,
   que está en la moneda del comprobante. Si la factura está en otra moneda, el
   tipo de cambio del día del cobro o pago puede no coincidir con `tipoCambio`:
   decir la diferencia.
4. Si el cobro llega con menos que el total, `consultar_mis_retenciones` con
   `cuitContraparte` igual al CUIT del cliente: las retenciones que practicó
   explican la diferencia.

Presentar cada movimiento con el comprobante que lo concilia o como pendiente,
y no repetir una consulta que ya se hizo con los mismos parámetros.

## IVA a pagar de una cartera de clientes

"¿Cuánto IVA pagan mis clientes este mes?": `resumir_iva`, sin `periodo` (toma
el mes anterior, que es el que vence este mes), con los `cuits` o filtros del
pedido y `saldoAPagarMinimo` si pidió solo los que pagan más de un importe.
El mínimo es inclusivo: si pidió "más de" un importe, sacar de la respuesta y
del total a los que pagan exactamente ese importe.

1. Seguir con `offset` mientras el campo `total` de `pagination` supere lo recibido.
   `totales` ya suma todas las páginas.
2. Informar el `saldoAPagar` de `totales`, aclarando si `presentadasSinSaldoAPagar`
   deja afuera alguna, y, por cliente, el `saldoAPagar` con su
   débito y crédito fiscal y la `fechaPresentacion`; si la `secuencia` es mayor
   que 0, que es una rectificativa.
3. Listar aparte los `sinPresentar` con la fecha de `syncedAt`, los
   `sinDatos` con su motivo, y no presentar a los `noCorresponde` como
   deudores: no liquidan IVA.
4. Para cruzar la DDJJ de un cliente con sus comprobantes, `consultar_libro_iva`
   de ese CUIT y período.

## Deducciones de ingresos brutos de Convenio Multilateral

"¿Cuánto le retuvieron de ingresos brutos a este cliente en octubre?" o "¿qué
deducciones tienen mis clientes de Convenio Multilateral este mes?":
`consultar_deducciones_convenio_multilateral` para un cliente, con el detalle
de cada deducción, o `resumir_deducciones_convenio_multilateral` para varios,
con los períodos del pedido.

1. Presentar el total de cada período por jurisdicción, separando retenciones
   de percepciones y nombrando el régimen. La jurisdicción `null` agrupa las
   retenciones bancarias y las SIRTAC informadas sin jurisdicción: mostrarla
   aparte, con el desglose de `porRegimen`.
2. Aclarar que un agente puede informar tarde: el período en curso
   (`parcial`) y el anterior pueden crecer.
3. Listar aparte los `noAdheridos` (no están en Convenio Multilateral) y los
   clientes sin dato, con su motivo.

## Facturación, retenciones o deuda de una cartera de clientes

Con el `resumir_*` del servicio: `resumir_mis_comprobantes`,
`resumir_mis_retenciones`, `resumir_sct` o `resumir_ccma`.

1. Llamarlo con los `cuits` que nombró el usuario o los filtros que lo describen
   (una etiqueta, los monotributistas), y lo que acote el pedido: el rango de
   meses, `impuestos` si pidió solo algunos, `deudaVencidaMinima` (o
   `saldoDeudorMinimo` en la CCMA) si pidió solo los que deben más de un
   importe. `incluirMeses: true` solo si pidió la evolución mes a mes, con un
   `limit` más chico.
2. Seguir con `offset` mientras el campo `total` de `pagination` supere lo recibido.
3. Presentar por cliente, con la fecha de `syncedAt`:
   - Facturación: lo emitido y lo recibido (`neto`, `iva`, `bruto`) y el
     `ivaSaldoTecnico`, aclarando que es una estimación desde comprobantes y no
     el saldo de la DDJJ.
   - Retenciones: un total por impuesto, separando retenciones de percepciones.
   - Deuda: la deuda vencida con su apertura por impuesto (`porImpuesto`), y el
     capital por vencer, las faltas de presentación y el próximo vencimiento si
     suman.
4. Listar aparte los clientes sin dato, los que tienen el rango incompleto
   (`mesesSinDatos` o `mesesParciales`, con datos hasta `datosHasta`) o
   `bloqueosSincronizacion`, con qué hacer en cada caso, los `noGuardados` y los
   `excluidosPorFiltro`. Para el detalle de uno, el `consultar_*` del servicio.
