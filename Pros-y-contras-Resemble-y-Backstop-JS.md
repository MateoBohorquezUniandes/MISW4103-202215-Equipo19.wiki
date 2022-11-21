# Pros y contras de Resemle JS

| Pros | Contras |
|----|-----------|
|  Se puede hacer comparación entre dos imagenes | No tiene una interfaz para ver reportes|
|  Se puede reducir el area que se va a comparar mediante pixeles   | |
|  Se puede especificar partes de la imagen de la comparacion indicando un color en rgb | |
|   | |
# Pros y contras de Backstop

| Pros | Contras |
|----|-----------|
| Pruebas en Chrome modo headless | Se tiene que especificar los escenarios en el archivo json para que se puedan generar las imágenes a comparar |
| Ejecución de scripts de pruebas con Playwright y Puppeteer | No permite colocar imágenes y que solo sean comparadas |
| Fácil de usar y la comparación de imágenes se realiza de una manera rápida | En la definición del escenario, se tiene como regla tomar el primer selector que encuentre en pantalla, ejemplo: si se tiene un listado de elementos "a", solo tomará y trabajará con el primero |
| Tiene un módulo para administrar escenarios de pruebas exitosos o fallidos | Cuando se define el escenario se asume que los selectores serán igual en la versión "x" y "x + 1", el cual el diseño debería ser así, sin embargo hay ocasiones donde el selector cambia entre las versiones que se están evaluando |
| Escritura de escenarios en formato json | |
| Interfaz grafica con funcionalidades precisas que permiten visualizar el reporte y las diferencias entre las imágenes | |