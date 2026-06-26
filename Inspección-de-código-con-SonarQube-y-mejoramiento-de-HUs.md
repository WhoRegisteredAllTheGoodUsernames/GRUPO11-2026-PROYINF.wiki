# Inspección inicial

Al realizar la inspección inicial, la mayoria de los issues eran de severidad **moderada** y relacionados a la mantenibilidad del código; sin embargo, para la corrección inicial se priorizaron los errores de severidad **bloqueante** y **alta**:

![sumario-inicial](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/a3645f615a966f7d601d489747c70d4d9bb335b3/inspections/sumario.png)

- Declaración explícitas de constantes para código SQL en javascript (en los archivos donde se utilizaban, no solo este).

![issue1](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/a3645f615a966f7d601d489747c70d4d9bb335b3/inspections/proyecto-backend-src-db-crearObtenerScoring-js.png)

- Manejo de exepción por tipo incorrecto de entrada en generador de documentos.

![issue2](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/a3645f615a966f7d601d489747c70d4d9bb335b3/inspections/proyecto-Test_PDFS-nuevo_generador-py.png)

Además de esto, se resolvió un issue de mantenibilidad que implicaba reducir la complegidad cognitiva de la declaración de la función de scoring.

# Mejoramiento de HUs e issues nuevos

Después de realizar los cambios y volver a ejecutar el análisis, se obtuvo un nuevo issue a partir de las correcciones:

![sumario-nuevo](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/70e2e5ba507ab11e3b511a5722f107b7dbf4e33a/inspections/sumario.png)

- El uso de una condición negada con un condicional if-else puede ser confiuso, así que se quitó la negación.

![issue3](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/70e2e5ba507ab11e3b511a5722f107b7dbf4e33a/inspections/proyecto-backend-src-controllers-aplicarScoring-js.png)

# Versión final

Una vez arreglado el último issue, el análisis siguiente no reportó nuevos:

![sumario-nuevo](https://github.com/WhoRegisteredAllTheGoodUsernames/GRUPO11-2026-PROYINF/blob/785985fba52709c49562e28c4ed0034c0d2a4dab/inspections/sumario.png)