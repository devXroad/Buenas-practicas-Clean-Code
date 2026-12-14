# Buenas prácticas de Clean Code

## Índice

- [1. Variables](#1-variables)
- [2. Formato](#2-formato)
- [3. Funciones](#3-funciones)
- [4. Comentarios](#4-comentarios)
- [5. Objetos y estructuras de datos](#5-objetos-y-estructuras-de-datos)
- [6. Clases](#6-clases)
- [7. Testing](#7-testing)
- [8. Concurrencia](#8-concurrencia)

---

# 1. Variables

Guía resumida de **Clean Code** para variables. Estas técnicas valen para **cualquier lenguaje** (Java, Python, PHP, C#, JS); en JavaScript usa además `const` por defecto y `let` solo si el valor cambia (nunca `var`).

## Nombres descriptivos y pronunciables

El nombre debe explicar qué guarda sin abreviaturas crípticas ni quitar vocales. *(Universal).*

**❌ Código erróneo:**

```javascript
const fchAct = "2026-12-01";
const prcProd = 29.99;
```

**✅ Código correcto:**

```javascript
const fechaActual = "2026-12-01";
const precioProducto = 29.99;
```

## Vocabulario consistente

Usa siempre la misma palabra para el mismo concepto en todo el proyecto; no mezcles sinónimos (`usuario`, `cliente`, `perfil` o `conseguir`, `coger`, `obtener`). *(Universal).*

**❌ Código erróneo:**

```javascript
function conseguirInfoUsuario() { /* ... */ }
function cogerDatosCliente() { /* ... */ }
function leerRegistroPerfil() { /* ... */ }
```

**✅ Código correcto:**

```javascript
function obtenerUsuario() {
  return { nombre: "Laura", rol: "alumna" };
}
```

## Nombres buscables (sin números mágicos)

No dejes números o valores sueltos sin contexto; guárdalos en constantes en `UPPER_SNAKE_CASE` fáciles de entender y buscar. *(Universal).*

**❌ Código erróneo:**

```javascript
if (tiempoInactivo > 86400000) {
  cerrarSesion();
}
```

**✅ Código correcto:**

```javascript
const MILISEGUNDOS_POR_DIA = 86400000;

if (tiempoInactivo > MILISEGUNDOS_POR_DIA) {
  cerrarSesion();
}
```

## Variables explicativas

Extrae expresiones u operaciones en variables intermedias con nombres claros en vez de pasarlas de golpe. *(Universal; en JS puedes apoyarte en la desestructuración).*

![Piezas revueltas frente a piezas clasificadas en una bandeja](img/variables-explicativas.jpg)
*Igual que al montar algo conviene separar cada pieza en su hueco antes de empezar, las variables intermedias dejan claro qué es cada dato.*

**❌ Código erróneo:**

```javascript
const codigoEnvio = "Madrid-28001";
registrarEnvio(codigoEnvio.split("-")[0], codigoEnvio.split("-")[1]);
```

**✅ Código correcto:**

```javascript
const codigoEnvio = "Madrid-28001";
const [ciudad, codigoPostal] = codigoEnvio.split("-");

registrarEnvio(ciudad, codigoPostal);
```

## Evita el mapeo mental (sé explícito)

Al recorrer listas usa nombres claros (`ciudad`) en lugar de letras sueltas (`c`, `x`) que obligan a recordar qué significan. *(Universal).*

![Botes opacos sin identificar frente a tarros transparentes](img/evita-mapeo-mental.jpg)
*Una variable como `c` o `x` es un bote opaco que te obliga a recordar qué guardaste; un nombre explícito deja ver el contenido al instante.*

**❌ Código erróneo:**

```javascript
const ciudades = ["Madrid", "Sevilla", "Valencia"];
ciudades.forEach((c) => enviarPedido(c));
```

**✅ Código correcto:**

```javascript
const ciudades = ["Madrid", "Sevilla", "Valencia"];
ciudades.forEach((ciudad) => enviarPedido(ciudad));
```

## Sin contexto redundante

Si el objeto o clase ya indica el contexto (`coche`), no repitas su nombre en cada propiedad (`colorCoche`). *(Universal).*

**❌ Código erróneo:**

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

**✅ Código correcto:**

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

[Volver al índice](#índice)

---

# 2. Formato

El formato organiza visualmente el código para leerlo rápido en equipo. La regla clave en **cualquier lenguaje** es mantener la **consistencia** en todo el proyecto y automatizarla con herramientas como *Prettier* o *ESLint*.

## Capitalización consistente

Distingue cada elemento usando siempre el mismo estilo: en JS se usa `UPPER_SNAKE_CASE` para constantes fijas, `camelCase` para variables/funciones y `PascalCase` para clases. *(Universal como convención).*

**❌ Código erróneo:**

```javascript
const DIAS_P_SEM = 7;
const diasPorMes = 30;

function borrarUsu() { /* ... */ }
function restau_usu() { /* ... */ }

class animal {}
class Perro {}
```

**✅ Código correcto:**

```javascript
const DIAS_POR_SEMANA = 7;
const DIAS_POR_MES = 30;

function borrarUsuario() { /* ... */ }
function restaurarUsuario() { /* ... */ }

class Animal {}
class Perro {}
```

## Cercanía y orden vertical (regla del periódico)

Coloca la función principal arriba y las auxiliares a las que llama justo debajo en orden de ejecución, para leer de arriba abajo sin saltar por el archivo. *(Universal).*

![Cables cruzados sin orden frente a cableado estructurado de arriba abajo](img/formato-orden.jpg)
*Ambos funcionan igual por dentro, pero cuando todo salta de abajo arriba cuesta seguir el hilo; ordenarlo en secuencia permite recorrerlo de un vistazo.*

**❌ Código erróneo:**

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

**✅ Código correcto:**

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

## Sangría y espaciado limpio (vertical y horizontal)

Mantén la misma sangría dentro de `{ }`, deja espacios en operadores (`a * b`) y separa con una línea en blanco los bloques distintos (datos, lógica y retorno). *(Universal).*

**❌ Código erróneo:**

```javascript
function resumenPedido(producto,precio,unidades){
const subtotal=precio*unidades
let envio=5;
if(subtotal>=50){envio=0}
const total=subtotal+envio
return `${unidades}x ${producto}: ${total}€`;}
```

**✅ Código correcto:**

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

[Volver al índice](#índice)

---

# 3. Funciones

Las funciones son los bloques básicos sobre los que se construye cualquier programa. Aunque en esta guía todos los ejemplos están escritos en **JavaScript**, los principios que se explican aquí son **universales**: se aplican exactamente igual en Java, PHP, Python, C# o cualquier otro lenguaje de programación.

Escribir funciones limpias hace que el código sea más fácil de leer, entender, probar y mantener en equipo. A continuación se recogen los consejos más importantes con ejemplos sencillos.

## Una función debe hacer una sola cosa (y ser pequeña)

Es la regla más importante al diseñar funciones en cualquier lenguaje. Si una función intenta encargarse de varias tareas a la vez (por ejemplo, filtrar datos, transformarlos y mostrarlos o enviarlos), crece demasiado, se vuelve difícil de entender y cuesta mucho reutilizarla o probarla por separado.

Lo recomendable es que cada función sea corta y tenga una **única responsabilidad**: si al explicar lo que hace necesitas usar varias veces la palabra *"y"* (*"filtra usuarios **y** calcula descuentos **y** envía correos"*), es una señal clara de que conviene dividirla en funciones más pequeñas.

**❌ Código erróneo:**

```javascript
const usuarios = [
  { nombre: "Ana", activo: true, email: "ana@ejemplo.com" },
  { nombre: "Luis", activo: false, email: "luis@ejemplo.com" },
  { nombre: "Marta", activo: true, email: "marta@ejemplo.com" }
];

// Esta función filtra, formatea el mensaje y lo envía todo junto
function procesarUsuarios(lista) {
  for (let i = 0; i < lista.length; i++) {
    if (lista[i].activo) {
      const mensaje = `Hola ${lista[i].nombre}, tienes un nuevo aviso.`;
      console.log(`Enviando a ${lista[i].email}: ${mensaje}`);
    }
  }
}

procesarUsuarios(usuarios);
```

**✅ Código correcto:**

```javascript
const usuarios = [
  { nombre: "Ana", activo: true, email: "ana@ejemplo.com" },
  { nombre: "Luis", activo: false, email: "luis@ejemplo.com" },
  { nombre: "Marta", activo: true, email: "marta@ejemplo.com" }
];

function obtenerUsuariosActivos(lista) {
  return lista.filter((usuario) => usuario.activo);
}

function enviarAviso(usuario) {
  const mensaje = `Hola ${usuario.nombre}, tienes un nuevo aviso.`;
  console.log(`Enviando a ${usuario.email}: ${mensaje}`);
}

function notificarUsuariosActivos(lista) {
  const activos = obtenerUsuariosActivos(lista);
  activos.forEach(enviarAviso);
}

notificarUsuariosActivos(usuarios);
```

## Usar nombres descriptivos con verbos claros

El nombre de una función debe dejar claro **qué hace exactamente** sin que otra persona tenga que abrirla y leer su código interno. Por convención universal, como las funciones representan acciones, sus nombres deben ser **verbos o frases verbales** (`calcularTotal`, `validarCorreo`, `aplicarDescuentoPorcentaje`).

Un nombre un poco más largo pero descriptivo es siempre mejor que uno corto y ambiguo como `procesar`, `hacer` o `calcular`.

**❌ Código erróneo:**

```javascript
// ¿Qué calcula? ¿Suma, resta un importe fijo o aplica un porcentaje?
function calcular(precio, valor) {
  return precio - (precio * valor) / 100;
}

console.log(calcular(100, 20)); // 80
```

**✅ Código correcto:**

```javascript
// El nombre indica exactamente la acción y el significado de sus parámetros
function aplicarDescuentoPorcentaje(precio, porcentaje) {
  return precio - (precio * porcentaje) / 100;
}

console.log(aplicarDescuentoPorcentaje(100, 20)); // 80
```

## Limitar el número de parámetros (idealmente 2 o menos)

Cuantos más parámetros recibe una función (mayor **aridad**), más difícil es recordar en qué orden pasarlos, entender cada llamada y probar todas las combinaciones posibles. Lo ideal en cualquier lenguaje es tener **0, 1 o 2 parámetros**.

Cuando una función necesita recibir varios datos relacionados, es mucho mejor agruparlos en una sola estructura (un objeto). En JavaScript moderno esto queda especialmente limpio gracias a la **desestructuración de objetos**, ya que deja ver el nombre de cada dato en la propia llamada y el orden deja de importar.

**❌ Código erróneo:**

```javascript
function crearMenu(titulo, cuerpo, textoBoton, cancelable) {
  return { titulo, cuerpo, textoBoton, cancelable };
}

// Al leer esta llamada cuesta saber qué significa cada parámetro y su orden
const menu = crearMenu("Salir", "¿Guardar cambios?", "Aceptar", true);
console.log(menu);
```

**✅ Código correcto:**

```javascript
function crearMenu({ titulo, cuerpo, textoBoton, cancelable }) {
  return { titulo, cuerpo, textoBoton, cancelable };
}

// Cada propiedad tiene su nombre explícito y no depende del orden
const menu = crearMenu({
  titulo: "Salir",
  cuerpo: "¿Guardar cambios?",
  textoBoton: "Aceptar",
  cancelable: true
});
console.log(menu);
```

## Usar valores por defecto en los parámetros

En lugar de comprobar manualmente dentro de la función si un parámetro llegó vacío o usar el operador lógico `||` (cortocircuito), es más limpio declarar **valores por defecto** directamente en la cabecera de la función.

En JavaScript este detalle es especialmente importante: el operador `||` sustituye cualquier valor *falsy* (`0`, `""`, `false`, `null`, `NaN`), lo que provoca errores silenciosos cuando el `0` o `false` son datos válidos. En cambio, un parámetro por defecto solo se aplica cuando el argumento es estrictamente `undefined`.

**❌ Código erróneo:**

```javascript
function calcularPrecioFinal(precio, descuento) {
  // Error: si pasamos 0 de descuento, 0 || 10 evalúa a 10
  const descuentoAplicado = descuento || 10;
  return precio - descuentoAplicado;
}

console.log(calcularPrecioFinal(50, 0)); // Devuelve 40 en lugar de 50
```

**✅ Código correcto:**

```javascript
function calcularPrecioFinal(precio, descuento = 10) {
  // Solo aplica 10 si descuento es undefined; respeta el 0
  return precio - descuento;
}

console.log(calcularPrecioFinal(50, 0)); // Devuelve 50
console.log(calcularPrecioFinal(50));    // Devuelve 40 (usa el valor por defecto)
```

## Evitar banderas (*flags*) booleanas como parámetros

Pasar un parámetro booleano (`true` / `false`) para decidir qué camino tomar dentro de una función indica que **esa función está haciendo dos cosas distintas**: una cuando recibe `true` y otra cuando recibe `false`.

Además, al leer la llamada desde fuera (`crearArchivo("datos.txt", true)`), nadie sabe qué significa ese `true` sin ir a consultar la definición de la función. La solución universal es dividirla en **dos funciones con nombres explícitos**.

**❌ Código erróneo:**

```javascript
function crearArchivo(nombre, esTemporal) {
  if (esTemporal) {
    return `/tmp/${nombre}`;
  } else {
    return `/documentos/${nombre}`;
  }
}

// Al leer la llamada no queda claro qué significa "true" o "false"
console.log(crearArchivo("notas.txt", false));
console.log(crearArchivo("borrador.txt", true));
```

**✅ Código correcto:**

```javascript
function crearArchivo(nombre) {
  return `/documentos/${nombre}`;
}

function crearArchivoTemporal(nombre) {
  return `/tmp/${nombre}`;
}

// Cada llamada explica por sí sola su intención
console.log(crearArchivo("notas.txt"));
console.log(crearArchivoTemporal("borrador.txt"));
```

## Preferir funciones puras y evitar efectos secundarios

Una **función pura** cumple dos reglas muy sencillas: ante los mismos argumentos **siempre devuelve el mismo resultado**, y **no produce efectos secundarios** (no modifica variables globales ni altera los objetos o arrays que recibe como parámetros).

En JavaScript los arrays y objetos se pasan por referencia: si una función modifica directamente el array que recibe (por ejemplo usando `.push()`), cambia los datos en otras partes del programa de forma inesperada. Devolver una copia nueva con el operador *spread* (`...`) hace que el código sea predecible y mucho más fácil de depurar.

**❌ Código erróneo:**

```javascript
const carrito = ["Teclado", "Ratón"];

// Efecto secundario: modifica el array original recibido por referencia
function agregarProducto(lista, producto) {
  lista.push(producto);
  return lista;
}

const nuevoCarrito = agregarProducto(carrito, "Monitor");
console.log("Original:", carrito);       // ["Teclado", "Ratón", "Monitor"] (mutado)
console.log("Nuevo:", nuevoCarrito);     // ["Teclado", "Ratón", "Monitor"]
```

**✅ Código correcto:**

```javascript
const carrito = ["Teclado", "Ratón"];

// Función pura: no altera el array original y devuelve uno nuevo
function agregarProducto(lista, producto) {
  return [...lista, producto];
}

const nuevoCarrito = agregarProducto(carrito, "Monitor");
console.log("Original:", carrito);       // ["Teclado", "Ratón"] (intacto)
console.log("Nuevo:", nuevoCarrito);     // ["Teclado", "Ratón", "Monitor"]
```

## Separar consultas de comandos (CQS)

El principio **CQS** (*Command-Query Separation*) establece que una función debe ser una de estas dos cosas, pero **nunca ambas a la vez**:

- **Consulta**: responde una pregunta devolviendo un valor, **sin modificar** ningún dato del sistema.
- **Comando**: realiza una acción que **modifica** el estado, sin mezclar comprobaciones ocultas con efectos inesperados.

Cuando una parte del programa necesita cambiar su propio estado, ese cambio debe quedar aislado en un comando con un nombre explícito, nunca escondido dentro de una función que parece limitarse a consultar un dato.

**❌ Código erróneo:**

```javascript
const inventario = {
  stock: 5,

  // Parece una consulta ("comprobar"), pero por dentro modifica el stock
  comprobarStock(cantidad) {
    if (this.stock >= cantidad) {
      this.stock -= cantidad;
      return true;
    }
    return false;
  }
};

if (inventario.comprobarStock(2)) {
  console.log("Stock restante tras solo preguntar:", inventario.stock); // 3
}
```

**✅ Código correcto:**

```javascript
const inventario = {
  stock: 5,

  // Consulta: solo pregunta y devuelve true/false sin modificar nada
  hayStockSuficiente(cantidad) {
    return this.stock >= cantidad;
  },

  // Comando: modifica su propio estado interno de forma explícita
  descontarStock(cantidad) {
    this.stock -= cantidad;
  }
};

if (inventario.hayStockSuficiente(2)) {
  inventario.descontarStock(2);
  console.log("Stock restante:", inventario.stock); // 3
}
```

## Usar cláusulas de guarda (*early return*) para evitar anidamiento

Una costumbre heredada de lenguajes antiguos es forzar que cada función tenga un único `return` al final. En funciones modernas eso suele provocar estructuras llenas de `if` dentro de `else` con mucha indentación (código difícil de seguir).

Con las **cláusulas de guarda**, comprobamos al principio de la función los casos inválidos o límite y salimos de inmediato con `return`. Así reducimos niveles de sangrado, evitamos ejecutar código innecesario y dejamos el caso principal mucho más limpio y legible.

**❌ Código erróneo:**

```javascript
function calcularEnvio(pedido) {
  let coste = 0;

  if (pedido !== null) {
    if (pedido.articulos > 0) {
      if (pedido.total >= 50) {
        coste = 0;
      } else {
        coste = 4.99;
      }
    } else {
      coste = 0;
    }
  } else {
    coste = 0;
  }

  return coste;
}

console.log(calcularEnvio({ articulos: 2, total: 30 })); // 4.99
```

**✅ Código correcto:**

```javascript
function calcularEnvio(pedido) {
  if (!pedido || pedido.articulos <= 0) {
    return 0;
  }

  if (pedido.total >= 50) {
    return 0;
  }

  return 4.99;
}

console.log(calcularEnvio({ articulos: 2, total: 30 })); // 4.99
```

## No repetir código (DRY) extrayendo funciones

El principio **DRY** (*Don't Repeat Yourself* — no te repitas) busca evitar que una misma lógica aparezca copiada en varios lugares del programa. Cuando duplicamos código, cualquier cambio futuro (como actualizar un impuesto o corregir un fallo) obliga a buscar y modificar todas las copias, multiplicando el riesgo de dejar errores atrás.

Siempre que dos o más funciones repitan el mismo cálculo o proceso, conviene **extraer esa lógica común** a una función reutilizable y llamarla desde donde se necesite.

**❌ Código erróneo:**

```javascript
function calcularPrecioProducto(precioBase) {
  const conIva = precioBase * 1.21;
  return Number(conIva.toFixed(2));
}

function calcularPrecioServicio(precioBase) {
  const conIva = precioBase * 1.21;
  return Number(conIva.toFixed(2));
}

// Si el IVA cambia, habría que acordarse de editar todas las funciones repetidas
console.log(calcularPrecioProducto(20)); // 24.2
console.log(calcularPrecioServicio(50)); // 60.5
```

**✅ Código correcto:**

```javascript
function aplicarIVA(precioBase, porcentajeIVA = 21) {
  const importeFinal = precioBase * (1 + porcentajeIVA / 100);
  return Number(importeFinal.toFixed(2));
}

// Una sola función centraliza el cálculo y sirve para cualquier caso
console.log(aplicarIVA(20));     // 24.2
console.log(aplicarIVA(50));     // 60.5
console.log(aplicarIVA(100, 10)); // 110 (IVA reducido)
```

[Volver al índice](#índice)

---

# 4. Comentarios

En cualquier lenguaje de programación, **la única fuente de la verdad es el código**, ya que los comentarios no se ejecutan, siempre compilan y tienden a quedarse obsoletos.

Antiguamente, las limitaciones de memoria obligaban a usar nombres crípticos y a llenar los archivos de comentarios. Hoy en día, el objetivo es escribir código autoexplicativo y reservar los comentarios únicamente para aquello que el código no puede expresar por sí mismo.

## No comentes código confuso: reescríbelo y explícalo en el código

No comentes el código incorrecto o confuso: reescríbelo. Antes de escribir un comentario para explicar qué hace un bloque o una condición, piensa si puedes extraer una función o usar variables explicativas con buenos nombres.

**❌ Código erróneo:**

```javascript
// Comprueba si el empleado tiene derecho a todos los beneficios
if (empleado.tipo === 1 && empleado.edad > 65 && empleado.activo) {
  aplicarBeneficios(empleado);
}
```

**✅ Código correcto:**

```javascript
function tieneDerechoABeneficiosCompletos(empleado) {
  const esEmpleadoPorHoras = empleado.tipo === TIPO_EMPLEADO.POR_HORAS;
  return esEmpleadoPorHoras && empleado.edad > 65 && empleado.activo;
}

if (tieneDerechoABeneficiosCompletos(empleado)) {
  aplicarBeneficios(empleado);
}
```

## Evita los comentarios redundantes y obvios

Un comentario que solo repite en lenguaje natural lo que ya dice el código añade ruido visual y hace que, con el tiempo, nuestro cerebro aprenda a ignorar todos los comentarios. No expliques el **qué** si ya es evidente leyendo el código.

**❌ Código erróneo:**

```javascript
// Incrementa el contador en 1
contador++;

// Devuelve el precio total con IVA
function obtenerPrecioConIva(precio) {
  // Multiplica el precio por 1.21
  return precio * 1.21;
}
```

**✅ Código correcto:**

```javascript
contador++;

function obtenerPrecioConIva(precio) {
  const IVA = 0.21;
  return precio * (1 + IVA);
}
```

## Comenta el "por qué", las advertencias y lo que el código no puede contar

Ningún extremo es bueno: tener cero comentarios en un proyecto grande también es un problema, porque el código no puede explicar lo que es invisible. Los comentarios realmente valiosos sirven para explicar:
- **Por qué** se tomó una decisión de diseño o por qué se descartó otra alternativa más obvia.
- **Advertencias de consecuencias** (rendimiento, efectos colaterales, concurrencia o deuda técnica).
- **Amplificación** de un detalle que a simple vista parece irrelevante pero es crítico.

**❌ Código erróneo:**

```javascript
// Recorta los espacios del texto
const contenido = texto.trim();
procesarLista(contenido);
```

**✅ Código correcto:**

```javascript
// El trim() es crítico: eliminar los espacios iniciales evita que el parser
// interprete este elemento como una sublista anidada.
const contenido = texto.trim();
procesarLista(contenido);
```

## No dejes código comentado

Dejar bloques de código comentados es uno de los peores hábitos: nadie se atreve a borrarlo porque asume que alguien lo dejó ahí por algún motivo importante, y acaba acumulándose como código muerto y obsoleto. Para recuperar código antiguo ya existen los sistemas de control de versiones como Git.

**❌ Código erróneo:**

```javascript
function calcularEnvio(total) {
  // if (total > 30) {
  //   return 0;
  // }
  // return 4.99;
  return total >= 50 ? 0 : 5.99;
}
```

**✅ Código correcto:**

```javascript
function calcularEnvio(total) {
  const LIMITE_ENVIO_GRATIS = 50;
  const COSTE_ESTANDAR = 5.99;

  return total >= LIMITE_ENVIO_GRATIS ? 0 : COSTE_ESTANDAR;
}
```

## No escribas historiales de cambios ni menciones de autor

Añadir diarios de cambios, fechas o firmas de quién modificó una función tenía sentido hace décadas, cuando no había control de versiones. Hoy en día esa información es inapropiada dentro del código porque Git (`git log`, `git blame`) la gestiona automáticamente con total precisión.

**❌ Código erróneo:**

```javascript
/**
 * 10-11-2026: Creada función sumar (Chema)
 * 12-11-2026: Añadida validación de números (Pablo)
 */
function sumar(a, b) {
  return a + b;
}
```

**✅ Código correcto:**

```javascript
function sumar(a, b) {
  return a + b;
}
```

## Evita marcadores de posición y comentarios de llave de cierre

Usar líneas llenas de barras o asteriscos para separar secciones añade ruido innecesario. Del mismo modo, marcar el cierre de bloques (`} // if`, `} // while`) suele ser señal de que la función es demasiado larga y tiene demasiados niveles de anidamiento; la solución es dividirla en funciones más pequeñas.

**❌ Código erróneo:**

```javascript
////////////////////////////////////////////////////////////////////////////////
// Validaciones
////////////////////////////////////////////////////////////////////////////////
function procesarPedidos(pedidos) {
  for (const pedido of pedidos) {
    if (pedido.activo) {
      enviar(pedido);
    } // if
  } // for
} // procesarPedidos
```

**✅ Código correcto:**

```javascript
function procesarPedidos(pedidos) {
  const pedidosActivos = pedidos.filter((pedido) => pedido.activo);
  pedidosActivos.forEach(enviar);
}
```

## Evita comentarios obsoletos o engañosos

Un comentario desactualizado es peor que no tener ningún comentario, porque genera falsas expectativas y provoca errores al mantener el software. Si modificas el código, actualiza o elimina el comentario asociado; mejor aún, haz que el código no necesite ese comentario.

**❌ Código erróneo:**

```javascript
// Devuelve el precio con un 10% de descuento
function aplicarDescuento(precio) {
  return precio * 0.8;
}
```

**✅ Código correcto:**

```javascript
function aplicarDescuento(precio, porcentajeDescuento) {
  return precio * (1 - porcentajeDescuento / 100);
}
```

[Volver al índice](#índice)

---

# 5. Objetos y estructuras de datos

Los objetos nos ayudan a guardar un conjunto de datos que están relacionados, como las características de un coche. Estas buenas prácticas nos permitirán tener un código más legible y fácil de comprender.

## Utilizar getters y setters (Encapsulación)

Es mejor usar getters y setters que acceder directamente a las propiedades de un objeto porque nos permite:

- No tener que mirar en cada sitio si la propiedad del objeto existe o es válida; la propia lógica del getter o setter lo administra.
- Ocultar cómo están organizados los datos por dentro.
- Usar lazy load (carga diferida) en caso de recoger datos pesados, como los de una base de datos, para cargarlos solo cuando se piden.

**❌ Código erróneo:**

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

**✅ Código correcto:**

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

**❌ Código erróneo:**

```javascript
const cuenta = {
  titular: "Carlos",
  saldo: 100
};

cuenta.saldo = -500;
```

**✅ Código correcto:**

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

[Volver al índice](#índice)

---

# 6. Clases

Una clase es una plantilla o molde que representa un concepto del mundo real o de nuestro programa (como un Usuario, una Factura o un Pedido). En ella se agrupan juntas las características (atributos o datos) y las acciones que ese concepto puede realizar (métodos o comportamiento) para poder crear objetos a partir de ella.

## Buenos nombres
El nombre es la carta de presentación de una clase. Como las clases representan conceptos o cosas del mundo real, deben nombrarse con **sustantivos** y nunca con verbos (los verbos son para los métodos). También hay que evitar palabras genéricas que sirven para todo —como `Manager`, `Processor`, `Utils` o `Info`— y prefijos o sufijos técnicos como `I` o `Impl`, porque solo añaden ruido.

**Truco para saber si el nombre es bueno:** Si te cuesta ponerle un nombre concreto, o no puedes explicar qué hace la clase en unas 25 palabras sin usar "y", "o", "si" ni "pero", es señal de que está haciendo demasiadas cosas.

**❌ Código incorrecto**
```javascript
// Verbo como nombre de clase
class ProcesarFactura {
    ejecutar() { /* ... */ }
}

// Nombre genérico que no dice nada concreto
class UsuarioManager {
    guardar() { /* ... */ }
    enviarCorreo() { /* ... */ }
}

// Prefijos y sufijos técnicos innecesarios
class UsuarioImpl { /* ... */ }
```

**✅ Código correcto**
```javascript
// Sustantivos claros del negocio
class Factura {
    calcularTotal() { /* ... */ }
}

class Usuario {
    #nombre;
    #email;
}

// Nombres con sentido real en lugar de adornos técnicos
class MysqlUsuarioRepositorio {
    guardar(usuario) { /* ... */ }
}
```

## Una sola responsabilidad (SRP)
El tamaño de una clase no se mide por cuántas líneas tiene, sino por cuántas responsabilidades asume. El Principio de Responsabilidad Única (SRP) dice que una clase debe tener **un único motivo para cambiar**. Si una clase calcula precios y además genera un PDF, un cambio en el diseño visual del PDF podría romper sin querer los cálculos de la factura.

**❌ Código incorrecto**
```javascript
class Factura {
    #importe;
    #iva;

    constructor(importe, iva) {
        this.#importe = importe;
        this.#iva = iva;
    }

    calcularTotal() {
        return this.#importe + (this.#importe * this.#iva);
    }

    imprimirEnPDF() {
        console.log("=== FACTURA ===");
        console.log("Total a pagar: " + this.calcularTotal() + " €");
    }
}
```

**✅ Código correcto**
```javascript
class Factura {
    #importe;
    #iva;

    constructor(importe, iva) {
        this.#importe = importe;
        this.#iva = iva;
    }

    calcularTotal() {
        return this.#importe + (this.#importe * this.#iva);
    }
}

// Responsabilidad 2: solo mostrar o imprimir la factura
class ImpresoraFactura {
    imprimirEnPDF(factura) {
        console.log("=== FACTURA ===");
        console.log("Total a pagar: " + factura.calcularTotal() + " €");
    }
}
```

## Orden interno (La metáfora del periódico)
Una clase bien organizada se lee de arriba a abajo igual que un artículo de periódico: primero el titular y el resumen (lo más general e importante) y, conforme bajas, aparecen los detalles técnicos.

Por eso, las variables van arriba, seguidas de los métodos públicos, y justo debajo de cada método público se colocan los métodos privados (`#` en JavaScript) que este utiliza. Además, todo debe ser privado por defecto: cada método público es un compromiso que otras clases van a usar y que luego te costará mucho cambiar.

**❌ Código incorrecto**
```javascript
class Pedido {
    validarStock() {}

    productos = [];

    cobrarTarjeta() {}

    pagar() {
        this.validarStock();
        this.cobrarTarjeta();
    }

    static MAX_PRODUCTOS = 50;
}
```

**✅ Código correcto**
```javascript
class Pedido {
    static MAX_PRODUCTOS = 50;
    #productos = [];

    pagar() {
        this.#validarStock();
        this.#cobrarTarjeta();
    }

    #validarStock() {}

    #cobrarTarjeta() {}
}
```

## Dile, no preguntes (Tell, don't ask)
En programación orientada a objetos, los datos y la lógica que trabaja con ellos deben vivir juntos dentro de la misma clase (eso se llama **alta cohesión**). Un error muy común es crear clases "huecas" (modelos anémicos) que solo tienen atributos, *getters* y *setters*, obligando a otras clases a sacarles los datos para hacer los cálculos fuera.

En lugar de preguntarle los datos a un objeto para operar con ellos, **dile directamente al objeto que haga el trabajo**. Así proteges sus datos internos y el código queda mucho más limpio.

**❌ Código incorrecto**
```javascript
class Factura {
    #bruto;
    #descuento;

    constructor(bruto, descuento) {
        this.#bruto = bruto;
        this.#descuento = descuento;
    }

    getBruto() { return this.#bruto; }
    getDescuento() { return this.#descuento; }
}

// Otra clase le "saca" los datos a Factura para hacer el cálculo fuera
class Calculadora {
    calcularNeto(factura) {
        return factura.getBruto() - (factura.getBruto() * factura.getDescuento());
    }
}
```

**✅ Código correcto**
```javascript
// Los datos y el cálculo viven juntos en la misma clase
class Factura {
    #bruto;
    #descuento;

    constructor(bruto, descuento) {
        this.#bruto = bruto;
        this.#descuento = descuento;
    }

    calcularNeto() {
        return this.#bruto - (this.#bruto * this.#descuento);
    }
}

// Quien la usa simplemente le pide el resultado
const neto = factura.calcularNeto();
```

## Constructores con nombre
Un constructor normal debe ser lo más simple posible: solo tiene que guardar los datos que recibe, sin hacer cálculos raros ni lanzar sorpresas. El problema aparece cuando una clase puede crearse de varias formas distintas o necesita validar datos antes de existir; si llenamos el constructor de parámetros confusos, nadie sabe qué significa cada uno.

La solución es crear **métodos estáticos con nombres descriptivos**. Así, al crear el objeto, el código se lee casi como una frase en español.

**❌ Código incorrecto**
```javascript
class Tablero {
    constructor(aleatorio, tamano) {}
}

// Al usarlo, nadie sabe qué significan "true" o "false" sin abrir la clase
const t1 = new Tablero(true, 10);
const t2 = new Tablero(false, 10);
```

**✅ Código correcto**
```javascript
class Tablero {
    #tamano;

    // Constructor simple
    constructor(tamano) {
        this.#tamano = tamano;
    }

    // Constructores con nombre 
    static crearVacio(tamano) {
        return new Tablero(tamano);
    }

    static crearConCeldasAleatorias(tamano) {
        const tablero = new Tablero(tamano);
        tablero.rellenarAleatoriamente();
        return tablero;
    }
}

// Al usarlo, se entiende al instante
const t1 = Tablero.crearConCeldasAleatorias(10);
const t2 = Tablero.crearVacio(10);
```

## Depender de interfaces, no de clases concretas (DIP)
Las clases importantes de tu aplicación (la lógica de negocio) no deberían depender directamente de detalles técnicos concretos, como una base de datos específica (MySQL) o una API externa. Si lo hacen, quedan "atadas" a esa tecnología y cualquier cambio te obliga a reescribir tu lógica.

La solución es el Principio de Inversión de Dependencias (DIP): la clase recibe la dependencia por el constructor en lugar de crearla dentro. De esta forma, si mañana cambias de MySQL a MongoDB, o si quieres pasarle una base de datos falsa para hacer pruebas automáticas, tu clase sigue funcionando sin tocar una sola línea.

**❌ Código incorrecto**
```javascript
// Atado para siempre a MySQL: si cambias de base de datos, tienes que modificar esta clase
class ServicioFacturas {
    #db = new MysqlBaseDatos();

    guardarFactura(factura) {
        this.#db.insertarEnMysql(factura);
    }
}
```

**✅ Código correcto**
```javascript
class MysqlBaseDatos {
    guardar(factura) { /* Guarda en MySQL */ }
}

// Depende de cualquier objeto que tenga el método guardar(), no de MySQL
class ServicioFacturas {
    #db;

    constructor(db) {
        this.#db = db;
    }

    guardarFactura(factura) {
        this.#db.guardar(factura);
    }
}

// Puedes usarla con MySQL, con MongoDB o con una base de datos falsa para tests
const servicio = new ServicioFacturas(new MysqlBaseDatos());
```

[Volver al índice](#índice)

---

# 7. Testing

El testing consiste en escribir pequeños programas que comprueban que nuestro código hace lo que debe. Es importante mantener el código de los tests al día, ya que actúa como una red de seguridad que permite refactorizar y añadir funcionalidades sin miedo a romper el código existente.

## Las 3 leyes del TDD

**TDD** (*Test-Driven Development*) consiste en escribir primero el test y después el código. Se resume en tres leyes:

1. No escribir código de producción hasta tener un test que falle.
2. No escribir más test del necesario para que falle.
3. No escribir más código de producción del necesario para que el test pase.

Así se trabaja en ciclos muy cortos: el test falla, escribimos lo mínimo para que pase y limpiamos el código.

**Ejemplo:** construir `esMayorDeEdad` paso a paso.

```javascript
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

## Estructura de un test: Arrange, Act, Assert

Todo test debería tener tres partes, siempre en este orden:

- **Arrange:** preparar los datos.
- **Act:** ejecutar una única acción.
- **Assert:** comprobar el resultado.

**❌ Código erróneo:**

```javascript
// Nombre poco claro y todo mezclado en una sola línea
test("test 1", () => {
  const c = new Carrito(); c.agregar("Libro", 10, 2); c.agregar("Lápiz", 1.5); assert.strictEqual(c.total(), 21.5);
});
```

**✅ Código correcto:**

```javascript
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

## Un único concepto por test

Cada test debe comprobar un solo concepto. Así, cuando falla, su nombre indica qué ha fallado sin que tengamos que abrir el código.

**❌ Código erróneo:**

```javascript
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

```javascript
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

## Tests legibles con funciones auxiliares

Las funciones auxiliares son pequeñas funciones de apoyo, que se extraen del cuerpo del test, para ocultar detalles irrelevantes y resaltar la intención.

**❌ Código erróneo:**

```javascript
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

```javascript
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

## Los 5 principios F.I.R.S.T.

Un buen test cumple cinco características: **F**ast, **I**ndependent, **R**epeatable, **S**elf-validating y **T**imely.

### Fast (rápidos)

Los tests deben ejecutarse rápido; si no, nadie los ejecuta a menudo. Lo lento (red, base de datos, esperas) se sustituye por una versión falsa.

**❌ Código erróneo:**

```javascript
// Espera 2 segundos de verdad cada vez que se ejecuta
test("carga el usuario", async () => {
  const usuario = await cargarUsuario(7);
  assert.strictEqual(usuario.nombre, "Usuario 7");
});
```

**✅ Código correcto:**

```javascript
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

```javascript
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

```javascript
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

```javascript
function saludar() {
  return new Date().getHours() < 12 ? "Buenos días" : "Buenas tardes";
}

// El resultado depende de la hora a la que se ejecute
test("saluda", () => {
  assert.strictEqual(typeof saludar(), "string"); // solo podemos comprobar que devuelve "algo"
});
```

**✅ Código correcto:**

```javascript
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

```javascript
// Hay que mirar la consola y decidir uno mismo si está bien
console.log(carrito.total()); // ¿era 21.5? ¿me acuerdo?
```

**✅ Código correcto:**

```javascript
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

```javascript
// 1. Escribo todo el código
// 2. "Ya haré los tests más tarde"
// 3. Los tests nunca llegan
```

**✅ Código correcto:**

```javascript
// 1. Escribo un test que falla
// 2. Escribo el código mínimo para que pase
// 3. Limpio el código
// 4. Repito con el siguiente test
```

[Volver al índice](#índice)

# 8. Concurrencia
## Idea general

Concurrencia es hacer **varias cosas a la vez** para ganar rendimiento. Es difícil porque el orden de ejecución cambia de una vez a otra, y los fallos aparecen de forma esporádica y son muy difíciles de reproducir.

En JS el código corre en **un solo hilo**, pero cada `await` deja que **otras tareas se ejecuten y cambien los datos**. Es la misma condición de carrera que en Java, solo que ocurre en los `await`.

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
```

## 1. Condición de carrera

Varias tareas leen y modifican el mismo dato y el resultado depende de quién llegue antes. Se soluciona con un **mutex**: solo una tarea a la vez ejecuta el código protegido.

❌ **Mal**

```js
let saldo = 100;

async function retirar(cantidad) {
  const actual = saldo;        // lee
  await sleep(10);             // otra tarea entra aquí
  saldo = actual - cantidad;   // escribe un valor viejo
}

await Promise.all([retirar(30), retirar(30)]);
console.log(saldo); // 70 (debería ser 40)
```

✅ **Bien**

```js
class Mutex {
  #cola = Promise.resolve();
  ejecutar(tarea) {
    const resultado = this.#cola.then(tarea);
    this.#cola = resultado.catch(() => {});
    return resultado;
  }
}

const mutex = new Mutex();
const retirar = (cantidad) => mutex.ejecutar(async () => {
  const actual = saldo;
  await sleep(10);
  saldo = actual - cantidad;
});

await Promise.all([retirar(30), retirar(30)]);
console.log(saldo); // 40
```

## 2. Separar la concurrencia del resto del código (SRP)

El código concurrente tiene sus propios problemas, así que va **separado** de la lógica de negocio. Así el negocio se prueba sin concurrencia.

❌ **Mal**

```js
const cantidades = await Promise.all(sitios.map(async (sitio) => {
  const datos = await descargar(sitio);
  return datos.articulos.filter((a) => a.destacado).length; // negocio mezclado
}));
```

✅ **Bien**

```js
const contarDestacados = (datos) =>          // negocio: función pura
  datos.articulos.filter((a) => a.destacado).length;

const todos = await Promise.all(sitios.map(descargar));   // solo concurrencia
const cantidades = todos.map(contarDestacados);
```

## 3. Limitar los datos compartidos

Lo más seguro es **no compartir datos**: cada tarea recibe lo que necesita por parámetro, usa variables locales o una **copia** (`structuredClone`) y devuelve su resultado. Si algo debe compartirse, se encapsula y se protege en un único sitio.

❌ **Mal**

```js
let usuarioActual;

async function saludar(usuario) {
  usuarioActual = usuario;
  await sleep(10);
  console.log(`Hola ${usuarioActual}`);
}

await Promise.all([saludar('Ana'), saludar('Luis')]);
// Hola Luis
// Hola Luis   (¡Ana desapareció!)
```

✅ **Bien**

```js
async function saludar(usuario) {
  await sleep(10);
  console.log(`Hola ${usuario}`);
}
// Hola Ana
// Hola Luis
```

## 4. Conocer las herramientas del lenguaje

*Específico de JS (en Java sería `java.util.concurrent`).*

No reinventes la rueda y conoce sus trampas.

❌ **Mal**: `forEach` con `async` no espera a las tareas.

```js
let terminadas = 0;
urls.forEach(async (u) => { await descargar(u); terminadas++; });
console.log(terminadas); // 0
```

✅ **Bien**: `Promise.all` espera a todas; `Promise.allSettled` devuelve el resultado de cada una aunque alguna falle.

```js
await Promise.all(urls.map(descargar));
```

## 5. Comprobar y luego actuar

Dos operaciones correctas por separado pueden fallar **juntas** si otra tarea se cuela entre ambas. Deben ocurrir de forma indivisible.

❌ **Mal**: hay un `await` entre `has()` y `set()`.

```js
async function obtener(id) {
  if (!cache.has(id)) cache.set(id, await cargarUsuario(id));
  return cache.get(id);
}
// Con dos llamadas a la vez, cargarUsuario se ejecuta 2 veces
```

✅ **Bien**: guardar la **promesa** en el mismo instante en que se comprueba.

```js
function obtener(id) {
  if (!cache.has(id)) cache.set(id, cargarUsuario(id));
  return cache.get(id);
}
// cargarUsuario se ejecuta 1 vez
```

## 6. Secciones críticas lo más pequeñas posible

Mientras una tarea tiene el bloqueo, las demás esperan. Bloquea **solo** lo compartido y deja fuera el trabajo lento.

❌ **Mal**

```js
await mutex.ejecutar(async () => {
  const dato = await descargarDato();   // lento y no necesita bloqueo
  await guardar(dato);
});
```

✅ **Bien**

```js
const dato = await descargarDato();
await mutex.ejecutar(() => guardar(dato));
```

## 7. Modelos de ejecución

| Término | Significado |
|---|---|
| **Exclusión mutua** | Solo una tarea accede al recurso a la vez |
| **Inanición** | Una tarea nunca llega a ejecutarse |
| **Bloqueo mutuo (deadlock)** | Dos tareas se esperan para siempre. Se evita bloqueando siempre **en el mismo orden** |
| **Bloqueo activo (livelock)** | Las tareas intentan avanzar pero se estorban sin éxito |
| **Productor-consumidor** | Una cola de trabajo con un número limitado de trabajadores, para no saturar recursos |

### Exclusión mutua

Ya la usamos en la sección 1: solo una tarea a la vez ejecuta el código protegido.

```js
const mutex = new Mutex();
await Promise.all([
  mutex.ejecutar(async () => { /* sección crítica A */ }),
  mutex.ejecutar(async () => { /* sección crítica B: espera a que A termine */ }),
]);
```

### Inanición (starvation)

En JS ocurre, por ejemplo, cuando una tarea acapara el motor con microtareas y otra nunca llega a ejecutarse.

❌ **Mal**: `await Promise.resolve()` solo genera microtareas, y el `setTimeout` nunca llega a ejecutarse.

```js
let activo = true;
setTimeout(() => { activo = false; }, 10);   // nunca se ejecuta

async function acaparador() {
  while (activo) await Promise.resolve();    // el programa se cuelga
}
await acaparador();
```

✅ **Bien**: ceder el turno de verdad con un temporizador.

```js
async function amable() {
  while (activo) await sleep(0);             // deja respirar al resto
}
await amable();
```

### Bloqueo mutuo (deadlock)

❌ **Mal**: cada tarea bloquea los recursos en un orden distinto.

```js
const mutexA = new Mutex();
const mutexB = new Mutex();

const tarea1 = mutexA.ejecutar(async () => {
  await sleep(10);
  await mutexB.ejecutar(async () => console.log('tarea1 terminó'));
});

const tarea2 = mutexB.ejecutar(async () => {
  await sleep(10);
  await mutexA.ejecutar(async () => console.log('tarea2 terminó'));
});

await Promise.all([tarea1, tarea2]);
// Nunca se imprime nada: tarea1 espera a B y tarea2 espera a A para siempre
```

✅ **Bien**: bloquear siempre en el mismo orden (primero A, luego B).

```js
const tarea1 = mutexA.ejecutar(async () => {
  await sleep(10);
  await mutexB.ejecutar(async () => console.log('tarea1 terminó'));
});

const tarea2 = mutexA.ejecutar(async () => {
  await sleep(10);
  await mutexB.ejecutar(async () => console.log('tarea2 terminó'));
});

await Promise.all([tarea1, tarea2]);
// tarea1 terminó
// tarea2 terminó
```

### Bloqueo activo (livelock)

Las tareas no están bloqueadas, pero se ceden el paso mutuamente y nunca avanzan. Es difícil de reproducir en JS, porque un solo hilo rompe la simetría. La solución habitual es reintentar con un **retardo aleatorio**:

```js
async function reintentar(operacion, maxIntentos = 5) {
  for (let i = 0; i < maxIntentos; i++) {
    if (await operacion()) return true;
    await sleep(Math.random() * 20);   // retardo distinto en cada tarea: se rompe la simetría
  }
  return false;
}
```

### Productor-consumidor

Una cola de trabajo con un número limitado de trabajadores, para no saturar recursos (por ejemplo, 100 descargas con solo 3 a la vez).

```js
async function procesarConLimite(tareas, maxTrabajadores) {
  const resultados = new Array(tareas.length);
  let siguiente = 0;

  async function trabajador() {
    while (siguiente < tareas.length) {
      const i = siguiente++;                 // síncrono: ninguna otra tarea se cuela
      resultados[i] = await tareas[i]();
    }
  }

  await Promise.all(Array.from({ length: maxTrabajadores }, trabajador));
  return resultados;
}

// Uso: 10 tareas, pero solo 3 trabajadores a la vez
const tareas = Array.from({ length: 10 }, (_, i) => async () => {
  await sleep(50);
  return `resultado ${i}`;
});
console.log(await procesarConLimite(tareas, 3));
```

## 8. Cierre correcto

Hacer que un programa arranque es fácil; hacer que **termine bien** no. Hay que planificar el cierre desde el principio.

❌ **Mal**

```js
async function trabajador() {
  while (true) await sleep(20);   // nunca termina
}
```

✅ **Bien**: los trabajadores revisan una señal de cierre.

```js
async function trabajador(signal) {
  while (!signal.aborted) await sleep(20);
}

const control = new AbortController();
const tarea = trabajador(control.signal);
control.abort();   // "¡a cerrar!"
await tarea;
```

## 9. Probar código concurrente

Los fallos concurrentes aparecen una vez cada mil ejecuciones, así que hay que **forzarlos**: no ignorar los fallos "esporádicos", probar primero la lógica sin concurrencia y ejecutar **muchas tareas a la vez** con **retardos aleatorios** (*jiggle*).

❌ **Mal**: una sola llamada. La prueba pasa, pero el código está mal.

```js
await new Contador().incrementar();   // valor = 1, todo "bien"
```

✅ **Bien**

```js
const jiggle = () => sleep(Math.random() * 3);   // solo en pruebas
const contador = new Contador();                 // lee, await jiggle(), escribe
await Promise.all(Array.from({ length: 50 }, () => contador.incrementar()));
console.log(contador.valor); // 1 en vez de 50: ¡fallo detectado!
```

**Idea clave:** hazla **pequeña, aislada y bien probada**: comparte lo mínimo y protege solo lo necesario.
