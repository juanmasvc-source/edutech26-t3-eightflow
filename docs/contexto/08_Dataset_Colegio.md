# 08 · Dataset ficticio de colegio

> **Todos los datos son sintéticos** (semilla fija, dominio público CC0). Se pueden usar libremente. Si se modifican, hay que declarar en `data/README.md` que son sintéticos.

## Contexto
Colegio imaginario con **240 estudiantes** de 8vo EGB a 3ro BGU, dos paralelos por curso (A/B), año lectivo 2025-2026, régimen Sierra. Corte de los datos: enero de 2026. Archivo recibido: `dataset-ficticio-colegio.zip`.

## Archivos
| Archivo | Filas | Una fila es |
| --- | --- | --- |
| estudiantes.csv | 240 | un estudiante |
| asistencia.csv | 18480 | un estudiante en un día lectivo (sep a dic 2025) |
| notas.csv | 10080 | una nota parcial de una materia |
| pensiones.csv | 2400 | la pensión de un mes |
| horarios.csv | 420 | un bloque de clase de un curso y paralelo |
| docentes.csv | 14 | un docente |

## Diccionario de datos
| Archivo | Columnas |
| --- | --- |
| estudiantes | `codigo` (EST-###, clave), `nombre_ficticio`, `curso`, `paralelo` (A/B), `anio_nacimiento`, `genero` (F/M/X), `necesidad_educativa`, `beca_porcentaje` (0, 10, 25, 50), `representante_codigo` (REP-###), `fecha_ingreso` |
| asistencia | `codigo_estudiante`, `fecha` (AAAA-MM-DD), `estado` (presente, atraso, falta_justificada, falta_injustificada) |
| notas | `codigo_estudiante`, `anio_lectivo`, `quimestre` (1-2), `parcial` (1-3), `materia`, `nota` (0 a 10, nota mínima para aprobar: 7) |
| pensiones | `codigo_estudiante`, `mes` (AAAA-MM), `valor` (USD, con beca aplicada sobre 185), `estado` (pagado, vencido, por_vencer), `fecha_pago` (vacía si no se pagó) |
| horarios | `curso`, `paralelo`, `dia`, `hora_inicio`, `hora_fin`, `materia`, `docente_codigo` |
| docentes | `codigo` (DOC-##), `nombre_ficticio`, `materia_principal` |

## Relaciones entre tablas
- `asistencia`, `notas`, `pensiones` se unen a `estudiantes` por `codigo_estudiante` = `codigo`.
- `estudiantes.representante_codigo` agrupa a los hermanos (comparten representante).
- `horarios.docente_codigo` = `docentes.codigo`.
- `horarios` se une a `estudiantes` por `curso` + `paralelo`.
- Un pago es **tardío** si `fecha_pago` cae después del día 10 del mes.

## Cifras verificadas al abrir los archivos
| Dato | Valor |
| --- | --- |
| Cursos | 8vo, 9no, 10mo EGB; 1ro, 2do, 3ro BGU |
| Representantes distintos | 204 (hay familias con varios estudiantes) |
| Becas | 148 estudiantes sin beca, 38 con 10 %, 31 con 25 %, 23 con 50 % |
| Necesidades educativas | 148 ninguna, 21 TEA, 21 discapacidad visual, 19 discalculia, 16 dislexia, 15 TDAH |
| Pensiones: periodo | 10 meses, de 2025-09 a 2026-06 |
| Pensiones: estados | 1126 pagadas, 74 vencidas, 1200 por vencer |
| Monto pagado | USD 188,570.50 |
| Monto vencido | USD 12,108.25 |
| Monto por vencer | USD 200,678.75 |
| Pagos hechos tarde | 83 pensiones pagadas después del día 10 |
| Asistencia: estados | 16512 presente, 706 falta injustificada, 655 atraso, 607 falta justificada |
| Materias en notas | 7: Matemática, Lengua y Literatura, Ciencias Naturales, Estudios Sociales, Inglés, Educación Física, Educación Cultural y Artística |
| Horarios | Lunes a viernes, 7 bloques por día |

## Ideas propuestas por la organización (solo referencia)
- Alerta temprana: asistencia baja y notas en descenso.
- Seguimiento de pensiones vencidas por familia (representante).
- Apoyo a estudiantes con necesidades educativas: cruza notas y asistencia.
- Optimización de horarios o carga docente.

## Cómo lo usa nuestra idea
- `pensiones` y `estudiantes` (representante y beca) alimentan el estado de cuenta y los perfiles de familia.
- Las pensiones llegadas a vencimiento son 1200 (sep 2025 a ene 2026): 1126 pagadas y 74 vencidas. Las 1200 por vencer son de feb a jun 2026.
- 56 familias tienen al menos una pensión vencida.
- El dataset **no trae** comprobantes, canal de contacto ni respuesta a mensajes: si se generan datos sintéticos adicionales, se declaran en `data/README.md`.

## Cómo cargarlo
n8n, DuckDB, SQLite, Google Sheets o pandas. Declarar el origen en `data/README.md`.

## Ubicación de los archivos
Los CSV originales están en el zip entregado por la organización; este documento no los reemplaza.
