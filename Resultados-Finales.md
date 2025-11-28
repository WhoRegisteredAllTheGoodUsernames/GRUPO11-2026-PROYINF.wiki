En este proyecto se logró implementar de manera coherente el flujo completo de un préstamo digital, abarcando todas las historias de usuario definidas:
- Simulación de crédito: se desarrolló una funcionalidad que permite simular montos, cuotas, tasa de interés y tipo de seguro, y mostrar el costo total del crédito junto con el valor de la cuota.
- Solicitud del préstamo: se hizo un formulario digital para enviar la solicitud, incluyendo datos personales como el género, teléfono, correo, dirección, ingresos mensuales y rubro.
- Asignación de scoring: el sistema procesa los datos ingresados por el cliente para asignar el puntaje correspondiente. 
- Modificación de reglas de admisibilidad: Se pueden ajustar las reglas de forma directa.
- Firma Digital: se integró el servicio de firma electrónica.

Así, se cubrió el ciclo del préstamo: simulación -> solicitud -> evaluación -> scoring -> reglas -> firma -> historiales.

Matriz de trazabilidad:
| **Funcionalidad del sistema**                         | **Historia de Usuario asociada**          |
|-------------------------------------------------------|--------------------------------------------|
| Realizar simulación de crédito                        | HU1: Simulación                            |
| Mostrar detalle de condiciones y costos del crédito   | HU1: Simulación                            |
| Enviar solicitud de préstamo                          | HU2: Solicitud                             |
| Completar formulario con datos personales             | HU2: Solicitud                             |
| Validación automática de admisibilidad                | HU2: Solicitud / HU4: Reglas               |
| Asignación de puntaje de riesgo                       | HU3: Scoring                               |
| Modificación de la fórmula de admisibilidad           | HU4: Reglas                                |
| Visualizar historial de simulaciones                  | HU7: Historial de simulaciones             |
| Visualizar historial de solicitudes                   | HU6: Historial de solicitudes              |
| Firma digital de contrato                             | HU5: Firma digital                         |




