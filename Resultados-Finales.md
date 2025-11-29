## Aspectos que lograron ser trabajados
En este proyecto se logró implementar de manera coherente el flujo completo de un préstamo digital, abarcando todas las historias de usuario definidas:
- Simulación de crédito: se desarrolló una funcionalidad que permite simular montos, cuotas, tasas de interés y tipo de seguro, y mostrar el costo total del crédito junto con el valor de la cuota.
- Solicitud del préstamo: se hizo un formulario digital para enviar la solicitud, incluyendo datos personales como el género, teléfono, correo, dirección, ingresos mensuales y rubro.
- Asignación de scoring: el sistema procesa los datos ingresados por el cliente para asignar el puntaje correspondiente. 
- Modificación de reglas de admisibilidad: Se pueden ajustar las reglas de forma directa.
- Firma Digital: se integró el servicio de firma electrónica.
- Historiales: se implementó un historial tanto para las solicitudes como para las simulaciones realizadas.


## Principales funcionalidades 
Las principales funcionalidades identificadas y la o las historias de usuario con las que se relacionan se presentan en la siguiente tabla: 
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

## ¿Fue un éxito el proyecto?
Como grupo consideramos que sí logramos cumplir con los objetivos principales del proyecto. El propósito inicial fue digitalizar todo el flujo o parte crítica del proceso de petición de un préstamo de consumo, y eso se consiguió mediante las funcionalidades ya mencionadas.

Aunque ciertas funcionalidades como la biometría facial o la carga de documentos —como liquidaciones— no fueron implementadas, su ausencia no afectó el cumplimiento del objetivo central. El proceso completo logró modelarse y ejecutarse de igual manera utilizando alternativas viables dentro del alcance del proyecto.

Un ejemplo de esto es la evaluación del cliente, donde implementamos un modelo interno de scoring basado en variables definidas por el grupo. Si bien no incluimos consultas a agentes externos, este cálculo permitió simular razonablemente el proceso de evaluación crediticia. Por otro lado, la etapa de cobranza -que fue parte de nuestros objetivos iniciales- corresponde a un proceso complementario y posterior al otorgamiento del crédito, por lo que su implementación no fue algo indispensable para el funcionamiento central de la aplicación web.

Por todo lo anterior, consideramos que el proyecto sí fue un éxito, ya que logramos implementar un sistema funcional, coherente con nuestras historias de usuario y capaz de representar el ciclo completo de un préstamo digital:  
**simulación → solicitud → evaluación → scoring → reglas → firma → historiales.**

## Principales puntos que influyeron en el resultado del proyecto:
- Una clara estructuración del flujo principal: nos permitió concentrarnos en los puntos esenciales del proceso. 
- Diseño de un modelo interno para el scoring: evitó tener que integrar servicios externos complejos.
- Historias de usuario claras y bien definidas: guiaron un proceso de desarrollo ordenado.
- División de tareas: hizo posible implementar la mayor parte del sistema dentro de los plazos.


