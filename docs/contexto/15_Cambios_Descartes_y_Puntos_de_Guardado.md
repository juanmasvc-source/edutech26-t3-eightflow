# 15 · Cambios, descartes y puntos de guardado

> **Actualizado el sábado 28, 02:45.** Registra qué se cambió o se quitó durante el hackathon y por qué, y la regla para no perder una versión que funciona.

## 1. Qué se cambió o descartó
| Antes | Ahora | Motivo |
| --- | --- | --- |
| WF1 (Telegram Trigger, Get a file, Analyze image con Gemini, Code, respuesta "Recibido") | Workflows A, B y C de un compañero | Los tres workflows ya cubren el ciclo completo; WF1 solo leía el comprobante |
| Modelo de visión: Google Gemini (`gemini-3.5-flash-lite`, plan gratuito) | OpenAI vía HTTP Request (`gpt-4o-mini` hoy; `gpt-4.1-nano` por probar) | Cuota de OpenAI de un compañero; mismo servicio para leer y para redactar |
| Bot de Telegram propio de Juan | Bot de un compañero | Es el que ya está conectado a los workflows y se usa en la demo |
| Tres salidas: conciliado automático, revisión humana, rechazado | Todo pago válido queda "por verificar" y lo decide la tesorera con botones | Decisión del equipo: aprobación siempre humana |
| Validar fecha, titular y confianza del modelo | No implementado | El LLM no devuelve titular ni confianza; la fecha no se valida |
| Varios hermanos en una transferencia, pago parcial | No implementado | Un comprobante se asocia a una sola cuota |
| Cobranza por perfil y propuesta de acuerdos | Tres casos según días de atraso (por_vencer, atraso_corto, atraso_largo) | Alcance del hackathon |
| Cola de revisión en el dashboard | Botones Aprobar/Rechazar en Telegram; tablero C de solo lectura | Más simple y ya funciona |
| Datos en un solo lugar sin relación | Hojas de Google Sheets unidas por `id_familia` | Se añadió la clave para relacionar datos que estaban divididos |
| Commits directos a `main` | Solo Pull Request con 1 aprobación (ruleset `proteger-main`) | Revisar antes de que algo llegue a `main` |
| `n8n/wf1_conciliacion.json` | A_recordatorio_mensual.json, B_mensajes_entrantes.json, C_tablero_en_vivo.json (saneados) | Reemplazo de WF1 |

Lo que **no** se cambia: el chat fijo del aviso a la tesorera en B. Es el panel de tesorería de la demo (la cuenta de Telegram que hace de tesorera). Los documentos no deben pedir cambiarlo.

## 2. Pendientes que siguen abiertos
- Confirmar si A debe leer la misma hoja de Google que B y C (hoy usa otra).
- Probar `gpt-4.1-nano`; si no lee bien los comprobantes, se queda `gpt-4o-mini`.
- Publicar los tres workflows (hoy exportados con `active: false`).

## 3. Puntos de guardado (regla del equipo)
Un punto de guardado es una versión que funciona y a la que se puede volver. Se crea **antes** de cambiar algo y **después** de confirmar que lo cambiado funciona.

**En n8n (los JSON actuales ya funcionan con todos sus caminos):**
1. Antes de editar un workflow, duplicarlo (menú de tres puntos, Duplicate) y nombrar la copia con la hora, por ejemplo "B - respaldo 0300 OK". La copia queda **sin publicar**.
2. Descargar el JSON original (menú de tres puntos, Download) y guardarlo en una carpeta local fuera del repo, por ejemplo `C:\Users\DELL\respaldo-n8n\` con la hora en el nombre. Esos archivos tienen datos reales: nunca se suben al repo.
3. Editar el workflow original. Si el cambio no funciona: despublicar el original y publicar la copia de respaldo. Solo un workflow con Telegram Trigger puede estar publicado por bot.
4. Probar un cambio nuevo (por ejemplo el modelo) con pocas pruebas antes de dejarlo.

**En el repo:**
1. Todo cambio va en una rama y se integra por Pull Request.
2. Después de fusionar y comprobar que sigue bien, crear un tag de guardado: `punto-01`, `punto-02`, etc. (`git tag punto-01` y `git push origin punto-01`).
3. Para volver a un punto: crear una rama desde el tag (`git checkout -b recuperar punto-01`) y abrir un Pull Request. No se reescribe `main`.
4. El tag `entrega` es distinto: se crea una sola vez antes de las 14:00 y no se mueve.

**Antes de las 14:00:** re-exportar los tres workflows, sanearlos (documento 11, sección 7), comprobar que no quedan secretos, fusionar y crear `punto-final` y luego `entrega` sobre el mismo commit.
