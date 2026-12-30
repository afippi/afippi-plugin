# La Agenda

La Agenda de Afippi tiene las Tareas del estudio: las que Afippi crea a partir
de los Vencimientos del calendario fiscal (`origen: "vencimiento"`) y las que carga el estudio
(`origen: "propia"`). Cada una tiene una fecha de vencimiento, un estado, a lo
sumo un colaborador, etiquetas y los clientes a los que aplica. La fecha la fija el
estudio: puede no coincidir con el calendario fiscal, así que no corregirla con
el calendario.

## Estados

- El estado de una Tarea (`pendiente`, `en_curso`, `completada`) lo pone el
  estudio.
- `vencida` no es un estado: es una Tarea cuya fecha ya pasó y no está
  completada. Puede estar `pendiente` o `en_curso`.
- Cada cliente tiene su propio estado dentro de la Tarea (`pendiente`, `en_curso`,
  `hecho`), independiente del de la Tarea: una Tarea completada puede tener
  clientes pendientes, y una con todos sus clientes hechos puede seguir pendiente.
  Informar los dos, sin deducir uno del otro.
- `diasParaVencer` cuenta días de calendario en hora argentina: 0 vence hoy, 1
  mañana, negativo ya venció.

## `listar_tareas`

"¿Qué vence esta semana?", "¿qué tengo atrasado?", "¿qué Tareas tiene Agus?".

La Agenda tiene lo que el estudio decidió seguir. Si preguntan qué les vence a los
clientes, `resumir_sct` con `vencenHasta` dice los vencimientos de cada uno:
responder con los dos, diciendo de dónde sale cada dato.

- Sin parámetros devuelve las vencidas y las pendientes con vencimiento entre
  30 días antes y 30 días después de hoy. Para otro período, `desde` y `hasta`
  (AAAA-MM-DD); para ver las completadas, incluir `completada` en `situacion`.
  Sin `desde` entran también todas las vencidas anteriores, por viejas que
  sean; con un solo extremo, el otro queda a 60 días de él.
- `clienteIds` deja las Tareas en las que está alguno de esos clientes, con lo que el
  estudio marcó para cada uno en `clientes`. `incluirClientes: true` trae en
  `clientes` todos los de cada Tarea, con su estado: para saber a quiénes les falta,
  una sola llamada, sin abrir cada Tarea con `ver_tarea`. `colaborador` y `etiqueta`
  van por nombre. Si el nombre no existe, la respuesta lista los que
  hay.
- `situaciones` cuenta vencidas, pendientes y completadas de toda la selección, no
  solo de la página. Seguir con `offset` mientras el campo `total` de `pagination` supere lo
  recibido.
- `cuits` cuenta los clientes de cada Tarea por estado. Para verlos en varias Tareas,
  `incluirClientes: true`; en una, `ver_tarea`.

Presentar primero las vencidas, con cuántos días llevan vencidas, y después las
próximas por fecha, con su colaborador y cuántos clientes faltan.

## `ver_tarea`

Con el `id` de `listar_tareas`: la Tarea con su descripción, cada cliente con su
nombre y su estado, y aparte los marcados «No corresponde» (el estudio decidió
que ese cliente no debe esa obligación; Afippi no lo vuelve a agregar). No
presentar los «No corresponde» como pendientes. En una Tarea propia viene
vacío: un cliente quitado de ella ya no forma parte.

Para saber qué presentó un cliente, usar el `consultar_*` del servicio: la Agenda
dice lo que marcó el estudio, no lo que se presentó.
