# Afippi

Consultá desde una conversación con tu asistente la información que Afippi
tiene de los clientes de tu estudio contable.

## Instalación

Buscá Afippi en el directorio de plugins y conectores de Claude o en el de apps
de ChatGPT.

## Cómo se usa

Conectá Afippi con tu cuenta y preguntá por un cliente o por un CUIT:

- «¿Qué deuda tiene García?»
- «Mostrame las notificaciones del DFE que no leí.»
- «Armá la posición de IVA de octubre de este CUIT.»

El conector responde con lo que Afippi sincroniza todos los días para los CUITs
guardados en tu cuenta. Las consultas no ejecutan sincronizaciones.

Necesitás una cuenta de Afippi con la suscripción activa o en período de prueba.

## Qué puede hacer además de consultar

Tres herramientas cambian datos o envían información.

- `consultar_dfe_contenido` marca la comunicación como leída en Afippi al
  abrirla. Consultar la lista de comunicaciones no las marca como leídas.
- `eliminar_cuit` borra un cliente de tu cuenta de Afippi con todo lo que
  Afippi guarda de él. No se puede deshacer. El asistente la usa solo si se lo
  pedís, y antes te pide que confirmes.
- `submit_feedback` le envía al equipo de Afippi un comentario corto cuando una
  herramienta falla o falta, sin datos de tus clientes.

El conector no envía mensajes ni mails. Si lo pedís, el asistente puede
preparar un mensaje de WhatsApp o usar tu conector de correo para avisarles
a tus clientes. Afippi no presenta declaraciones, no paga ni cambia accesos.

## Qué datos envía

- Las consultas viajan a `mcp.afippi.com` con tu autorización de Afippi (OAuth).
- Afippi registra los pedidos y las respuestas con su proveedor de analítica
  (PostHog). No recibe la conversación completa ni le entrega tus credenciales
  fiscales al asistente.
- [Política de privacidad](https://afippi.com/privacidad) y
  [términos](https://afippi.com/terminos).

## Contenido

- `skills/afippi/`: cómo consultar, qué trae cada servicio y guías para tareas
  contables frecuentes.
- El manifiesto, el ícono y la dirección del conector.
