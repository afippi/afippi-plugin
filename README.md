# Afippi

Consultá desde una conversación con tu asistente la información que Afippi
tiene de los clientes de tu estudio contable.

## Instalación

En Claude Code:

```
/plugin install afippi --marketplace afippi/afippi-plugin
```

En Claude y ChatGPT, buscá Afippi en el directorio de conectores o apps.

## Cómo se usa

Conectá Afippi con tu cuenta y preguntá por un cliente o por un CUIT:

- «¿Qué deuda tiene García?»
- «Mostrame las notificaciones del DFE que no leí.»
- «Armá la posición de IVA de octubre de este CUIT.»

El conector responde con lo que Afippi sincroniza todos los días para los CUITs
guardados en tu cuenta. Los clientes se agregan en Afippi, no desde la
conversación.

Necesitás una cuenta de Afippi con la suscripción activa o en período de prueba.

## Qué datos envía

- Las consultas viajan a `mcp.afippi.com` con tu autorización de Afippi (OAuth).
- El conector no pide ni recibe claves fiscales.
- `submit_feedback` le manda al equipo de Afippi un comentario corto cuando una
  herramienta falla o falta, sin datos de tus clientes.
- El conector no presenta ni paga nada.
- [Política de privacidad](https://afippi.com/privacidad) y
  [términos](https://afippi.com/terminos).

## Contenido

- `skills/afippi/`: cómo consultar, qué trae cada servicio y guías para tareas
  contables frecuentes.
- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` y `.mcp.json`:
  manifiesto, marketplace y conector para Claude.
- `plugin.json` y `mcp.json`: manifiesto, conector y datos de revisión para
  ChatGPT.
- `assets/`: el logo.
