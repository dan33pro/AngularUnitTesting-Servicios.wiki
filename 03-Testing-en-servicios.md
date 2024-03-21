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

	private value = 'my value';

  constructor() { }

  getValue() {
    return this.value;
  }

  setValue (value: string) {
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

4. Con estos conceptos nuestras pruebas quedarían así:
```ts
import { ValueService } from './value.service';

fdescribe('ValueService', () => {
  let service: ValueService;
  
  beforeEach(() => {
    service = new ValueService();
  });

  it('should be create', () => {
    expect(service).toBeTruthy();
  });

  describe('Test for getValue', () => {
    // AAA
    it('Should return "my value"', () => {
      expect(service.getValue()).toBe('my value');
    });
  });

  describe('Test for setValue', () => {
    // AAA
    it('Should change the value', () => {
      expect(service.getValue()).toBe('my value');
      service.setValue('change');
      expect(service.getValue()).toBe('change');
    });
  });

  describe('Test for getPromiseValue', () => {
    // AAA
    it('Should return "promise value" from promise', (doneFn) => {
      service.getPromiseValue()
      .then((value) => {
        // assert
        expect(value).toBe('promise value');
        doneFn();
      });
    });

    it('Should return "promise value" from promise using async', async () => {
     const rta = await service.getPromiseValue();
     expect(rta).toBe('promise value');
    });
  });
});
```
 
# Servicios con dependencias

