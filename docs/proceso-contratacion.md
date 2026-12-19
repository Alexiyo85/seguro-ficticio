# Descripción del Proceso: Contratación de Seguro

## 1. Objetivo y Alcance
* **Objetivo:** Permitir que un cliente obtenga una cotización personalizada y formalice la contratación de su póliza de forma ágil y transparente, garantizando que se cumplan las políticas de suscripción de la compañía.
* **Inicio del proceso:** Cuando el solicitante inicia una petición de presupuesto indicando sus datos básicos y las características del bien o cobertura deseada.
* **Fin del proceso:** Cuando la póliza queda emitida y confirmada tras la aceptación de condiciones y el pago inicial, o bien cuando la solicitud es rechazada o abandonada.

---

## 2. Actores Intervinientes
Este proceso involucra a los perfiles definidos en el catálogo de actores (`docs/actores.md`):
* **Laura Martínez (Solicitante / Tomador del Seguro):** Inicia la solicitud de presupuesto, aporta sus datos, revisa la oferta y decide si contrata.
* **Carlos Gómez (Suscriptor / Analista de Riesgos):** Interviene únicamente si la solicitud requiere revisión manual por alguna excepción en las reglas de negocio.
* **Elena Navarro (Agente de Atención al Cliente):** Asiste al solicitante si surgen bloqueos, dudas sobre coberturas o incidencias durante el alta.

---

## 3. Flujo Principal (Camino Feliz)
1. **Solicitud de presupuesto:** La **Solicitante** introduce sus datos personales (edad, contacto) y los detalles del riesgo a asegurar (tipo de bien, antigüedad y capital deseado).
2. **Validación y cálculo:** El sistema verifica automáticamente que se cumplan las reglas básicas (edad permitida y cobertura mínima) y calcula el precio final aplicando los recargos correspondientes si los hubiera.
3. **Revisión de condiciones:** La **Solicitante** consulta el desglose del presupuesto, las coberturas incluidas y las condiciones particulares de la póliza.
4. **Aceptación y formalización:** Si está de acuerdo, la **Solicitante** confirma sus datos, acepta las condiciones contractuales y selecciona el método de pago.
5. **Emisión de la póliza:** Una vez validado el pago, el sistema activa la póliza y envía la documentación oficial de confirmación al correo de la **Solicitante**.

---

## 4. Variantes y Excepciones
* **Incumplimiento de requisitos obligatorios:** Si la solicitante no cumple la edad mínima/máxima o solicita una cobertura inferior al mínimo permitido, el sistema detiene el proceso y muestra un aviso explicando el motivo.
* **Solicitud sujeta a revisión manual:** Si el bien a asegurar supera cierta antigüedad o presenta condiciones especiales que requieren criterio experto, el caso pasa a bandeja del **Suscriptor** para su aprobación o ajuste antes de emitir presupuesto firme.
* **Abandono o solicitud de ayuda:** Si la solicitante tiene dudas durante la revisión de condiciones, puede guardar el presupuesto para retomarlo más tarde o contactar con un **Agente de Atención al Cliente** para que le ayude a cerrar la contratación.

---

## 5. Dudas y Supuestos Iniciales
*(Para trasladar al documento de dudas y supuestos)*
* ¿Cuánto tiempo de validez tendrá un presupuesto guardado antes de que caduque su precio?
* ¿El pago de la primera cuota se realiza en el mismo momento de la firma o mediante domiciliación bancaria posterior?
* En caso de revisión manual por parte del suscriptor, ¿cuál es el tiempo máximo de respuesta prometido al cliente?
* ¿Se requiere firma electrónica avanzada o basta con la aceptación mediante verificación por código SMS/correo?
