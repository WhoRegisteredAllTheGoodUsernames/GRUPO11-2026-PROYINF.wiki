# HU1

Endpoint a testear: `/simulacion`.

## Información correcta para simulación

| Inputs | Salida esperada | Contexto de ejecución |
| ------ | --------------- | --------------------- |
| JSON Payload: `{"monto": 10000000, "cuotas": 48, "tasa": 1.4, "seguro": "Desgravamen"}` | La respuesta debe ser una redirección (HTTP Code 302) a `/resultadoSimulacion`. | Al enviar datos de simulación acordados como correctos, el backend debería procesarlos correctamente y entregar la respuesta esperada. Esto se realiza para comprobar que las reglas de correctitud implementadas sean las esperadas. |

## Información incompleta y erronea para simulación

| Inputs | Salida esperada | Contexto de ejecución |
| ------ | --------------- | --------------------- |
| JSON Payload: `{"monto": 5000000, "cuotas": 0, "tasa": 1.4}` | La respuesta debe ser de rechazo (HTTP Code 400), con el texto de la respuesta siendo: `Faltan datos para la simulación`. | Al enviar información de simulación incorrecta (la cantidad de cuotas no puede ser menor o igual a cero) y/o incompleta (falta definir el tipo de seguro), el backend debe ser capaz de identificar el problema responder adecuadamente sin fallos de ejecución. Esto le da un grado de robustez frente a peticiones incorrectas o malintencionadas.|

# HU8

Endpoints a testear: `/simulacion` y `/datos-personales`.

## Flujo completo válido para usuario invitado

| Inputs | Salida esperada | Contexto de ejecución |
| ------ | --------------- | --------------------- |
| JSON Payloads: `datos_personales = {"remuneracionNetaMensual": 1500000, "antiguedadLaboral": 24, "deudaActualTotal": 0, "profesion": "Ingeniero", "genero": "masculino"}` y `datos_simulacion = {"monto": 5000000, "cuotas": 24, "tasa": 1.2, "seguro": "Desgravamen"}` | En secuencia: Al enviar `datos_personales` al endpoint `/datos-personales`, el backend debe responder de forma afirmativa (HTTP Code 200); Al enviar `datos_simulacion` al endpoint `/simulacion`, el backend debe responder de forma afirmativa (HTTP Code 200) y devolver el mismo payload con la key `estado` definida. | Se prueba que el flujo de simulación inteligente funcione en sus etapas principales cuando los datos ingresados son correctos. Se busca verificar que el comportamiento del backend sea adecuado a la información ingresada y comprobar el almacenamiento de la información temporal del usuario en la sesión. |

## Valor incorrecto de remuneración para usuario invitado

| Inputs | Salida esperada | Contexto de ejecución |
| ------ | --------------- | --------------------- |
| JSON Payload: `{"remuneracionNetaMensual": 0, "antiguedadLaboral": 12, "deudaActualTotal": 100000, "profesion": "Técnico", "genero": "femenino"}` | La respuesta debe ser de rechazo (HTTP Code 400) con un json que contiene el par: `"error": "Faltan datos para la simulación"`. | Al enviar información de simulación incorrecta (la remuneración no puede ser menor o igual a cero), el backend debe ser capaz de identificar el problema responder adecuadamente sin fallos de ejecución. Esto le da un grado de robustez frente a peticiones incorrectas o malintencionadas. |