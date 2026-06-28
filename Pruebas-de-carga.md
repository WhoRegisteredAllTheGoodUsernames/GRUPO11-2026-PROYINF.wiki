## Plan general de pruebas

El objetivo general de estas pruebas es obtener una métrica de la cantidad de usuarios concurrentes necesarios para que el tiempo de respuesta deje de ser aceptable; por lo tanto, se considerará una cantidad de tiempo de testeo (50 segundos) y límite de respuesta (1 segundo) constante para todos los endpoints.

Los datos que se ocuparán para el testeo están diseñados para ser válidos, por lo que la respuesta esperada siempre es la adecuada para estos.

Se considerarán 3 endpoints:

- `/simulacion`
- `/datos-personales`
- `/registro`

Para esta iteración sólo se ejecutarán las pruebas para el endpoint `/registro`.

## Parámetros específicos

**Nota:** Para la prueba de registro, se considera un contador para mantener la unicidad de los usuarios y evitar demoras por errores de duplicados. Esto se realiza con una base de datos limpia.

| Endpoint | Datos de petición |
| -------- | ----------------- |
| `/simulacion` | `{"monto": 10000000, "cuotas": 48, "tasa": 1.4, "seguro": "Desgravamen"}` |
| `/datos-personales` | `{"remuneracionNetaMensual": 1500000, "antiguedadLaboral": 24, "deudaActualTotal": 0, "profesion": "Ingeniero", "genero": "masculino"}` |
| `/registro` | `rut=${counter}&pass=${counter}&primer-nombre=Nombre1-${counter}&segundo-nombre=Nombre2-${counter}&apellido-paterno=Apellido1-${counter}&apellido-materno=Apellido2-${counter}&tipo%5B%5D=C&fecha-nacimiento=2026-06-28` |

## Ejecución y resultados
![grafico](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/051ac813f3030763319e47ae59810762122b0e35/loadtests/test.png)