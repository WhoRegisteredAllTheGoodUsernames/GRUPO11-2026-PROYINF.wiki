# Estimación inicial

## Procedimiento de estimación

 - Método: Planning Poker
 - Escala de Story Points: 0 - 89 puntos
 - Unidad: Esfuerzo/horas

## Resultados

<img width="836" height="372" alt="image" src="https://github.com/user-attachments/assets/129e9ece-6f43-4776-ae79-3a38244d6bbf" />

La HU de mayor prioridad es la HU 8 (Ingreso ágil de datos para la simulación inteligente); ya que dentro del nuevo flujo de uso, esta correspondería al primer paso que realizaría el usuario y es la mejor candidata para una integración expedita con el trabajo realizado hasta ahora.

# Estimación de HUs no implementadas

## Procedimiento de estimación

 - Método: Planning Poker
 - Escala de Story Points: Cuadrados/Exponentes de 2 (0, 1, 2, 4, ...)
 - Unidad: Dificultad

## Resultados

<img width="1335" height="473" alt="20260629_21h26m26s_grim" src="https://github.com/user-attachments/assets/36050c16-7d23-476f-a7b1-5762122cada5" />

La nueva escala fue elegida en base al crecimiento del puntaje respecto a la dificultad: A medida que el trabajo empleado en una HU aumenta en dificultad, se hacen más irrelevantes los grados intermedios porque la dificultad necesaria (percibida) para avanzar al siguiente aumenta: por ejemplo: Una tarea difícil y una ligeramente más dificil no tienen mayor diferencia, ya que su base de dificultad ya es alta; pero una tarea fácil y una trivial se perciben como distintas.

Las respuestas que cada uno entregó se basaron en la experiencia de lo desarrollado hasta el momento, sumada a lo aprendido en otras instancias de desarrollo que cada uno ha experimentado. Es por eso que después de que cada integrante entregase su tarjeta con puntuación, se pidió que todos diéramos una pequeña explicación para el puntaje asignado, llegando a las conclusiones que se muestran a continuación.

La HU9 quedó con un puntaje (score) de 16 puntos, siendo la más alta de las 3 revisadas. Como equipo se conversó el por qué de esto. La persona que puso el puntaje más alto, correspondiente a 32, indicó que la dificultad radica en definir un buen modelo matemático capaz de predecir o estimar con cierta precisión la probabilidad de aceptación de un crédito dada la información que se manejara del cliente, sin embargo, quien puso el menor puntaje, correspondiente a 4 puntos, indicó que precisamente, una vez definido el modelo, el desarrollo sería realmente sencillo ya que la plataforma ya contaba con endpoints para simulaciones, y sería sólo agregar recomendaciones basadas en los porcentajes obtenidos, y presentarlos. En la entrega del hito 2, esta historia de usuario recibió 13 puntos de dificultad, que si bien están en otra escala, sí se puede comparar con el resto. Notamos que sí se marca una diferencia, pues en aquella ocasión empató en el primer lugar de dificultad con la HU11, siendo que en este nuevo análisis la HU9 triplicó su puntaje frente a la 11. 

La HU11 obtuvo un puntaje de 8 puntos. El equipo en general concordó en este puntaje, con la mentalidad de que correspondía a un endpoint sencillo de implementar respecto a código, pero que muy probablemente saldrían dificultades para autenticar la identidad de la persona, pues bastaría que algún número del rut no se lea bien, o que haya una diferencia en la forma de escribir el nombre entre documentos, para que la dificultad creciera exponencialmente. En el hito 2, esta historia de usuario recibió una puntuación de 13 puntos, y como se mencionó anteriormente, empató en dificultad con la HU9, mientras que ahora es tres veces menor. Esto refleja que hemos aprendido a estimar mejor los costos y dificultades de las features a implementar, en base al conocimiento recibido y la experiencia vivida. 

Finalmente, la Hu12 quedó con 4 puntos, siendo la más baja. Todos en el equipo asignamos la misma dificultad de 4 puntos, justificando con que sería realmente sencillo agregar un endpoint intermedio que con un formulario pidiera o diera la oportunidad de ingresar y modificar los datos que no se hayan leído bien.  Para la estimación inicial hecha en el hito 2, recibió una puntuación de sólo 5 puntos, que comparado con las otras estimaciones hechas en esa misma instancia, nuevamente es la más baja de todas, por lo que podemos asumir que se hizo correctamente y mantenemos el mismo nivel de esfuerzo relativo al resto de las features. 

En lo que respecta a las historias de usuario que sí implementamos, podemos rescatar lo siguiente respecto a la estimación inicial hecha en el hito 2:

 - La HU8 'Ingreso ágil de datos para Simulación Inteligente', recibió un puntaje de 13 puntos, que se sitúa con el mismo nivel de dificultad que la 9 y la 11. Ahora que ya ha sido implementada en su totalidad, podemos decir con certeza que 13 fue una puntuación ligeramente superior a lo que realmente costó. Si bien requirió esfuerzo y tiempo, no presentó grandes dificultades, no al menos como las que ahora sabemos podrían aparecer por ejemplo en la HU9.

 - La HU 10 'Extracción automática de antecedentes vía OCR' recibió un puntaje de 34 puntos de esfuerzo, siendo con diferencia la mayor. En este caso, y una vez ya fue implementada, podemos decir que estuvo bien estimada, pues efectivamente sí consideró mucho mayor tiempo y esfuerzo que el resto, cercano a 3 veces la HU8, que recibió alrededor de un tercio de puntos de esfuerzo. Esta HU si estuvo bien estimada.

----

**Trabajo realizado y tiempo empleado:**

- *[10 minutos]* Coordinación para reunión de reestimación.
- *[5 minutos]* Definición de parámetros para sesión de Planning Poker.
- *[30 minutos]* Reestimación mediante Planning Poker.
- *[90 minutos]* Actualización a página de wiki con lo conversado en reunión (razón de la nueva escala y diferencias/mantenimiento de puntajes para HUs implementadas o no)
