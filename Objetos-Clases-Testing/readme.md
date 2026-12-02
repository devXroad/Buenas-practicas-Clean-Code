- [Clases](#clases)
  - [1. Buenos nombres](#1-buenos-nombres)
  - [2. Una sola responsabilidad (SRP)](#2-una-sola-responsabilidad-srp)
  - [3. Orden interno (La metáfora del periódico)](#3-orden-interno-la-metáfora-del-periódico)
  - [4. Dile, no preguntes (Tell, don't ask)](#4-dile-no-preguntes-tell-dont-ask)
  - [5. Constructores con nombre](#5-constructores-con-nombre)
  - [6. Depender de interfaces, no de clases concretas (DIP)](#6-depender-de-interfaces-no-de-clases-concretas-dip)

# Clases
Una clase es una plantilla o molde que representa un concepto del mundo real o de nuestro programa (como un Usuario, una Factura o un Pedido). En ella se agrupan juntas las características (atributos o datos) y las acciones que ese concepto puede realizar (métodos o comportamiento) para poder crear objetos a partir de ella.

## 1. Buenos nombres
El nombre es la carta de presentación de una clase. Como las clases representan conceptos o cosas del mundo real, deben nombrarse con **sustantivos** y nunca con verbos (los verbos son para los métodos). También hay que evitar palabras genéricas que sirven para todo —como `Manager`, `Processor`, `Utils` o `Info`— y prefijos técnicos como `I` o `Impl`, porque el propio editor ya nos indica el tipo y esos adornos solo añaden ruido.

**Truco para saber si el nombre es bueno:** Si te cuesta ponerle un nombre concreto, o no puedes explicar qué hace la clase en unas 25 palabras sin usar "y", "o", "si" ni "pero", es señal de que está haciendo demasiadas cosas.
  
  
      
**❌Código incorrecto**
```java
// Verbo como nombre de clase
class ProcesarFactura {
    void ejecutar() { ... }
}

// Nombre genérico que no dice nada concreto
class UsuarioManager {
    void guardar() { ... }
    void enviarCorreo() { ... }
}

// Prefijos y sufijos técnicos innecesarios
interface IUsuario { ... }
class UsuarioImpl implements IUsuario { ... }
```
**✅ Código correcto**
```java
// Sustantivos claros del negocio
class Factura {
    double calcularTotal() { ... }
}

class Usuario {
    private String nombre;
    private String email;
}

// Nombres con sentido real en lugar de adornos técnicos
interface UsuarioRepositorio {
    void guardar(Usuario usuario);
}

class MysqlUsuarioRepositorio implements UsuarioRepositorio {
    public void guardar(Usuario usuario) { ... }
}
```
[Volver arriba](#clases)  

## 2. Una sola responsabilidad (SRP)
El tamaño de una clase no se mide por cuántas líneas tiene, sino por cuántas responsabilidades asume. El Principio de Responsabilidad Única (SRP) dice que una clase debe tener **un único motivo para cambiar**. Si una clase calcula precios y además genera un PDF, un cambio en el diseño visual del PDF podría romper sin querer los cálculos de la factura.


**❌Código incorrecto**
```java
// 2 motivos para cambiar: si cambian los impuestos O si cambia el diseño del PDF
class Factura {
    private double importe;
    private double iva;

    public double calcularTotal() {
        return importe + (importe * iva);
    }

    public void imprimirEnPDF() {
        System.out.println("=== FACTURA ===");
        System.out.println("Total a pagar: " + calcularTotal() + " €");
    }
}
```
**✅ Código correcto**
```java
// Responsabilidad 1: solo lógica de cálculo de la factura
class Factura {
    private double importe;
    private double iva;

    public double calcularTotal() {
        return importe + (importe * iva);
    }
}

// Responsabilidad 2: solo mostrar o imprimir la factura
class ImpresoraFactura {
    public void imprimirEnPDF(Factura factura) {
        System.out.println("=== FACTURA ===");
        System.out.println("Total a pagar: " + factura.calcularTotal() + " €");
    }
}
```
[Volver arriba](#clases)  

## 3. Orden interno (La metáfora del periódico)
Una clase bien organizada se lee de arriba a abajo igual que un artículo de periódico: primero el titular y el resumen (lo más general e importante) y, conforme bajas, aparecen los detalles técnicos. 

Por eso, las variables van arriba, seguidas de los métodos públicos, y justo debajo de cada método público se colocan los métodos privados que este utiliza. Además, todo debe ser `private` por defecto: cada método que haces `public` es un compromiso que otras clases van a usar y que luego te costará mucho cambiar.

**❌ Código incorrecto**
```java
// Todo desordenado, variables en medio y detalles expuestos como públicos
class Pedido {
    public void validarStock() {}

    public List<String> productos;  

    public void cobrarTarjeta() {}

    public void pagar() { 
        validarStock();
        cobrarTarjeta();
    }

    public static final int MAX_PRODUCTOS = 50; 
}
```
**✅ Código correcto**
```java
// Orden descendente (de lo general a lo concreto) y buena encapsulación
class Pedido {
    public static final int MAX_PRODUCTOS = 50;
    private List<String> productos;

    
    public void pagar() {
        validarStock();
        cobrarTarjeta();
    }

    
    private void validarStock() {}

    private void cobrarTarjeta() {}
}
```
[Volver arriba](#clases)  

## 4. Dile, no preguntes (Tell, don't ask)
En programación orientada a objetos, los datos y la lógica que trabaja con ellos deben vivir juntos dentro de la misma clase (eso se llama **alta cohesión**). Un error muy común es crear clases "huecas" (modelos anémicos) que solo tienen atributos, *getters* y *setters*, obligando a otras clases a sacarles los datos para hacer los cálculos fuera.

En lugar de preguntarle los datos a un objeto para operar con ellos, **dile directamente al objeto que haga el trabajo**. Así proteges sus datos internos y el código queda mucho más limpio.

**❌ Código incorrecto**
```java
class Factura {
    private double bruto;
    private double descuento;

    public double getBruto() { return bruto; }
    public double getDescuento() { return descuento; }
}

// Otra clase le "saca" los datos a Factura para hacer el cálculo fuera
class Calculadora {
    public double calcularNeto(Factura factura) {
        return factura.getBruto() - (factura.getBruto() * factura.getDescuento());
    }
}
```
**✅ Código correcto**
```java
// Los datos y el cálculo viven juntos en la misma clase
class Factura {
    private double bruto;
    private double descuento;

    public double calcularNeto() {
        return bruto - (bruto * descuento);
    }
}

// Quien la usa simplemente le pide el resultado
double neto = factura.calcularNeto();
```
[Volver arriba](#clases)  

## 5. Constructores con nombre
Un constructor normal debe ser lo más simple posible: solo tiene que guardar los datos que recibe, sin hacer cálculos raros ni lanzar sorpresas. El problema aparece cuando una clase puede crearse de varias formas distintas o necesita validar datos antes de existir; si llenamos la clase de constructores sobrecargados, nadie sabe cuál usar ni qué significa cada parámetro.

La solución es hacer el constructor `private` y crear **métodos estáticos con nombres descriptivos**. Así, al crear el objeto, el código se lee casi como una frase en español.

**❌ Código incorrecto**
```java
class Tablero {
    public Tablero(boolean aleatorio, int tamano) {}
}

// Al usarlo, nadie sabe qué significan "true" o "false" sin abrir la clase
Tablero t1 = new Tablero(true, 10);
Tablero t2 = new Tablero(false, 10);
```  
**✅ Código correcto**
```java
class Tablero {
    private int tamano;

    // Constructor privado y simple
    private Tablero(int tamano) {
        this.tamano = tamano;
    }

    // Constructores con nombre (métodos estáticos claros)
    public static Tablero crearVacio(int tamano) {
        return new Tablero(tamano);
    }

    public static Tablero crearConCeldasAleatorias(int tamano) {
        Tablero tablero = new Tablero(tamano);
        tablero.rellenarAleatoriamente();
        return tablero;
    }
}

// Al usarlo, se entiende al instante
Tablero t1 = Tablero.crearConCeldasAleatorias(10);
Tablero t2 = Tablero.crearVacio(10);
```
[Volver arriba](#clases)  
  
## 6. Depender de interfaces, no de clases concretas (DIP)
Las clases importantes de tu aplicación (la lógica de negocio) no deberían depender directamente de detalles técnicos concretos, como una base de datos específica (MySQL) o una API externa. Si lo hacen, quedan "atadas" a esa tecnología y cualquier cambio te obliga a reescribir tu lógica.

La solución es el Principio de Inversión de Dependencias (DIP): la clase recibe una **interfaz** por el constructor. De esta forma, si mañana cambias de MySQL a MongoDB, o si quieres pasarle una base de datos falsa para hacer pruebas automáticas, tu clase sigue funcionando sin tocar una sola línea.

**❌ Código incorrecto**
```java
// Atado para siempre a MySQL: si cambias de base de datos, tienes que modificar esta clase
class ServicioFacturas {
    private MysqlBaseDatos db = new MysqlBaseDatos();

    public void guardarFactura(Factura factura) {
        db.insertarEnMysql(factura);
    }
}
```
**✅ Código correcto**
```java
interface BaseDatos {
    void guardar(Factura factura);
}

class MysqlBaseDatos implements BaseDatos {
    public void guardar(Factura factura) { /* Guarda en MySQL */ }
}

// Depende de la interfaz, no de MySQL
class ServicioFacturas {
    private BaseDatos db;

    public ServicioFacturas(BaseDatos db) {
        this.db = db;
    }

    public void guardarFactura(Factura factura) {
        db.guardar(factura);
    }
}

// Puedes usarla con MySQL, con MongoDB o con una base de datos falsa para tests
ServicioFacturas servicio = new ServicioFacturas(new MysqlBaseDatos());
```
[Volver arriba](#clases)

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
