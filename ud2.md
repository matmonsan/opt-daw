---
title: Tecnologías web con Vue.js
description: "<strong>Módulo: </strong>Programación Web Avanzada <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
{% raw %}

[⌂ Volver al inicio](index.md)

## Índice

1. [Frameworks del desarrollo web: Vue.js](#1-frameworks-del-desarrollo-web-vuejs)
2. [Crear un proyecto Vue](#2-crear-un-proyecto-vue)
3. [Componentes de un solo archivo](#3-componentes-de-un-solo-archivo)
4. [Plantillas y reactividad](#4-plantillas-y-reactividad)
5. [Comunicación entre componentes](#5-comunicación-entre-componentes)
6. [Consumir una API](#6-consumir-una-api)
7. [Vue Router](#7-vue-router)
8. [Librerías de desarrollo web](#8-librerías-de-desarrollo-web)
9. [Preprocesadores y postprocesadores](#9-preprocesadores-y-postprocesadores)
10. [Extensiones del lenguaje y superconjuntos tipados](#10-extensiones-del-lenguaje-y-superconjuntos-tipados)
11. [Componentes web](#11-componentes-web)
12. [Verificar y documentar](#12-verificar-y-documentar)
13. [Actividades](#13-actividades)
    - [Actividad 1: documentar la instalación del entorno](#actividad-1-documentar-la-instalación-del-entorno)
    - [Actividad 2: mi primera página con componentes](#actividad-2-mi-primera-página-con-componentes)
    - [Actividad 3: contador de repeticiones y rutina](#actividad-3-contador-de-repeticiones-y-rutina)
    - [Actividad 4: tarjetas de recetas](#actividad-4-tarjetas-de-recetas)
    - [Actividad 5: personajes desde una API](#actividad-5-personajes-desde-una-api)
    - [Actividad 6: el multiverso con Router y Pinia](#actividad-6-el-multiverso-con-router-y-pinia)
    - [Actividad 7: configurar y documentar el multiverso](#actividad-7-configurar-y-documentar-el-multiverso)

---

## 1. Frameworks del desarrollo web: Vue.js

Un framework de *frontend* es un conjunto de herramientas que organiza cómo se construye la interfaz de una aplicación web. Sin framework, el programador modifica el DOM a mano: busca elementos, cambia su texto, añade nodos y tiene que acordarse de actualizar todo cuando cambian los datos.

Ejemplo sin framework (JavaScript puro): un contador que suma 1 cada vez que se pulsa un botón.

```html
<p id="contador">0</p>
<button id="boton">Sumar</button>

<script>
  let contador = 0

  const parrafo = document.getElementById('contador')
  const boton = document.getElementById('boton')

  boton.addEventListener('click', () => {
    contador++
    parrafo.textContent = contador   // hay que actualizar la pantalla a mano
  })
</script>
```

Hay que buscar cada elemento con `getElementById`, escuchar el clic y, después de cambiar la variable, acordarse de escribir el nuevo valor en el párrafo. Si se olvida esta última línea, la variable cambia pero la pantalla sigue mostrando 0.

El mismo ejemplo con Vue:

```vue
<script setup>
import { ref } from 'vue'
const contador = ref(0)
</script>

<template>
  <p>{{ contador }}</p>
  <button @click="contador++">Sumar</button>
</template>
```

Qué hace cada parte:

- **`<script setup>`:** contiene la lógica del componente.
- **`import { ref } from 'vue'`:** importa la función `ref`, que sirve para crear datos reactivos.
- **`const contador = ref(0)`:** crea un dato reactivo que empieza en 0. Reactivo significa que Vue vigila sus cambios.
- **`<template>`:** contiene el HTML que se muestra en pantalla.
- **`{{ contador }}`:** muestra el valor de `contador` dentro del párrafo.
- **`@click="contador++"`:** cuando se pulsa el botón, suma 1 a `contador`.

No hay `getElementById` ni ninguna línea que actualice el párrafo: al cambiar `contador`, Vue vuelve a pintar automáticamente el valor en pantalla. A esto se le llama programación declarativa y reactiva: se describe qué se quiere mostrar, no cómo modificar el DOM. Todo esto se explica con detalle en los apartados 3 y 4.

### 1.1. Frameworks más utilizados

| Framework | Creado por | Lenguaje habitual | Curva de aprendizaje | Uso típico |
|---|---|---|---|---|
| Vue.js | Evan You (comunidad) | JavaScript o TypeScript | Suave | Aplicaciones pequeñas y medianas, proyectos que crecen poco a poco |
| React | Meta | JavaScript con JSX | Media | Aplicaciones de todos los tamaños, enorme comunidad |
| Angular | Google | TypeScript obligatorio | Alta | Aplicaciones empresariales grandes |
| Svelte | Rich Harris (comunidad) | JavaScript o TypeScript | Suave | Aplicaciones ligeras y rápidas |

Todos sirven para lo mismo: construir interfaces a partir de componentes reutilizables. La diferencia está en la sintaxis, el tamaño del ecosistema y la dificultad.

### 1.2. Cómo justificar la elección de una tecnología

En un proyecto real la tecnología no se elige por moda, sino respondiendo a unas preguntas:

| Criterio | Pregunta |
|---|---|
| Tamaño del proyecto | ¿Es una web pequeña o una aplicación con decenas de pantallas? |
| Equipo | ¿Qué conoce ya el equipo? ¿Cuánto tiempo hay para aprender? |
| Ecosistema | ¿Tiene soluciones oficiales para rutas, estado, pruebas...? |
| Comunidad | ¿Hay documentación, tutoriales y respuestas a dudas? |
| Mantenimiento | ¿Se actualiza con frecuencia? ¿Tiene licencia libre? |

En este módulo usamos Vue 3 porque:

- Tiene la curva de aprendizaje más suave: se parece mucho a HTML, CSS y JavaScript.
- Tiene herramientas oficiales para lo que necesita una aplicación web: Vite (crear y ejecutar el proyecto), Vue Router (rutas) y Pinia (estado compartido).
- Su documentación oficial está traducida al español: [https://es.vuejs.org](https://es.vuejs.org).

---

## 2. Crear un proyecto Vue

### 2.1. Preparar el entorno

Solo hay que hacerlo una vez en cada ordenador.

#### Paso 1: instalar Node.js

Vue no se instala como un programa: se descarga en cada proyecto mediante `npm`, el gestor de paquetes que viene con Node.js.

1. Descarga el instalador de la versión LTS (la estable, recomendada) para Windows: [node-v26.15.0-x64.msi](https://nodejs.org/dist/v26.15.0/node-v26.15.0-x64.msi). Si usas macOS o Linux, o hay una versión LTS más reciente, descárgala desde la [página de descargas de Node.js](https://nodejs.org/es/download).
2. Ejecuta el instalador y deja todas las opciones por defecto (incluida la de añadir Node al PATH).
3. Cierra todas las terminales y abre una nueva (en VS Code: menú *Terminal → New Terminal*).
4. Comprueba que se ha instalado:

```bash
node -v      # por ejemplo v22.12.0
npm -v       # por ejemplo 10.9.0
```

![Comprobación de las versiones de Node.js y npm](assets/img/ud2/terminal-node.png)

Si aparecen los números de versión, Node.js y npm están listos.

#### Paso 2: preparar Visual Studio Code

Instala estas extensiones desde el panel de extensiones (`Ctrl + Shift + X`):

| Extensión | Para qué sirve |
|---|---|
| Vue - Official | Colores, autocompletado y detección de errores en los archivos `.vue` |
| ESLint | Subraya los errores del código mientras se escribe |
| Prettier - Code formatter | Formatea el código al guardar |

#### Paso 3: instalar Vue DevTools en el navegador

Instala la extensión [Vue.js devtools para Firefox](https://addons.mozilla.org/es-ES/firefox/addon/vue-js-devtools/) pulsando *Agregar a Firefox*. En Chrome se busca con el mismo nombre en la Chrome Web Store. Al abrir las herramientas de desarrollador (`F12`) en una página hecha con Vue aparece una pestaña Vue para ver los componentes y sus datos.

### 2.2. Crear el proyecto

#### Paso 4: lanzar el asistente

Abre una terminal en la carpeta donde quieras guardar el proyecto y ejecuta:

```bash
npm create vue@latest
```

La primera vez pregunta si quieres instalar `create-vue`: responde `y` y pulsa `Enter`.

El asistente hace varias preguntas:

- **Nombre del proyecto:** escribe un nombre en minúsculas y sin espacios, por ejemplo `mi-proyecto`. Se creará una carpeta con ese nombre.
- **Características:** aparece una lista. Se mueve con las flechas, se marca o desmarca con la barra espaciadora y se confirma con `Enter`. Marca solo estas:

| Opción | ¿La marco? | Para qué sirve |
|---|---|---|
| TypeScript | No (en este módulo usamos JavaScript) | Tipos en JavaScript |
| JSX | No | HTML dentro de JavaScript |
| Router | Sí | Navegar entre páginas |
| Pinia | Sí | Datos compartidos entre componentes |
| Vitest, End-to-End | No | Pruebas automáticas |
| ESLint | Sí | Detectar errores y malas prácticas |
| Prettier | Sí | Formatear el código automáticamente |

- **Resto de preguntas:** si pregunta por características experimentales, no marques ninguna y pulsa `Enter`. Si pregunta si quieres empezar con un proyecto vacío, responde No: el código de ejemplo ayuda a ver cómo se organiza todo.

Al terminar, el asistente muestra los comandos que hay que ejecutar a continuación:

![Final del asistente de creación del proyecto](assets/img/ud2/terminal-create.png)

`npm run format` es opcional: formatea con Prettier el código de ejemplo.

#### Paso 5: instalar las dependencias y arrancar

```bash
cd mi-proyecto
npm install       # descarga Vue y el resto de librerías en la carpeta node_modules
npm run dev       # arranca el servidor de desarrollo
```

La terminal muestra algo parecido a:

![Instalación de dependencias y arranque del servidor de desarrollo](assets/img/ud2/terminal-dev.png)

Abre `http://localhost:5173` en el navegador (o pulsa `Ctrl` y haz clic en el enlace): aparece la página de bienvenida de Vue.

![Página de bienvenida del proyecto Vue](assets/img/ud2/navegador.png)

Para detener el servidor, pulsa `Ctrl + C` en la terminal. Para volver a trabajar otro día basta con abrir la carpeta y ejecutar `npm run dev` (`npm install` solo se repite si se añaden librerías o se descarga el proyecto en otro ordenador).

#### Paso 6: abrir el proyecto en VS Code y comprobar que funciona

1. En VS Code: *File → Open Folder* y elige la carpeta `mi-proyecto`.
2. Abre `src/App.vue` y cambia el texto `msg="You did it!"` por `msg="¡Hola, Vue!"`. Guarda (`Ctrl + S`).
3. El navegador se actualiza solo y muestra el cambio, sin recargar la página.

![El navegador muestra el cambio realizado en App.vue](assets/img/ud2/navegador-cambio.png)

Si ves el cambio, el entorno está listo.

#### Problemas frecuentes

| Problema | Solución |
|---|---|
| `node` o `npm` no se reconoce como comando | Cierra y vuelve a abrir la terminal (o VS Code). Si sigue fallando, reinstala Node.js. |
| En PowerShell: «la ejecución de scripts está deshabilitada en este sistema» | Ejecuta una vez `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` y responde `S`, o usa la terminal *Command Prompt* en VS Code. |
| `npm run dev` da «Missing script: dev» | No estás dentro de la carpeta del proyecto: haz `cd mi-proyecto`. |
| El puerto 5173 está ocupado | Vite usa otro automáticamente (5174...): mira la URL que aparece en la terminal. |
| Errores de módulos no encontrados | Falta `npm install`, o hay que borrar `node_modules` y volver a ejecutarlo. |

### 2.3. Estructura del proyecto

<img src="assets/img/ud2/vue-estructura.svg" alt="Estructura de carpetas de un proyecto Vue creado con create-vue" width="100%">

El archivo `main.js` crea la aplicación, le añade los complementos y la monta en el HTML:

```js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'

const app = createApp(App)
app.use(createPinia())
app.use(router)
app.mount('#app')
```

### 2.4. Scripts de `package.json`

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo con recarga automática |
| `npm run build` | Genera la versión optimizada para producción en `dist/` |
| `npm run preview` | Sirve la carpeta `dist/` para comprobarla antes de publicarla |
| `npm run lint` | Revisa el código con ESLint |
| `npm run format` | Formatea el código con Prettier |

> **Nota:** la carpeta `node_modules` no se sube nunca a Git (ya está en `.gitignore`). Quien descargue el proyecto ejecuta `npm install` y la regenera.

---

## 3. Componentes de un solo archivo

### 3.1. ¿Qué es un componente?

Una página web se puede ver como un conjunto de piezas: una cabecera, un menú, varias tarjetas de película, un pie de página... En Vue, cada una de esas piezas es un componente.

<img src="assets/img/ud2/vue-componentes-pagina.svg" alt="Página de un cine dividida en componentes: cabecera, tres tarjetas de película y pie" width="100%">

Un componente es como una pieza de LEGO: se construye una vez y se puede usar todas las veces que se quiera. Si la cartelera tiene 50 películas, no se escribe 50 veces el HTML de la tarjeta: se escribe una vez el componente `TarjetaPelicula` y se repite.

Ventajas:

- **Orden:** cada parte de la página está en su propio archivo y es fácil de encontrar.
- **Reutilización:** un componente se escribe una vez y se usa en muchos sitios.
- **Mantenimiento:** si hay que cambiar el diseño de la cabecera, se cambia en un único archivo y el cambio se ve en todas las páginas.

### 3.2. ¿Cómo llega un componente a la pantalla?

Una aplicación Vue tiene una sola página HTML, `index.html`, que está casi vacía:

```html
<!-- index.html -->
<body>
  <div id="app"></div>
  <script type="module" src="/src/main.js"></script>
</body>
```

El recorrido es este:

<img src="assets/img/ud2/vue-montaje.svg" alt="index.html carga main.js, que monta App.vue, que usa los demás componentes" width="100%">

1. El navegador abre `index.html`, que solo tiene un `<div id="app">` vacío.
2. `index.html` carga `src/main.js`.
3. `main.js` crea la aplicación a partir de `App.vue` y la coloca dentro de ese `<div>` con `app.mount('#app')`.
4. `App.vue` es el componente principal (componente raíz) y dentro de él se usan todos los demás.

Por eso nunca se escribe HTML en `index.html`: todo el contenido sale de los componentes.

### 3.3. Las partes de un archivo `.vue`

Cada componente es un archivo con extensión `.vue` que reúne en un solo sitio el HTML, el JavaScript y el CSS de esa pieza. Por eso se llaman componentes de un solo archivo (*Single File Components*). Tiene tres bloques:

```vue
<script setup>
// 1. JavaScript: los datos y las funciones del componente
</script>

<template>
  <!-- 2. HTML: lo que se ve en pantalla -->
</template>

<style scoped>
/* 3. CSS: el aspecto del componente */
</style>
```

#### Bloque `<script setup>`: el JavaScript

Aquí se escribe JavaScript normal: variables, funciones, importaciones... Todo lo que se declara aquí se puede usar directamente en la plantilla.

```vue
<script setup>
const nombre = 'Ana'
const edad = 20
const ciudad = 'Sevilla'
</script>
```

#### Bloque `<template>`: el HTML

Aquí se escribe el HTML del componente. Para mostrar el valor de una variable del `<script>` se escribe entre dobles llaves `{{ }}` (interpolación):

```vue
<template>
  <p>Me llamo {{ nombre }}, tengo {{ edad }} años y vivo en {{ ciudad }}.</p>
</template>
```

En pantalla aparece: «Me llamo Ana, tengo 20 años y vivo en Sevilla.»

Dentro de las llaves se puede poner cualquier expresión de JavaScript que devuelva un valor:

| Plantilla | Resultado |
|---|---|
| `{{ nombre }}` | Ana |
| `{{ nombre.toUpperCase() }}` | ANA |
| `{{ edad + 1 }}` | 21 |
| `{{ edad >= 18 ? 'Mayor de edad' : 'Menor de edad' }}` | Mayor de edad |
| `{{ 'Hola, ' + nombre }}` | Hola, Ana |

> **Nota:** las llaves solo sirven para mostrar valores. No se pueden escribir dentro instrucciones como `if`, `for` o `let`; para eso existen las directivas del apartado 4.

#### Bloque `<style scoped>`: el CSS

Aquí se escribe CSS normal. La palabra `scoped` hace que los estilos solo afecten a este componente.

Por ejemplo, si la cabecera tiene una clase `.titulo` en verde y el pie tiene otra clase `.titulo` en gris, con `scoped` cada una se queda en su componente y no se pisan. Sin `scoped`, los estilos se aplican a toda la página y pueden aparecer conflictos difíciles de encontrar.

Regla práctica: pon siempre `scoped`, salvo en los estilos generales de la aplicación.

> **Nota:** el bloque `<style>` es opcional. Si un componente no necesita estilos propios, se puede quitar.

### 3.4. Tu primer componente paso a paso

#### Paso 1: dejar el proyecto limpio

El proyecto creado con `npm create vue@latest` trae una página de ejemplo. Para empezar desde cero:

1. En `src/main.js`, borra la primera línea: `import './assets/main.css'`. Esos estilos son los de la página de ejemplo y descolocarían los tuyos.
2. Sustituye todo el contenido de `src/App.vue` por:

```vue
<script setup>
</script>

<template>
  <h1>Mi primera aplicación Vue</h1>
</template>
```

Guarda y comprueba en el navegador que solo aparece el título.

#### Paso 2: crear el archivo del componente

En la carpeta `src/components/` crea un archivo nuevo llamado `SaludoUsuario.vue` (clic derecho sobre la carpeta → *New File*).

#### Paso 3: escribir el componente

```vue
<!-- src/components/SaludoUsuario.vue -->
<script setup>
const nombre = 'Ana'
</script>

<template>
  <p class="saludo">Hola, {{ nombre }}. ¡Bienvenida a Vue!</p>
</template>

<style scoped>
.saludo {
  color: teal;
  font-size: 20px;
}
</style>
```

Si guardas ahora, no aparece nada nuevo en el navegador. Es normal: el componente existe, pero nadie lo está usando todavía.

#### Paso 4: usar el componente en `App.vue`

Para usar un componente dentro de otro hay que hacer dos cosas:

1. Importarlo en el `<script setup>`.
2. Escribirlo en el `<template>` como si fuera una etiqueta HTML.

```vue
<!-- src/App.vue -->
<script setup>
import SaludoUsuario from './components/SaludoUsuario.vue'   // 1. importar
</script>

<template>
  <h1>Mi primera aplicación Vue</h1>
  <SaludoUsuario />                                          <!-- 2. usar -->
  <SaludoUsuario />
  <SaludoUsuario />
</template>
```

Detalles de la importación:

- `SaludoUsuario` es el nombre con el que se usará el componente en la plantilla.
- `'./components/SaludoUsuario.vue'` es la ruta del archivo. El `./` significa «desde la carpeta donde estoy» (`src`).
- La etiqueta `<SaludoUsuario />` se cierra con `/>` porque no tiene nada dentro.

#### Paso 5: comprobar el resultado

![Resultado del primer componente usado tres veces](assets/img/ud2/primer-componente.png)

El componente aparece tres veces porque se ha escrito tres veces en `App.vue`. Todas las copias dicen lo mismo porque el nombre está fijo dentro del componente. En el apartado 5 se verá cómo pasar a cada copia un nombre distinto (*props*).

### 3.5. Una página hecha con componentes

Lo normal es dividir la página en varios componentes y que `App.vue` solo se encargue de colocarlos. Ejemplo con una cabecera, el saludo anterior y un pie:

```vue
<!-- src/components/CabeceraCine.vue -->
<script setup>
const nombreCine = 'Mis Películas'
</script>

<template>
  <header class="cabecera">
    <h1>{{ nombreCine }}</h1>
    <nav>Cartelera · Próximos estrenos · Contacto</nav>
  </header>
</template>

<style scoped>
.cabecera {
  background-color: #2a9d8f;
  color: white;
  padding: 10px 20px;
}
</style>
```

```vue
<!-- src/components/PieCine.vue -->
<script setup>
const anio = new Date().getFullYear()
</script>

<template>
  <footer class="pie">
    <p>© {{ anio }} Mis Películas. Todos los derechos reservados.</p>
  </footer>
</template>

<style scoped>
.pie {
  background-color: #264653;
  color: white;
  padding: 10px 20px;
  font-size: 14px;
}
</style>
```

```vue
<!-- src/App.vue -->
<script setup>
import CabeceraCine from './components/CabeceraCine.vue'
import SaludoUsuario from './components/SaludoUsuario.vue'
import PieCine from './components/PieCine.vue'
</script>

<template>
  <CabeceraCine />
  <main>
    <SaludoUsuario />
    <p>Aquí aparecerá la cartelera de la semana.</p>
  </main>
  <PieCine />
</template>

<style scoped>
main {
  padding: 10px 20px;
}
</style>
```

Resultado:

![Página formada por tres componentes](assets/img/ud2/pagina-componentes.png)

Fíjate en que `App.vue` es muy corto y se lee casi como un índice de la página: cabecera, contenido y pie. Cada componente se ocupa solo de su parte. El año del pie se calcula con JavaScript (`new Date().getFullYear()`), así que se actualiza solo cada año.

### 3.6. Normas de nombres

| Norma | Correcto | Incorrecto |
|---|---|---|
| PascalCase: cada palabra empieza en mayúscula, sin espacios ni guiones | `TarjetaPelicula.vue` | `tarjetapelicula.vue`, `tarjeta-pelicula.vue` |
| Al menos dos palabras, para no confundirse con etiquetas HTML | `PieCine.vue` | `Pie.vue`, `Footer.vue` |
| El nombre del archivo y el de la importación coinciden | `import PieCine from './components/PieCine.vue'` | `import pie from './components/PieCine.vue'` |
| Las páginas completas van en `views/` y terminan en `View` | `InicioView.vue` | `Inicio.vue` en `components/` |

> **Nota:** ESLint marca como error los componentes de una sola palabra (regla *multi-word-component-names*).

> **Nota:** en esta unidad usamos siempre `<script setup>` (*Composition API*). Es la forma recomendada en Vue 3 y la que aparece en la documentación oficial. En internet también se encuentran ejemplos con `export default { data() {...} }` (*Options API*), que es la forma antigua: no hay que mezclarlas.

### 3.7. Poner imágenes en un componente

Una imagen se pone en un componente con la etiqueta `<img>` de HTML de siempre. Lo único que hay que saber es dónde guardar el archivo y cómo escribir la ruta. Hay tres formas.

#### Opción 1: carpeta `public/` (la más sencilla)

Todo lo que está en `public/` se sirve tal cual, como si estuviera en la raíz de la web.

1. Crea la carpeta `public/img/` (desde el explorador de VS Code: clic derecho sobre `public` → New Folder).
2. Arrastra la foto dentro, por ejemplo `poster.jpg`.
3. En el componente, escribe la ruta empezando por `/` y sin poner `public`:

```html
<template>
  <img src="/img/poster.jpg" alt="Póster de la película" />
</template>
```

La ruta es la misma desde cualquier componente, esté en la carpeta que esté.

#### Opción 2: carpeta `src/assets/`

1. Guarda la foto en `src/assets/`, por ejemplo `src/assets/poster.jpg`.
2. En el componente, escribe la ruta relativa desde el archivo `.vue` en el que estás. Desde un componente de `src/components/` hay que subir un nivel con `../`:

```html
<template>
  <img src="../assets/poster.jpg" alt="Póster de la película" />
</template>
```

También se puede escribir `@/assets/poster.jpg`, donde `@` significa «la carpeta `src`». Así la ruta no depende de dónde esté el componente.

La ventaja de esta opción es que Vite revisa las imágenes: si el nombre está mal escrito, avisa con un error en la terminal en lugar de mostrar una imagen rota.

#### Opción 3: imagen de internet

Se copia la dirección de la imagen (clic derecho sobre ella → Copiar dirección de imagen) y se pone directamente en `src`:

```html
<template>
  <img src="https://ejemplo.com/poster.jpg" alt="Póster de la película" />
</template>
```

Es lo más rápido, pero si la web cambia o borra la imagen, deja de verse.

#### Tamaño de la imagen

El tamaño se controla desde el CSS del componente, no cambiando el archivo:

```html
<style scoped>
img {
  width: 150px;
}
</style>
```

Si solo se indica el ancho, el alto se ajusta solo y la imagen no se deforma.


---

## 4. Plantillas y reactividad

### 4.1. Datos reactivos con `ref`

Un dato reactivo es un dato que, al cambiar, actualiza la pantalla. Se crea con `ref`:

```vue
<script setup>
import { ref } from 'vue'

const contador = ref(0)

function sumar() {
  contador.value++      // en <script> se usa .value
}
</script>

<template>
  <p>Has pulsado {{ contador }} veces</p>   <!-- en la plantilla, sin .value -->
  <button @click="sumar">Sumar</button>
</template>
```

Regla para no equivocarse: dentro de `<script>` se escribe `contador.value`; dentro de `<template>` se escribe `contador`.

### 4.2. Directivas

Las directivas son atributos especiales que empiezan por `v-` y añaden comportamiento al HTML.

| Directiva | Abreviatura | Para qué sirve | Ejemplo |
|---|---|---|---|
| `{{ }}` | | Mostrar un dato | `<p>{{ nombre }}</p>` |
| `v-bind` | `:` | Dar valor a un atributo desde un dato | `<img :src="foto">` |
| `v-on` | `@` | Escuchar un evento | `<button @click="sumar">` |
| `v-if` / `v-else` | | Mostrar u ocultar (crea o elimina el elemento) | `<p v-if="error">{{ error }}</p>` |
| `v-show` | | Mostrar u ocultar (solo cambia `display`) | `<div v-show="abierto">` |
| `v-for` | | Repetir un elemento por cada dato de una lista | `<li v-for="t in tareas" :key="t.id">` |
| `v-model` | | Enlazar un campo de formulario con un dato en los dos sentidos | `<input v-model="texto">` |

Ejemplos:

```vue
<template>
  <!-- Atributos dinámicos y clases condicionales -->
  <img :src="pelicula.imagen" :alt="pelicula.titulo">
  <p :class="{ destacada: pelicula.nota >= 90 }">{{ pelicula.titulo }}</p>

  <!-- Eventos -->
  <button @click="verTrailer">Ver tráiler</button>
  <form @submit.prevent="guardar">...</form>   <!-- .prevent evita recargar la página -->

  <!-- Condicionales -->
  <p v-if="tareas.length === 0">No hay tareas</p>
  <p v-else>Tienes {{ tareas.length }} tareas</p>

  <!-- Listas: :key debe ser un valor único, normalmente el id -->
  <ul>
    <li v-for="tarea in tareas" :key="tarea.id">{{ tarea.texto }}</li>
  </ul>

  <!-- Formularios -->
  <input v-model="nuevaTarea" placeholder="Escribe una tarea">
  <p>Estás escribiendo: {{ nuevaTarea }}</p>
</template>
```

### 4.3. Propiedades calculadas con `computed`

Una propiedad calculada es un dato que se obtiene a partir de otros y se recalcula sola cuando estos cambian:

```js
import { ref, computed } from 'vue'

const tareas = ref([
  { id: 1, texto: 'Estudiar Vue', hecha: true },
  { id: 2, texto: 'Hacer la actividad', hecha: false }
])

const pendientes = computed(() => tareas.value.filter(t => !t.hecha).length)
```

En la plantilla se usa como cualquier dato: `{{ pendientes }}`.

### 4.4. Ejemplo completo: lista de tareas

```vue
<script setup>
import { ref, computed } from 'vue'

const tareas = ref([])
const nuevaTarea = ref('')
let siguienteId = 1

const pendientes = computed(() => tareas.value.filter(t => !t.hecha).length)

function anadirTarea() {
  if (nuevaTarea.value.trim() === '') return
  tareas.value.push({ id: siguienteId++, texto: nuevaTarea.value, hecha: false })
  nuevaTarea.value = ''
}

function borrarTarea(id) {
  tareas.value = tareas.value.filter(t => t.id !== id)
}
</script>

<template>
  <h2>Tareas ({{ pendientes }} pendientes)</h2>

  <form @submit.prevent="anadirTarea">
    <input v-model="nuevaTarea" placeholder="Nueva tarea">
    <button>Añadir</button>
  </form>

  <p v-if="tareas.length === 0">No hay tareas</p>
  <ul v-else>
    <li v-for="tarea in tareas" :key="tarea.id">
      <input type="checkbox" v-model="tarea.hecha">
      <span :class="{ hecha: tarea.hecha }">{{ tarea.texto }}</span>
      <button @click="borrarTarea(tarea.id)">✕</button>
    </li>
  </ul>
</template>

<style scoped>
.hecha {
  text-decoration: line-through;
  color: gray;
}
</style>
```

---

## 5. Comunicación entre componentes

Cuando una aplicación crece, se divide en componentes padre e hijo. La comunicación sigue una regla sencilla:

<img src="assets/img/ud2/vue-props-eventos.svg" alt="El padre envía datos al hijo con props y el hijo avisa al padre con eventos" width="100%">

- **Props:** el padre envía datos al hijo.
- **Eventos (*emits*):** el hijo avisa al padre de que ha pasado algo.

### 5.1. Props

El hijo declara qué datos espera recibir con `defineProps`:

```vue
<!-- src/components/TarjetaPelicula.vue -->
<script setup>
const props = defineProps({
  pelicula: { type: Object, required: true },
  destacada: { type: Boolean, default: false }
})
</script>

<template>
  <article :class="{ destacada: props.destacada }">
    <h3>{{ pelicula.titulo }}</h3>
    <p>{{ pelicula.director }} · {{ pelicula.anio }}</p>
  </article>
</template>
```

El padre se los pasa como atributos (con `:` si el valor es una expresión de JavaScript):

```vue
<TarjetaPelicula :pelicula="{ titulo: 'Mi vecino Totoro', director: 'Hayao Miyazaki', anio: 1988 }" destacada />
<TarjetaPelicula v-for="p in peliculas" :key="p.id" :pelicula="p" />
```

> **Nota:** un hijo nunca modifica sus props. Si necesita cambiar algo, se lo pide al padre mediante un evento.

### 5.2. Eventos

El hijo declara sus eventos con `defineEmits` y los lanza con `emit`, pudiendo enviar datos:

```vue
<!-- src/components/TarjetaPelicula.vue -->
<script setup>
const props = defineProps({
  pelicula: { type: Object, required: true }
})
const emit = defineEmits(['favorito'])
</script>

<template>
  <article>
    <h3>{{ pelicula.titulo }}</h3>
    <p>{{ pelicula.director }} · {{ pelicula.anio }}</p>
    <button @click="emit('favorito', props.pelicula)">Añadir a favoritos</button>
  </article>
</template>
```

El padre escucha el evento con `@` como si fuera un evento del navegador:

```vue
<!-- src/App.vue -->
<script setup>
import { ref } from 'vue'
import TarjetaPelicula from './components/TarjetaPelicula.vue'

const peliculas = ref([
  { id: 1, titulo: 'Mi vecino Totoro', director: 'Hayao Miyazaki', anio: 1988 },
  { id: 2, titulo: 'El viaje de Chihiro', director: 'Hayao Miyazaki', anio: 2001 }
])
const favoritos = ref([])

function anadirAFavoritos(pelicula) {
  favoritos.value.push(pelicula)
}
</script>

<template>
  <p>Películas en favoritos: {{ favoritos.length }}</p>
  <TarjetaPelicula
    v-for="p in peliculas"
    :key="p.id"
    :pelicula="p"
    @favorito="anadirAFavoritos"
  />
</template>
```

### 5.3. Slots

Un *slot* permite que el padre meta contenido HTML dentro del hijo. Es útil para componentes contenedores, como una caja o una ventana modal:

```vue
<!-- src/components/CajaAviso.vue -->
<template>
  <div class="aviso">
    <slot />   <!-- aquí aparece lo que escriba el padre -->
  </div>
</template>
```

```vue
<CajaAviso>
  <strong>Estreno:</strong> la nueva película llega a los cines el viernes.
</CajaAviso>
```

### 5.4. Ventajas de dividir en componentes

- **Modularidad:** cada componente hace una sola cosa y es fácil de entender.
- **Reutilización:** `TarjetaPelicula` se usa en la cartelera, en la lista de favoritos y en el buscador.
- **Coherencia:** si se cambia el diseño de la tarjeta, cambia en toda la aplicación.

---

## 6. Consumir una API

Vue no tiene datos propios: los obtiene de una API REST, como las que se construyen con Spring Boot. Para practicar usaremos la API pública de [Studio Ghibli](https://ghibliapi.vercel.app), que devuelve las películas de ese estudio de animación y no necesita registro:

| Petición | Devuelve |
|---|---|
| `GET https://ghibliapi.vercel.app/films` | Un array con todas las películas |
| `GET https://ghibliapi.vercel.app/films/{id}` | Una película |

Cada película tiene, entre otros, estos campos:

| Campo | Contenido | Ejemplo |
|---|---|---|
| `id` | Identificador | `58611129-2dbc-4a81-a72f-77ddfc1b1b49` |
| `title` | Título (en inglés) | `My Neighbor Totoro` |
| `image` | URL del póster | `https://image.tmdb.org/...jpg` |
| `movie_banner` | URL de una imagen panorámica | `https://image.tmdb.org/...jpg` |
| `description` | Sinopsis (en inglés) | `Two sisters move to the country...` |
| `director` | Director | `Hayao Miyazaki` |
| `release_date` | Año de estreno | `1988` |
| `running_time` | Duración en minutos | `86` |
| `rt_score` | Nota de la crítica, de 0 a 100 | `93` |

> **Nota:** `release_date`, `running_time` y `rt_score` llegan como texto (`"86"`), no como número. Para hacer cálculos hay que convertirlos con `Number(p.running_time)`.

### 6.1. Cargar datos al mostrar el componente

`onMounted` ejecuta código cuando el componente aparece en pantalla. Es el lugar para pedir los datos. La petición es asíncrona (se explica a fondo en la [UD3](ud3.md#7-programación-asíncrona)), por eso se usa `async` y `await`.

Una buena interfaz contempla siempre tres estados: cargando, error y datos.

```vue
<!-- src/components/ListaPeliculas.vue -->
<script setup>
import { ref, onMounted } from 'vue'

const peliculas = ref([])
const cargando = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    const respuesta = await fetch('https://ghibliapi.vercel.app/films')
    if (!respuesta.ok) throw new Error(`Error ${respuesta.status}`)
    peliculas.value = await respuesta.json()
  } catch (e) {
    error.value = 'No se han podido cargar las películas'
  } finally {
    cargando.value = false
  }
})
</script>

<template>
  <p v-if="cargando">Cargando...</p>
  <p v-else-if="error">{{ error }}</p>
  <ul v-else>
    <li v-for="p in peliculas" :key="p.id">{{ p.title }} ({{ p.release_date }}) - {{ p.director }}</li>
  </ul>
</template>
```

### 6.2. La URL de la API en una variable de entorno

La dirección de la API cambia entre desarrollo y producción, así que no se escribe en el código. Vite lee las variables de los archivos `.env` que empiezan por `VITE_`:

```bash
# .env.development
VITE_API_URL=https://ghibliapi.vercel.app
```

```js
const respuesta = await fetch(`${import.meta.env.VITE_API_URL}/films`)
```

> **Nota:** tras crear o modificar un `.env` hay que parar y volver a lanzar `npm run dev`.

---

## 7. Vue Router

### 7.1. ¿Para qué sirve el router?

Una web tradicional tiene muchas páginas HTML: al pulsar un enlace, el navegador pide una página nueva al servidor y la pantalla se recarga entera.

Una aplicación Vue es una aplicación de una sola página (SPA, *Single Page Application*): solo existe `index.html`. Aun así, el usuario quiere tener «páginas» distintas (inicio, cartelera, ficha de una película...), cada una con su propia dirección, poder usar los botones atrás y adelante del navegador y guardar una dirección en favoritos.

Vue Router resuelve esto: mira la URL del navegador y decide qué componente mostrar, sin recargar la página.

<img src="assets/img/ud2/router-rutas.svg" alt="Vue Router: cada URL del navegador muestra una vista distinta dentro de RouterView" width="100%">

A los componentes que funcionan como páginas completas se les llama vistas y se guardan en la carpeta `src/views/`.

### 7.2. El router en el proyecto

Si al crear el proyecto se marcó la opción Router, Vue Router ya está instalado y configurado. Intervienen tres archivos:

| Archivo | Qué hace |
|---|---|
| `src/router/index.js` | Define las rutas: qué vista corresponde a cada URL |
| `src/main.js` | Activa el router en la aplicación con `app.use(router)` |
| `src/App.vue` | Contiene los enlaces del menú y el hueco donde aparece cada vista |

El ejemplo de este apartado es una pequeña aplicación con cuatro vistas: inicio, cartelera, ficha de una película y página de error. Los datos de las películas están en un archivo propio:

```js
// src/data/peliculas.js
export const peliculas = [
  { id: 1, titulo: 'Mi vecino Totoro', director: 'Hayao Miyazaki', anio: 1988, duracion: 86 },
  { id: 2, titulo: 'El viaje de Chihiro', director: 'Hayao Miyazaki', anio: 2001, duracion: 124 },
  { id: 3, titulo: 'La tumba de las luciérnagas', director: 'Isao Takahata', anio: 1988, duracion: 89 }
]
```

### 7.3. Crear las vistas

Las vistas son componentes normales. Para empezar, crea en `src/views/` estas dos (borra antes `HomeView.vue` y `AboutView.vue`, que trae el proyecto de ejemplo):

```vue
<!-- src/views/InicioView.vue -->
<template>
  <h2>Bienvenido a Mis Películas</h2>
  <p>Consulta la cartelera y entra en la ficha de cada película.</p>
</template>
```

```vue
<!-- src/views/CarteleraView.vue -->
<script setup>
import { peliculas } from '../data/peliculas.js'
</script>

<template>
  <h2>Cartelera</h2>
  <ul>
    <li v-for="pelicula in peliculas" :key="pelicula.id">{{ pelicula.titulo }}</li>
  </ul>
</template>
```

### 7.4. Definir las rutas

Cada ruta es un objeto con tres propiedades:

- **`path`:** la dirección que aparece en el navegador, después del dominio.
- **`name`:** un nombre para identificar la ruta.
- **`component`:** la vista que se muestra cuando la URL coincide con `path`.

```js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import InicioView from '../views/InicioView.vue'
import CarteleraView from '../views/CarteleraView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/', name: 'inicio', component: InicioView },
    { path: '/cartelera', name: 'cartelera', component: CarteleraView }
  ]
})

export default router
```

- `createRouter` crea el router con la lista de rutas (`routes`).
- `createWebHistory` hace que las direcciones sean normales, como `/cartelera`.
- `export default router` permite importarlo en `main.js`, donde ya está activado con `app.use(router)`.

### 7.5. El menú y el hueco de las vistas

En `App.vue` se usan dos componentes que trae Vue Router:

- **`<RouterLink to="...">`:** un enlace a una ruta. Se usa en lugar de `<a href="...">`, porque `<a>` recargaría la página entera y se perderían los datos de la aplicación.
- **`<RouterView />`:** el hueco donde se muestra la vista de la ruta actual. Lo que está fuera de él (la cabecera, el menú) se ve en todas las páginas.

```vue
<!-- src/App.vue -->
<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>
    <h1>Mis Películas</h1>
    <nav>
      <RouterLink to="/">Inicio</RouterLink>
      <RouterLink to="/cartelera">Cartelera</RouterLink>
    </nav>
  </header>

  <main>
    <RouterView />
  </main>
</template>

<style scoped>
header {
  background-color: #2a9d8f;
  color: white;
  padding: 10px 20px;
}

nav a {
  color: white;
  margin-right: 15px;
}

/* Vue Router añade esta clase al enlace de la página en la que estamos */
nav a.router-link-exact-active {
  font-weight: bold;
  text-decoration: none;
}

main {
  padding: 10px 20px;
}
</style>
```

Al pulsar en Cartelera, la URL cambia a `/cartelera`, la cabecera se queda igual y solo cambia lo que hay dentro de `<RouterView />`. El enlace de la página actual aparece en negrita gracias a la clase `router-link-exact-active`:

![La vista Cartelera dentro de la aplicación](assets/img/ud2/router-cartelera.png)

### 7.6. Rutas con parámetros

Para la ficha de cada película no se crea una ruta por película: se crea una sola ruta con un parámetro, que se escribe con dos puntos delante:

```js
import PeliculaView from '../views/PeliculaView.vue'

// dentro de routes:
{ path: '/pelicula/:id', name: 'pelicula', component: PeliculaView }
```

Con esta ruta, `/pelicula/1`, `/pelicula/2` y `/pelicula/3` muestran la misma vista, `PeliculaView`, y la vista lee el valor de `:id` para saber qué película enseñar.

#### Enlazar a una ruta con parámetro

En la cartelera, cada título pasa a ser un enlace. Como la dirección depende de la película, `to` lleva dos puntos delante (`:to`) y la dirección se construye con una plantilla de texto:

```vue
<!-- src/views/CarteleraView.vue -->
<script setup>
import { RouterLink } from 'vue-router'
import { peliculas } from '../data/peliculas.js'
</script>

<template>
  <h2>Cartelera</h2>
  <ul>
    <li v-for="pelicula in peliculas" :key="pelicula.id">
      <RouterLink :to="`/pelicula/${pelicula.id}`">{{ pelicula.titulo }}</RouterLink>
    </li>
  </ul>
</template>
```

#### Leer el parámetro en la vista

Dentro de la vista, `useRoute()` da acceso a la ruta actual, y `route.params.id` contiene el valor de `:id` que aparece en la URL:

```vue
<!-- src/views/PeliculaView.vue -->
<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { peliculas } from '../data/peliculas.js'

const route = useRoute()
const router = useRouter()

const pelicula = computed(() => peliculas.find((p) => p.id === Number(route.params.id)))

function volver() {
  router.push('/cartelera')
}
</script>

<template>
  <div v-if="pelicula">
    <h2>{{ pelicula.titulo }}</h2>
    <p>Director: {{ pelicula.director }}</p>
    <p>Año: {{ pelicula.anio }}</p>
    <p>Duración: {{ pelicula.duracion }} minutos</p>
  </div>
  <p v-else>No existe ninguna película con el identificador {{ route.params.id }}.</p>

  <button @click="volver">Volver a la cartelera</button>
</template>
```

Tres detalles importantes:

- Los parámetros de la URL siempre llegan como texto (`'2'`), por eso se convierten con `Number()` antes de compararlos con el `id` numérico.
- Se usa `computed` para que, si la URL cambia de `/pelicula/1` a `/pelicula/2` sin salir de la vista, la película mostrada se actualice.
- Si el identificador no existe (`/pelicula/9`), `find` devuelve `undefined` y se muestra el mensaje del `v-else`.

![Ficha de una película en la ruta /pelicula/2](assets/img/ud2/router-pelicula.png)

### 7.7. Navegar desde el código

`RouterLink` sirve cuando el usuario pulsa un enlace. Para cambiar de página desde JavaScript (al pulsar un botón, después de guardar un formulario...) se usa `useRouter()`:

| Código | Qué hace |
|---|---|
| `router.push('/cartelera')` | Va a la ruta indicada |
| `` router.push(`/pelicula/${id}`) `` | Va a una ruta con parámetro |
| `router.back()` | Vuelve a la página anterior, como el botón atrás del navegador |

En `PeliculaView`, el botón Volver a la cartelera llama a `router.push('/cartelera')`.

> **Nota:** no hay que confundirlos: `useRoute()` (sin `r` final) da información de la ruta actual, como sus parámetros; `useRouter()` sirve para navegar.

### 7.8. Página no encontrada (404)

Si el usuario escribe una dirección que no existe, conviene mostrar una página de error en lugar de una pantalla vacía. Se añade una vista más:

```vue
<!-- src/views/NoEncontradoView.vue -->
<script setup>
import { RouterLink } from 'vue-router'
</script>

<template>
  <h2>Página no encontrada</h2>
  <p>La dirección que buscas no existe.</p>
  <RouterLink to="/">Volver al inicio</RouterLink>
</template>
```

Y una ruta que la muestre con cualquier URL que no coincida con las anteriores. Debe ir siempre la última de la lista:

```js
{ path: '/:pathMatch(.*)*', name: 'no-encontrado', component: NoEncontradoView }
```

![Página de error al visitar una dirección que no existe](assets/img/ud2/router-no-encontrado.png)

### 7.9. Resumen

El archivo de rutas completo del ejemplo queda así:

```js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import InicioView from '../views/InicioView.vue'
import CarteleraView from '../views/CarteleraView.vue'
import PeliculaView from '../views/PeliculaView.vue'
import NoEncontradoView from '../views/NoEncontradoView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/', name: 'inicio', component: InicioView },
    { path: '/cartelera', name: 'cartelera', component: CarteleraView },
    { path: '/pelicula/:id', name: 'pelicula', component: PeliculaView },
    { path: '/:pathMatch(.*)*', name: 'no-encontrado', component: NoEncontradoView }
  ]
})

export default router
```

| Necesito... | Uso |
|---|---|
| Asociar una URL a una vista | Una ruta en `src/router/index.js` |
| Un enlace a otra página | `<RouterLink to="/cartelera">` |
| Un enlace que depende de un dato | `` <RouterLink :to="`/pelicula/${id}`"> `` |
| Indicar dónde se muestran las vistas | `<RouterView />` en `App.vue` |
| Leer un parámetro de la URL | `useRoute()` y `route.params.id` |
| Cambiar de página desde JavaScript | `useRouter()` y `router.push(...)` |
| Una página de error | Ruta `/:pathMatch(.*)*` al final |

> **Nota:** en proyectos grandes se suele escribir `component: () => import('../views/PeliculaView.vue')` en lugar de importar la vista arriba. Así la vista solo se descarga cuando se visita por primera vez (carga diferida).

---

## 8. Librerías de desarrollo web

Una librería es código de terceros que se añade al proyecto para no reinventar la rueda: rutas, estado, peticiones HTTP, estilos, gráficos, fechas...

### 8.1. Instalar y mantener librerías con npm

```bash
npm install axios          # dependencia de la aplicación
npm install -D sass        # dependencia solo de desarrollo (-D)
npm uninstall axios        # quitar una librería
```

Cada instalación queda registrada en `package.json`:

```json
"dependencies": {
  "axios": "^1.7.9",
  "pinia": "^3.0.1",
  "vue": "^3.5.13",
  "vue-router": "^4.5.0"
},
"devDependencies": {
  "sass": "^1.83.0",
  "vite": "^6.0.11"
}
```

- **`dependencies`:** lo que necesita la aplicación para funcionar.
- **`devDependencies`:** herramientas que solo se usan al programar o compilar.
- **`package-lock.json`:** guarda la versión exacta instalada de cada paquete para que todo el equipo tenga lo mismo. Se sube a Git.

Las versiones siguen el formato `MAYOR.MENOR.PARCHE` (versionado semántico). El símbolo `^` permite actualizar a versiones menores y parches, pero no a una versión mayor, que podría romper la compatibilidad.

Comandos para mantener el proyecto al día:

| Comando | Qué hace |
|---|---|
| `npm outdated` | Lista las librerías que tienen versiones nuevas |
| `npm update` | Actualiza respetando los rangos de `package.json` |
| `npm audit` | Busca vulnerabilidades conocidas |

Antes de instalar una librería conviene comprobar en [npmjs.com](https://www.npmjs.com) que es compatible con Vue 3, que se ha actualizado recientemente, que tiene muchas descargas semanales y que su licencia es libre.

### 8.2. Pinia

Las props sirven entre padre e hijo, pero hay datos que necesitan muchos componentes a la vez: la lista de películas favoritas, el usuario que ha iniciado sesión... Pinia guarda esos datos en un *store* compartido.

```js
// src/stores/favoritos.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useFavoritosStore = defineStore('favoritos', () => {
  const peliculas = ref([])

  const cantidad = computed(() => peliculas.value.length)
  const minutosTotales = computed(() =>
    peliculas.value.reduce((suma, p) => suma + Number(p.running_time), 0)
  )

  function agregar(pelicula) {
    peliculas.value.push(pelicula)
  }

  function vaciar() {
    peliculas.value = []
  }

  return { peliculas, cantidad, minutosTotales, agregar, vaciar }
})
```

Un *store* se escribe igual que un componente: `ref` para los datos, `computed` para los valores calculados y funciones para las acciones. Desde cualquier componente se usa así:

```vue
<script setup>
import { useFavoritosStore } from '@/stores/favoritos'

const favoritos = useFavoritosStore()
</script>

<template>
  <p>Favoritos: {{ favoritos.cantidad }} películas ({{ favoritos.minutosTotales }} minutos de cine)</p>
  <button @click="favoritos.vaciar()">Vaciar</button>
</template>
```

> **Nota:** `@` es un atajo configurado en Vite que apunta a la carpeta `src`.

### 8.3. Bootstrap y otras librerías

Bootstrap aporta estilos y una rejilla adaptable a móvil sin escribir CSS:

```bash
npm install bootstrap
```

```js
// src/main.js
import 'bootstrap/dist/css/bootstrap.min.css'
```

A partir de ese momento se pueden usar sus clases en las plantillas: `class="container"`, `class="row"`, `class="col-md-4"`, `class="btn btn-primary"`...

Otras librerías muy utilizadas:

| Librería | Para qué |
|---|---|
| `axios` | Peticiones HTTP con menos código que `fetch` e interceptores para añadir el token |
| `tailwindcss` | Estilos mediante clases de utilidad |
| `vuetify`, `primevue` | Componentes ya hechos (tablas, diálogos, formularios) |
| `chart.js` + `vue-chartjs` | Gráficos de barras, líneas o sectores |

Ejemplo con `axios`: un único archivo configura la URL base y lo usan todos los componentes.

```js
// src/services/api.js
import axios from 'axios'

const api = axios.create({ baseURL: import.meta.env.VITE_API_URL })

export default api
```

```js
import api from '@/services/api'

const respuesta = await api.get('/films')   // axios ya convierte el JSON
peliculas.value = respuesta.data
```

---

## 9. Preprocesadores y postprocesadores

El navegador solo entiende CSS. Las herramientas de procesado transforman el código antes de que llegue al navegador:

<img src="assets/img/ud2/css-procesado.svg" alt="El preprocesador Sass convierte SCSS en CSS y el postprocesador PostCSS añade prefijos y lo minifica" width="100%">

| | Preprocesador | Postprocesador |
|---|---|---|
| Entrada | Un lenguaje que amplía CSS (SCSS, Less) | CSS normal |
| Salida | CSS | CSS mejorado |
| Para qué | Escribir menos y mejor: variables, anidamiento, reutilización | Añadir prefijos de navegador, minificar, compatibilidad |
| Ejemplo | Sass | PostCSS con Autoprefixer |

### 9.1. Sass (SCSS)

```bash
npm install -D sass
```

Vite lo detecta solo. Basta con indicar `lang="scss"` en el bloque de estilos:

```vue
<style lang="scss" scoped>
$color-principal: #2a9d8f;
$radio: 8px;

.tarjeta {
  border: 1px solid $color-principal;
  border-radius: $radio;

  h3 {                       // anidamiento: equivale a .tarjeta h3
    color: $color-principal;
  }

  &:hover {                  // & es el propio selector: .tarjeta:hover
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
  }
}
</style>
```

Las variables comunes se pueden guardar en `src/assets/variables.scss` e importarlas con `@use '@/assets/variables' as *;`.

### 9.2. PostCSS y Autoprefixer

Vite ya incluye PostCSS y minifica el CSS al hacer `npm run build`. Para añadir prefijos automáticamente según los navegadores que se quieran soportar:

```bash
npm install -D autoprefixer
```

```js
// postcss.config.js (en la raíz del proyecto)
export default {
  plugins: {
    autoprefixer: {}
  }
}
```

Los navegadores objetivo se indican en `package.json`:

```json
"browserslist": ["> 0.5%", "last 2 versions", "not dead"]
```

Se escribe CSS normal y Autoprefixer añade lo necesario. Por ejemplo, `user-select: none;` se convierte en el resultado en:

```css
-webkit-user-select: none;
user-select: none;
```

---

## 10. Extensiones del lenguaje y superconjuntos tipados

### 10.1. Extensiones del lenguaje

Una extensión del lenguaje añade a HTML, CSS o JavaScript una sintaxis que el navegador no entiende y que una herramienta (Vite) traduce. Ya las hemos usado:

| Extensión | Amplía | Ejemplo |
|---|---|---|
| Componentes `.vue` | HTML + JS + CSS | `<template>`, `<script setup>`, `v-for` |
| SCSS | CSS | Variables y anidamiento |
| JSX | JavaScript | HTML dentro de JS (habitual en React) |
| TypeScript | JavaScript | Tipos |

Junto a ellas se configuran dos herramientas que mantienen el código consistente, ya incluidas si se marcaron al crear el proyecto:

- **ESLint:** analiza el código y avisa de errores (variables sin usar, componentes mal nombrados...). Se ejecuta con `npm run lint` y VS Code subraya los problemas al escribir.
- **Prettier:** formatea el código (sangrías, comillas, punto y coma) igual para todo el equipo. Se ejecuta con `npm run format`.

Para que VS Code formatee al guardar, en `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

### 10.2. TypeScript

TypeScript es un superconjunto tipado de JavaScript: todo código JavaScript es TypeScript válido, pero además permite indicar el tipo de cada dato. Así los errores aparecen en el editor, antes de ejecutar.

```ts
// JavaScript: el error solo aparece al ejecutar (o nunca)
function totalEntradas(precio, cantidad) {
  return precio * cantidad
}
totalEntradas('8', 2)    // 50 por casualidad... o NaN en otros casos

// TypeScript: el editor marca el error al escribir
function totalEntradas(precio: number, cantidad: number): number {
  return precio * cantidad
}
totalEntradas('8', 2)    // ✖ Argument of type 'string' is not assignable to parameter of type 'number'
```

Lo básico:

```ts
let nombre: string = 'Ana'
let edad: number = 20
let activo: boolean = true
let notas: number[] = [7, 8.5, 6]

// interface: describe la forma de un objeto
interface Pelicula {
  id: number
  titulo: string
  duracion: number
  nota?: number           // ? = opcional
}

const p: Pelicula = { id: 1, titulo: 'Mi vecino Totoro', duracion: 86 }
```

#### Probar TypeScript

En este módulo Vue se programa con JavaScript; TypeScript solo se prueba aparte para conocer cómo funciona. Hay dos formas sencillas:

- **Sin instalar nada:** escribir el código en el [TypeScript Playground](https://www.typescriptlang.org/play) y ver los errores marcados en rojo y el JavaScript que se genera.
- **En el ordenador:** crear un archivo `cine.ts` y compilarlo a JavaScript:

```bash
npm install -D typescript
npx tsc cine.ts        # muestra los errores de tipos y genera cine.js
node cine.js
```

Si hay errores de tipos, `tsc` los muestra en la terminal indicando la línea, antes de ejecutar nada. Esa es la ventaja de un superconjunto tipado: detectar errores pronto.

> **Nota:** Angular usa TypeScript de forma obligatoria y Vue y React lo admiten como opción al crear el proyecto. En proyectos grandes y equipos numerosos es lo habitual.

---

## 11. Componentes web

Los componentes web (*Web Components*) son el estándar del navegador para crear etiquetas HTML propias, sin ningún framework. Funcionan en cualquier página, con Vue, con React o sin nada.

Se basan en dos piezas:

- **Custom Elements:** registrar una etiqueta nueva, que debe llevar un guion: `<saludo-usuario>`.
- **Shadow DOM:** aislar el HTML y el CSS del componente para que no choquen con el resto de la página.

```js
// saludo-usuario.js
class SaludoUsuario extends HTMLElement {
  connectedCallback() {
    const nombre = this.getAttribute('nombre') ?? 'invitado'
    const sombra = this.attachShadow({ mode: 'open' })
    sombra.innerHTML = `
      <style> p { color: teal; font-weight: bold; } </style>
      <p>Hola, ${nombre}</p>
    `
  }
}

customElements.define('saludo-usuario', SaludoUsuario)
```

```html
<script src="saludo-usuario.js"></script>
<saludo-usuario nombre="Ana"></saludo-usuario>
```

Para usarlo dentro de Vue hay que avisar a Vue de que esa etiqueta no es un componente suyo, en `vite.config.js`:

```js
vue({
  template: {
    compilerOptions: {
      isCustomElement: (etiqueta) => etiqueta === 'saludo-usuario'
    }
  }
})
```

| | Componente Vue | Componente web |
|---|---|---|
| Depende de | Vue | Solo del navegador |
| Reactividad | Automática | Hay que programarla |
| Facilidad | Alta | Media |
| Uso típico | Interfaz de una aplicación Vue | Piezas compartidas entre proyectos con tecnologías distintas |

---

## 12. Verificar y documentar

### 12.1. Verificar que todo funciona

Un proyecto no está terminado cuando funciona en `npm run dev` en un ordenador. Hay que comprobarlo en todas las fases:

| Fase | Comprobación |
|---|---|
| Desarrollo | `npm run dev` sin errores en la consola del navegador ni en la terminal |
| Calidad | `npm run lint` sin errores |
| Producción | `npm run build` termina bien y `npm run preview` muestra la aplicación correctamente |
| Navegadores | Se prueba al menos en Chrome y Firefox (y Edge o Safari si es posible) |
| Móvil | Modo dispositivo de las DevTools (`Ctrl + Shift + M`) en varios tamaños |

Vue DevTools ayuda a revisar los componentes, sus props, el *store* de Pinia y las rutas.

### 12.2. Documentar la configuración

El archivo `README.md` del proyecto explica qué se ha usado y por qué. Plantilla mínima:

```markdown
# Mi cartelera

## Tecnologías elegidas
| Tecnología | Versión | Motivo de la elección |
|---|---|---|
| Vue 3 + Vite | 3.5 / 6.0 | ... |
| Vue Router | 4.5 | ... |
| Pinia | 3.0 | ... |
| Bootstrap | 5.3 | ... |

## Requisitos e instalación
npm install
npm run dev

## Configuración
- Variables de entorno: ...
- Sass, Autoprefixer, ESLint, Prettier: qué hace cada uno y cómo se ha configurado.

## Pruebas realizadas
| Navegador | Versión | Resultado |
|---|---|---|

## Problemas encontrados y cómo se resolvieron
```

---

## 13. Actividades

Las actividades 2, 3 y 4 se hacen en el proyecto `practicas-vue`, creado en la actividad 1. Las actividades 5, 6 y 7 construyen una aplicación nueva, `multiverso`, que va creciendo de una actividad a la siguiente.

### Actividad 1: documentar la instalación del entorno

Sigue los pasos del apartado 2 en tu ordenador y documenta el proceso en un documento de Google Docs. El proyecto que crees se llamará `practicas-vue`.

#### Contenido del documento

1. **Portada:** título «Instalación del entorno Vue», nombre, curso y fecha.
2. **Un apartado por cada paso (1 a 6):** qué se hace y para qué sirve, explicado con tus palabras, los comandos ejecutados y una captura de pantalla que demuestre que se ha hecho. Como mínimo debe haber capturas de:
   - La terminal con `node -v` y `npm -v`.
   - Las extensiones Vue - Official, ESLint y Prettier instaladas en VS Code.
   - Vue DevTools instalado en el navegador.
   - El asistente de `npm create vue@latest` con las opciones marcadas.
   - La terminal tras `npm install` y `npm run dev`.
   - La página de bienvenida en `http://localhost:5173`.
   - `App.vue` modificado en VS Code y el cambio visible en el navegador.
   - La pestaña Vue de las DevTools (`F12`) mostrando los componentes de la página.
3. **Estructura del proyecto:** captura de las carpetas en VS Code y una frase explicando qué contiene cada una (`src`, `components`, `views`, `router`, `stores`, `public`, `node_modules`).
4. **Problemas encontrados:** errores que te hayan salido y cómo los has resuelto. Si no ha habido ninguno, provoca uno de la tabla de problemas frecuentes (por ejemplo, ejecutar `npm run dev` fuera de la carpeta del proyecto) y documenta cómo se soluciona.

#### Entrega

Comparte el documento con el profesor con permiso de comentario y entrega el enlace en la plataforma.

### Actividad 2: mi primera página con componentes

Crea en `practicas-vue` la portada de un cine inventado, aplicando lo visto en el apartado 3. La página debe tener cuatro partes: una cabecera con el nombre del cine y un menú, una película destacada con sus datos y su póster, el horario de sesiones y un pie.

Requisitos:

- Cada parte de la página es un componente distinto, y `App.vue` solo se encarga de colocarlos.
- Los datos (nombre del cine, título, director, horas de sesión...) se guardan como constantes en el `<script setup>` de cada componente y se muestran con `{{ }}`.
- Cada componente tiene sus propios estilos con `<style scoped>`.
- Los nombres de los componentes siguen las normas del apartado 3.6.
- No deben quedar restos del proyecto de ejemplo.

El resultado puede parecerse a esto (el cine, la película, los colores y la distribución los eliges tú):

<img src="assets/img/ud2/actividad2-cine.png" alt="Ejemplo de portada de cine hecha con cuatro componentes: cabecera, película destacada, horario de sesiones y pie" width="500">

#### Comprobación

| Prueba | Resultado esperado |
|---|---|
| Abrir `http://localhost:5173` | Se ven las cuatro partes de la página en orden |
| Cambiar un dato en un componente y guardar | El navegador se actualiza solo |
| Pantalla del navegador y terminal | Sin errores en la consola (`F12`) ni en la terminal de `npm run dev` |
| `npm run lint` | Sin errores |

### Actividad 3: contador de repeticiones y rutina

Crea en `src/components/` dos componentes y muéstralos en `App.vue`:

1. **`ContadorRepeticiones.vue`:** el número de repeticiones de un ejercicio, con tres botones: sumar, restar y reiniciar. El número no puede bajar de 0 (el botón restar se desactiva con `:disabled` cuando vale 0) y se muestra en rojo cuando pasa de 20. Debajo se muestran las calorías gastadas con un `computed`, a 0,5 kcal por repetición.
2. **`RutinaEjercicios.vue`:** un campo de texto y un botón para añadir ejercicios a la rutina del día. Cada ejercicio tiene una casilla para marcarlo como hecho y un botón para borrarlo. Encima de la lista se muestra «Te quedan X ejercicios» con un `computed`, y si la lista está vacía, el mensaje «No hay ejercicios en la rutina».

#### Comprobación

| Prueba | Resultado esperado |
|---|---|
| Pulsar restar con el contador a 0 | El botón está desactivado |
| Llegar a 21 | El número se ve en rojo y las calorías marcan 10,5 kcal |
| Añadir un texto vacío | No se añade nada |
| Marcar un ejercicio como hecho | Aparece tachado y el contador de ejercicios pendientes baja |

### Actividad 4: tarjetas de recetas

1. Crea `src/data/recetas.js` que exporte un array con 6 recetas (`id`, `nombre`, `minutos` de preparación, `dificultad` con el valor `'fácil'`, `'media'` o `'difícil'`, `imagen` con la URL de una foto y `vegetariana`, que vale `true` o `false`).
2. Crea `TarjetaReceta.vue`, que recibe una receta por props y muestra la foto, el nombre, los minutos y la dificultad. Si `vegetariana` vale `true`, muestra la etiqueta «Vegetariana» en verde.
3. Cada tarjeta tiene un botón Añadir al menú que emite el evento `anadir` con la receta.
4. En `App.vue` pinta todas las tarjetas con `v-for` y muestra cuántas recetas hay en el menú y cuántos minutos de cocina suman.
5. Crea `CajaAviso.vue` con un *slot* y úsala para mostrar «¡Mucho trabajo en la cocina! Tu menú pasa de 2 horas» cuando los minutos superen 120.

### Actividad 5: personajes desde una API

En esta actividad empieza una aplicación nueva que consulta la API pública de Rick and Morty (no necesita registro ni clave).

1. Crea el proyecto `multiverso` con `npm create vue@latest`, igual que en el apartado 2, pero respondiendo Yes a Router y a Pinia.
2. Crea `.env.development` con `VITE_API_URL=https://rickandmortyapi.com/api`.
3. Crea `ListaPersonajes.vue`, que al montarse pide `GET /character` y muestra los personajes con un componente `TarjetaPersonaje.vue` (imagen, nombre, especie y estado). La respuesta no es un array directamente: los personajes vienen dentro de la propiedad `results`.
4. El estado se muestra con un color: verde si vale `Alive`, rojo si vale `Dead` y gris si vale `unknown`.
5. Muestra un mensaje mientras carga y otro si hay error (pruébalo escribiendo mal la URL).
6. Añade un buscador: un `input` con `v-model` y un `computed` que muestre solo los personajes cuyo nombre o especie contienen el texto escrito, sin distinguir mayúsculas y minúsculas.

#### Comprobación

| Prueba | Resultado esperado |
|---|---|
| Abrir la página | Aparece «Cargando...» y después 20 tarjetas |
| Escribir `alien` | Solo aparecen los 5 personajes de especie Alien |
| Escribir `rick` | Aparecen 4 personajes: Rick Sanchez, Adjudicator Rick, Alien Rick y Antenna Rick |
| URL de la API mal escrita | Aparece el mensaje de error, no una pantalla en blanco |

### Actividad 6: el multiverso con Router y Pinia

1. Crea tres vistas y sus rutas:
   - `/` → `InicioView`: la lista de personajes de la actividad 5.
   - `/personaje/:id` → `PersonajeView`: pide `GET /character/:id` y muestra la ficha completa (imagen, nombre, estado, especie, género, planeta de origen, ubicación actual y número de episodios en los que aparece) con un botón Añadir al equipo. El origen y la ubicación están en `origin.name` y `location.name`, y los episodios en el array `episode`.
   - `/equipo` → `EquipoView`: lista de personajes del equipo, cuántos siguen vivos y botón Vaciar.
   - Cualquier otra URL → `NoEncontradoView`.
2. Cada tarjeta de la lista tiene un enlace Ver ficha (`RouterLink`).
3. Crea el *store* `equipo` de Pinia con `personajes`, `cantidad`, `vivos` (cuántos tienen el estado `Alive`), `agregar` y `vaciar`. Un personaje no se puede añadir dos veces y el equipo tiene como máximo 6 personajes.
4. La cabecera de `App.vue` muestra siempre «Equipo (N)», que se actualiza al añadir desde cualquier vista.
5. Instala `axios` y crea `src/services/api.js`. Todas las peticiones del proyecto deben pasar por ahí.

#### Comprobación

| Prueba | Resultado esperado |
|---|---|
| Abrir `/personaje/2` | Aparece la ficha de Morty Smith |
| Abrir `/personaje/99999` | Aparece un mensaje de error (la API responde 404) |
| Añadir el mismo personaje dos veces | El contador de la cabecera solo sube una vez |
| Añadir un séptimo personaje | No se añade y se muestra un aviso |
| Abrir `/no-existe` | Aparece la vista de página no encontrada |

### Actividad 7: configurar y documentar el multiverso

Completa la aplicación de la actividad 6 con la siguiente configuración y entrega el repositorio de GitHub.

1. **Librerías:** instala Bootstrap y aplica su rejilla a la lista de personajes (4 columnas en escritorio, 2 en tableta y 1 en móvil). Ejecuta `npm outdated` y `npm audit` y anota el resultado en el README.
2. **Preprocesador y postprocesador:** instala Sass. Crea `src/assets/variables.scss` con al menos dos variables (colores) y úsalas en dos componentes con `lang="scss"` y anidamiento. Configura Autoprefixer con `browserslist`.
3. **Extensiones y tipos:** `npm run lint` no debe dar errores y Prettier debe formatear al guardar. Aparte del proyecto, crea `personajes.ts` con una `interface Personaje` y una función tipada `contarVivos(personajes: Personaje[]): number`. Provoca un error de tipos, haz una captura de cómo lo detecta `npx tsc`, corrígelo y ejecuta el JavaScript generado.
4. **Componente web:** crea el componente web `<aviso-portal>` que reciba el atributo `mensaje` y úsalo en el pie de la aplicación.
5. **Verificación:** ejecuta `npm run build` y `npm run preview`, y prueba la aplicación en dos navegadores distintos y en vista móvil.
6. **Documentación:** README siguiendo la plantilla del apartado 12.2, justificando por qué se ha elegido cada tecnología.

#### Evidencias y criterios de evaluación

| Criterio (RA2) | Evidencia |
|---|---|
| a) Selección justificada de tecnologías | Tabla de tecnologías y motivos del README |
| b) Extensiones del lenguaje y superconjuntos tipados | ESLint y Prettier configurados, SCSS y `personajes.ts` con captura del error detectado |
| c) Componentes web y reutilización | `TarjetaPersonaje` y `<aviso-portal>` reutilizados en varias vistas |
| d) Librerías de terceros | Bootstrap, axios, Router y Pinia funcionando; resultado de `npm outdated` y `npm audit` |
| e) Verificación de la integración | Tabla de pruebas en navegadores y móvil; `build` y `preview` correctos |
| f) Documentación del proceso | README completo |

{% endraw %}
