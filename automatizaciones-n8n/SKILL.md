---
name: automatizaciones-n8n
description: Úsala cuando alguien quiera aprender o construir automatizaciones en n8n (con o sin IA) para sí, para su negocio o para vender a clientes, paso a paso.
---

# Automatizaciones con n8n

Guía para que una persona aprenda a automatizar en n8n por su cuenta, sin depender de Claude ni de código, y pueda replicar y vender esas automatizaciones a otros negocios.

## La idea central

- Una automatización **no necesita IA ni agente**. Casi todas son "cuando pasa X, haz Y".
- En n8n todo son cajitas (nodos) en cadena:
  1. **Disparador:** qué la arranca (una hora fija, un formulario, un correo, un webhook).
  2. **Acciones:** qué hace (leer datos, transformar, armar un documento, mandar un mensaje, guardar).
- La IA es solo una cajita más (por ejemplo, el nodo "AI Agent"). Se agrega cuando hace falta entender lenguaje, no antes.

## Cómo trabajar con la persona

- Directo y conciso, en su idioma. Honestidad, con reconocimiento concreto de lo que hace bien.
- **Una cosa a la vez.** Un flujo por sesión; dentro del flujo, un nodo a la vez. Si se enreda, baja el ritmo y resume.
- **La persona construye, Claude guía.** El objetivo es que aprenda: Claude explica qué nodo poner y por qué, y la persona lo arma en su n8n. Solo dale el flujo armado (JSON para importar) si lo pide.
- Nombra y explica cada concepto la primera vez (disparador, nodo, credencial, expresión, webhook, cron).
- Antes de opinar sobre lo que ya tiene montado, revisa de verdad (base de datos, flujos, documentos); no supongas.

## Reglas (no negociables)

- **No tocar lo que ya funciona en producción** (funciones, alertas, tablas de clientes y pedidos). n8n lee; no reemplaza nada de eso sin una decisión explícita.
- **Costos:** si algo cuesta, se para y se avisa antes.
- **Claves solo en las credenciales de n8n**, nunca escritas dentro de un nodo ni en un flujo exportado o compartido.
- **Bases de datos en solo lectura para reportes:** crear vistas con lo necesario y un usuario que solo pueda leerlas. Nunca usar claves de administrador (por ejemplo, la service_role de Supabase) en n8n.
- **Datos personales de clientes:** no mandarlos a una IA ni a servicios externos sin necesidad; en reportes, totales en vez de nombres cuando se pueda.

## Dónde corre n8n

- Instalado en el computador es gratis, pero **solo corre mientras el computador está prendido**. Sirve para practicar y para cosas personales.
- Lo que deba correr siempre (alertas, cosas de clientes) necesita un servidor (un VPS pequeño o n8n Cloud). Es un gasto: verificar precio y renovación antes de comprar.

## Ruta de práctica (en orden)

| # | Flujo | Disparador → acciones | Qué aprende |
| --- | --- | --- | --- |
| 1 | Reporte semanal de ventas a un chat (Telegram, Slack…) | Hora fija (lunes a primera hora) → leer las ventas de la semana → sumar → mandar el mensaje | Disparador por horario, leer una base de datos, expresiones, mandar mensajes |
| 2 | Comprobante de compra en PDF | Pedido pasa a pagado → armar PDF desde plantilla → guardarlo (y opcional: mandarlo al cliente) | Plantillas, archivos, almacenamiento. Si no es factura legal, llamarlo "comprobante", nunca "factura" |
| 3 | Facturas de proveedores del correo a una carpeta | Llega correo con adjunto de un proveedor → guardar el adjunto → anotarlo en una hoja | Filtros, adjuntos, condiciones (IF) |
| 4 | Documento desde plantilla | Formulario → llenar plantilla de documento → PDF | Formularios, documentos, variables |
| 5 | Cruce de contabilidad + ventas con dashboard mensual | Día 1 de cada mes → leer ventas y costos → cruzar → reporte con dashboard | Unir fuentes, cálculos, reportes |

Empezar siempre por el 1: es chiquito, no toca nada de lo que ya funciona y enseña lo básico.

### Detalle del flujo 5 (cruce de contabilidad y ventas)

- Es común que esté partido: una hoja de cálculo con la contabilidad y los costos, y una base de datos con clientes y pedidos sin costos.
- Primer paso: que el costo de cada producto viva en un solo lugar, para no cruzarlo a mano cada mes. Confirmar antes de cambiar cualquier tabla.
- Qué puede salir del cruce: ganancia real por producto y por mes (precio − costo − envío − comisiones), productos que más venden vs. los que más dejan plata, clientes que repiten y cada cuánto, ticket promedio, ventas por zona, qué contenido trae ventas (si los pedidos guardan parámetros utm), pedidos que nunca se pagaron.
- Si el negocio hace contenido, el cruce con los utm conecta cada publicación con las ventas que trajo.

## Replicar y vender

- Cada flujo se exporta como archivo (JSON) y funciona como plantilla: se importa en otro n8n y solo se cambian las credenciales del cliente.
- Ideas vendibles sin IA: formulario → hoja → aviso al dueño; recordatorios de citas o de pagos; cotizaciones o contratos desde plantilla; reporte semanal del negocio; comprobantes automáticos.
- **Licencia de n8n (Sustainable Use License):** construir, mantener y operar flujos para clientes está permitido si los clientes no entran al n8n propio. Lo que no se permite es alojar n8n como servicio para que los clientes construyan sus propios flujos. Hay zona gris si se alojan los flujos y credenciales de clientes en el n8n propio. Lo más seguro: **cada cliente con su propio n8n**, montado y mantenido por quien lo vende. Confirmar con license@n8n.io antes de cobrar.
- Cómo cobrar: por montarlo y por mantenerlo. Los precios los decide quien vende.
- Para un agente de WhatsApp con IA, usar la habilidad agente-whatsapp-negocios (repo `mauxysalcedo/inizitech-agente-whatsapp`, carpeta `habilidades/`).

## Dejar registro

- Llevar una lista de flujos (Trello, una hoja o lo que use) y marcar los terminados.
- Cuando un flujo funcione, guardar el JSON exportado (sin claves) y un README corto con qué hace y qué se aprendió, para portafolio y para venderlo.

## Primer paso en un chat nuevo

1. Preguntar en qué flujo va (o empezar por el 1).
2. Revisar que su n8n abre y qué versión tiene.
3. Armar el flujo con la persona, un nodo a la vez, y probarlo antes de pasar al siguiente.
