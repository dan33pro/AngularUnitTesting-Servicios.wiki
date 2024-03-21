# Tu primera prueba en Angular
**describe** - define una suite de tests. Una colección de tests. Recibe dos parámetros, un `String `con el nombre de la suite y una `function()` donde se definen los tests.

**it** - define un test en particular. Recibe como parámetro el nombre del test y una función a ejecutar por el test.

**expect** - Lo que esperar recibir ese test. Con **expect** se hace la comprobación del test.

[Tests Unitarios con Jasmine | Coding Potions](https://codingpotions.com/angular-testing)

## AAA
**Arrange (Arreglar):** Se establece el estado inicial, conocida como el sujeto a probar. Aquí se inicializan variables, importaciones. Se crea el ambiente a probar.

**Act (Actuar):** Se generan acciones o estímulos. Se llaman métodos, o se simulan clicks por ejemplo

**Assert (Afirmar):** observar el comportamiento. Los resultados son los esperados. Eje: Que algo cambie, se incremente, o no suceda nada.

# Explorando matchers
1. Esperar si está definido:
```ts
expect( name ).toBeDefined();
expect( name2 ).toBeUndefined();
```
2. Esperar valores booleanos
```ts
expect(1 + 3 === 4).toBeTruthy();
expect(1 + 1 === 3).toBeFalsy();
```
3. Esperar mayor o menor
```ts
expect(5).toBeLessThan(10);
expect(20).toBeGreaterThan(10);
```
4. Esperar un match con un regex:
```ts
expect('123456').toMatch(/123/);
```
5. Esperar que lo contenga un array:
```ts
expect(['apples', 'oranges', 'pears']).toContain('oranges');
```
## Otros ejemplos:
Pueden estar repetidos de los ejemplos anteriores, lista de [Matchers de Jasmine 28.1](https://jestjs.io/docs/using-matchers):
1. Comunes:
```ts
.toBe();
.not.toBe();
.toEqual();
```
2. Veracidad:
```ts
.toBeNull()
.toBeUndefined()
.toBeDefined()
.toBeTruthy() 
.toBeFalsy() 
```
3. Números:
```ts
.toBeGreaterThan(3);
.toBeGreaterThanOrEqual(3.5);
.toBeLessThan(5);
.toBeLessThanOrEqual(4.5);
```
4. Números decimales:
```ts
expect(0.3).toBeCloseTo(0.3)
```
5. Strings:
```ts
.not.toMatch(/I/);
.toMatch(/stop/);
```
6. Arrays:
```ts
.toContain('milk');
```
7. Excepciones:
```ts
myfunction.toThrow(Error);
```

# Reporte de coverage
Para poder generar un reporte de cobertura (más visual y específico) que no estará en modo escucha continua, lo que se debe hacer es correr el siguiente comando en la terminal:
```ts
ng test --no-watch --code-coverage
```
Ahora que se ha generado este coverage podrás ver en tu sistema de carpetas del proyecto una carpeta con el nombre de **coverage**.

Al entrar nos vamos al archivo **index.html**, damos clic derecho, seleccionamos la opción Reveal in Explorer y abrimos el archivo `index.html` en nuestro navegador para ver el reporte gráficamente.

Al ver el reporte podemos darnos cuenta cuantas veces se ha corrido cada prueba unitaria.

## Problemas de las pruebas masivas
Por lo que es recomendable colocar una `fdescribe` para hacer **Focus** a la prueba que se está realizando.

Esto hará que el reporte de cobertura sea más bajo y, por tanto, solo selecciona partes específicas del código.

Si no estuviéramos realizando una prueba de alguna parte de nuestro código con **FOCUS** el reporte de coverge gráfico nos avisa. Por lo que es necesario cubrir todas las posibles pruebas.

***

Para poder forzar una cantidad de pruebas mínima podemos cambiar el archivo de karma y así si no realizamos una cantidad de pruebas mínima el reporte de coverage y el testing nos devolverá un error.

- El cambio en el archivo `karma.conf.js es` el siguiente:
```js
coverageReporter: {
  ...
  check: {
    global: {
      statements: 80,
      branches: 80,
      functions: 80,
      lines: 80
    }
  }
}
```
Al hacer este cambio todas las opciones que te da el reporte de coverage deben superar el **80%** para poder aceptar las pruebas. Eso solo se logra si hacemos la prueba de funcionalidad general es decir sin hacer **FOCUS** en componentes específicos.

# Mocha Report
1. Instalar Mocha Report:
```bash
npm i karma-mocha-reporter --save-dev
```
2. Agregar en `karma.conf.js` en plug-ins:
```js
require('karma-mocha-reporter')
```

3. Cambiar `reporters` a:
```js
reporters: ['mocha'],
```
