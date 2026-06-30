# Inspección inicial

Al realizar la inspección inicial, la mayoria de los issues eran de severidad **moderada** y relacionados a la mantenibilidad del código; sin embargo, para la corrección inicial se priorizaron los errores de severidad **bloqueante** y **alta**:

![sumario-inicial](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/a3645f615a966f7d601d489747c70d4d9bb335b3/inspections/sumario.png)

- Declaración explícitas de constantes para código SQL en javascript (en los archivos donde se utilizaban, no solo este).

![issue1](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/a3645f615a966f7d601d489747c70d4d9bb335b3/inspections/proyecto-backend-src-db-crearObtenerScoring-js.png)

- Manejo de exepción por tipo incorrecto de entrada en generador de documentos.

![issue2](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/a3645f615a966f7d601d489747c70d4d9bb335b3/inspections/proyecto-Test_PDFS-nuevo_generador-py.png)

Además de esto, se resolvió un issue que implicaba reducir la complegidad cognitiva de la declaración de la función de scoring.

## Respecto a la severidad

En este caso se abordaron issues relacionados a la mantenibilidad del código de severidad **bloqueante** y **alta**. Según la documentación de [SonarQube](https://docs.sonarsource.com/sonarqube-cloud/standards/managing-rules/rules#software-quality-severities), estos se pueden interpretar de la siguiente manera:

- **Bloqueante**: Se asigna a problemas que deberían ser solucionados lo antes posible por la alta posibilidad de generar consecuencias graves. En este caso, aplicado a la declaración explícita de una constante o el contexto de una variable; la consecuencia podría ser la sobreescritura accidental del valor correcto para la variable, generando pposibles errores de ejecución y seguridad.
- **Alta**: Se asigna a los problemas que pueden generar consecuencias severas, por lo que deben ser solucionados pronto, pero no son tan prioritarios como **Bloqueante**. El código afectado era un manejo de exepciones sobre-generalizado, cuando esto no corresponde por el propósito del código; por lo tanto, puede causar que las excepciones que no deberían ser atrapadas por el bloque, pueden ser ocultadas y manejadas de forma incorrecta.

# Mejoramiento de HUs e issues nuevos

Después de realizar los cambios y volver a ejecutar el análisis, se obtuvo un nuevo issue a partir de las correcciones:

![sumario-nuevo](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/70e2e5ba507ab11e3b511a5722f107b7dbf4e33a/inspections/sumario.png)

- El uso de una condición negada con un condicional if-else puede ser confiuso, así que se quitó la negación.

![issue3](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/70e2e5ba507ab11e3b511a5722f107b7dbf4e33a/inspections/proyecto-backend-src-controllers-aplicarScoring-js.png)

# Versión final

Una vez arreglado el último issue, el análisis siguiente no reportó nuevos:

![sumario-nuevo](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/785985fba52709c49562e28c4ed0034c0d2a4dab/inspections/sumario.png)

----

**Trabajo realizado y tiempo empleado:**

- *[10 minutos]* Ejecución de análisis inicial y selección de issues a abordar.
- *[30 minutos]* Implementación de cambios para resolución de issues y testeo.
- *[5 minutos]* Ejecución de análisis posterior.
- *[20 minutos]* Implementación de correciones a cambios iniciales.
- *[5 minutos]* Ejecución de análisis final.
- *[30 minutos]* Descripción de resultados en página de wiki.