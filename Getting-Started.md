### Componente de Frontend

Todos los componentes Frontend de cualquier framework siguen los siguiente conceptos y flujo de ejecución  


![Untitled](https://github.com/user-attachments/assets/25d9ddc4-8fb9-4b86-aca2-2083021285d3)

### **Props - entrada de datos (padre a hijo)**

Los datos que recibe el componente hijo desde el padre

- En **React** se llaman props
- En **Angular** se llaman  @Input()
- Los props cambiar la template pero desde fuera del componente


 
**React** 
```html
<div name=”props”></div>
```

**Angular**

```html
 <div [name]=”name”></div>
```

## State

El estado cambio la template, pero dentro del componente

- En **React** seria el hook **UseState**
- En **Angular por defecto las propiedades o miembros de la clase ya son reactivos, angular por defecto hace re-render al componente del DOM real al detectar cambios.**

### Eventos - salida de datos (hijo a padre)

Se refiere a comunicar el componente padre con el componente hijo, disparando data del componente hacia arriba para que el padre lo maneje y cambie sus props

- En **React** serian los callback
- En **Angular** seria un Event Emitter

# Estado local

En angular todas las mutaciones que del componente se hacen atreves de funciones, que son métodos de la clase de typescript, es decir las propiedades en angular ya son por defecto reactivas, no es necesario el uso de procedimientos como **useState**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})

export class AppComponent {
  counter = 0;

  count() {
    this.counter++;
  }

}

 <p>{{counter}}</p>

<button (click)="count()">contar</button>
```