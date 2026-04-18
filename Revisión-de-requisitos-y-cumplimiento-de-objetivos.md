# Cumplimiento de objetivos

A partir de la revisión de los objetivos definidos inicialmente, se observa que el sistema desarrollado logra cubrir en gran medida las funcionalidades centrales asociadas al proceso de solicitud de un préstamo de consumo.

En particular, los objetivos relacionados con el modelo de scoring y las reglas de admisibilidad fueron implementados mediante una lógica interna que permite evaluar al cliente en función de las variables ya definidas. Asimismo, las etapas de simulación, solicitud, evaluación y firma se encuentran implementadas a nivel funcional, permitiendo representar el flujo principal del crédito desde la perspectiva del usuario.

Cabe destacar que algunas funcionalidades fueron abordadas como “caja negra”, tales como la firma digital avanzada, el procesamiento de documentos y las notificaciones, lo que implica que, si bien el sistema contempla estas etapas dentro del flujo, su implementación no incluye integraciones reales ni validaciones externas, sino una simulación de su comportamiento. Por otro lado, las etapas de retroalimentación y cobranza no fueron implementadas, por lo que los objetivos asociados a estas funcionalidades no se cumplen.

En consecuencia, se concluye que el objetivo general se cumple de manera parcial: se logró digitalizar la parte crítica del proceso de solicitud de crédito — incluyendo simulación, solicitud, evaluación y firma —, pero no se implementó el ciclo completo del crédito ni todas las funcionalidades de soporte definidas inicialmente.


# Requisitos

ID | Requisito (HU) | Estado actual | Evidencia | Comentario
-- | -- | -- | -- | --
#1 | HU1: Simulación de crédito personal | Implementado | Imagen 1 en anexo | Está implementado correctamente y se asigna al usuario que corresponde, almacenando la simulación en su historial de simulaciones. Cumple con ambos criterios de aceptación.
#2 | HU2: Solicitud de préstamo | Implementado | Imagen 2 en anexo | Al igual que la HU1, actualmente está correctamente implementada. Se podría mejorar la experiencia de usuario con un mejor frontend. Cumple con los cuatro criterios de aceptación definidos.
#3 | HU3: Asignación de Scoring a clientes | Implementado | Imagen 3 en anexo | Actualmente asigna el scoring preguntando nuevamente algunos datos que podrían ya estar almacenados sobre el usuario. Podría mejorar en ese aspecto, al igual que haciendo más visible el resultado del mismo. El sistema cumple en esta HU con tres de los cuatro criterios de aceptación, siendo el que no cumple aquel que menciona hacer consultas a fuentes externas para obtener información sobre el solicitante del crédito. Esto no se implementó porque en ese momento no se terminó considerando necesario dada la dificultad de acceso a dicha información y a que con datos locales se podía igualmente obtener un scoring válido.
#4 | HU4: Modificación de fórmula de reglas de admisibilidad | Parcialmente Implementado | Imagen 4 en anexo | En este apartado, si bien funciona perfectamente, falta mejorar el frontend enormemente, y quizás que sea más visible la fórmula que actualmente se está utilizando. En este apartado se cumplen dos de los tres criterios de aceptación, siendo el que falta aquel que dice que se deben registrar todos los cambios de fórmulas. Falta implementarlo.
#5 | HU5: Firma digital de contrato | Implementado | Imagen 5 en anexo | El sistema de firma digital de contrato está funcionando perfectamente. Al usuario le llega un correo para confirmar la firma y luego uno con la confirmación. La limitación mayor es que usa una plataforma externa con limitaciones en cantidad de uso mensual y de capacidades por ser el plan gratuito. Es por esto último que hay dos de los cuatro criterios de aceptación que no se cumplen. Son aquellos que dictan que el solicitante debería recibir un último correo con el estado final de la firma digital (aceptación / rechazo). Se está considerando migrar a otro sistema en el que sí se pueda implementar esto a futuro.
#6 | HU6: Seguimiento del crédito | Implementado | Imagen 6 en anexo | El software despliega exitosamente un listado de todos los créditos solicitados. Desde ahí se puede ver el estado de cada uno de ellos. Queda evidente la necesidad de poder ingresar a cada uno de ellos para ver más detalles, e implementar un sistema de filtrado y búsqueda para mejorar la experiencia usuaria. En este caso faltó el criterio de aceptación que habla de la posibilidad de ver desde este panel el estado de las etapas del crédito, como las cuotas, pagos intereses, etc. Esto no se implementó porque ninguna de estas etapas posteriores fueron implementadas. Por eso la HU igualmente se considera implementada.
#7 | HU7: Historial de Simulaciones | Implementado | Imagen 7 en anexo | Similar a la HU7, el sistema muestra en el apartado un listado con todas las simulaciones completadas, incluso si no han sido solicitadas. A diferencia del anterior, en este apartado sí podemos ver más información de la solicitud al poder hacer la solicitud desde ahí mismo. Igualmente el listado es sencillo y podría implementarse sistema de búsqueda y filtrado de resultados. Cumple con todos los criterios de aceptación.

# Anexos

<img width="1024" alt="anexo 1" src="https://github.com/user-attachments/assets/ec5cedd8-2efe-4782-afa8-1117e0f4f763" />
<img width="1024" alt="anexo 2" src="https://github.com/user-attachments/assets/a0514666-9f05-4b37-a28d-3684ace4e9b5" />
<img width="1024" alt="anexo 3" src="https://github.com/user-attachments/assets/9c25c775-e0ae-4317-84be-89e3acefcbe6" />
<img width="1024" alt="anexo 4" src="https://github.com/user-attachments/assets/24ac310d-e9f5-4bd8-a5f5-3eb4eb3c0d6b" />
<img width="1024" alt="anexo 5" src="https://github.com/user-attachments/assets/1684f2ec-0bde-4359-ad13-983c603dd962" />
<img width="1024" alt="anexo 6" src="https://github.com/user-attachments/assets/077a503e-4619-45ca-abed-25ec8cbf9b63" />
<img width="1024" alt="anexo 7" src="https://github.com/user-attachments/assets/edeb5c8d-584f-4a5f-987a-823760ddf15a" />
