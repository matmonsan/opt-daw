---
title: Programación avanzada aplicada al desarrollo web
description: "<strong>Módulo: </strong>Programación Web Avanzada <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
{% raw %}

[⌂ Volver al inicio](index.md)

## Índice

0. [Preparar el entorno](#0-preparar-el-entorno)
1. [Desestructuración y operador spread](#1-desestructuración-y-operador-spread)
2. [Programación funcional](#2-programación-funcional)
3. [Closures](#3-closures)
4. [Memoization y caché](#4-memoization-y-caché)
5. [Decoradores](#5-decoradores)
6. [Iteradores y generadores](#6-iteradores-y-generadores)
7. [Programación asíncrona](#7-programación-asíncrona)
8. [Actividades](#8-actividades)
    - [Actividad 1: desestructuración y spread](#actividad-1-desestructuración-y-spread)
    - [Actividad 2: programación funcional](#actividad-2-programación-funcional)
    - [Actividad 3: closures](#actividad-3-closures)
    - [Actividad 4: memoization y caché](#actividad-4-memoization-y-caché)
    - [Actividad 5: decoradores](#actividad-5-decoradores)
    - [Actividad 6: iteradores y generadores](#actividad-6-iteradores-y-generadores)
    - [Actividad 7: programación asíncrona](#actividad-7-programación-asíncrona)

Cada apartado tiene una explicación corta y ejemplos que se pueden copiar y ejecutar. En el apartado 8 hay una actividad con ejercicios cortos de cada apartado. Todo lo que se ve aquí se usa a diario en Vue: desestructurar respuestas de la API, copiar arrays con spread, `map` y `filter` en las plantillas, `async`/`await` para pedir datos...

---

## 0. Preparar el entorno

Los ejercicios se ejecutan con Node.js desde la terminal, sin navegador:

```bash
mkdir ud3
cd ud3
npm init -y
npm pkg set type=module     # permite usar import/export y await fuera de funciones
```

Cada ejercicio se guarda en un archivo (`ej1.js`, `ej2.js`...) y se ejecuta con:

```bash
node ej1.js
```

---

## 1. Desestructuración y operador spread

### 1.1. Desestructuración de objetos

La desestructuración extrae propiedades de un objeto y las guarda en variables, en una sola línea.

```js
const pelicula = { id: 1, titulo: 'Mi vecino Totoro', director: 'Hayao Miyazaki', anio: 1988, duracion: 86 }

// Sin desestructurar
const titulo1 = pelicula.titulo
const anio1 = pelicula.anio

// Desestructurando
const { titulo, anio } = pelicula
console.log(titulo, anio)            // Mi vecino Totoro 1988
```

Opciones útiles:

```js
const { titulo: nombre } = pelicula          // renombrar: crea la variable nombre
const { nota = 0 } = pelicula                // valor por defecto si no existe
const { id, ...resto } = pelicula            // resto = { titulo, director, anio, duracion }

// Objetos anidados
const sesion = { sala: { numero: 3, planta: 1 }, hora: '18:30' }
const { sala: { numero } } = sesion
console.log(numero)                           // 3
```

En los parámetros de una función es donde más se usa:

```js
function mostrar({ titulo, anio }) {
  console.log(`${titulo} (${anio})`)
}
mostrar(pelicula)                             // Mi vecino Totoro (1988)
```

### 1.2. Desestructuración de arrays

En los arrays se extrae por posición:

```js
const colores = ['rojo', 'verde', 'azul']
const [primero, segundo] = colores            // 'rojo', 'verde'
const [, , tercero] = colores                 // 'azul' (se saltan posiciones)

// Intercambiar dos variables
let a = 1, b = 2;
[a, b] = [b, a]
```

### 1.3. Operador spread `...`

El operador spread expande los elementos de un array o las propiedades de un objeto. Sirve sobre todo para copiar y combinar sin modificar el original.

```js
// Arrays
const frutas = ['pera', 'manzana']
const masFrutas = [...frutas, 'kiwi']        // ['pera', 'manzana', 'kiwi']
const copia = [...frutas]                    // copia independiente
const todas = [...frutas, ...['uva', 'mango']]

console.log(Math.max(...[4, 9, 2]))          // 9

// Objetos
const actualizada = { ...pelicula, duracion: 90 }    // copia con la duración cambiada
const conGenero = { ...pelicula, genero: 'animación' }
```

### 1.4. Parámetro rest

Los mismos tres puntos en los parámetros de una función recogen todos los argumentos en un array:

```js
function sumar(...numeros) {
  return numeros.reduce((total, n) => total + n, 0)
}
sumar(1, 2, 3, 4)       // 10
```

| Uso | Dónde aparece `...` | Qué hace |
|---|---|---|
| Spread | Al crear un array u objeto o al llamar a una función | Expande |
| Rest | En la desestructuración o en los parámetros | Agrupa |

---

## 2. Programación funcional

La programación funcional construye los programas a partir de funciones pequeñas, predecibles y que no modifican los datos. Tres ideas básicas:

### 2.1. Funciones puras

Una función es pura si cumple dos condiciones:

1. Con los mismos argumentos devuelve siempre el mismo resultado.
2. No tiene efectos secundarios: no modifica variables externas, no escribe en pantalla, no hace peticiones.

```js
// Pura: solo depende de sus parámetros
function minutosAHoras(minutos) {
  return minutos / 60
}

// Impura: depende de una variable externa y la modifica
let minutosVistos = 0
function verPelicula(minutos) {
  minutosVistos += minutos
  return minutosVistos
}
```

Las funciones puras son fáciles de probar y de reutilizar, porque no dependen de nada más.

### 2.2. Inmutabilidad

Inmutable significa que los datos no se modifican: en lugar de cambiar un array u objeto, se crea uno nuevo.

```js
const favoritas = [{ titulo: 'Mi vecino Totoro', nota: 8 }]

// Mutable (evitar): cambia el array original
favoritas.push({ titulo: 'El viaje de Chihiro', nota: 9 })

// Inmutable: crea un array nuevo
const nuevasFavoritas = [...favoritas, { titulo: 'El viaje de Chihiro', nota: 9 }]

// Modificar un elemento sin mutar
const conNotaCambiada = favoritas.map(p => p.titulo === 'Mi vecino Totoro' ? { ...p, nota: 10 } : p)

// Eliminar sin mutar
const sinTotoro = favoritas.filter(p => p.titulo !== 'Mi vecino Totoro')
```

> **Nota:** `const` impide reasignar la variable, pero no impide cambiar el contenido de un array u objeto. Para congelar un objeto se usa `Object.freeze(objeto)`.

| Mutan el original (evitar) | Crean uno nuevo (preferir) |
|---|---|
| `push`, `pop`, `splice` | `[...array, x]`, `filter`, `slice` |
| `sort`, `reverse` | `toSorted`, `toReversed` |
| `objeto.prop = x` | `{ ...objeto, prop: x }` |

### 2.3. Funciones de orden superior: `map`, `filter`, `reduce`

Una función de orden superior recibe o devuelve otra función. Las más usadas son los métodos de los arrays:

```js
const peliculas = [
  { titulo: 'Mi vecino Totoro', director: 'Hayao Miyazaki', anio: 1988, duracion: 86 },
  { titulo: 'El viaje de Chihiro', director: 'Hayao Miyazaki', anio: 2001, duracion: 124 },
  { titulo: 'La tumba de las luciérnagas', director: 'Isao Takahata', anio: 1988, duracion: 89 }
]

// map: transforma cada elemento → array del mismo tamaño
const titulos = peliculas.map(p => p.titulo)
// ['Mi vecino Totoro', 'El viaje de Chihiro', 'La tumba de las luciérnagas']

// filter: se queda con los que cumplen la condición
const cortas = peliculas.filter(p => p.duracion < 100)    // Totoro y La tumba de las luciérnagas

// reduce: reduce el array a un único valor
const minutos = peliculas.reduce((suma, p) => suma + p.duracion, 0)   // 299

// find, some, every
const chihiro = peliculas.find(p => p.titulo === 'El viaje de Chihiro')
const hayLargas = peliculas.some(p => p.duracion > 120)   // true
const todasRecientes = peliculas.every(p => p.anio > 1980) // true

// Encadenar
const minutosMiyazaki = peliculas
  .filter(p => p.director === 'Hayao Miyazaki')
  .map(p => p.duracion)
  .reduce((suma, duracion) => suma + duracion, 0)         // 210
```

---

## 3. Closures

Un *closure* (clausura) es una función que recuerda las variables del lugar donde se creó, aunque ese lugar ya haya terminado de ejecutarse.

```js
function crearContador() {
  let cuenta = 0                     // variable privada

  return function () {
    cuenta++
    return cuenta
  }
}

const contador = crearContador()
console.log(contador())   // 1
console.log(contador())   // 2
console.log(contador())   // 3
console.log(cuenta)       // ✖ ReferenceError: cuenta no existe fuera
```

`crearContador` ya terminó, pero la función devuelta sigue teniendo acceso a `cuenta`. Nadie más puede leerla ni modificarla: está encapsulada.

### 3.1. Encapsular datos

Con un closure se pueden crear objetos con datos privados, accesibles solo a través de sus funciones:

```js
function crearCuenta(saldoInicial) {
  let saldo = saldoInicial

  return {
    ingresar(cantidad) {
      if (cantidad <= 0) throw new Error('Cantidad no válida')
      saldo += cantidad
    },
    retirar(cantidad) {
      if (cantidad > saldo) throw new Error('Saldo insuficiente')
      saldo -= cantidad
    },
    consultar() {
      return saldo
    }
  }
}

const cuenta = crearCuenta(100)
cuenta.ingresar(50)
console.log(cuenta.consultar())   // 150
cuenta.saldo = 1000000            // no sirve de nada: saldo no es una propiedad
console.log(cuenta.consultar())   // 150
```

### 3.2. Fábricas de funciones

Un closure también permite crear funciones configuradas:

```js
function crearDescuento(porcentaje) {
  return precio => precio * (1 - porcentaje / 100)
}

const carnetJoven = crearDescuento(20)
const diaDelEspectador = crearDescuento(30)
console.log(carnetJoven(8))        // 6.4  (entrada de 8 € con un 20 % de descuento)
console.log(diaDelEspectador(8))   // 5.6
```

> **Nota:** los *stores* de Pinia y los componentes con `<script setup>` funcionan gracias a closures: las funciones del componente recuerdan sus `ref`.

---

## 4. Memoization y caché

Guardar resultados ya calculados evita repetir operaciones costosas.

- **Memoization:** guardar el resultado de una función según sus argumentos. Si se vuelve a llamar con los mismos, se devuelve el resultado guardado.
- **Caché:** la misma idea aplicada a datos externos, por ejemplo las respuestas de una API.

### 4.1. Memoization

Se implementa con un closure que guarda los resultados en un `Map`:

```js
function memoizar(fn) {
  const cache = new Map()

  return function (n) {
    if (cache.has(n)) {
      return cache.get(n)            // ya calculado
    }
    const resultado = fn(n)
    cache.set(n, resultado)
    return resultado
  }
}
```

Ejemplo con una operación lenta:

```js
function cuadradoLento(n) {
  for (let i = 0; i < 1e9; i++) {}    // simula un cálculo costoso
  return n * n
}

const cuadradoRapido = memoizar(cuadradoLento)

console.time('primera')
cuadradoRapido(9)
console.timeEnd('primera')            // ~ 500 ms

console.time('segunda')
cuadradoRapido(9)
console.timeEnd('segunda')            // ~ 0.01 ms
```

Solo tiene sentido memoizar funciones puras: si el resultado dependiera de algo externo, el valor guardado podría quedar desactualizado.

### 4.2. Caché de peticiones

Si varios componentes piden la misma URL, no hace falta pedirla varias veces:

```js
const cache = new Map()

async function obtenerJSON(url) {
  if (cache.has(url)) {
    console.log('Desde la caché:', url)
    return cache.get(url)
  }
  console.log('Petición a la API:', url)
  const respuesta = await fetch(url)
  const datos = await respuesta.json()
  cache.set(url, datos)
  return datos
}

const TOTORO = 'https://ghibliapi.vercel.app/films/58611129-2dbc-4a81-a72f-77ddfc1b1b49'

await obtenerJSON(TOTORO)   // Petición a la API
await obtenerJSON(TOTORO)   // Desde la caché
```

En el navegador, si se quiere que la caché sobreviva a una recarga, se guarda en `localStorage` (solo admite texto, por eso se usa `JSON.stringify` y `JSON.parse`):

```js
localStorage.setItem('categorias', JSON.stringify(datos))
const guardado = JSON.parse(localStorage.getItem('categorias'))
```

---

## 5. Decoradores

Un decorador es una función que recibe otra función y devuelve una versión ampliada con un comportamiento extra (registrar las llamadas, medir el tiempo, comprobar permisos...), sin modificar el código original. La función `memoizar` del apartado anterior ya es un decorador.

### 5.1. Decoradores como funciones

```js
function conRegistro(fn) {
  return function (...args) {
    console.log(`Llamada a ${fn.name} con`, args)
    const resultado = fn(...args)
    console.log(`Resultado:`, resultado)
    return resultado
  }
}

function sumar(a, b) {
  return a + b
}

const sumarConRegistro = conRegistro(sumar)
sumarConRegistro(2, 3)
// Llamada a sumar con [ 2, 3 ]
// Resultado: 5
```

Otro ejemplo: medir cuánto tarda una función.

```js
function medirTiempo(fn) {
  return function (...args) {
    const inicio = performance.now()
    const resultado = fn(...args)
    console.log(`${fn.name} tardó ${(performance.now() - inicio).toFixed(2)} ms`)
    return resultado
  }
}
```

Los decoradores se pueden combinar: `medirTiempo(conRegistro(sumar))`.

### 5.2. La sintaxis `@` en TypeScript

TypeScript (y Angular, que lo usa constantemente) permite aplicar decoradores a los métodos de una clase con `@`, igual que las anotaciones de Spring:

```ts
function registrar(metodo: any, contexto: ClassMethodDecoratorContext) {
  return function (this: any, ...args: any[]) {
    console.log(`Llamada a ${String(contexto.name)} con`, args)
    return metodo.apply(this, args)
  }
}

class Calculadora {
  @registrar
  sumar(a: number, b: number) {
    return a + b
  }
}

new Calculadora().sumar(2, 3)   // Llamada a sumar con [ 2, 3 ]
```

> **Nota:** la sintaxis `@` todavía no funciona en JavaScript puro en los navegadores ni en Node; necesita TypeScript. La versión con funciones del apartado 5.1 funciona en cualquier sitio.

---

## 6. Iteradores y generadores

### 6.1. Iteradores

Un iterable es cualquier cosa que se puede recorrer con `for...of`: arrays, cadenas, `Map`, `Set`...

```js
for (const letra of 'Hola') console.log(letra)
for (const [clave, valor] of new Map([['a', 1], ['b', 2]])) console.log(clave, valor)
```

Por dentro, `for...of` usa un iterador: un objeto con un método `next()` que devuelve cada vez `{ value, done }`.

```js
const iterador = ['a', 'b'][Symbol.iterator]()
console.log(iterador.next())   // { value: 'a', done: false }
console.log(iterador.next())   // { value: 'b', done: false }
console.log(iterador.next())   // { value: undefined, done: true }
```

Escribir iteradores a mano es incómodo. Para eso existen los generadores.

### 6.2. Generadores

Un generador es una función que se declara con `function*` y que puede pausarse con `yield`. Cada `yield` entrega un valor y la función se detiene hasta que se le pide el siguiente.

```js
function* numeros() {
  yield 1
  yield 2
  yield 3
}

for (const n of numeros()) {
  console.log(n)             // 1, 2, 3
}

const lista = [...numeros()] // [1, 2, 3]
```

Los valores se generan bajo demanda, de uno en uno. Esto permite incluso secuencias infinitas:

```js
function* idsInfinitos() {
  let id = 1
  while (true) {
    yield id++
  }
}

const ids = idsInfinitos()
console.log(ids.next().value)   // 1
console.log(ids.next().value)   // 2
```

Ejemplo práctico: dividir una colección en páginas.

```js
function* paginar(elementos, tamano) {
  for (let i = 0; i < elementos.length; i += tamano) {
    yield elementos.slice(i, i + tamano)
  }
}

const alumnos = ['Ana', 'Luis', 'Eva', 'Juan', 'Sara']
for (const pagina of paginar(alumnos, 2)) {
  console.log(pagina)     // ['Ana', 'Luis'], ['Eva', 'Juan'], ['Sara']
}
```

### 6.3. Generadores asíncronos

Si cada valor hay que pedirlo a una API, se usa un generador asíncrono (`async function*`) y se recorre con `for await...of`. Este ejemplo pide a la [API de Studio Ghibli](https://ghibliapi.vercel.app) varias películas, una detrás de otra, y entrega cada una en cuanto llega:

```js
const ids = [
  '58611129-2dbc-4a81-a72f-77ddfc1b1b49',   // Mi vecino Totoro
  'dc2e6bd1-8156-4886-adff-b39e6043af0c',   // El viaje de Chihiro
  '2baf70d1-42bb-4437-b551-e5fed5a87abe'    // El castillo en el cielo
]

async function* peliculasUnaAUna(ids) {
  for (const id of ids) {
    const respuesta = await fetch(`https://ghibliapi.vercel.app/films/${id}`)
    yield await respuesta.json()
  }
}

for await (const pelicula of peliculasUnaAUna(ids)) {
  console.log(`Recibida: ${pelicula.title} (${pelicula.release_date})`)
}
// Recibida: My Neighbor Totoro (1988)
// Recibida: Spirited Away (2001)
// Recibida: Castle in the Sky (1986)
```

Así se procesa cada película en cuanto llega, sin esperar a tener todos los datos.

---

## 7. Programación asíncrona

### 7.1. Código bloqueante y no bloqueante

JavaScript ejecuta una sola tarea a la vez. Si una operación lenta (una petición a una API, leer un archivo) bloqueara el programa, la página se quedaría congelada. Por eso esas operaciones son asíncronas: se lanzan, el programa sigue, y cuando terminan se procesa el resultado.

```js
console.log('1. Inicio')
setTimeout(() => console.log('3. Han pasado 2 segundos'), 2000)
console.log('2. Fin')
// 1. Inicio
// 2. Fin
// 3. Han pasado 2 segundos
```

### 7.2. Promesas

Una promesa representa un valor que llegará en el futuro. Tiene tres estados: pendiente, cumplida (*fulfilled*) o rechazada (*rejected*).

```js
function esperar(ms) {
  return new Promise(resolve => setTimeout(resolve, ms))
}

fetch('https://ghibliapi.vercel.app/films/58611129-2dbc-4a81-a72f-77ddfc1b1b49')
  .then(respuesta => respuesta.json())
  .then(pelicula => console.log(pelicula.title))      // My Neighbor Totoro
  .catch(error => console.error('Error:', error.message))
```

### 7.3. `async` y `await`

`async`/`await` permite escribir código asíncrono como si fuera secuencial. Es la forma recomendada:

- Una función `async` siempre devuelve una promesa.
- `await` espera a que la promesa termine y devuelve su valor. Solo se puede usar dentro de funciones `async` (o en módulos, fuera de funciones).

```js
const TOTORO = '58611129-2dbc-4a81-a72f-77ddfc1b1b49'
const CHIHIRO = 'dc2e6bd1-8156-4886-adff-b39e6043af0c'
const LAPUTA = '2baf70d1-42bb-4437-b551-e5fed5a87abe'

async function mostrarPelicula(id) {
  const respuesta = await fetch(`https://ghibliapi.vercel.app/films/${id}`)
  const pelicula = await respuesta.json()
  console.log(pelicula.title)
}

await mostrarPelicula(TOTORO)      // My Neighbor Totoro
```

### 7.4. Control de errores

Los errores se capturan con `try...catch`. Hay que tener en cuenta que `fetch` no lanza error con un `404` o un `500`: solo falla si no hay conexión. Por eso se comprueba `respuesta.ok`.

```js
async function obtenerPelicula(id) {
  try {
    const respuesta = await fetch(`https://ghibliapi.vercel.app/films/${id}`)
    if (!respuesta.ok) {
      throw new Error(`La API respondió ${respuesta.status}`)
    }
    return await respuesta.json()
  } catch (error) {
    console.error('No se pudo obtener la película:', error.message)
    return null
  } finally {
    console.log('Petición terminada')    // se ejecuta siempre
  }
}

await obtenerPelicula(TOTORO)        // la película
await obtenerPelicula('no-existe')   // La API respondió 404 → null
```

### 7.5. Varias peticiones a la vez

Si las peticiones no dependen unas de otras, se lanzan en paralelo con `Promise.all`, que es mucho más rápido que hacerlas una detrás de otra:

```js
// Secuencial: una tras otra (lento)
const totoro = await obtenerPelicula(TOTORO)
const chihiro = await obtenerPelicula(CHIHIRO)

// En paralelo (rápido)
const [a, b, c] = await Promise.all([
  obtenerPelicula(TOTORO),
  obtenerPelicula(CHIHIRO),
  obtenerPelicula(LAPUTA)
])
```

Si alguna falla, `Promise.all` falla entero. `Promise.allSettled` espera a todas e informa del resultado de cada una.

### 7.6. Asincronía y experiencia de usuario

En una interfaz, cada operación asíncrona debe informar al usuario de lo que pasa:

| Situación | Qué hacer |
|---|---|
| Mientras espera | Mostrar «Cargando...» o un indicador y desactivar el botón para evitar dobles clics |
| Si falla | Mostrar un mensaje comprensible, nunca una pantalla en blanco |
| Si termina bien | Mostrar los datos o un aviso de confirmación |

En Vue se traduce en tres variables reactivas, como en la [UD2](ud2.md#61-cargar-datos-al-mostrar-el-componente):

```js
const cargando = ref(false)
const error = ref(null)

async function guardar() {
  cargando.value = true
  error.value = null
  try {
    await api.post('/valoraciones', valoracion)
  } catch (e) {
    error.value = 'No se ha podido guardar tu valoración'
  } finally {
    cargando.value = false
  }
}
```

```vue
<button @click="guardar" :disabled="cargando">
  {{ cargando ? 'Guardando...' : 'Guardar' }}
</button>
<p v-if="error" class="error">{{ error }}</p>
```

---

## 8. Actividades

Cada actividad reúne varios ejercicios cortos de un apartado. Guarda cada ejercicio en su propio archivo (`a1-ej1.js`, `a1-ej2.js`...) y ejecútalo con `node`.

### Actividad 1: desestructuración y spread

1. Dado `const sesion = { pelicula: 'El viaje de Chihiro', sala: { numero: 2, planta: 1 }, hora: '20:00' }`, obtén en una sola línea `pelicula`, `numero` y una variable `idioma` que valga `'VOSE'` por defecto.
2. Escribe `function presentar({ titulo, anio, director })` que devuelva `"El viaje de Chihiro (2001), de Hayao Miyazaki"`.
3. Crea una sesión igual a la del ejercicio 1 pero con `hora: '22:15'`, sin modificar la original. Comprueba con `console.log` que la original no ha cambiado.
4. Dados `const animacion = ['Mi vecino Totoro', 'Ponyo']` y `const drama = ['Only Yesterday']`, crea con spread el array `todas`, que contenga las tres películas y además `'Arrietty'` al final.
5. Escribe `media(...notas)` que devuelva la media de cualquier número de notas: `media(8, 9, 7)` devuelve `8`.

### Actividad 2: programación funcional

1. Indica cuáles de estas funciones son puras y por qué: `(a, b) => a + b`, `() => Math.random()`, `(lista) => { lista.push(1); return lista }`, `(n) => console.log(n)`.
2. Con el array `peliculas` del apartado 2.3, obtén sin bucles `for`: los títulos en mayúsculas, la película más larga y la duración media.
3. Escribe la función pura `peliculasDe(peliculas, director)`, que devuelva solo las películas de ese director.
4. Escribe `anadirHoras(peliculas)`, que devuelva un array nuevo en el que cada película tenga además la propiedad `horas` (la duración en horas, con un decimal). Comprueba que el array original no cambia.
5. Con `reduce`, obtén un objeto con el número de películas de cada año: `{ 1988: 2, 2001: 1 }`.

### Actividad 3: closures

1. Crea `crearGeneradorId(prefijo)`, que devuelva una función que genere `'ENT-1'`, `'ENT-2'`... cada vez que se llama (por ejemplo, para numerar entradas).
2. Crea `crearSaludo(cine)`, que devuelva una función que reciba un nombre: `crearSaludo('Cines Luna')('Ana')` devuelve `"Bienvenida a Cines Luna, Ana"`.
3. Crea `crearContadorVisionados()` con las funciones `ver()` y `total()`. La cuenta no debe poder modificarse desde fuera.
4. Crea `crearListaFavoritas()` con las funciones `agregar(pelicula)`, `eliminar(titulo)`, `minutosTotales()` y `listar()`. La lista de películas no debe ser accesible desde fuera y `listar()` debe devolver una copia.

### Actividad 4: memoization y caché

1. Escribe la función lenta `calcularRecaudacion(espectadores)`, con un bucle vacío de `1e9` vueltas antes de devolver `espectadores * 8`. Memoízala y mide con `console.time` la primera y la segunda llamada con el mismo valor.
2. Modifica `memoizar` para que muestre por consola `Desde la caché` cuando devuelva un resultado guardado.
3. Pide tres veces la misma película con `obtenerJSON` y comprueba que solo se hace una petición real.
4. Modifica `obtenerJSON` para que los datos guardados caduquen a los 10 segundos: guarda junto a los datos la hora (`Date.now()`) y, si han pasado más de 10 000 ms, vuelve a pedirlos.

### Actividad 5: decoradores

1. Aplica el decorador `conRegistro` a la función `minutosAHoras` y comprueba lo que muestra al llamarla.
2. Escribe el decorador `soloPositivos(fn)`, que lance un error si algún argumento es negativo y, si no, llame a `fn`. Aplícalo a `minutosAHoras`.
3. Escribe el decorador `unaVez(fn)`, que ejecute `fn` solo la primera vez y, en las siguientes llamadas, devuelva el primer resultado. Pruébalo con una función que muestre un mensaje de bienvenida.
4. Combina dos decoradores: `medirTiempo(conRegistro(minutosAHoras))`.

### Actividad 6: iteradores y generadores

1. Crea el generador `rango(inicio, fin, paso)` y úsalo con `for...of` para mostrar `0, 5, 10, 15, 20`.
2. Crea el generador infinito `sesiones(horas)`, que devuelva las horas en bucle (`'16:00', '18:30', '21:00', '16:00'...`), y muestra las 7 primeras.
3. Usa el generador `paginar` para mostrar una lista de 10 títulos de películas en páginas de 3.
4. Pide `GET https://ghibliapi.vercel.app/films`, obtén los `id` de todas las películas con `map` y usa `peliculasUnaAUna` para mostrar el título y la duración de cada una según llega. Al final muestra la duración total. Recuerda que `running_time` llega como texto: conviértelo con `Number()`.

### Actividad 7: programación asíncrona

1. Escribe `async function cuentaAtras(n)`, que muestre `n, n-1... 1, ¡Empieza la película!` esperando un segundo entre cada número (usa la función `esperar`).
2. Escribe `obtenerPersonaje(id)` contra `https://ghibliapi.vercel.app/people/${id}` con control de errores, y pruébala con un id existente (búscalo en `https://ghibliapi.vercel.app/people`) y otro inexistente.
3. Obtén en paralelo las películas `TOTORO`, `CHIHIRO` y `LAPUTA` con `Promise.all` y muestra la suma de sus duraciones. Mide con `console.time` la diferencia con hacerlo de forma secuencial.
4. Escribe `cargarCartelera()`, que muestre `Cargando...`, pida `GET https://ghibliapi.vercel.app/films` y después muestre `Hay 22 películas en cartelera`. Si la URL está mal escrita, debe mostrar `No se han podido cargar las películas` en lugar de detener el programa.

{% endraw %}
