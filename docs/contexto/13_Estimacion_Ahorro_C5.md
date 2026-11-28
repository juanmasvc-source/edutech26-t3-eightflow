# 13 · Estimación de ahorro (C5)

> **Estado: pendiente de datos.** En T3, C5 exige estimar el ahorro de tiempo o dinero del proceso automatizado. No se calculan cifras hasta tener números reales; aquí solo queda lo verificable y lo que falta.

## 1. Exigencia
- T3 pide **estimar el ahorro de tiempo o dinero** del proceso automatizado (criterio C5).
- C5 puntúa ruta de adopción: quién usa, quién paga o sostiene, costo aproximado y siguiente paso concreto.

## 2. Datos verificados del dataset
| Dato | Valor |
| --- | --- |
| Estudiantes | 240 |
| Familias (representantes) | 204 |
| Facturación mensual de pensiones | USD 40,135.75 |
| Pensiones llegadas a vencimiento (sep 2025 a ene 2026) | 1200 |
| Pensiones vencidas al corte | 74 (6.2 %) por USD 12,108.25 |
| Familias con al menos una vencida | 56 |
| Pagos hechos después del día 10 | 83 |

## 3. Qué automatiza la solución actual
- Lectura del comprobante y comprobaciones (familia, referencia repetida, deuda, monto): las hace el flujo.
- Aprobación del pago: **sigue siendo humana**, pero con el caso ya preparado y un botón.
- Recordatorios mensuales por caso de atraso: los redacta y envía el flujo.

## 4. Variables que habrá que medir o fijar
- Comprobantes por mes.
- Minutos de revisión manual por comprobante hoy.
- Minutos que tarda la tesorera en aprobar un caso ya preparado.
- Porcentaje de comprobantes que pasan las reglas (`resultado: ok`) frente a los que reciben `no_legible`, `sin_familia`, `repetido` o `sin_deuda`.
- Costo de la hora de secretaría.
- Porción adicional de mora recuperada gracias a los recordatorios.
- Costo de la solución: n8n Cloud, OpenAI API (`gpt-4o-mini`, pago por uso) y Google Sheets.

## 5. Fuentes para esas variables
- Entrevista de campo (documento 10, sección 6).
- Resultados del prototipo: estados de la hoja `pagos` y resultados del nodo "Validar pago".
- Datos del dataset para la mora.

## 6. Pendiente
- Fórmulas y escenarios (conservador, base, optimista), con números reales.
- Ruta de adopción: quién paga, costo y siguiente paso.
- Límites honestos de la estimación.
