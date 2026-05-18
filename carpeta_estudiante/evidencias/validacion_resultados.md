# Validación de resultados y salidas

## Objetivo del sistema

Validar registros de producción rural y mostrar una salida clara de error, advertencia o éxito.

---

## Observación inicial

Al ejecutar la primera prueba manual con los datos: **Lunes, leche 10, maíz 20, Ana**, el sistema mostró una salida de éxito, pero fue necesario revisar si el cálculo y la interpretación del resultado eran correctos.  
Durante la revisión inicial se identificó que el sistema podía mostrar resultados aunque algunos datos no fueran válidos, por lo que era necesario mejorar la validación de campos vacíos, valores no numéricos, cantidades negativas y cifras inusuales. **(confianza: alta)**

---

## Tabla de pruebas

| Nº | Datos ingresados | Resultado esperado | Resultado obtenido | ¿Cumple? | Interpretación |
|---|---|---|---|---|---|
| 1 | Lunes, leche 10, maíz 20, Ana | Éxito | Éxito | Sí | El sistema aceptó los datos porque todos los campos estaban completos y las cantidades eran válidas. |
| 2 | Día vacío, leche 10, maíz 20, Ana | Error | Error | Sí | El sistema detectó que el campo del día estaba vacío y solicitó completarlo. |
| 3 | Martes, leche abc, maíz 20, Luis | Error | Error | Sí | El sistema identificó que “abc” no es un valor numérico válido para la cantidad de leche. |
| 4 | Miércoles, leche -5, maíz 15, Marta | Error | Error | Sí | El sistema rechazó la cantidad negativa porque la producción no puede registrarse con valores menores que cero. |
| 5 | Jueves, leche 0, maíz 12, Pedro | Advertencia | Advertencia | Sí | El sistema permitió revisar el registro, pero avisó que una producción en cero puede ser un dato inusual. |
| 6 | Viernes, leche 3, maíz 8, Sofía | Advertencia | Advertencia | Sí | El sistema mostró advertencia porque las cantidades son muy bajas y deben verificarse antes de reportarlas. |
| 7 | Sábado, leche 99999, maíz 2000, Elena | Advertencia | Advertencia | Sí | El sistema detectó valores demasiado altos y recomendó revisar si fueron digitados correctamente. |

---

## Mensajes interpretados

1. Mensaje:  
   **Error: todos los campos son obligatorios.**

   - Interpretación:  
   Este mensaje significa que el usuario dejó uno o más campos vacíos y el sistema no puede procesar el registro hasta que la información esté completa. **(confianza: alta)**

2. Mensaje:  
   **Advertencia: la cantidad ingresada parece inusual, revise el dato antes de continuar.**

   - Interpretación:  
   Este mensaje significa que el dato no necesariamente está mal, pero puede ser muy bajo, igual a cero o demasiado alto, por lo que debe verificarse antes de tomarlo como correcto. **(confianza: alta)**

---

## Mejora aplicada en el código

Se mejoró la función encargada de procesar el registro para que primero valide los datos antes de mostrar la salida final. **(confianza: alta)**

Las mejoras aplicadas fueron:

- Se validaron los campos vacíos.
- Se convirtieron las cantidades de texto a número usando una conversión numérica.
- Se rechazaron valores no numéricos.
- Se rechazaron cantidades negativas.
- Se agregaron advertencias para valores en cero, muy bajos o demasiado altos.
- Se ajustó la comparación entre resultado esperado y resultado obtenido.
- Se mejoraron los mensajes para que el usuario entienda si la salida corresponde a error, advertencia o éxito.

La parte más importante fue corregir la lógica de validación, porque antes el sistema podía aceptar datos incorrectos o interpretar mal los resultados. **(confianza: alta)**

---

## Conclusión

Después de aplicar las mejoras, el sistema sí cumple el objetivo funcional, porque valida registros de producción rural y muestra salidas claras según cada caso. **(confianza: alta)**

El sistema ahora diferencia correctamente entre errores, advertencias y registros exitosos. **(confianza: alta)**  
También permite comparar el resultado esperado con el resultado obtenido, lo cual ayuda a comprobar si la página funciona correctamente. **(confianza: alta)**  
La validación de datos mejora la calidad del proyecto porque evita procesar información incompleta, negativa o incorrecta. **(confianza: alta)**  
En conclusión, la actividad permitió observar resultados, interpretar salidas y corregir la lógica del sistema para hacerlo más confiable y claro para el usuario. **(confianza: alta)**