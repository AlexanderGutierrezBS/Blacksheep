# BLACKSHEEP · Tienda web

Tienda de perfumes de **@_blacksheep.sr**. Los productos, precios y pedidos viven en Supabase (proyecto *BlackSheep*).

## Qué hay en cada archivo

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La estructura de la página: inicio, colección, Chopp, nosotros, carrito. |
| `estilos.css` | Todo el diseño (colores, letras, animaciones). |
| `app.js` | La tienda: trae los productos, filtros, carrito y pedido por WhatsApp. |
| `panel.js` | El panel de administración (entrás desde `tu-tienda/#panel`). |
| `config.js` | La dirección de tu base de Supabase y tu Instagram. |
| `assets/` | Logos, la oveja y Chopp. |

## Cómo se manejan las cosas

- **Precios**: se calculan solos con la fórmula (costo + margen, redondeado para arriba). Se cambia desde el panel → *Fórmula*.
- **Ofertas, stock, precio fijo, ocultar productos**: panel → *Productos*.
- **Pedidos**: llegan por WhatsApp y quedan guardados en panel → *Pedidos*.
- **Número de WhatsApp**: panel → *Ajustes*.
- **Actualización diaria desde ASHIBAH** (6:47, hora de Argentina): trae costos y productos; los precios se recalculan solos, los productos nuevos se publican y los que ASHIBAH ya no tiene se ocultan. Los productos propios y los costos fijados a mano no se tocan. Estado y botón *Actualizar ahora* en panel → *Ajustes*.

Los costos y márgenes nunca se ven en la tienda: solo los administradores pueden leerlos.

## Diseño de temporada (Navidad 2026)

La tienda usa el diseño **"Navidad con actitud"** (rojo, negro y dorado, con la oveja de gorro y Chopp en el sillón).

- Los textos de la cinta animada están en `app.js`, en `ANUNCIOS`.
- La cuenta regresiva es automática: cuenta hasta Navidad, después hasta Año Nuevo, y en enero se oculta sola.
- El botón **Ofertas** de la portada aparece solo cuando hay alguna oferta activa (panel → *Productos*).
- Las fotos de los perfumes son versiones sin fondo, con el mismo nombre más `-V` (por ejemplo `BS-AFNAN-9PM-V.webp`). Las originales siguen guardadas con su nombre de siempre.

**Para volver al diseño anterior (boutique) en enero:** recuperar `index.html`, `estilos.css` y `app.js` de la versión `53ec958` ("Stock por tamaño y pestaña Stock en el panel"). Las fotos sin fondo también se ven bien en ese diseño.
