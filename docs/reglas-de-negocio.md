# Reglas de negocio del proceso de contratación

Todos los valores son **ficticios** y están pendientes de validar. Se usan para practicar análisis y diseño de pruebas.

| ID | Regla | Valor | Paso o variante |
|---|---|---|---|
| RN-01 | La persona solicitante debe tener una edad dentro del rango permitido en la fecha de la solicitud. | Entre 18 y 70 años, ambos inclusive. | PC-02, V1 |
| RN-02 | El capital asegurado no puede ser inferior al mínimo. | 10.000 € | PC-02, V1 |
| RN-03 | Si el bien supera cierta antigüedad, la solicitud requiere revisión manual del suscriptor. | Más de 20 años | PC-02, V2 |
| RN-04 | Un presupuesto guardado caduca pasado su plazo de validez. | 30 días naturales desde su emisión | PC-03, V3 |
| RN-05 | Los bienes de antigüedad intermedia se calculan con un recargo sobre el precio base. | Entre 10 y 20 años (ambos inclusive): recargo del 10 % | PC-02 |
| RN-06 | Cada solicitud permite un número máximo de intentos de pago. | 3 intentos | PC-05, V5 |

## Casos límite para pruebas futuras

- RN-01: 17, 18, 70 y 71 años.
- RN-02: 9.999 € y 10.000 €.
- RN-03 y RN-05: antigüedad de 10, 20 y 21 años.
- RN-04: día 30 y día 31.
- RN-06: tercer intento fallido.
