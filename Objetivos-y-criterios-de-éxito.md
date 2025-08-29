# **Objetivo general**: 
- Lanzar una aplicación web que sea portable a aplicación móvil y que digitalice la parte crítica del proceso de petición de un préstamo de consumo.
# **Objetivos por funciones específicas**:
##**Modelo de Scoring**
- Se definen las variables principales para aplicar el modelo, como también los valores a producir y los rangos en que se clasifican (o de admisión).
##**Reglas de Admisibilidad**
- Se definen las reglas de admisibilidad para un cliente de crédito.
# **Objetivos por etapas**:
##**Simulación**
- Implementar la vista de simulación, con los parámetros de monto, cuotas, mes de primer pago, días de pago, opción de seguro frente a deuda por muerte (con o sin seguro). Implementar la vista de resultados con (aparte de los parámetros anteriores) el monto líquido, valor de cuota, tasa de interés mensual y anual, valor de impuestos, gastos notariales, monto y costo total del crédito. Al aceptar la simulación, lleva a la solicitud.
##**Solicitud**
- Muestra la vista de formulario para ingresar los datos del cliente: Nombre completo (campos separados por partes), rut, número de documento, fecha de nacimiento, género, etc. Una vez completados, pedir foto por ambos lados del carnet, y liquidaciones de remuneración. Aplica las reglas de admisibilidad para permitir el envío de la solicitud.
##**Evaluación**
- De forma interna, obtiene los datos de DICOM y CCS de la persona, y les aplica el modelo de Scoring junto con la información de la solicitud. Muestra al usuario una notificación por correo y la aplicación con el resultado de la evaluación. Si se aprueba, lleva a la firma.
##**Firma**
- En la vista de firma, se pide la autenticación por biometría facial y clave única al usuario; después, lleva al servicio de firma digital avanzada para firmar el contrato de préstamos y pagaré. Una vez realizadas las dos etapas, almacena en la base de datos del sistema los documentos generados y envía una copia por correo al cliente.
##**Cobranza**
- Una semana antes del vencimiento de la cuota actual pendiente, se envían mensajes al correo del cliente con recordatorios de pago, acceso al portal de pago u otros métodos. Si la cuota está vencida, envía mensajes todos los días con la misma información, además del cobro por mora.
 