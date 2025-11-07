**Nota 1**: Todas son relativas a la dirección del backend, por defecto `localhost:3000`.

**Nota 2**: Las descripciones siguen el formato:
  - `ruta`: Uso/función
    - `parámetro`: Descripción del parámetro

# Servicios
 - `POST /registro`: Registra el usuario
   - `rut`: Rut del usuario con el dígito verificador incluido en formato numérico, k se reemplaza por 0
   - `pass`: Contraseña para la cuenta del usuario
   - `primer-nombre`: Primer nombre del usuario
   - `segundo-nombre`: (Puede estar vacío) Segundo nombre del usuario
   - `apellido-materno`: Apellido materno del usuario
   - `apellido-paterno`: (Puede estar vacío) Apellido paterno del usuario
   - `tipo`: Si el usuario es cliente (valor 'C') o bancario ('B')
   - `fecha-nacimiento`: Fecha de nacimiento del usuario
 - `POST /login`: Permite iniciar sesión y establecer el parámetro de conexión `req.session.user`
   - `rut`: Rut del usuario
   - `pass`: Contraseña de la cuenta del usuario
 - `POST /logout`: Cierra la sesión del usuario destruyendo `req.session.user`
 - `POST /mod_scoring`: Permite modificar la función de scoring actual reemplazándola por una nueva que será aplicada a las siguientes simulaciones
   - `funcion`: Cadena con la función de scoring. Es lineal y tiene la forma ej: "20monto-numero_cuotas". Permite las variables "monto", "numero_cuotas", "tasa_interes" y "seguro"
 - `GET /mod_scoring`: Obtiene la cadena de la última función de scoring creada o "" si no hay
 - `POST /simulacion`: Permite guardar y procesar una simulación de préstamo
   - `monto`: Monto del préstamo
   - `cuotas`: Cuotas de pago
   - `mes-pago`: Mes de inicio de pago
   - `dia-pago`: Días en que se paga la cuota
   - `seguro`: Tipo de seguro, puede ser "Desgravaren" o "Nada"
   - `tasa`: Tasa de interés aplicada al préstamo
 - `GET /resultadosSimulacion`: Retorna los resultados de la última simulación hecha (guardada en `req.session`)
 - `GET /solucitud/<idSimulacion>`: Obtiene los datos de una simulación asociada con el cliente (identificado con `req.session.user`)
   - `idSimulacion`: El id de la simulación a consultar
 - `GET /solucitud/<idSimulacion>/datos`: Obtiene los datos del cliente (identificado con `req.session.user`) al que está asociado una solicitud
   - `idSimulacion`: El id de la simulación a consultar
 -  `POST /solucitud/<idSimulacion>/datos`: Actualiza los datos del cliente (identificado con `req.session.user`), incluyendo scoring actual, al que está asociado cierta simulación
    - `idSimulacion`: El id de la simulación a consultar
    - `salario`: Salario del cliente
    - `rubro`: Rubro del cliente
    - `genero`: Género del cliente, admite los valores "F", "M" y "X"
    - `email`: Correo del cliente
    - `telefono`: Teléfono del cliente
 - `GET /solucitud/<idSimulacion>/confirmar`: Retorna los datos de la simulación y el scoring del cliente (identificado con `req.session.user`) que se ocupó para verificar la aprobación del préstamo
   - `idSimulacion`: El id de la simulación a consultar
 - `POST /solucitud/<idSimulacion>/confirmar`: Verifica que el cliente (identificado con `req.session.user`) tenga el scoring requerido para aprobar la simulación y obtener el préstamo, guarda el estado de aprobación y lo retorna
   - `idSimulacion`: El id de la simulación a consultar
