# Comentarios

En cualquier lenguaje de programación, **la única fuente de la verdad es el código**, ya que los comentarios no se ejecutan, siempre compilan y tienden a quedarse obsoletos.

Antiguamente, las limitaciones de memoria obligaban a usar nombres crípticos y a llenar los archivos de comentarios. Hoy en día, el objetivo es escribir código autoexplicativo y reservar los comentarios únicamente para aquello que el código no puede expresar por sí mismo.

[No comentes código confuso: reescríbelo y explícalo en el código](#no-comentes-código-confuso-reescríbelo-y-explícalo-en-el-código)  
[Evita los comentarios redundantes y obvios](#evita-los-comentarios-redundantes-y-obvios)  
[Comenta el "por qué", las advertencias y lo que el código no puede contar](#comenta-el-por-qué-las-advertencias-y-lo-que-el-código-no-puede-contar)  
[No dejes código comentado](#no-dejes-código-comentado)  
[No escribas historiales de cambios ni menciones de autor](#no-escribas-historiales-de-cambios-ni-menciones-de-autor)  
[Evita marcadores de posición y comentarios de llave de cierre](#evita-marcadores-de-posición-y-comentarios-de-llave-de-cierre)  
[Evita comentarios obsoletos o engañosos](#evita-comentarios-obsoletos-o-engañosos)

## No comentes código confuso: reescríbelo y explícalo en el código

No comentes el código incorrecto o confuso: reescríbelo. Antes de escribir un comentario para explicar qué hace un bloque o una condición, piensa si puedes extraer una función o usar variables explicativas con buenos nombres.

❌ **Mal:**
```js
// Comprueba si el empleado tiene derecho a todos los beneficios
if (empleado.tipo === 1 && empleado.edad > 65 && empleado.activo) {
  aplicarBeneficios(empleado);
}
```

✅ **Bien:**
```js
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

❌ **Mal:**
```js
// Incrementa el contador en 1
contador++;

// Devuelve el precio total con IVA
function obtenerPrecioConIva(precio) {
  // Multiplica el precio por 1.21
  return precio * 1.21;
}
```

✅ **Bien:**
```js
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

❌ **Mal:**
```js
// Recorta los espacios del texto
const contenido = texto.trim();
procesarLista(contenido);
```

✅ **Bien:**
```js
// El trim() es crítico: eliminar los espacios iniciales evita que el parser
// interprete este elemento como una sublista anidada.
const contenido = texto.trim();
procesarLista(contenido);
```

## No dejes código comentado

Dejar bloques de código comentados es uno de los peores hábitos: nadie se atreve a borrarlo porque asume que alguien lo dejó ahí por algún motivo importante, y acaba acumulándose como código muerto y obsoleto. Para recuperar código antiguo ya existen los sistemas de control de versiones como Git.

❌ **Mal:**
```js
function calcularEnvio(total) {
  // if (total > 30) {
  //   return 0;
  // }
  // return 4.99;
  return total >= 50 ? 0 : 5.99;
}
```

✅ **Bien:**
```js
function calcularEnvio(total) {
  const LIMITE_ENVIO_GRATIS = 50;
  const COSTE_ESTANDAR = 5.99;

  return total >= LIMITE_ENVIO_GRATIS ? 0 : COSTE_ESTANDAR;
}
```

## No escribas historiales de cambios ni menciones de autor

Añadir diarios de cambios, fechas o firmas de quién modificó una función tenía sentido hace décadas, cuando no había control de versiones. Hoy en día esa información es inapropiada dentro del código porque Git (`git log`, `git blame`) la gestiona automáticamente con total precisión.

❌ **Mal:**
```js
/**
 * 10-11-2026: Creada función sumar (Chema)
 * 12-11-2026: Añadida validación de números (Pablo)
 */
function sumar(a, b) {
  return a + b;
}
```

✅ **Bien:**
```js
function sumar(a, b) {
  return a + b;
}
```

## Evita marcadores de posición y comentarios de llave de cierre

Usar líneas llenas de barras o asteriscos para separar secciones añade ruido innecesario. Del mismo modo, marcar el cierre de bloques (`} // if`, `} // while`) suele ser señal de que la función es demasiado larga y tiene demasiados niveles de anidamiento; la solución es dividirla en funciones más pequeñas.

❌ **Mal:**
```js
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

✅ **Bien:**
```js
function procesarPedidos(pedidos) {
  const pedidosActivos = pedidos.filter((pedido) => pedido.activo);
  pedidosActivos.forEach(enviar);
}
```

## Evita comentarios obsoletos o engañosos

Un comentario desactualizado es peor que no tener ningún comentario, porque genera falsas expectativas y provoca errores al mantener el software. Si modificas el código, actualiza o elimina el comentario asociado; mejor aún, haz que el código no necesite ese comentario.

❌ **Mal:**
```js
// Devuelve el precio con un 10% de descuento
function aplicarDescuento(precio) {
  return precio * 0.8;
}
```

✅ **Bien:**
```js
function aplicarDescuento(precio, porcentajeDescuento) {
  return precio * (1 - porcentajeDescuento / 100);
}
```
