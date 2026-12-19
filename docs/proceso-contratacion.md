# Descripción del proceso: contratación de un seguro

## 1. Objetivo y alcance

- **Objetivo:** permitir que una persona obtenga un presupuesto personalizado y formalice la contratación de su póliza de forma ágil y transparente, cumpliendo las políticas de suscripción de la compañía.
- **Inicio:** la persona solicitante pide un presupuesto indicando sus datos básicos y las características del bien o la cobertura deseada.
- **Fin:** el proceso termina en uno de estos estados:
  - **Póliza emitida**, tras aceptar las condiciones y completar el pago inicial.
  - **Solicitud rechazada** por incumplir las reglas o por decisión del suscriptor.
  - **Solicitud abandonada**, o presupuesto caducado sin contratar.
- **Fuera de alcance:** renovaciones, siniestros y modificaciones de pólizas ya emitidas.

## 2. Actores

Definidos en `docs/actores.md`:

- **Solicitante / Tomador del seguro:** pide el presupuesto, aporta sus datos, revisa la oferta y decide si contrata.
- **Suscriptor / Analista de riesgos:** revisa manualmente las solicitudes que lo requieren según las reglas de negocio.
- **Agente de atención al cliente:** atiende dudas e incidencias del solicitante durante el proceso.

## 3. Flujo principal

| Paso | Actor | Descripción | Reglas |
|---|---|---|---|
| PC-01 | Solicitante | Introduce sus datos personales (edad, contacto) y los del bien a asegurar (tipo, antigüedad y capital deseado). | |
| PC-02 | Sistema | Valida los requisitos obligatorios y calcula el precio aplicando los recargos que correspondan. | RN-01, RN-02, RN-05 |
| PC-03 | Solicitante | Consulta el desglose del presupuesto, las coberturas y las condiciones particulares. | RN-04 |
| PC-04 | Solicitante | Confirma sus datos, acepta las condiciones y elige el método de pago. | |
| PC-05 | Sistema | Valida el pago, activa la póliza y envía la documentación de confirmación al correo del solicitante. | RN-06 |

## 4. Variantes y excepciones

### V1. Requisitos obligatorios no cumplidos (desde PC-02)
Si la edad queda fuera del rango permitido o el capital es inferior al mínimo, el sistema detiene el proceso, muestra el motivo y la solicitud se rechaza. *(RN-01, RN-02)*

### V2. Revisión manual (desde PC-02)
Si el bien supera la antigüedad que obliga a revisión, la solicitud pasa a la bandeja del suscriptor, que decide:
- **Aprobar:** se emite un presupuesto firme y el solicitante continúa en PC-03.
- **Ajustar:** el suscriptor modifica parámetros (por ejemplo, el recargo o el capital) y se informa al solicitante, que debe aceptar el nuevo presupuesto para continuar en PC-03.
- **Rechazar:** se notifica el motivo al solicitante y el proceso termina como "solicitud rechazada".

*(RN-03)*

### V3. Presupuesto guardado (desde PC-03)
El solicitante puede guardar el presupuesto y retomarlo más tarde. Si supera su plazo de validez, caduca y hay que calcularlo de nuevo desde PC-01. *(RN-04)*

### V4. Solicitud de ayuda (desde PC-03 o PC-04)
El solicitante puede contactar con un agente de atención al cliente para resolver dudas o incidencias. El agente informa y registra la incidencia, pero no modifica el precio. El solicitante vuelve al paso en el que estaba.

### V5. Pago fallido (desde PC-05)
Si el pago no se valida, la póliza no se emite y se avisa al solicitante, que puede reintentarlo o cambiar de método de pago. Tras agotar los intentos permitidos, el pago se bloquea y el presupuesto queda guardado hasta que caduque. *(RN-06)*

## 5. Dudas y supuestos

Las dudas y los supuestos de este proceso se mantienen en un único documento: `docs/dudas.md`.

## 6. Reglas de negocio

Las reglas citadas (RN-01 a RN-06) están definidas en `docs/reglas-de-negocio.md`.
