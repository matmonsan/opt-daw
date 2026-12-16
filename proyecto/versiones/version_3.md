---
title: Versión 3
description: "<strong>Módulo:</strong> Programación Web Avanzada <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
[⌂ Volver al enunciado del proyecto](../enunciado_proyecto.md)

# **FECHA DE ENTREGA:** 26/02/2027

# Versión 3 — Interfaz web con Vue.js

## Objetivo

Construir la Parte 2 del proyecto: la aplicación Vue 3 de la carpeta `frontend/`, que consume la API de la Parte 1. El cliente podrá iniciar sesión, consultar el catálogo, usar el carrito, hacer pedidos y consultarlos; el administrador tendrá un panel para gestionar los productos y los pedidos. Además, se desplegará la aplicación completa (<span class="investigacion">investigación</span>). Con esta versión se cierra el proyecto.

## Planificación orientativa

| Semana | Trabajo |
|---|---|
| 11/01 - 17/01 | Apartado 1: proyecto Vue y diseño base |
| 18/01 - 24/01 | Apartado 2: inicio de sesión y rutas protegidas |
| 25/01 - 31/01 | Apartado 3: catálogo y detalle de producto |
| 01/02 - 07/02 | Apartados 4 y 5: carrito y compra |
| 08/02 - 14/02 | Apartados 5 y 6: mis pedidos y panel de administración |
| 15/02 - 21/02 | Apartado 6: panel de administración |
| 22/02 - 26/02 | Apartados 7 y 8: despliegue y cierre |

---

## Enunciado

### 1. Proyecto Vue y diseño base

Cread el proyecto con `npm create vue@latest`, activando Vue Router y Pinia. Usad `axios` o `fetch` y, si queréis, una librería de estilos o componentes (Bootstrap, Tailwind CSS, Vuetify, PrimeVue...).

<img src="../../assets/img/proyecto/estructura-frontend.svg" alt="Estructura del proyecto Vue.js" width="100%">

- La URL de la API se lee de `VITE_API_URL` (`.env.development`, con un `.env.example` en el repositorio).
- Configurad CORS en el backend para el origen de Vite (`http://localhost:5173`). El navegador envía antes una petición `OPTIONS` (*preflight*) sin token: comprobad que vuestro filtro de autenticación la deja pasar.
- Definid todas las rutas de la aplicación (con vistas provisionales para las que aún no estén hechas) y una vista 404.
- Diseño base adaptable a móvil: cabecera con logotipo y navegación, pie y zona de contenido.
- Portada con los productos destacados (`/api/productos/destacados`).

### 2. Inicio de sesión y rutas protegidas

- Vistas de inicio de sesión y registro, integradas con la opción elegida en la Versión 1 (SDK web de Firebase, `@supabase/supabase-js` o los *endpoints* de Spring Security), con mensajes de error comprensibles.
- *Store* de Pinia `sesion` con el token, el usuario de `GET /api/usuarios/me` y los *getters* `estaAutenticado` y `esAdmin`. La sesión sobrevive a una recarga de la página.
- El token se añade a todas las peticiones desde un único punto (interceptor de `axios` o envoltorio de `fetch` en `services/api.js`). Si la API responde `401`, se cierra la sesión y se redirige al inicio de sesión.
- Rutas con `meta.requiereSesion` y `meta.requiereAdmin` y un *navigation guard* (`router.beforeEach`).
- La cabecera muestra el nombre del usuario, *Mis pedidos*, *Cerrar sesión* y, solo para administradores, el acceso al panel.

### 3. Catálogo y detalle de producto

Componentes reutilizables comunicados con *props* y eventos: como mínimo `TarjetaProducto`, `ListaProductos` y `FiltrosCatalogo`.

- Catálogo (`/catalogo`): cuadrícula de tarjetas con filtro por categoría, búsqueda por texto y ordenación, usando los parámetros de la API (no se filtra en el navegador). Mensajes mientras carga, si hay un error y si no hay resultados.
- Detalle (`/productos/:id`): todos los datos del producto, imagen, stock disponible, selector de cantidad, botón para añadir al carrito y mensaje si el producto no existe (`404`).

Toda la comunicación con la API está en `services/`: los componentes no construyen URLs.

### 4. Carrito

- *Store* de Pinia `carrito` que guarda el carrito devuelto por la API y se actualiza tras cada operación. La cabecera muestra siempre el número de artículos.
- Vista del carrito (`/carrito`): líneas con imagen, cantidad modificable, subtotal y botón para quitar; total; botón para vaciarlo con confirmación; mensaje si está vacío.

### 5. Compra y mis pedidos

- Botón *Confirmar pedido* en el carrito, que llama a `POST /api/pedidos` y se desactiva mientras se procesa para evitar pedidos duplicados. Si la API responde `409` por falta de stock, se muestra el mensaje de error. Al terminar se muestra el código del pedido y el contador del carrito pasa a 0.
- Mis pedidos (`/pedidos`): listado con código, fecha, estado (con un distintivo de color) y total.
- Detalle (`/pedidos/:id`): líneas e importes, y botón para cancelar el pedido, solo si el estado lo permite y con confirmación.

Los formularios validan los datos antes de enviarlos y muestran los errores que devuelva la API de forma comprensible.

### 6. Panel de administración

Rutas bajo `/admin`, solo para administradores:

- Resumen con los datos de `GET /api/admin/estadisticas`: tarjetas con ventas, número de pedidos y ticket medio, y al menos una gráfica (por ejemplo, pedidos por estado con Chart.js y `vue-chartjs`).
- Productos: tabla con búsqueda; un mismo formulario para crear y editar con validación; retirar y reactivar productos.
- Pedidos: tabla con filtro por estado y cambio de estado ofreciendo solo las transiciones válidas.

### 7. Investigación: despliegue
{: .investigacion}

> Este apartado no se explica en clase. Es trabajo de investigación y debe documentarse en la memoria.
{: .investigacion}

Elegid una opción:

- **Docker Compose:** `Dockerfile` para el backend y para el frontend (`npm run build` servido con Nginx, configurado para que las rutas de Vue funcionen al recargar). `docker compose up --build` deja la tienda completa funcionando en `http://localhost`.
- **Nube:** base de datos gestionada, API en Render, Railway o similar, y Vue en Netlify, Vercel o similar, con las variables de entorno, CORS y los dominios autorizados en el proveedor de autenticación configurados.

En ambos casos, no incluyáis secretos en las imágenes ni en el repositorio.

### 8. Cierre del proyecto

`README.md` final con descripción, capturas, tecnologías, cómo arrancar en desarrollo y con Docker (o URL del despliegue), usuarios de prueba y enlaces a Swagger y a la colección de Postman. Fusión en `main` y etiqueta `v3`.

---

## Requisitos

- Proyecto que arranca con `npm install` y `npm run dev`, con la URL de la API en variables de entorno y CORS configurado.
- Inicio de sesión, registro y cierre de sesión; sesión persistente; token en todas las peticiones; rutas protegidas por sesión y por rol.
- Catálogo con los filtros y la ordenación de la API, y componentes reutilizables con *props* y eventos.
- Carrito centralizado en Pinia.
- Compra, listado y detalle de pedidos y cancelación desde la interfaz.
- Panel de administración accesible solo para administradores, con estadísticas, gestión de productos y cambio de estado de los pedidos.
- Aplicación desplegada o arrancable con un comando, sin secretos en el repositorio.
- Diseño adaptable a móvil y escritorio.
- Etiqueta `v3` en `main`.

## Reparto en la pareja

| Persona A | Persona B |
|---|---|
| Proyecto Vue, `api.js`, diseño base y portada | CORS, *router* y vista 404 |
| Vistas de acceso e integración con el proveedor | *Store* de sesión, interceptor y *guards* |
| Detalle de producto y componentes de tarjeta y lista | Catálogo con filtros y ordenación |
| *Store* y vista del carrito | Confirmar pedido, *Mis pedidos* y cancelación |
| Resumen de administración con gráfica | Gestión de productos y pedidos en el panel |
| Despliegue del backend y la base de datos | Despliegue del frontend y `README.md` final |

## Criterios de finalización

- Sin sesión no se ve ninguna página salvo las de acceso, y un cliente no puede entrar en `/admin` ni escribiendo la URL.
- Al recargar la página la sesión sigue activa.
- Un cliente puede añadir productos al carrito, comprar, consultar sus pedidos y cancelar uno.
- Un administrador puede crear un producto y verlo al momento en el catálogo, y llevar un pedido de `PENDIENTE` a `ENTREGADO`.
- La tienda completa funciona en el entorno desplegado.

## Entrega

Incluid en la memoria:

- Tabla de rutas (ruta, vista, *endpoints* que usa, si requiere administrador) y árbol de componentes con sus *props* y eventos.
- Explicación del *store* de sesión, del interceptor y de los *guards*, y de dónde se guarda el token.
- Capturas en escritorio y móvil del catálogo, el detalle, el carrito, *Mis pedidos* y cada sección del panel de administración.
- Investigación sobre el despliegue: opción elegida, diagrama de la arquitectura desplegada, configuración y gestión de secretos.
- Valoración final del proyecto por cada persona de la pareja.

Consultad los requisitos comunes de entrega en el [enunciado general](../enunciado_proyecto.md#contenido-de-cada-entrega). Tras esta entrega se realizará la [defensa final del proyecto](../enunciado_proyecto.md#defensa-final-del-proyecto).

---

[← Versión 2](version_2.md) · [⌂ Volver al enunciado del proyecto](../enunciado_proyecto.md)
