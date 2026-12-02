# Variables

Guía resumida de **Clean Code** para variables. Estas técnicas valen para **cualquier lenguaje** (Java, Python, PHP, C#, JS); en JavaScript usa además `const` por defecto y `let` solo si el valor cambia (nunca `var`). Código probado en [variables.js](variables.js).

## 1. Nombres descriptivos y pronunciables

El nombre debe explicar qué guarda sin abreviaturas crípticas ni quitar vocales. *(Universal).*

❌ **Mal:**

```javascript
const fchAct = "2026-12-01";
const prcProd = 29.99;
```

✅ **Bien:**

```javascript
const fechaActual = "2026-12-01";
const precioProducto = 29.99;
```

## 2. Vocabulario consistente

Usa siempre la misma palabra para el mismo concepto en todo el proyecto; no mezcles sinónimos (`usuario`, `cliente`, `perfil` o `conseguir`, `coger`, `obtener`). *(Universal).*

❌ **Mal:**

```javascript
function conseguirInfoUsuario() { /* ... */ }
function cogerDatosCliente() { /* ... */ }
function leerRegistroPerfil() { /* ... */ }
```

✅ **Bien:**

```javascript
function obtenerUsuario() {
  return { nombre: "Laura", rol: "alumna" };
}
```

## 3. Nombres buscables (sin números mágicos)

No dejes números o valores sueltos sin contexto; guárdalos en constantes en `UPPER_SNAKE_CASE` fáciles de entender y buscar. *(Universal).*

❌ **Mal:**

```javascript
if (tiempoInactivo > 86400000) {
  cerrarSesion();
}
```

✅ **Bien:**

```javascript
const MILISEGUNDOS_POR_DIA = 86400000;

if (tiempoInactivo > MILISEGUNDOS_POR_DIA) {
  cerrarSesion();
}
```

## 4. Variables explicativas

Extrae expresiones u operaciones en variables intermedias con nombres claros en vez de pasarlas de golpe. *(Universal; en JS puedes apoyarte en la desestructuración).*

![Piezas revueltas frente a piezas clasificadas en una bandeja](img/variables-explicativas.jpg)
*Igual que al montar algo conviene separar cada pieza en su hueco antes de empezar, las variables intermedias dejan claro qué es cada dato.*

❌ **Mal:**

```javascript
const codigoEnvio = "Madrid-28001";
registrarEnvio(codigoEnvio.split("-")[0], codigoEnvio.split("-")[1]);
```

✅ **Bien:**

```javascript
const codigoEnvio = "Madrid-28001";
const [ciudad, codigoPostal] = codigoEnvio.split("-");

registrarEnvio(ciudad, codigoPostal);
```

## 5. Evita el mapeo mental (sé explícito)

Al recorrer listas usa nombres claros (`ciudad`) en lugar de letras sueltas (`c`, `x`) que obligan a recordar qué significan. *(Universal).*

![Botes opacos sin identificar frente a tarros transparentes](img/evita-mapeo-mental.jpg)
*Una variable como `c` o `x` es un bote opaco que te obliga a recordar qué guardaste; un nombre explícito deja ver el contenido al instante.*

❌ **Mal:**

```javascript
const ciudades = ["Madrid", "Sevilla", "Valencia"];
ciudades.forEach((c) => enviarPedido(c));
```

✅ **Bien:**

```javascript
const ciudades = ["Madrid", "Sevilla", "Valencia"];
ciudades.forEach((ciudad) => enviarPedido(ciudad));
```

## 6. Sin contexto redundante

Si el objeto o clase ya indica el contexto (`coche`), no repitas su nombre en cada propiedad (`colorCoche`). *(Universal).*

❌ **Mal:**

```javascript
const coche = {
  marcaCoche: "Seat",
  modeloCoche: "Ibiza",
  colorCoche: "Blanco"
};

function describirCoche(coche) {
  return `${coche.marcaCoche} ${coche.modeloCoche} (${coche.colorCoche})`;
}
```

✅ **Bien:**

```javascript
const coche = {
  marca: "Seat",
  modelo: "Ibiza",
  color: "Blanco"
};

function describirCoche(coche) {
  return `${coche.marca} ${coche.modelo} (${coche.color})`;
}
```

## 7. Parámetros por defecto

Asigna el valor predeterminado en la firma de la función en lugar de usar condicionales o `||` dentro. *(Lenguajes modernos; en JS solo actúa ante `undefined`, respetando `0` o `false`).*

❌ **Mal:**

```javascript
function crearTienda(nombre) {
  const nombreTienda = nombre || "Tienda Online";
  return `Bienvenido a ${nombreTienda}`;
}
```

✅ **Bien:**

```javascript
function crearTienda(nombre = "Tienda Online") {
  return `Bienvenido a ${nombre}`;
}
```


# Formato

El formato organiza visualmente el código para leerlo rápido en equipo. La regla clave en **cualquier lenguaje** es mantener la **consistencia** en todo el proyecto y automatizarla con herramientas como *Prettier* o *ESLint*. Código probado en [formato.js](formato.js).

## 1. Capitalización consistente

Distingue cada elemento usando siempre el mismo estilo: en JS se usa `UPPER_SNAKE_CASE` para constantes fijas, `camelCase` para variables/funciones y `PascalCase` para clases. *(Universal como convención).*

❌ **Mal:**

```javascript
const DIAS_P_SEM = 7;
const diasPorMes = 30;

function borrarUsu() { /* ... */ }
function restau_usu() { /* ... */ }

class animal {}
class Perro {}
```

✅ **Bien:**

```javascript
const DIAS_POR_SEMANA = 7;
const DIAS_POR_MES = 30;

function borrarUsuario() { /* ... */ }
function restaurarUsuario() { /* ... */ }

class Animal {}
class Perro {}
```

## 2. Cercanía y orden vertical (regla del periódico)

Coloca la función principal arriba y las auxiliares a las que llama justo debajo en orden de ejecución, para leer de arriba abajo sin saltar por el archivo. *(Universal).*

![Cables cruzados sin orden frente a cableado estructurado de arriba abajo](img/formato-orden.jpg)
*Ambos funcionan igual por dentro, pero cuando todo salta de abajo arriba cuesta seguir el hilo; ordenarlo en secuencia permite recorrerlo de un vistazo.*

❌ **Mal:**

```javascript
const IVA = 0.21;

function calcularIVA(precio) {
  return precio * IVA;
}

function enviarRecibo(cliente, total) {
  return `Recibo para ${cliente}: ${total}€`;
}

function calcularTotal(precio) {
  return precio + calcularIVA(precio);
}

function finalizarCompra(cliente, precio) {
  const total = calcularTotal(precio);
  return enviarRecibo(cliente, total);
}
```

✅ **Bien:**

```javascript
const IVA = 0.21;

function finalizarCompra(cliente, precio) {
  const total = calcularTotal(precio);
  return enviarRecibo(cliente, total);
}

function calcularTotal(precio) {
  return precio + calcularIVA(precio);
}

function calcularIVA(precio) {
  return precio * IVA;
}

function enviarRecibo(cliente, total) {
  return `Recibo para ${cliente}: ${total}€`;
}
```

## 3. Sangría y espaciado limpio (vertical y horizontal)

Mantén la misma sangría dentro de `{ }`, deja espacios en operadores (`a * b`) y separa con una línea en blanco los bloques distintos (datos, lógica y retorno). *(Universal).*

❌ **Mal:**

```javascript
function resumenPedido(producto,precio,unidades){
const subtotal=precio*unidades
let envio=5;
if(subtotal>=50){envio=0}
const total=subtotal+envio
return `${unidades}x ${producto}: ${total}€`;}
```

✅ **Bien:**

```javascript
const MINIMO_ENVIO_GRATIS = 50;
const COSTE_ENVIO = 5;

function resumenPedido(producto, precio, unidades) {
  const subtotal = precio * unidades;
  let envio = COSTE_ENVIO;

  if (subtotal >= MINIMO_ENVIO_GRATIS) {
    envio = 0;
  }

  const total = subtotal + envio;
  return `${unidades}x ${producto}: ${total}€`;
}
```
