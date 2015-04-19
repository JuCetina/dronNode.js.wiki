Bienvenido al wiki de dronNode.js!

1. Para utilizar este código debes instalar node.js de https://nodejs.org/

2. En la consola, dentro de la carpeta del proyecto instalar express y la librería para controlar el Dron

<p>npm install express</p>
<p>npm install ar-drone</p>

3. El Dron genera una red wifi, nos debemos conectar a ella.

4. Correr en consola el archivo server.js (debemos estar ubicados dentro de la carpeta del proyecto)

node server.js

5. Abrir opciones.html en el navegador así:

127.0.0.1:8080

**Al dar click en los links de opciones.html se pueden ver en consola los mensajes que tienen que ver con la acción que estamos realizando y el estado actual de la batería del Dron.