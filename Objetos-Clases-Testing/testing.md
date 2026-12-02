# Testing

El testing consiste en escribir pequeños programas que comprueban que nuestro código hace lo que debe. Es importante mantener el código de los tests al día, ya que actúa como una red de seguridad que permite refactorizar y añadir funcionalidades sin miedo a romper el código existente.

## Índice

- [Las 3 leyes del TDD](#las-3-leyes-del-tdd)
- [Estructura de un test: Arrange, Act, Assert](#estructura-de-un-test-arrange-act-assert)
- [Un único concepto por test](#un-único-concepto-por-test)
- [Tests legibles con funciones auxiliares](#tests-legibles-con-funciones-auxiliares)
- [Los 5 principios F.I.R.S.T.](#los-5-principios-first)
  - [Fast (rápidos)](#fast-rápidos)
  - [Independent (independientes)](#independent-independientes)
  - [Repeatable (repetibles)](#repeatable-repetibles)
  - [Self-validating (autovalidables)](#self-validating-autovalidables)
  - [Timely (oportunos)](#timely-oportunos)

---

## Las 3 leyes del TDD

**TDD** (*Test-Driven Development*) consiste en escribir primero el test y después el código. Se resume en tres leyes:

1. No escribir código de producción hasta tener un test que falle.
2. No escribir más test del necesario para que falle.
3. No escribir más código de producción del necesario para que el test pase.

Así se trabaja en ciclos muy cortos: el test falla, escribimos lo mínimo para que pase y limpiamos el código.

**Ejemplo:** construir `esMayorDeEdad` paso a paso.

```js
// Ciclo 1: el test falla (la función aún no existe)
test("a los 18 años se es mayor de edad", () => {
  assert.strictEqual(esMayorDeEdad(18), true);
});

// Código mínimo para que pase
function esMayorDeEdad(edad) {
  return true;
}

// Ciclo 2: nuevo test, falla porque siempre devuelve true
test("a los 17 años no se es mayor de edad", () => {
  assert.strictEqual(esMayorDeEdad(17), false);
});

// Código mínimo para que pasen los dos
function esMayorDeEdad(edad) {
  return edad >= 18;
}
```

[Volver arriba](#testing)

---

## Estructura de un test: Arrange, Act, Assert

Todo test debería tener tres partes, siempre en este orden:

- **Arrange:** preparar los datos.
- **Act:** ejecutar una única acción.
- **Assert:** comprobar el resultado.

**❌ Código erróneo:**
```js
// Nombre poco claro y todo mezclado en una sola línea
test("test 1", () => {
  const c = new Carrito(); c.agregar("Libro", 10, 2); c.agregar("Lápiz", 1.5); assert.strictEqual(c.total(), 21.5);
});
```

**✅ Código correcto:**
```js
test("el total suma el precio por la cantidad de cada producto", () => {
  // Arrange
  const carrito = new Carrito();
  carrito.agregar("Libro", 10, 2);
  carrito.agregar("Lápiz", 1.5);

  // Act
  const total = carrito.total();

  // Assert
  assert.strictEqual(total, 21.5);
});
```

[Volver arriba](#testing)

---

## Un único concepto por test

Cada test debe comprobar un solo concepto. Así, cuando falla, su nombre indica qué ha fallado sin que tengamos que abrir el código.

**❌ Código erróneo:**
```js
// Tres conceptos distintos en un solo test
test("testSumarMeses", () => {
  const treintaYUnoDeMayo = fecha("2024-05-31");
  assert.strictEqual(comoTexto(sumarMeses(treintaYUnoDeMayo, 1)), "2024-06-30");
  assert.strictEqual(comoTexto(sumarMeses(treintaYUnoDeMayo, 2)), "2024-07-31");
  assert.strictEqual(comoTexto(sumarMeses(fecha("2024-01-31"), 1)), "2024-02-29");
});
```

Si falla la primera aserción, el test se detiene y no sabremos si las otras funcionan.

**✅ Código correcto:**
```js
test("si el mes siguiente tiene 30 días, el 31 pasa a ser 30", () => {
  const resultado = sumarMeses(fecha("2024-05-31"), 1);
  assert.strictEqual(comoTexto(resultado), "2024-06-30");
});

test("dos meses después, si el mes tiene 31 días, se mantiene el 31", () => {
  const resultado = sumarMeses(fecha("2024-05-31"), 2);
  assert.strictEqual(comoTexto(resultado), "2024-07-31");
});

test("en febrero de un año bisiesto el 31 pasa a ser 29", () => {
  const resultado = sumarMeses(fecha("2024-01-31"), 1);
  assert.strictEqual(comoTexto(resultado), "2024-02-29");
});
```

[Volver arriba](#testing)

---

## Tests legibles con funciones auxiliares

Las funciones auxiliares son pequeñas funciones de apoyo, que se extraen del cuerpo del test, para ocultar detalles irrelevantes y resaltar la intención.

**❌ Código erróneo:**
```js
test("testListadoDePaginasEnXml", () => {
  const paginas = ["PaginaUno", "PaginaUno.Hija", "PaginaDos"];
  const peticion = { recurso: "raiz", consulta: "tipo:paginas" };
  const respuesta = responderListado(paginas);
  const xml = respuesta.cuerpo;

  assert.strictEqual(respuesta.estado, 200);
  assert.strictEqual(respuesta.tipo, "text/xml");
  assert.ok(xml.includes("<nombre>PaginaUno</nombre>"));
  assert.ok(xml.includes("<nombre>PaginaDos</nombre>"));
});
```

**✅ Código correcto:**
```js
// Funciones auxiliares
function crearPaginas(...nombres) { /* ... */ }
function pedirListado() { /* ... */ }
function comprobarQueLaRespuestaEsXml() { /* ... */ }
function comprobarQueLaRespuestaContiene(...fragmentos) { /* ... */ }

test("el listado de páginas se devuelve en XML", () => {
  crearPaginas("PaginaUno", "PaginaUno.Hija", "PaginaDos");

  pedirListado();

  comprobarQueLaRespuestaEsXml();
  comprobarQueLaRespuestaContiene("<nombre>PaginaUno</nombre>", "<nombre>PaginaDos</nombre>");
});
```

[Volver arriba](#testing)

---

## Los 5 principios F.I.R.S.T.

Un buen test cumple cinco características: **F**ast, **I**ndependent, **R**epeatable, **S**elf-validating y **T**imely.

### Fast (rápidos)

Los tests deben ejecutarse rápido; si no, nadie los ejecuta a menudo. Lo lento (red, base de datos, esperas) se sustituye por una versión falsa.

**❌ Código erróneo:**
```js
// Espera 2 segundos de verdad cada vez que se ejecuta
test("carga el usuario", async () => {
  const usuario = await cargarUsuario(7);
  assert.strictEqual(usuario.nombre, "Usuario 7");
});
```

**✅ Código correcto:**
```js
// Sustituimos la espera por una función falsa
test("carga el usuario", async () => {
  const sinEspera = async () => {};

  const usuario = await cargarUsuario(7, sinEspera);

  assert.strictEqual(usuario.nombre, "Usuario 7");
});
```

### Independent (independientes)

Un test no debe depender de otro: cada uno debe poder ejecutarse solo y en cualquier orden.

**❌ Código erróneo:**
```js
// Los dos tests comparten el mismo carrito
const carritoCompartido = new Carrito();

test("agregar un libro", () => {
  carritoCompartido.agregar("Libro", 10);
  assert.strictEqual(carritoCompartido.total(), 10);
});

test("agregar un lápiz", () => {
  carritoCompartido.agregar("Lápiz", 2);
  assert.strictEqual(carritoCompartido.total(), 12); // solo funciona si el anterior se ejecutó antes
});
```

**✅ Código correcto:**
```js
// Cada test crea su propio carrito
test("agregar un libro", () => {
  const carrito = new Carrito();
  carrito.agregar("Libro", 10);
  assert.strictEqual(carrito.total(), 10);
});

test("agregar un lápiz", () => {
  const carrito = new Carrito();
  carrito.agregar("Lápiz", 2);
  assert.strictEqual(carrito.total(), 2);
});
```

### Repeatable (repetibles)

Un test debe dar el mismo resultado en cualquier entorno y a cualquier hora. Lo que cambia (la hora, valores aleatorios, la red) se recibe como parámetro para controlarlo desde el test.

**❌ Código erróneo:**
```js
function saludar() {
  return new Date().getHours() < 12 ? "Buenos días" : "Buenas tardes";
}

// El resultado depende de la hora a la que se ejecute
test("saluda", () => {
  assert.strictEqual(typeof saludar(), "string"); // solo podemos comprobar que devuelve "algo"
});
```

**✅ Código correcto:**
```js
// La hora se recibe por parámetro (por defecto, la actual)
function saludar(ahora = new Date()) {
  return ahora.getHours() < 12 ? "Buenos días" : "Buenas tardes";
}

test("por la mañana saluda con buenos días", () => {
  const manana = new Date(2024, 0, 15, 9, 0);
  assert.strictEqual(saludar(manana), "Buenos días");
});

test("por la tarde saluda con buenas tardes", () => {
  const tarde = new Date(2024, 0, 15, 18, 0);
  assert.strictEqual(saludar(tarde), "Buenas tardes");
});
```

### Self-validating (autovalidables)

El resultado de un test debe ser claro: pasa o falla, sin tener que mirar la consola.

**❌ Código erróneo:**
```js
// Hay que mirar la consola y decidir uno mismo si está bien
console.log(carrito.total()); // ¿era 21.5? ¿me acuerdo?
```

**✅ Código correcto:**
```js
test("el total del carrito es 21.5", () => {
  const carrito = new Carrito();
  carrito.agregar("Libro", 10, 2);
  carrito.agregar("Lápiz", 1.5);

  // El propio test decide si está bien o mal
  assert.strictEqual(carrito.total(), 21.5);
});
```

### Timely (oportunos)

Los tests se escriben justo antes del código que los hace pasar (ver las [3 leyes del TDD](#las-3-leyes-del-tdd)). Si se dejan para el final, el código queda difícil de probar y muchas veces nunca se escriben.

**❌ Código erróneo:**
```js
// 1. Escribo todo el código
// 2. "Ya haré los tests más tarde"
// 3. Los tests nunca llegan
```

**✅ Código correcto:**
```js
// 1. Escribo un test que falla
// 2. Escribo el código mínimo para que pase
// 3. Limpio el código
// 4. Repito con el siguiente test
```

[Volver arriba](#testing)

---
