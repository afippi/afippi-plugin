# Afippi

Consultá ARCA (ex AFIP) desde una conversación con tu asistente. Afippi lee los
servicios de ARCA de los contribuyentes que administra un estudio contable:
Mis Comprobantes, Libro IVA Digital, declaraciones juradas de IVA, Mis
Retenciones, CCMA, Sistema de Cuentas Tributarias, Mis Facilidades, Sistema
Registral, Domicilio Fiscal Electrónico y liquidaciones de granos y de hacienda.

## Instalación

En Claude Code:

```
/plugin install afippi --marketplace afippi/afippi-plugin
```

En Claude y ChatGPT, buscá Afippi en el directorio de conectores o apps.

## Cómo se usa

Conectá Afippi con tu cuenta y preguntá por un cliente o por un CUIT:

- «¿Qué deuda tiene García en ARCA?»
- «Mostrame las notificaciones del DFE que no leí.»
- «Armá la posición de IVA de octubre de este CUIT.»

Los CUITs guardados en tu cuenta de Afippi se responden al instante, con lo que
Afippi sincroniza todos los días. Un CUIT que todavía no guardaste se puede leer
de ARCA en el momento con su clave fiscal, y guardarlo si querés.
Para guardar muchos clientes de una vez, el asistente te pasa un link donde
subís el Excel de Afippi con sus claves fiscales.

La clave fiscal nunca se escribe en la conversación: el asistente te pasa un
link de Afippi donde la cargás, con los datos de tu cliente ya completados y su
situación fiscal según el padrón de ARCA.

Necesitás una cuenta de Afippi con la suscripción activa o en período de prueba.

## Qué datos envía

- Las consultas viajan a `mcp.afippi.com` con tu autorización de Afippi (OAuth).
- La clave fiscal nunca se escribe en la conversación: cuando una consulta la
  necesita, el conector responde un link a Afippi donde la cargás. Si no
  guardás el CUIT, la clave sirve una hora y después se borra.
- La clave fiscal solo se guarda, cifrada, si pedís guardar el CUIT en tu
  cuenta.
- `submit_feedback` le manda al equipo de Afippi un comentario corto cuando una
  herramienta falla o falta, sin datos de tus clientes.
- Afippi no presenta ni paga nada en ARCA. Para leer un servicio que no está
  adherido, lo adhiere, como en su sincronización diaria; una clave vencida no
  la renueva.
- [Política de privacidad](https://afippi.com/privacidad) y
  [términos](https://afippi.com/terminos).

## Contenido

- `skills/afippi/`: cómo elegir entre los datos guardados y la lectura en el
  momento, qué trae cada servicio y guías para tareas contables frecuentes.
- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` y `.mcp.json`:
  manifiesto, marketplace y conector para Claude.
- `plugin.json` y `mcp.json`: manifiesto, conector y datos de revisión para
  ChatGPT.
- `assets/`: el logo.
