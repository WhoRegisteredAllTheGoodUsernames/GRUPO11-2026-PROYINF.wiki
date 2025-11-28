En este proyecto se logró implementar de manera coherente el flujo completo de un préstamo digital, abarcando todas las historias de usuario definidas:
- Simulación de crédito: se desarrolló una funcionalidad que permite simular montos, cuotas, tasa de interés y tipo de seguro, y mostrar el costo total del crédito junto con el valor de la cuota.
- Solicitud del préstamo: se hizo un formulario digital para enviar la solicitud, incluyendo datos personales como el género, teléfono, correo, dirección, ingresos mensuales y rubro.
- Asignación de scoring: el sistema procesa los datos ingresados por el cliente para asignar el puntaje correspondiente. 
- Modificación de reglas de admisibilidad: Se pueden ajustar las reglas de forma directa.
- Firma Digital: se integró el servicio de firma electrónica.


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

¿Fue un éxito el proyecto?
Como grupo consideramos que sí logramos cumplir con los objetivos principales del proyecto. El propósito inicial fue digitalizar todo el flujo de proceso de solicitud de un préstamo de consumo, y eso se consiguió mediante las funcionalidades ya mencionadas.
Aunque ciertas funcionalidades como la biometría facial o la carga de documentos como liquidaciones no fueron implementadas, su ausencia no afectó el cumplimiento del objetivo central porque el proceso de logró modelar y ejecutar igual. Un ejemplo de esto es que para la evaluación del cliente implementamos un modelo interno de scoring basado en nuestras variables, y si bien, no incluimos consultas a agentes externos, este cálculo simula razonablemente el proceso de evaluación. 
Debido a esto, consideramos que el proyecto si fue un éxito ya que logramos implementar un sistema funcional, coherente con nuestras historias de usuario
y capaz de representar el ciclo de un préstamo: simulación -> solicitud -> evaluación -> scoring -> reglas -> firma -> historiales.

Principales puntos que influyeron en el resultado del proyecto:
- Una clara estructuración del flujo principal: nos permitió concentrarnos en los puntos esenciales del proceso. 
- Diseño de un modelo interno para el scoring: evitó tener que integrar servicios externos complejos.
- Historias de usuario claras y bien definidas: guiaron un proceso de desarrollo ordenado.
- División de tareas: hizo posible implementar la mayor parte del sistema dentro de los plazos.


