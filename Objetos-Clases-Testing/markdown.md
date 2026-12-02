# Objetos y estructuras de datos

Los objetos nos ayudan a guardar un conjunto de datos que están relacionados, como las características de un coche. Estas buenas prácticas nos permitirán tener un código más legible y fácil de comprender.

## Índice

- [Utilizar getters y setters (Encapsulación)](#utilizar-getters-y-setters-encapsulación)
- [Utilizar atributos y métodos privados (Clausura)](#utilizar-atributos-y-métodos-privados-clausura)

## Utilizar getters y setters (Encapsulación)

Es mejor usar getters y setters que acceder directamente a las propiedades de un objeto porque nos permite:

- No tener que mirar en cada sitio si la propiedad del objeto existe o es válida; la propia lógica del getter o setter lo administra.
- Ocultar cómo están organizados los datos por dentro.
- Usar lazy load (carga diferida) en caso de recoger datos pesados, como los de una base de datos, para cargarlos solo cuando se piden.

❌ Código erróneo
```javascript
const producto = {
  nombre: "Teclado",
  precio: 50
};

const nuevoPrecio = -20;
if (nuevoPrecio >= 0) {
  producto.precio = nuevoPrecio;
} else {
  console.error("El precio no puede ser negativo");
}
```

✅ Código correcto
```javascript
class Producto {
  #nombre;
  #precio;

  constructor(nombre, precio) {
    this.#nombre = nombre;
    this.#precio = precio;
  }

  get precio() {
    return `${this.#precio}€`;
  }

  set precio(nuevoPrecio) {
    if (nuevoPrecio < 0) {
      console.error("El precio no puede ser negativo");
      return;
    }
    this.#precio = nuevoPrecio;
  }
}

const teclado = new Producto("Teclado", 50);
teclado.precio = -20; // El setter lo bloquea automáticamente
teclado.precio = 45;  // Cambio válido
console.log(teclado.precio); // Muestra: "45€"
```

## Utilizar atributos y métodos privados (Clausura)

Hacer privados los datos internos de un objeto mediante clausuras es importante para protegerlos y evitar accidentes o cambios no autorizados desde fuera:

- Impide que otras partes del programa modifiquen un atributo por error.
- Obliga a interactuar con el objeto únicamente a través de los métodos públicos que nosotros controlemos.

❌ Código erróneo
```javascript
const cuenta = {
  titular: "Carlos",
  saldo: 100
};

cuenta.saldo = -500;
```

✅ Código correcto
```javascript
function crearCuenta(titular, saldoInicial) {
  
  let saldo = saldoInicial;

  return {
    obtenerSaldo() {
      return saldo;
    },
    ingresar(cantidad) {
      if (cantidad > 0) {
        saldo += cantidad;
      }
    }
  };
}

const miCuenta = crearCuenta("Carlos", 100);
miCuenta.ingresar(50);
console.log(miCuenta.obtenerSaldo()); // Muestra: 150
// miCuenta.saldo -> undefined (está protegido)
```

---

[⬆️ Volver arriba](#objetos-y-estructuras-de-datos)