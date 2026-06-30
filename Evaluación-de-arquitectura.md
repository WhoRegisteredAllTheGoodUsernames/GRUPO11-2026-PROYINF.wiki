# Identificación y explicación de los concerns
## Seguridad de los datos y prevención ante fraudes

Uno de los principales concerns corresponde a la seguridad y la validación de la identidad del cliente. Como el sistema procesa información personal del usuario, como sus antecedentes financieros, es fundamental la comprobación de que los datos ingresados sean consistentes, auténticos y que efectivamente correspondan al solicitante del crédito. 

El sistema debe detectar además posibles inconsistencias debido a una errónea lectura de los documentos ingresados, o por algún intento de fraude en la fase previa a la etapa de evaluación o firma del crédito, en el escenario de que la solicitud de este sea aprobada. 
Este concern impacta de forma directa en la confiabilidad del proceso crediticio y en la capacidad de la institución misma para reducir riesgos tanto financieros como operacionales.

## Rapidez del proceso

La experiencia del usuario y la rapidez del proceso es un punto relevante. Considerando que el objetivo principal del proyecto es digitalizar la solicitud de créditos, el sistema debe minimizar la cantidad de instancias en la que el cliente deba interactuar con la plataforma. 
Esto implica reducir la cantidad de datos ingresados de forma manual, simplificando los formularios y automatizando procesos repetitivos, de modo que el usuario obtenga una respuesta de forma mucho más rápida y sencilla. 

Este concern busca mejorar la percepción del usuario frente al servicio y aumentar la probabilidad de que el usuario complete el flujo de la solicitud, de modo en que el abandono de este proceso se vea reducida.

## Mantenibilidad y evolución del proceso

La mantenibilidad y la capacidad de adaptación frente a futuros cambios es otro asunto a considerar. Debido a que las condiciones de admisibilidad, modelos de scoring y criterios de evaluación pueden variar según políticas internas o condiciones externas por el mercado financiero, la arquitectura debe soportar acciones como la modificación de reglas y parámetros sin requerir cambios complejos sobre el resto del sistema.

Este concern busca que la plataforma pueda evolucionar de manera flexible, facilitando futuras mejoras o ajustes regulatorios para la incorporación de nuevas funcionalidades sin comprometer la estabilidad general de la aplicación.

# Abordamiento de requisitos relacionados a los concerns

## Seguridad de los datos y prevención ante fraudes

Se definió una solución arquitectónica basada en validaciones automáticas y procesamiento modular de información sensible. El sistema incorpora mecanismos de extracción de datos vía OCR, validación cruzada de la información entre documentos y un cálculo automático del scoring, lo que permite verificar tanto la consistencia como la autenticidad de los antecedentes entregados por el cliente antes de avanzar a las demás etapas del proceso crediticio. 

También se separaron las funcionalidades de validación, procesamiento y evaluación en distintos módulos del sistema, facilitando el control de los datos procesados. Esto busca reducir la dependencia de validaciones manuales y así fortalecer la confiabilidad en el flujo del crédito, y disminuir el riesgo de solicitudes fraudulentas o que sean inconsistentes.

## Rapidez del proceso

Se diseñó una solución enfocada en minimizar la cantidad de interacción manual requerida por el cliente. El sistema incorpora un simulador inteligente que solicita un conjunto reducido de datos clave para generar recomendaciones personalizadas de crédito, además de reutilizar información obtenida automáticamente desde documentos procesados mediante OCR. 

De esta manera, la arquitectura permite reducir la interacción entre el cliente y el sistema, simplificar formularios extensos y acelerar el acceso a ciertos resultados, priorizando tanto la facilidad de uso como la disminución del abandono del flujo crediticio por parte de los usuarios.

## Mantenibilidad y evolución del sistema

Se adoptó una arquitectura modular que separa las funcionalidades como scoring, admisibilidad, simulación y la gestión de los parámetros. Esta organización nos permite modificar ya sean parámetros, fórmulas o criterios de evaluación sin afectar directamente el resto de los módulos del sistema.

Esta separación de responsabilidades favorece a su vez a la reutilización de componentes y simplifica la incorporación de nuevas funcionalidades o cambios que se deriven de ajustes regulatorios o de necesidades del negocio. 

# Trade-offs necesarios en la solución

## Seguridad de los datos y prevención ante fraudes

La incorporación de mecanismos automáticos de validación y procesamiento mejora la seguridad y confiabilidad del sistema, pero introduce una mayor complejidad tanto a nivel técnico como operacional. 

El uso de OCR y las validaciones pueden presentar errores de lectura o inconsistencias, especialmente en documentos de baja calidad, lo que podría afectar la continuidad del flujo automático para el usuario.

Asimismo, el aumento de controles y verificaciones puede incrementar el tiempo de procesamiento de las solicitudes y generar una experiencia menos fluida en comparación con un flujo que requiera de una menor cantidad de validaciones.

 - Riesgos asociados: Existe una dependencia importante de mecanismos automáticos como OCR, lo que puede provocar errores en la extracción o precisión de la información procesada. Además, un exceso de validaciones podría aumentar los tiempos de respuesta del sistema y afectar negativamente la experiencia del usuario.

## Rapidez del proceso

La automatización del ingreso y procesamiento de información mejora considerablemente la usabilidad del sistema y reduce el esfuerzo requerido por parte del cliente. Sin embargo, esta solución aumenta la dependencia a mecanismos automáticos como OCR y procesamiento de datos, los cuales pueden generar errores de interpretación o extracción de información.

Además, al simplificar el flujo y reducir la cantidad de datos solicitados manualmente, el sistema podría requerir validaciones adicionales en etapas posteriores para asegurar la precisión y consistencia de la información utilizada durante la evaluación del crédito.

 - Riesgos asociados: La reducción de información solicitada inicialmente podría generar evaluaciones preliminares menos precisas. Asimismo, errores en el procesamiento automático de datos podría provocar inconsistencias en las recomendaciones entregadas al usuario o afectar la calidad de la evaluación realizada por el sistema.

## Mantenibilidad y evolución del sistema:

Si bien la modularización mejora considerablemente la mantenibilidad y flexibilidad del sistema, también incrementa la complejidad estructural de la arquitectura. La existencia de múltiples componentes independientes genera una  mayor necesidad de coordinación e integración entre módulos, aumentando las interacciones internas requeridas para el correcto funcionamiento del sistema.

Además, puede requerir un mayor esfuerzo de diseño, validación y pruebas para asegurar que la comunicación entre componentes sea consistente, evitando así errores o inconsistencias durante la ejecución del flujo completo del crédito.

 - Riesgos asociados: Una coordinación inadecuada entre módulos podría dificultar la integración y mantenimiento futuro del sistema. Asimismo, cambios realizados en un componente podrían generar efectos indirectos sobre otros procesos relacionados, aumentando la complejidad de evolución y validación de la plataforma.


# Tiempo Empleado

### Estimación del tiempo total de identificación de concerns y trade-offs: 3 horas y 25 min aproximadamente. El detalle del paso a paso de los avances se detalla a continuación:

| Avance | Tiempo aproximado |
|-----------|----------------:|
| Revisión y verificación de los requisitos impuestos por el cliente | 20 min |
| Análisis de las historias de usuario para identificar los principales concerns basándonos en los requisitos ya revisados | 40 min |
| Selección de los tres concerns más relevantes | 25 min |
| Definición de las soluciones arquitectónicas para abordar cada concern seleccionado | 40 min |
| Identificación de los trade-offs y los riesgos asociados | 30 min |
| Redacción de los resultados y revisión de la documentación | 40 min |



### Estimación del tiempo para la iteración de las Historias de Usuario: 2 horas y 45 min aproximadamente. El detalle del paso a paso de los avances se detalla a continuación:

| Avance | Tiempo aproximado |
|-----------|----------------:| 
| Revisión de las historias de usuario | 30 min |
| Evaluación de cada HU respecto a los concerns y las decisiones arquitectónicas | 60 min |
| Identificación de cambios necesarios y actualización de la HU | 30 min |
| Redacción de las justificaciones para mantener o modificar las HUs | 30 min |
| Revisión final de la documentación | 15 min |



