## Plan general de pruebas

El objetivo general de estas pruebas es obtener una métrica de la cantidad de usuarios concurrentes necesarios para que el tiempo de respuesta deje de ser aceptable; por lo tanto, se considerará una cantidad de tiempo de testeo (50 segundos) y límite de respuesta (1 segundo) constante para todos los endpoints. 

Los datos que se ocuparán para el testeo están diseñados para ser válidos, por lo que la respuesta esperada siempre es la adecuada para estos. Esto es para no considerar retrasos por manejo de errores o por rutas alternativas de ejecución.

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

Para esta prueba se consideraron 100 usuarios realizando peticiones continuamente. Con un *Ramp-up period* de 50 segundos, cada 0.5 segundos un usuario nuevo empieza a realizar peticiones.

Como se ve en el gráfico, el tiempo de respuesta aumenta linealmente a medida que pasa el tiempo (y por lo tanto, los usuarios). A los 10 segundos (~20 usuarios) y 20 segundos (~40 usuarios) se puede observar un cambio en el comportamiento; mostrando un quiebre en los que podrían ser los posibles límites del sistema. Desde este punto en adelante, el tiempo aumenta linealmente y a los 40 segundos (~80 usuarios) se llega al límite. Hay peticiones puntuales que tardan mucho más que el resto en su vecindad; esto no se explica por errores de procesamiento.

![grafico](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/051ac813f3030763319e47ae59810762122b0e35/loadtests/test.png)

Nótese que el gráfico fue generado desde los resultados de la prueba, exportados a un csv y trabajados desde Libreoffice Calc. No se utlilizó el visor de la aplicación por problemas de visualización (tenía el tema oscuro mal configurado para QT).

----

**Trabajo realizado y tiempo empleado:**

- *[30 minutos]* Definición de plan de pruebas general.
- *[40 minutos]* Implementación de pruebas a ejecutar en JMeter.
- *[10 minutos]* Ejecución de prueba seleccionada.
- *[30 minutos]* Análisis de resultados y generación de gráfico de tiempo de respuesta.
- *[30 minutos]* Traspaso de resultados a página de wiki.