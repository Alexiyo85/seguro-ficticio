DOCUMENTO DE REGLAS DE NEGOCIO

Proyecto: Sistema de Emisión y Suscripción de Pólizas
Versión: 1.0
Fecha: 19 de diciembre de 2026
Autor: Equipo de Análisis Funcional

1. Propósito y Alcance

El presente documento define las reglas de negocio aplicables al proceso de evaluación y aprobación de solicitudes de pólizas de seguro. Su objetivo es estandarizar los criterios operativos y garantizar el cumplimiento de las políticas de suscripción de la compañía.

2. Catálogo de Reglas de Negocio


ID Regla	Nombre de la Regla	Descripción / Condición Lógica	Acción / Excepción	Prioridad
RN-001
	Edad Mínima y Máxima del Solicitante	El solicitante titular debe tener al menos 18 años cumplidos y no superar los 70 años al momento de radicar la solicitud.	Si no cumple el rango de edad, el sistema rechazará automáticamente la solicitud con el código ERR-AGE-01.	Alta
RN-002
	Cobertura Mínima Obligatoria	El capital asegurado base para cualquier póliza nueva no podrá ser inferior a 15.000 € (o su equivalente en moneda local).	Si el monto ingresado es menor, el sistema bloqueará el avance y sugerirá ajustar al mínimo permitido.	Alta
RN-003
	Recargo por Antigüedad del Bien	Si el bien a asegurar (ej. vehículo o inmueble) tiene más de 10 años de antigüedad, se aplicará un recargo automático del 15 % sobre la prima neta.	El recargo se calculará de forma transparente en el desglose de cotización antes de la firma.	Media


3. Detalle de las Reglas


RN-001: Edad Mínima y Máxima del Solicitante

• Tipo de regla: Restricción / Validación de entrada.
• Justificación: Cumplimiento legal de capacidad jurídica y políticas actuariales de riesgo.
• Mensaje al usuario: "Lo sentimos, el solicitante debe tener entre 18 y 70 años para contratar esta póliza."

RN-002: Cobertura Mínima Obligatoria

• Tipo de regla: Cálculo / Umbral operativo.
• Justificación: Garantizar la rentabilidad administrativa de la emisión y ofrecer una protección efectiva al asegurado.
• Mensaje al usuario: "El capital asegurado mínimo permitido para este producto es de 15.000 €."

RN-003: Recargo por Antigüedad del Bien

• Tipo de regla: Inferencia / Cálculo tarifario.
• Justificación: Compensar el incremento en la probabilidad de siniestro o desgaste asociado a bienes con mayor tiempo de uso.
• Mensaje al usuario: "Se ha aplicado un ajuste del 15 % por antigüedad del bien superior a 10 años."

4. Control de Cambios

• v1.0 (19/12/2026): Creación inicial del documento con reglas base de suscripción.

Actualización dudas