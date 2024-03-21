# Jest vs. Jasmine: entornos de testing para Angular
Jasmine: es un framework de pruebas Karma: es un test runner (corre las pruebas)

Karma corre por detrás, por lo que solo debemos poner atención en Jasmine donde escribiremos las pruebas.

El framework más famoso de pruebas actualmente es Jest.

## ¿Por qué no se hacen las pruebas en Jest?
Angular viene pre configurado para hacer las pruebas en Jasmine por lo que no se deben preocupar por nada.

Angular maneja muchos patrones por sí mismo, por ejemplo con un comando puedes instalar una PWA (progressive web app) o puedes configurar un service side rendering.

En framework de testing manejan la misma estructura por lo que no hay que preocuparse del framework a utilizar. En especial cuando hablamos de código JS.

Para poder iniciar seguiremos los siguientes pasos

1. Crear un proyecto nuevo de Angular:
> Verifica si tienes instalado el CLI de Angular `ng --version`
```bash
ng new ng-testing-services
```
2. Ingresamos al proyecto y lo abrimos en visual studio code

Nos vamos a fijar en archivos que no nos habíamos fijado previamente

**karma.config.js:** Es la configuración del test running, por eso tiene un paquete para Jasmine y uno para Chrome, debido a que las pruebas se realizan contra un navegador, por lo que karma lanza las pruebas contra un navegador. Cabe resaltar que se puede cambiar de navegador.

Karma automáticamente va a leer todos los archivos **.spec.ts** porque son especificaciones de como ese servicio o componente debería funcionar. Aquí se puede encontrar varias pruebas que ya corren

## Como correr pruebas

1. Vamos a la terminal y corremos el siguiente comando
```bash
ng test
```
2. Posteriormente, observamos las pruebas corridas en karma

2.1. WSL
Si estamos en **WSL** dentro de Windows es necesario instalar la versión estable más reciente de Google Chrome y hacer unos cambios en el archivo karme.conf.js

dentro del terminar de WSL con el usuario root corremos los siguientes códigos uno por uno:

```bash
sudo apt update && sudo apt -y upgrade && sudo apt -y autoremove
```

```bash
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
```
```bash
sudo apt -y install ./google-chrome-stable_current_amd64.deb
```
```bash
google-chrome --version
```
3. Cambiamos el código de `karma.conf.js`
```js
browsers: ['ChromeHeadless']
```
4. Corremos las pruebas y visualizamos si funciona.