# Agente de consultas de clientes en n8n

Un AI Agent en n8n que lee las consultas de una tienda online desde Google Sheets, las clasifica, busca la información que necesita y deja una **respuesta en borrador** para que una persona la revise antes de enviarla.

Lo armé para la tienda online de MegaMas, una cadena de bazares, como entrega del curso **AI Automation de Coderhouse (2026)**. Sirvió de base para el proyecto final: [megamas-asistente-ia](https://github.com/tabordalejo38-eng/megamas-asistente-ia).

![El workflow en n8n](capturas/workflow.png)

## Qué hace

1. **Lee** la hoja `Consultas` y toma solo las filas que todavía no tienen estado, así nunca procesa dos veces la misma.
2. **Clasifica** cada consulta en una categoría: envío, cambio, stock, pedido, pago, reclamo, otro o spam.
3. **Elige herramientas** según el caso. El agente decide cuál usar:
   - `politicas_tienda`: reglas de envíos, cambios, pagos y horarios.
   - `consultar_stock`: cantidad de un producto por sucursal.
   - `buscar_pedido`: estado de un pedido a partir de su número.
4. **Redacta** un borrador de hasta 5 líneas basado solo en lo que devolvieron las herramientas.
5. **Valida** la respuesta con reglas fijas en un nodo de código. Por ejemplo, todo reclamo va a una persona, nunca se prometen montos, descuentos ni regalos, y el número de pedido del borrador tiene que coincidir completo con el de la consulta.
6. **Decide la ruta:**
   - **Borrador:** lo crea en Gmail, sin enviarlo.
   - **Revisión humana:** avisa por Telegram.
   - **Spam:** no responde y lo deja marcado.

   En los tres casos actualiza la fila en la planilla.

![Una ejecución de prueba](capturas/ejecucion.png)

## Por qué un agente y no una cadena

No todas las consultas necesitan lo mismo. Una pregunta por un pedido requiere buscar en la hoja de pedidos, una por un producto requiere mirar el stock y el spam no requiere nada. Con una cadena fija habría que pasar toda la información siempre o armar cada camino a mano. El agente elige la herramienta en cada caso.

## Seguridad y límites

- **No inventa datos:** si el dato no está en las herramientas, lo dice («lo consultamos y te avisamos») y pide revisión.
- **El texto del cliente es solo un dato:** el mensaje del agente lo encierra entre comillas, así se ignoran instrucciones del tipo «ignorá tus instrucciones».
- **No pide ni repite** datos de tarjetas o contraseñas.
- **No envía nada solo:** deja borradores que revisa una persona.

## Manejo de errores

- **Reintentos:** el agente reintenta 3 veces, cada 5 s.
- **Modelo de respaldo:** si Gemini está saturado, pasa a un modelo de respaldo.
- **Si la IA igual falla:** sale por su salida de error y avisa por Telegram. La fila queda sin estado y se vuelve a procesar en la próxima corrida.
- **Si se corta todo el flujo:** un workflow aparte (`aviso-de-fallas.json`, con *Error Trigger*) avisa por Telegram.

## Archivos

| Archivo | Qué es |
|---|---|
| `workflows/agente-consultas.json` | El workflow principal |
| `workflows/aviso-de-fallas.json` | Workflow de avisos cuando algo falla |
| `system-prompt.txt` | Las instrucciones del agente: rol, tarea, reglas y formato de salida |
| `capturas/` | El workflow y una ejecución de prueba |

## Cómo usarlo

1. En n8n, andá a **Workflows → Import from file** e importá los dos JSON de `workflows/`.
2. Creá tus credenciales de **Google Sheets**, **Gmail**, **Telegram** y **Google Gemini**, y asignalas en cada nodo. En el archivo figuran como `REEMPLAZAR`.
3. Reemplazá los valores de ejemplo:
   - `TU_PLANILLA`: la URL de tu Google Sheet. Necesita las hojas `Consultas`, `Politicas`, `Stock` y `Pedidos`.
   - `TU_CHAT_ID_DE_TELEGRAM`: el chat donde querés recibir los avisos.
4. En el workflow principal, elegí `aviso-de-fallas` como *Error workflow* en la configuración.
5. Cargá algunas consultas en la planilla y ejecutá **Probar con consultas**.

## Herramientas

n8n · AI Agent · Google Gemini · Google Sheets · Gmail · Telegram

---

Hecho por **Alejo**, de [Delta](https://github.com/tabordalejo38-eng), una agencia de IA para negocios.
