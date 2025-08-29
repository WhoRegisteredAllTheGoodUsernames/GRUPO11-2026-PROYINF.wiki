**Nota:** Nuestra implementación no considera el soporte de clientes empresa (es decir: sólo soportará clientes que son personas naturales), por lo que sería omitido dentro del desarrollo y planeamiento; sin embargo, por temas de escalabilidad, se podría considerar a futuro.

# Objetivo

## Objetivo general: 
- Lanzar una aplicación web que sea portable a aplicación móvil y que digitalice la parte crítica del proceso de petición de un préstamo de consumo.

## Objetivos por funciones específicas:
### Modelo de Scoring
- Se definen las variables principales para aplicar el modelo, como también los valores a producir y los rangos en que se clasifican (o de admisión).

### Reglas de Admisibilidad
- Se definen las reglas de admisibilidad para un cliente de crédito.

## Objetivos por etapas:
### Retroalimentación
- Se implmementa la vista de retroalimentación, que permite enviar una calificación de la aplicación junto con una reseña o cometario a nombre del cliente.

### Simulación
- Implementar la vista de simulación, con los parámetros de monto, cuotas, mes de primer pago, días de pago, opción de seguro frente a deuda por muerte (con o sin seguro). Implementar la vista de resultados con (aparte de los parámetros anteriores) el monto líquido, valor de cuota, tasa de interés mensual y anual, valor de impuestos, gastos notariales, monto y costo total del crédito. Al aceptar la simulación, lleva a la solicitud.

### Solicitud
- Muestra la vista de formulario para ingresar los datos del cliente: Nombre completo (campos separados por partes), rut, número de documento, fecha de nacimiento, género, etc. Una vez completados, pedir foto por ambos lados del carnet, y liquidaciones de remuneración. Aplica las reglas de admisibilidad para permitir el envío de la solicitud.

### Evaluación
- De forma interna, obtiene los datos de DICOM y CCS de la persona, y les aplica el modelo de Scoring junto con la información de la solicitud. Muestra al usuario una notificación por correo y la aplicación con el resultado de la evaluación. Si se aprueba, lleva a la firma.

### Firma
- En la vista de firma, se pide la autenticación por biometría facial y clave única al usuario; después, lleva al servicio de firma digital avanzada para firmar el contrato de préstamos y pagaré. Una vez realizadas las dos etapas, almacena en la base de datos del sistema los documentos generados y envía una copia por correo al cliente.

### Cobranza
- Una semana antes del vencimiento de la cuota actual pendiente, se envían mensajes al correo del cliente con recordatorios de pago, acceso al portal de pago u otros métodos. Si la cuota está vencida, envía mensajes todos los días con la misma información, además del cobro por mora.

# Criterios de éxito
## Criterio general:
- Una vez digitalizados los componentes críticos para el proceso de petición de un crédito de consumo, se lanza la aplicación web.

## Criterios por funciones específicas:
### Modelo de Scoring
- Utilizando los valores, calcula el puntaje correspondiente. Dependiendo del puntaje, determina si el crédito se acepta o no.

### Reglas de admisibilidad
- Verifica que los valores ingresados sean consistentes con las reglas de admisibilidad. Si alguno o más falla, rechaza el crédito. 

## Criterios por etapas:
### Retroalimentación
- La vista permite enviar una calificación de la aplicación junto con una reseña. Las reseñas identifican al cliente y la fecha en que se realizaron.

### Simulación
- Permite al cliente ingresar los valores para la simulación, verifica que estos sean correctos. Acorde a los valores, calcula las variables resultantes para el crédito. Permite al usuario usar los valores simulados para la solicitud.

### Solicitud
- Permite al cliente ingresar sus datos personales, verificando la correctitud de estos. Solicita una foto del carnet por ambos lados que cumpla con los requisitos para una correcta verificación digital. Pide las liquidaciones de remuneración de los últimos 12 meses. Verifica los datos y documentos con las reglas de admisibilidad, y de ser aprobados, permite la evaluación de estos.

### Evaluación
- Obtiene los datos de DICOM y CSS del cliente. Utiliza los datos anteriores y los de la solicitud como valores para el modelo de Scoring y calcula el resultado. Si el resultado es aceptado, se notifica la aceptación de la solicitud por correo o dentro del portal.

### Firma
- Autentica al cliente con biometría facial y clave única. Una vez autenticado, lleva a realizar la firma digital avanzada del contrato de préstamos y pagaré. Una vez firmados, almacena los documentos y envía copias de estos al correo del cliente.

### Cobranza
- Realiza chequeo diario de la última cuenta a pagar o vencida. A una semana del cobro, y el mismo día, envía un correo con el recordatorio de pago, instrucciones y acceso al portal de pago o métodos alternativos. Si hay una cuota vencida, envía correos cada día con la misma información, además del cargo por mora.




