# EightFlow: conciliación de pensiones y cobranza adaptativa

**Hackathon EduTech Eight Academy · Track 3 · Equipo EightFlow**

> 🚧 **Estado: en construcción.** Ya existe un primer flujo ([WF1](n8n/wf1_conciliacion.json)) que recibe la foto por Telegram y lee el comprobante, probado con un comprobante sintético. Las reglas de verificación, el registro de pagos, la cobranza y el dashboard están pendientes. El resto de este documento describe el diseño que estamos implementando.

Un flujo en n8n que lee el comprobante de transferencia que una familia envía por Telegram, lo concilia con la pensión pendiente y registra el pago. Si hay duda, el caso pasa a revisión humana. Además, hace cobranza adaptativa a las familias con pensiones vencidas y ofrece un dashboard para tesorería.

**Principio de diseño:** la IA lee el comprobante y redacta mensajes; **las decisiones las toman reglas en código**.

## Contenido

- [Problema](#problema)
- [Usuario](#usuario)
- [Qué NO resolvemos](#qué-no-resolvemos)
- [Evidencia](#evidencia)
- [Solución](#solución)
- [Arquitectura](#arquitectura)
- [Límites y qué pasa si falla](#límites-y-qué-pasa-si-falla)
- [Privacidad](#privacidad)
- [Cómo correrlo](#cómo-correrlo)
- [Escalabilidad](#escalabilidad)
- [Equipo](#equipo)

## Problema

Cuando una familia paga la pensión por transferencia y envía el comprobante, alguien en el colegio tiene que leerlo, identificar a qué familia y pensión corresponde, verificar que el pago cuadre y registrarlo. En paralelo, hay que hacer seguimiento a las pensiones vencidas.

Queremos que los casos claros se concilien automáticamente, que los dudosos lleguen a una persona con el motivo explicado y que la cobranza se adapte a la situación de cada familia.

## Usuario

| Tipo | Quién | Qué necesita |
| --- | --- | --- |
| **Principal** | Secretaría o tesorería | Conciliar comprobantes, revisar casos dudosos y dar seguimiento a la mora |
| Secundario | Representante de la familia | Enviar su comprobante y recibir una respuesta |
| Secundario | Dirección financiera | Ver el estado de pagos, mora y cobranza |

## Qué NO resolvemos

- Facturación electrónica del SRI.
- Conexión con un extracto bancario real.
- Cobro judicial.
- Pasarela de pago.
- Llamadas telefónicas.

> La conciliación se hace contra la pensión pendiente registrada. Al no consultar el banco, **no se verifica que el dinero haya sido acreditado**.

## Evidencia

### Datos del dataset

Cifras del dataset **ficticio** de colegio entregado por la organización (ver [data/README.md](data/README.md)).

| Indicador | Valor |
| --- | ---: |
| Estudiantes | 240 |
| Familias | 204 |
| Pensiones a vencimiento (sep 2025 – ene 2026) | 1200 |
| Pensiones pagadas | 1126 |
| Pensiones vencidas | 74 |
| Monto vencido | USD 12,108.25 |
| Familias con pensiones vencidas | 56 |
| Pagos tardíos | 83 |

### Entrevista de campo

- **Entrevistado:** MENTOR-01, mentor del hackathon con experiencia en pagos y automatización (se omite el nombre por privacidad).
- **Fecha:** viernes 27 de noviembre de 2026.
- **Hallazgo principal:** el mentor ha presenciado de forma recurrente caos y problemas en los procesos del sector financiero, y considera que automatizarlos sería un gran alivio operativo.
- **Qué cambia en nuestra propuesta:** respalda la decisión de automatizar de punta a punta la conciliación de pagos y mantener a una persona para los casos dudosos.
- **Límite:** es una entrevista general al mentor, no a personal de un colegio; el dolor específico de secretaría escolar se validará con más entrevistas.

## Solución

### Flujo A: una familia paga

1. La familia envía por Telegram una foto del comprobante.
2. n8n recibe la imagen e identifica a la familia y sus pensiones pendientes.
3. Un modelo de visión (Google Gemini) lee monto, fecha, referencia, banco, titular y confianza.
4. Reglas en código validan:

   | Regla | Qué se revisa |
   | --- | --- |
   | Monto | Coincide con la pensión, considerando la beca |
   | Referencia | Referencia del comprobante |
   | Duplicado | El comprobante no se ha registrado antes |
   | Fecha | Fecha del pago |
   | Familia | El pago corresponde a la familia |
   | Confianza | La lectura alcanza el mínimo configurado (`CONFIANZA_MINIMA`) |

5. Según el resultado:

   | Resultado | Acción |
   | --- | --- |
   | **Cuadra** | Registra el pago, marca la pensión como pagada y avisa a la familia |
   | **Duda** | Envía el caso a la cola de revisión con el motivo; una persona aprueba o rechaza |
   | **Inválido** | Rechaza el comprobante y avisa a la familia |

6. La decisión queda en el registro de decisiones.

### Flujo B: cobranza adaptativa

1. Cada día se identifican las pensiones vencidas.
2. Se arma un perfil por familia.
3. La IA redacta el mensaje; **los montos y las fechas salen de la base de datos**.
4. Reglas en código comprueban si el acuerdo cabe en las reglas del colegio:
   - **Sí:** se envía por Telegram y se registra.
   - **No:** se avisa a una persona.
5. Si la familia responde con un comprobante, entra al Flujo A.

### Dashboard de tesorería

| Vista | Para qué |
| --- | --- |
| Cola de revisión | Aprobar o rechazar casos dudosos |
| Resumen del día | Ver lo procesado en la jornada |
| Mora | Seguir las pensiones vencidas |
| Cobranza | Seguir los mensajes y los casos derivados a una persona |
| Ahorro | Estimar el ahorro que aporta la automatización |

## Arquitectura

```mermaid
flowchart TD
  A["Familia envia foto del comprobante por Telegram"] --> B["n8n recibe la imagen e identifica familia y pensiones pendientes"]
  B --> C["Modelo de vision lee monto, fecha, referencia, titular y confianza"]
  C --> D{"Reglas en codigo: monto con beca, referencia, duplicado, fecha, familia, confianza"}
  D -->|Cuadra| E["Registra pago y marca pension pagada"]
  D -->|Duda| F["Cola de revision con motivo"]
  D -->|Invalido| G["Rechazado"]
  F --> H["Persona revisa en el dashboard"]
  H -->|Aprueba| E
  H -->|Rechaza| G
  E --> I["Aviso a la familia"]
  G --> I
  I --> J[("Registro de decisiones")]
  J --> K["Dashboard: cola, resumen del dia, mora, cobranza, ahorro"]
  subgraph Cobranza
    L["Cada dia: pensiones vencidas"] --> M["Perfil por familia"]
    M --> N["IA redacta mensaje; montos y fechas de la base"]
    N --> O{"Acuerdo cabe en las reglas del colegio?"}
    O -->|Si| P["Envia por Telegram y registra"]
    O -->|No| Q["Avisa a un humano"]
  end
  P --> J
  Q --> K
  P -.->|"Familia responde con comprobante"| A
```

| Componente | Tecnología |
| --- | --- |
| Orquestación | n8n |
| Canal con la familia | Telegram |
| Lectura de comprobantes | Google Gemini (plan gratuito, nodo de n8n "Analyze image") |
| Redacción de mensajes de cobranza | _Pendiente de definir_ |
| Asistente de construcción (fuera del flujo) | Claude (Anthropic) |
| Decisiones | Reglas en código |
| Almacenamiento | _Pendiente de definir_ |
| Dashboard | _Pendiente de definir_ |

Más detalle en [docs/arquitectura.md](docs/arquitectura.md).

## Límites y qué pasa si falla

Comportamiento previsto en el diseño, aún por implementar y probar:

| Situación | Qué pasa |
| --- | --- |
| Foto borrosa, incompleta o con confianza baja | Va a revisión humana con el motivo |
| El monto, la referencia, la fecha o la familia generan duda | Va a revisión humana con el motivo |
| Comprobante repetido | La regla de duplicados impide registrar el pago dos veces |
| Comprobante inválido | Se rechaza y se avisa a la familia |
| El modelo de IA no responde o devuelve datos ilegibles | No se registra el pago; el caso pasa a una persona |
| Falla n8n, Telegram o el almacenamiento | No se debe dar un pago por registrado sin confirmación; el caso se atiende manualmente |
| Un acuerdo de cobranza no cabe en las reglas del colegio | No se envía; se avisa a una persona |

**Límite principal:** leer un comprobante no demuestra que sea auténtico ni que el dinero haya llegado. Sin extracto bancario real, un comprobante alterado que cumpla las reglas podría pasar.

## Privacidad

- **Datos 100 % sintéticos:** no usamos información de personas reales.
- **Cobranza solo al representante:** los mensajes de cobro no se dirigen a estudiantes.
- **Menores:** los estudiantes no son destinatarios ni usuarios del flujo.
- **Servicios externos:** la imagen del comprobante se envía a la API de Google Gemini y Telegram es el canal. Usamos el plan gratuito solo con datos sintéticos; un uso con datos reales requeriría revisar consentimiento, tratamiento de datos y las condiciones del plan del proveedor.
- **Secretos:** las claves van en `.env`, que está excluido del repositorio. [.env.example](.env.example) contiene solo los nombres.

## Cómo correrlo

_Instrucciones completas pendientes._ El primer flujo exportado está en [n8n/wf1_conciliacion.json](n8n/wf1_conciliacion.json); al importarlo en n8n hay que asignar credenciales propias de Telegram y Google Gemini.

## Escalabilidad

- **WhatsApp** como canal de producción (el prototipo usa Telegram).

## Equipo

**EightFlow**

| Integrante | GitHub | Rol |
| --- | --- | --- |
| Juan Martin Villacreses Carvajal (capitán) | [@juanmasvc-source](https://github.com/juanmasvc-source) | Automatización |
| Anthony Alessandro Parrales Molina | [@anthalesspm-beep](https://github.com/anthalesspm-beep) | Datos e IA |
| Yeray Imanol Robles Benavides | [@Yray7](https://github.com/Yray7) | Construcción |
| Luciana Nicole Vivanco Lopez | [@vivivobolu-tech](https://github.com/vivivobolu-tech) | Producto |

---

Documentos relacionados: [Trabajo previo](PRIOR_WORK.md) · [Uso de IA](AI_USAGE.md) · [Datos](data/README.md) · [Licencia MIT](LICENSE)
