## HU1: Simulación de crédito personal

- **Escenario representado:** El cliente accede al simulador, ingresa monto, número de cuotas y tasa de interés. El sistema procesa los datos y muestra el detalle. Luego el cliente presiona "Solicitar préstamo" y el sistema lo redirige al formulario de solicitud con los datos precargados.

<img width="100%" height="auto" alt="Diagrama de secuencia" src="https://github.com/user-attachments/assets/bfab2e09-434e-465c-9963-d8ffdf2bb2a4" />

## HU2: Solicitud de préstamo

- **Escenario representado:** El cliente, luego de haber solicitado un crédito, completa el formulario de solicitud con sus datos personales y adjunta la documentación requerida (cédula, liquidaciones, etc). El sistema valida la información y verifica que cumpla con las reglas de admisibilidad. Finalmente, la solicitud se registra en el sistema y se notifica el cliente que quedó en estado de evaluación.

<img width="100%" height="auto" alt="Solicitud" src="https://github.com/user-attachments/assets/b9c3dc2b-29e1-4eb7-b40b-8030fa12408a" />

## HU3: Asignación de scoring a clientes

- **Escenario representado:** El cliente envía su solicitud de préstamo con los datos personales y documentos. El sistema recopila información y consulta fuentes externas como (como DICOM). Con los antecedentes listos, el sistema aplica el modelo de scoring y genera un puntaje entre 1 y 100. Finalmente, el puntaje se asocia al cliente y se guarda en el sistema para que pueda usarse en la evaluación del crédito. 

<img width="100%" height="auto" alt="Asignación de scoring" src="https://github.com/user-attachments/assets/10a105d9-d705-4c30-b50d-9fa1e6102f24" />

## HU4: Modificación de fórmula de reglas de admisibilidad

- **Escenario representado:** Un administrador de riesgos del banco accede a la configuración de la aplicación. El sistema muestra la fórmula actual de admisibilidad - basada en montos, cuotas y tasas de interés - y el administrador modifica y guarda los cambios realizados. El sistema actualiza las reglas de admisibilidad para las nuevas solicitudes que se realicen, registra el cambio en el historial y notifica al administrador que el cambio se realizó correctamente y quedó activa.

<img width="100%" height="auto" alt="Diagrama Secuencia HU 5" src="https://github.com/user-attachments/assets/869fbd46-595b-460f-adb9-3812dcb7c7f9" />

## HU5: Firma digital de contrato

- **Escenario representado:** El cliente luego de tener su préstamo aprobado, accede al servicio de la firma digital. El sistema solicita autenticación mediante biometría facial por ejemplo, y luego de validar la identidad, el sistema envía los documentos del contrato y el pagaré y el cliente realiza la firma electrónica. Luego, estos documentos firmados son almacenados en la carpeta digital y envía una copia al correo del cliente.

<img width="100%" height="auto" alt="Diagrama Secuencia HU 6" src="https://github.com/user-attachments/assets/468c8c7e-d6d6-4287-9744-dbc22860bd76" />
