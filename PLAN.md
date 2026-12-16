# Plan del Proyecto: Catálogo Web de Perfumería (Plantilla Reutilizable)

## Objetivo
Construir un catálogo web mobile-first para la perfumería **Luigui Parfum** (adaptado desde la plantilla reutilizable) que permita buscar productos, filtrar por presentación (`Todos`, `Sellados`, `Decants`) y por categoría (`Todos`, `Hombre`, `Mujer`, `Unisex`, `Árabes`), armar un carrito y enviar el pedido formateado directo a WhatsApp. Debe mantenerse fácil de clonar para futuros clientes cambiando solo los archivos de datos.

## Stack Tecnológico
- HTML5 semántico
- CSS3 puro (diseño mobile-first, sin frameworks externos)
- JavaScript Vanilla (ES6+, sin dependencias, listo para deploy estático en Vercel/Netlify)

## Arquitectura de Archivos (Separación de Datos y Vista)
- `PLAN.md`: Documento de control y estado de fases.
- `config.js`: Objeto de configuración única del negocio (`nombreTienda`, `subtitulo`, `telefonoWhatsapp`, `moneda`, `mensajeSaludo`, `googleSheetCsvUrl`).
- `productos.js`: Base de datos local de respaldo en memoria (se usa automáticamente si falla la descarga del Google Sheet).
- `index.html`: Estructura principal (header, buscador, selector de presentación, botones de categoría, contenedor vacío de productos, botón flotante del carrito y panel lateral/modal del carrito).
- `styles.css`: Estilos visuales elegantes (paleta crema/marfil, negro carbón y acentos dorados) adaptados primero a pantalla de celular.
- `app.js`: Carga dinámica desde Google Sheets CSV (con respaldo local), renderizado, filtro doble combinable (presentación + categoría + buscador), selector en línea `+/-`, ofertas, estados de disponibilidad, gestión del carrito y generación del enlace `https://wa.me/`.

## Reglas para los Agentes IA
- Trabajar **una sola fase por vez**, sin adelantarse a las siguientes.
- No instalar librerías externas ni cambiar el stack a React/Tailwind.
- Mantener comentarios claros en español dentro del código.
- Actualizar los checkboxes de este archivo al completar cada fase.

## Fases de Desarrollo
- [x] **Fase 1 (Maqueta y Datos):** Crear `config.js`, `productos.js` (con 8 perfumes variados de ejemplo) y la estructura visual estática en `index.html` y `styles.css` (sin lógica JS todavía).
- [x] **Fase 2 (Catálogo Dinámico y Filtros):** Crear `app.js` para pintar las tarjetas desde `productos.js` y activar el buscador en tiempo real + filtro por categorías (`Todos`, `Hombre`, `Mujer`, `Unisex`, `Árabes`).
- [x] **Fase 3 (Carrito en Memoria):** Programar en `app.js` la apertura/cierre del panel del carrito, agregar productos, sumar/restar cantidades, eliminar ítems y calcular el total en CLP.
- [x] **Fase 4 (Checkout a WhatsApp y Pulido):** Conectar el botón de confirmar pedido para armar el texto resumen con los productos y total, codificarlo con `encodeURIComponent` y abrir WhatsApp usando los datos de `config.js`.
- [x] **Etapa 1 MVP (Integración con Google Sheets CSV):**
  - Lectura dinámica del catálogo vía `fetch()` desde `CONFIG.googleSheetCsvUrl` con indicador de carga ("Cargando catálogo...") y respaldo automático en `productos.js` si la descarga falla.
  - Parser CSV nativo compatible con campos entre comillas (comas en `notas`), saltos `\r\n`/`\n` y omisión de filas vacías, para las columnas `id, marca, nombre, formato, categoria, notas, precio, precio_oferta, estado, imagen_url`.
  - Uso de `formato` (ej. `Frasco 100ml`, `Decant 10ml`) en tarjetas, buscador (junto a `nombre`, `marca` y `notas`), carrito y mensaje de WhatsApp.
  - Lógica de ofertas (`precio_oferta` válido `> 0` y `< precio`: etiqueta "Oferta", precio normal tachado y precio rebajado aplicado al carrito y WhatsApp) y estados (`Disponible`, `Últimas unidades` con etiqueta de urgencia, y `Agotado` atenuado con botón deshabilitado). Sin backend ni descuento automático de stock.
- [x] **Adaptación Luigui Parfum y Filtro Doble (Presentación + Categoría):**
  - Identidad configurada para **Luigui Parfum** en `config.js`, `index.html` (`<title>Luigui Parfum — Catálogo</title>`) y saludo de WhatsApp (`"Hola Luigui Parfum!"`), con `subtitulo` describiendo perfumes sellados y decants, tienda física en Isla de Yaquil, entregas en Santa Cruz y envíos a todo Chile, `googleSheetCsvUrl` conectada al Sheet del cliente y `telefonoWhatsapp` comentado para reemplazo posterior.
  - Selector de presentación arriba de los chips de categoría con 3 botones: `Todos` (activo por defecto), `Sellados` y `Decants`.
  - Clasificación automática sin modificar el Sheet: si `producto.formato` incluye `"decant"` (insensible a mayúsculas/tildes) pertenece a `Decants`; en caso contrario, pertenece a `Sellados`.
  - Filtrado combinable en tiempo real entre presentación, categoría (`Todos`, `Hombre`, `Mujer`, `Unisex`, `Árabes`) y buscador (ej. `Decants` + `Árabes`).
  - Estado vacío claro ("No encontramos perfumes con esos filtros") con botón rápido `Limpiar filtros` que restablece presentación, categoría y búsqueda.
