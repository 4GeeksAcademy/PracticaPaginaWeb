# Especificaciones técnicas — Maison Lumière

## 1. Contrato de `<head>` y tokens

Todas las vistas deben usar exactamente este bloque en `<head>`:

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maison Lumière</title>
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          brandDark: '#0f172a',
          brandAccent: '#d97706',
          brandBg: '#fafaf9'
        }
      }
    }
  }
</script>
```

| Concepto | Token |
|---|---|
| Fondo | `bg-brandBg` o `bg-stone-50` |
| Bordes | `border-stone-200` |
| Texto base | `text-slate-700` |
| Texto y primario | `text-slate-900`, `bg-slate-900` |
| Acento | `text-brandAccent`, `bg-brandAccent` |
| Tipografía | `font-sans` |
| Títulos | `font-bold text-slate-900` |
| Botones primarios | `bg-slate-900 text-white px-4 py-2 rounded-md hover:bg-slate-800` |
| Botones secundarios | `border border-slate-900 text-slate-900 px-4 py-2 rounded-md` |
| Tarjetas | `rounded-lg shadow-sm hover:shadow-md transition p-4` |

**Rutas relativas:**

- Desde todas las vistas raíz: `index.html`, `catalog.html`, `product.html`, `cart.html`, `checkout.html`.
- Usar siempre rutas relativas: `href="catalog.html"`, nunca rutas absolutas.
- Las imágenes locales deben residir en `assets/` o `images/`.
- Crear una sola convención de rutas y aplicarla en todas las ramas.

**Restricciones técnicas:**

- No incluir JavaScript propio.
- No incluir `<style>`, hojas CSS externas ni clases arbitrarias.
- El único `<script src>` permitido es el CDN de Tailwind.
- El único segundo bloque `<script>` permitido contiene únicamente `tailwind.config`.
- No usar frameworks, componentes personalizados, iconos externos ni dependencias npm.

## 2. Componentes congelados

### Navbar

| Elemento | Especificación |
|---|---|
| Etiqueta | `<header>` y `<nav aria-label="Navigation principale">` |
| Contenedor | `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8` |
| Altura | `h-16` |
| Marca | Enlace a `index.html` con texto “Maison Lumière” |
| Navegación | Enlaces a `index.html`, `catalog.html` y `cart.html` |
| Acciones permitidas | Solo enlace “Panier” y, opcionalmente, contador estático |
| Variantes | Ninguna; copiar exactamente la versión aprobada |

```html
<a href="index.html" aria-label="Maison Lumière — Accueil">Maison Lumière</a>
```

### Footer

| Elemento | Especificación |
|---|---|
| Etiqueta | `<footer>` |
| Contenedor | `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10` |
| Contenido | Marca, navegación y aviso legal |
| Navegación | Enlaces a `index.html` y `catalog.html` |
| Texto obligatorio | “Maison Lumière · Paris” |
| Variantes | Ninguna; copiar exactamente la versión aprobada |

### Product-card base

| Elemento | Especificación |
|---|---|
| Etiqueta raíz | `<article>` |
| Clases | `rounded-lg shadow-sm hover:shadow-md transition p-4` |
| Imagen | Enlace a `product.html`, relación 3:4 |
| Nombre | `<h3>` con `font-bold text-slate-900` |
| Referencia | `<p>` con `text-sm text-slate-700` |
| Precio | `<p>` con `font-bold text-slate-900` |
| Acciones | Únicamente el enlace que envuelve imagen y nombre |
| Variantes permitidas | Etiqueta opcional “Nouvelle” o “Best-seller” con `text-brandAccent` |
| Variantes prohibidas | Cambiar bordes, sombras, padding, tipografía o estructura |

## 3. Matriz de vistas y responsividad

| Vista | Mobile | Tablet | Desktop |
|---|---|---|---|
| `index.html` | Una columna | Dos columnas en filas | Seis columnas visibles por fila |
| `catalog.html` | Una columna | Dos columnas | Cuatro columnas × cinco filas |
| `product.html` | Una columna | Una columna | Dos columnas |
| `cart.html` | Productos apilados | Productos apilados | Tabla visual + resumen lateral |
| `checkout.html` | Pasos apilados | Dos columnas si hay espacio | Contenido + resumen lateral |

Reglas comunes:

- Contenedor principal: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`.
- Espaciado vertical: `py-10 sm:py-14 lg:py-16`.
- Interacciones solo mediante enlaces, formularios nativos o `<details>/<summary>`.
- No utilizar menús desplegables JS ni modales JS.

## 4. Especificaciones por vista

### `index.html`

| Región | Contenido exacto |
|---|---|
| Navbar | 1 componente congelado |
| Hero | 1 `<section>`, 1 `<h1>`, 1 párrafo y 1 enlace primario |
| Lanzamientos | 1 `<section>`, 1 `<h2>`, exactamente 6 product-cards |
| Más vendidos | 1 `<section>`, 1 `<h2>`, exactamente 6 product-cards |
| Footer | 1 componente congelado |

- Las dos filas horizontales usan `flex overflow-x-auto` en mobile y `grid` en desktop.
- El CTA del Hero enlaza a `catalog.html`.
- Todas las tarjetas enlazan a `product.html`.
- Enlaces entrantes: desde navbar, catálogo y tarjetas.
- Enlaces salientes: navbar, CTA principal, tarjetas y footer.

### `catalog.html`

| Elemento | Especificación |
|---|---|
| Productos | Exactamente 20 product-cards |
| Filas desktop | Exactamente 5 filas de 4 productos |
| Filtros | 1 barra visual con 2 `<fieldset>` |
| Categorías | “Toutes”, “Vestes”, “Robes”, “Chemises”, “Pantalons” |
| Tallas | “XS”, “S”, “M”, “L”, “XL” |
| Controles | Inputs nativos con `<label>`; no aplicar lógica dinámica |

- El filtro es visual: no requiere filtrar ni ocultar elementos con JS.
- El grid usa `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6`.
- Todas las tarjetas enlazan a `product.html`.
- Enlaces entrantes: desde navbar, Hero y filas de productos.
- Enlaces salientes: producto seleccionado y carrito desde navbar.

### `product.html`

| Región | Elemento exacto |
|---|---|
| Layout principal | 2 columnas en desktop |
| Columna izquierda | 1 fotografía principal |
| Columna derecha | Nombre, referencia, precio, tallas y CTA |
| Tallas | 1 `<fieldset>` con radios XS, S, M, L y XL |
| Compra | 1 enlace primario a `cart.html` |
| Información inferior | 1 sección “Matériaux” y 1 sección “Usages” |

- Usar `<fieldset>` y `<label>` para tallas.
- Incluir exactamente una referencia visible.
- Enlaces entrantes: desde todas las product-cards.
- Enlaces salientes: carrito y navbar.

### `cart.html`

| Elemento | Especificación |
|---|---|
| Productos | Exactamente 3 `<article>` |
| Cada producto | Miniatura, nombre, referencia, precio y cantidad estática |
| Cantidades | Valores visibles, sin controles de modificación |
| Totales | Subtotal, impuestos y total |
| CTA | 1 enlace primario a `checkout.html` |

- Layout mobile: una columna.
- Layout desktop: listado a la izquierda y resumen a la derecha.
- Subtotal, impuestos y total deben tener etiquetas claras y jerarquía visual.
- Enlaces entrantes: navbar y ficha de producto.
- Enlaces salientes: checkout y navegación principal.

### `checkout.html`

| Paso | Contenido exacto |
|---|---|
| Indicador | 1 `<ol>` con exactamente 3 pasos: Datos, Envío, Pago |
| Paso 1 | Datos personales: nombre, apellido, email y teléfono |
| Paso 2 | Dirección: dirección, código postal, ciudad, país y 2 opciones de envío |
| Paso 3 | Pago: titular, número, caducidad y CVC |

**Resolución sin JavaScript:**

- Usar exactamente 3 elementos `<details>`, uno por paso.
- Cada `<details>` debe incluir un `<summary>` con su número y título.
- Aplicar `name="checkout"` a los tres elementos para activar el comportamiento nativo exclusivo de apertura.
- El paso 1 inicia con `open`.
- Los pasos 2 y 3 empiezan cerrados.
- El usuario avanza mediante los `<summary>` nativos; no se requiere JS.
- El CTA final es un `<button type="submit">` dentro de un `<form>` nativo.
- Usar `method="get"` o `action="checkout.html"`; no simular confirmaciones dinámicas.

```html
<details name="checkout" open>
  <summary>1. Datos personales</summary>
</details>

<details name="checkout">
  <summary>2. Envío</summary>
</details>

<details name="checkout">
  <summary>3. Pago</summary>
</details>
```

- Enlaces entrantes: desde `cart.html` y navbar.
- Enlaces salientes: ninguna página posterior requerida; navbar permanece disponible.

## 5. Checklist de aceptación y PR

| Criterio | Verificación |
|---|---|
| Estructura | Existen exactamente `index.html`, `catalog.html`, `product.html`, `cart.html`, `checkout.html` |
| HTML | Cada vista usa etiquetas semánticas válidas |
| Head | Las cinco vistas usan el mismo bloque de `<head>` y config |
| Dependencias | No hay React, Vue, npm, CSS externo ni frameworks |
| JavaScript | No existen handlers, funciones propias ni `<script>` distintos del CDN/config |
| Paleta | Solo se usan tokens `brandBg`, `brandDark`, `brandAccent`, `stone`, `slate` y `amber` acordados |
| Navbar | Misma estructura y clases en todas las vistas |
| Footer | Misma estructura y clases en todas las vistas |
| Product-card | Misma estructura y clases en catálogo, lanzamientos y más vendidos |
| Catálogo | Contiene exactamente 20 productos en desktop: 4 columnas × 5 filas |
| Inicio | Contiene exactamente dos filas de 6 product-cards |
| Producto | Presenta foto, nombre, referencia, precio, talla y CTA |
| Carrito | Contiene exactamente 3 productos y subtotal, impuestos y total |
| Checkout | Contiene exactamente 3 pasos resueltos con `<details>/<summary>` |
| Enlaces | Catálogo → producto → carrito → checkout está completamente enlazado |
| Responsividad | Las vistas fueron revisadas en mobile, tablet y desktop |
| Git | Ningún integrante trabaja directamente sobre `main` |
| Revisión cruzada | El compañero revisa y aprueba la PR antes del merge |

**Comandos de revisión sugeridos:**

- Buscar archivos prohibidos: `find . -name "*.css" -o -name "package.json"`
- Buscar JavaScript propio: `grep -RInE "<script(?![^>]*src=)|addEventListener|javascript:" --include="*.html" .`
- Buscar enlaces rotos: abrir cada vista y comprobar los cinco destinos.
- Buscar número de productos: contar `.product-card` en `catalog.html` e inicio.

**Criterios de paridad entre ramas `feat/*` y `main`:**

- El merge debe preservar el mismo `<head>` en las cinco vistas.
- Navbar, footer y product-card deben coincidir exactamente con `main`.
- No se permiten retoques visuales locales tras la aprobación del componente.
- Las ramas deben conservar rutas relativas válidas.
- El resultado mergeado debe mantener cero JavaScript propio y ninguna dependencia adicional.
