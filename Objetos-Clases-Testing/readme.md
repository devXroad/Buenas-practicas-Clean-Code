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
