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

## Pago con tarjeta en cuotas (Mercado Pago)

- El precio grande es el de efectivo o transferencia. Debajo, más chico: "o 3 cuotas de … (total)".
- Precio con tarjeta = efectivo ÷ (1 − (comisión + costo de cuotas) × (1 + IVA) − colchón), redondeado para arriba a $1.000.
  Lo calcula la base (`precio_tarjeta`), así que lo que se muestra es lo que se cobra.
- Los porcentajes y el modo se cambian en el panel → Fórmula → "Cuotas con Mercado Pago".
  - Apagado: nadie ve cuotas. Prueba: solo quien abre la tienda con `?probar=mp` (se apaga con `?probar=no`). Activo: todos.
- Pago: función `mp-pagar` arma el pedido y el link de Checkout Pro. Función `mp-aviso` recibe el aviso de Mercado Pago,
  le pregunta a Mercado Pago cómo quedó el pago y, si está aprobado, descuenta el stock una sola vez (`confirmar_pago_mp`).
- Las claves de Mercado Pago están guardadas en la base, en un lugar que la página no puede leer (`privado.secretos`).
