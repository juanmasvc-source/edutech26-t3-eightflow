# 03 · Rúbrica de Evaluación

> Un solo instrumento para todos los tracks. Lo evalúan el jurado en el Show and Tell y la validación automática del repositorio. Escala de 1 a 5 por criterio.

## Criterios y pesos
| Código | Criterio | Peso |
| --- | --- | --- |
| C1 | Problema y usuario | 20 % |
| C2 | Solución funcionando en vivo | 25 % |
| C3 | Calidad técnica y repositorio | 15 % |
| C4 | Automatización e inteligencia (n8n / IA) | 15 % |
| C5 | Viabilidad e impacto en la institución educativa | 10 % |
| C6 | Show and Tell | 15 % |

> **Regla de no compensación:** si C2 obtiene 1, el puntaje total no puede superar 60/100, sin importar el resto.

## C1 · Problema y usuario (20 %)
| Nivel | Descriptor |
| --- | --- |
| 5 | Problema específico, con evidencia de campo (entrevistas o datos) y usuario concreto. El equipo sabe qué no va a resolver |
| 4 | Problema claro, usuario identificado y alguna evidencia, aunque parcial |
| 3 | Problema razonable pero genérico; el usuario es una categoría ("los estudiantes") |
| 2 | El problema se infiere de la solución, sin evidencia |
| 1 | No se identifica un problema educativo real |

## C2 · Solución funcionando en vivo (25 %)
| Nivel | Descriptor |
| --- | --- |
| 5 | El flujo principal corre en vivo de punta a punta, con datos, sin intervención manual oculta |
| 4 | Funciona en vivo con fallas menores que no impiden entender el valor |
| 3 | Funciona parcialmente; una parte clave se muestra simulada y el equipo lo declara |
| 2 | Solo se muestran pantallas o un video; nada se ejecuta en vivo |
| 1 | No hay producto demostrable |

## C3 · Calidad técnica y repositorio (15 %)
| Nivel | Descriptor |
| --- | --- |
| 5 | Arquitectura coherente, código legible, el README permite ejecutarlo, historial de commits distribuido en el tiempo y entre integrantes, sin secretos expuestos |
| 4 | Buena estructura con huecos menores de documentación o historial |
| 3 | Funciona, pero el repo es difícil de seguir o el historial está concentrado en pocos commits |
| 2 | Código desordenado, sin instrucciones de ejecución |
| 1 | Repositorio incompleto o con secretos expuestos |

Insumo automático que se muestra al jurado (no puntúa por sí solo): número de commits en la ventana, número de autores, horas con actividad, presencia de `.env.example` y alertas de secretos.

## C4 · Automatización e inteligencia (15 %)
| Nivel | Descriptor |
| --- | --- |
| 5 | La automatización o la IA resuelve una parte esencial del problema, con criterio: el equipo explica qué verifica, sus límites y qué pasa si falla. Workflows exportados en el repo |
| 4 | Uso relevante y bien integrado, con explicación parcial de límites |
| 3 | Uso correcto pero accesorio; el producto funcionaría casi igual sin él |
| 2 | Uso decorativo o no verificado |
| 1 | No hay automatización ni IA, o su uso no se declaró |

## C5 · Viabilidad e impacto (10 %)
| Nivel | Descriptor |
| --- | --- |
| 5 | Ruta clara de adopción en una institución real: quién la usa, quién paga o sostiene, costo aproximado y siguiente paso concreto |
| 4 | Ruta de adopción plausible con supuestos razonables |
| 3 | Se menciona un modelo, sin validar |
| 2 | Impacto declarado sin ruta |
| 1 | No se considera la adopción |

> **En T3 (nuestro track), C5 exige estimar el ahorro de tiempo o dinero del proceso automatizado.**

## C6 · Show and Tell (15 %)
Los descriptores de C6 **no estaban en el material recibido**. Lo que sí se sabe del formato está en el documento 07.

## Hoja de evaluación del juez
```
Equipo / Track / Sala / Juez / Conflicto de interés (si hay, no evalúa)
C1 Problema y usuario            (20 %)  1 2 3 4 5
C2 Solución en vivo              (25 %)  1 2 3 4 5
C3 Calidad técnica y repositorio (15 %)  1 2 3 4 5
C4 Automatización e IA           (15 %)  1 2 3 4 5
C5 Viabilidad e impacto          (10 %)  1 2 3 4 5
C6 Show and Tell                 (15 %)  1 2 3 4 5
Tiempo usado / Demo en vivo (Sí o respaldo autorizado)
Fortaleza / Recomendación
```

## Cómo se combinan los puntajes
- Los puntajes se normalizan por sala (la sección de la rúbrica que lo detalla no estaba en el material recibido).
- Con esos puntajes, el jurado delibera para definir ganadores.
