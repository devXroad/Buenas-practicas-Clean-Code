# Funciones

Las funciones son los bloques básicos sobre los que se construye cualquier programa. Aunque en esta guía todos los ejemplos están escritos en **JavaScript**, los principios que se explican aquí son **universales**: se aplican exactamente igual en Java, PHP, Python, C# o cualquier otro lenguaje de programación.

Escribir funciones limpias hace que el código sea más fácil de leer, entender, probar y mantener en equipo. A continuación se recogen los consejos más importantes con ejemplos sencillos.

---

[Una función debe hacer una sola cosa (y ser pequeña)](#1-una-función-debe-hacer-una-sola-cosa-y-ser-pequeña)

[Usar nombres descriptivos con verbos claros](#2-usar-nombres-descriptivos-con-verbos-claros)

[Limitar el número de parámetros (idealmente 2 o menos)](#3-limitar-el-número-de-parámetros-idealmente-2-o-menos)

[Usar valores por defecto en los parámetros](#4-usar-valores-por-defecto-en-los-parámetros)

[Evitar banderas (*flags*) booleanas como parámetros](#5-evitar-banderas-flags-booleanas-como-parámetros)

[Preferir funciones puras y evitar efectos secundarios](#6-preferir-funciones-puras-y-evitar-efectos-secundarios)

[Separar consultas de comandos (CQS)](#7-separar-consultas-de-comandos-cqs)

[Usar cláusulas de guarda (*early return*) para evitar anidamiento](#8-usar-cláusulas-de-guarda-early-return-para-evitar-anidamiento)

[No repetir código (DRY) extrayendo funciones](#9-no-repetir-código-dry-extrayendo-funciones)

---

## 1. Una función debe hacer una sola cosa (y ser pequeña)

Es la regla más importante al diseñar funciones en cualquier lenguaje. Si una función intenta encargarse de varias tareas a la vez (por ejemplo, filtrar datos, transformarlos y mostrarlos o enviarlos), crece demasiado, se vuelve difícil de entender y cuesta mucho reutilizarla o probarla por separado.

Lo recomendable es que cada función sea corta y tenga una **única responsabilidad**: si al explicar lo que hace necesitas usar varias veces la palabra *"y"* (*"filtra usuarios **y** calcula descuentos **y** envía correos"*), es una señal clara de que conviene dividirla en funciones más pequeñas.

<div style="background-color: rgba(248, 81, 73, 0.12); border-left: 5px solid #f85149; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**❌ Código erróneo**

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

</div>

<div style="background-color: rgba(46, 160, 67, 0.12); border-left: 5px solid #2ea043; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**✅ Código correcto**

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

</div>

---

## 2. Usar nombres descriptivos con verbos claros

El nombre de una función debe dejar claro **qué hace exactamente** sin que otra persona tenga que abrirla y leer su código interno. Por convención universal, como las funciones representan acciones, sus nombres deben ser **verbos o frases verbales** (`calcularTotal`, `validarCorreo`, `aplicarDescuentoPorcentaje`).

Un nombre un poco más largo pero descriptivo es siempre mejor que uno corto y ambiguo como `procesar`, `hacer` o `calcular`.

<div style="background-color: rgba(248, 81, 73, 0.12); border-left: 5px solid #f85149; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**❌ Código erróneo**

```javascript
// ¿Qué calcula? ¿Suma, resta un importe fijo o aplica un porcentaje?
function calcular(precio, valor) {
  return precio - (precio * valor) / 100;
}

console.log(calcular(100, 20)); // 80
```

</div>

<div style="background-color: rgba(46, 160, 67, 0.12); border-left: 5px solid #2ea043; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**✅ Código correcto**

```javascript
// El nombre indica exactamente la acción y el significado de sus parámetros
function aplicarDescuentoPorcentaje(precio, porcentaje) {
  return precio - (precio * porcentaje) / 100;
}

console.log(aplicarDescuentoPorcentaje(100, 20)); // 80
```

</div>

---

## 3. Limitar el número de parámetros (idealmente 2 o menos)

Cuantos más parámetros recibe una función (mayor **aridad**), más difícil es recordar en qué orden pasarlos, entender cada llamada y probar todas las combinaciones posibles. Lo ideal en cualquier lenguaje es tener **0, 1 o 2 parámetros**.

Cuando una función necesita recibir varios datos relacionados, es mucho mejor agruparlos en una sola estructura (un objeto). En JavaScript moderno esto queda especialmente limpio gracias a la **desestructuración de objetos**, ya que deja ver el nombre de cada dato en la propia llamada y el orden deja de importar.

<div style="background-color: rgba(248, 81, 73, 0.12); border-left: 5px solid #f85149; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**❌ Código erróneo**

```javascript
function crearMenu(titulo, cuerpo, textoBoton, cancelable) {
  return { titulo, cuerpo, textoBoton, cancelable };
}

// Al leer esta llamada cuesta saber qué significa cada parámetro y su orden
const menu = crearMenu("Salir", "¿Guardar cambios?", "Aceptar", true);
console.log(menu);
```

</div>

<div style="background-color: rgba(46, 160, 67, 0.12); border-left: 5px solid #2ea043; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**✅ Código correcto**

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

</div>

---

## 4. Usar valores por defecto en los parámetros

En lugar de comprobar manualmente dentro de la función si un parámetro llegó vacío o usar el operador lógico `||` (cortocircuito), es más limpio declarar **valores por defecto** directamente en la cabecera de la función.

En JavaScript este detalle es especialmente importante: el operador `||` sustituye cualquier valor *falsy* (`0`, `""`, `false`, `null`, `NaN`), lo que provoca errores silenciosos cuando el `0` o `false` son datos válidos. En cambio, un parámetro por defecto solo se aplica cuando el argumento es estrictamente `undefined`.

<div style="background-color: rgba(248, 81, 73, 0.12); border-left: 5px solid #f85149; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**❌ Código erróneo**

```javascript
function calcularPrecioFinal(precio, descuento) {
  // Error: si pasamos 0 de descuento, 0 || 10 evalúa a 10
  const descuentoAplicado = descuento || 10;
  return precio - descuentoAplicado;
}

console.log(calcularPrecioFinal(50, 0)); // Devuelve 40 en lugar de 50
```

</div>

<div style="background-color: rgba(46, 160, 67, 0.12); border-left: 5px solid #2ea043; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**✅ Código correcto**

```javascript
function calcularPrecioFinal(precio, descuento = 10) {
  // Solo aplica 10 si descuento es undefined; respeta el 0
  return precio - descuento;
}

console.log(calcularPrecioFinal(50, 0)); // Devuelve 50
console.log(calcularPrecioFinal(50));    // Devuelve 40 (usa el valor por defecto)
```

</div>

---

## 5. Evitar banderas (*flags*) booleanas como parámetros

Pasar un parámetro booleano (`true` / `false`) para decidir qué camino tomar dentro de una función indica que **esa función está haciendo dos cosas distintas**: una cuando recibe `true` y otra cuando recibe `false`.

Además, al leer la llamada desde fuera (`crearArchivo("datos.txt", true)`), nadie sabe qué significa ese `true` sin ir a consultar la definición de la función. La solución universal es dividirla en **dos funciones con nombres explícitos**.

<div style="background-color: rgba(248, 81, 73, 0.12); border-left: 5px solid #f85149; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**❌ Código erróneo**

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

</div>

<div style="background-color: rgba(46, 160, 67, 0.12); border-left: 5px solid #2ea043; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**✅ Código correcto**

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

</div>

---

## 6. Preferir funciones puras y evitar efectos secundarios

Una **función pura** cumple dos reglas muy sencillas: ante los mismos argumentos **siempre devuelve el mismo resultado**, y **no produce efectos secundarios** (no modifica variables globales ni altera los objetos o arrays que recibe como parámetros).

En JavaScript los arrays y objetos se pasan por referencia: si una función modifica directamente el array que recibe (por ejemplo usando `.push()`), cambia los datos en otras partes del programa de forma inesperada. Devolver una copia nueva con el operador *spread* (`...`) hace que el código sea predecible y mucho más fácil de depurar.

<div style="background-color: rgba(248, 81, 73, 0.12); border-left: 5px solid #f85149; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**❌ Código erróneo**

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

</div>

<div style="background-color: rgba(46, 160, 67, 0.12); border-left: 5px solid #2ea043; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**✅ Código correcto**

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

</div>

---

## 7. Separar consultas de comandos (CQS)

El principio **CQS** (*Command-Query Separation*) establece que una función debe ser una de estas dos cosas, pero **nunca ambas a la vez**:

- **Consulta**: responde una pregunta devolviendo un valor, **sin modificar** ningún dato del sistema.
- **Comando**: realiza una acción que **modifica** el estado, sin mezclar comprobaciones ocultas con efectos inesperados.

Cuando una parte del programa necesita cambiar su propio estado, ese cambio debe quedar aislado en un comando con un nombre explícito, nunca escondido dentro de una función que parece limitarse a consultar un dato.

<div style="background-color: rgba(248, 81, 73, 0.12); border-left: 5px solid #f85149; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**❌ Código erróneo**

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

</div>

<div style="background-color: rgba(46, 160, 67, 0.12); border-left: 5px solid #2ea043; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**✅ Código correcto**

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

</div>

---

## 8. Usar cláusulas de guarda (*early return*) para evitar anidamiento

Una costumbre heredada de lenguajes antiguos es forzar que cada función tenga un único `return` al final. En funciones modernas eso suele provocar estructuras llenas de `if` dentro de `else` con mucha indentación (código difícil de seguir).

Con las **cláusulas de guarda**, comprobamos al principio de la función los casos inválidos o límite y salimos de inmediato con `return`. Así reducimos niveles de sangrado, evitamos ejecutar código innecesario y dejamos el caso principal mucho más limpio y legible.

<div style="background-color: rgba(248, 81, 73, 0.12); border-left: 5px solid #f85149; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**❌ Código erróneo**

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

</div>

<div style="background-color: rgba(46, 160, 67, 0.12); border-left: 5px solid #2ea043; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**✅ Código correcto**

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

</div>

---

## 9. No repetir código (DRY) extrayendo funciones

El principio **DRY** (*Don't Repeat Yourself* — no te repitas) busca evitar que una misma lógica aparezca copiada en varios lugares del programa. Cuando duplicamos código, cualquier cambio futuro (como actualizar un impuesto o corregir un fallo) obliga a buscar y modificar todas las copias, multiplicando el riesgo de dejar errores atrás.

Siempre que dos o más funciones repitan el mismo cálculo o proceso, conviene **extraer esa lógica común** a una función reutilizable y llamarla desde donde se necesite.

<div style="background-color: rgba(248, 81, 73, 0.12); border-left: 5px solid #f85149; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**❌ Código erróneo**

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

</div>

<div style="background-color: rgba(46, 160, 67, 0.12); border-left: 5px solid #2ea043; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

**✅ Código correcto**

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

</div>
