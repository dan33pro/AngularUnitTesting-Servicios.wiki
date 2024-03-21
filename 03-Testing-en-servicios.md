# Pruebas unitarias para servicios
1. Creamos un servicio:
```bash
ng g s services/value
```
2. Vamos a agregar algunas cosas para testear en nuestro `.ts`:
```ts
import { Injectable } from '@angular/core';
import { of } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class ValueService {

  private value = 'My var';

  constructor() { }

  getValue() {
    this.value;
  }

  setValue(value: string) {
    this.value = value;
  }

  getPromiseValue() {
    return Promise.resolve('promise value');
  }

  getObservableValue() {
    return of('observable value');
  }
}
```
3. Ahora en nuestro `.spec.ts` vamos a remover algunas de las ayudas de **Angular** por ahora:
```ts
import { ValueService } from './value.service';

describe('ValueService', () => {
  let service: ValueService;
});
```
## Aclaraciones
Cada llamado a `it` es una prueba donde cada llamado a `it` debería de ser independiente de los otros, para que no afecte el comportamiento entre las pruebas.

Además, `beforeEach` nos permite preparar nuestro entorno para que este sea independiente antes de cada prueba.

4. 
 