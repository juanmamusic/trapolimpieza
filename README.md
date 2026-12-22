# Trapo Limpieza: propuesta de landing

Sitio estático bilingüe (ES/EN). No necesita compilación: en Vercel, importar el repo con **Framework Preset: Other** y publicar.

- `index.html`: todo el sitio (HTML, CSS y JS). Bootstrap 5 por CDN.
- `assets/video/hero.mp4`: video del inicio, sin pista de audio.
- `assets/audio/jingle-es.mp3` y `jingle-en.mp3`: jingle de cada idioma.
- `assets/img` y `assets/fonts`: imágenes y tipografías.

## Cambios rápidos
En el `<script>` de `index.html`, bajo **DATOS EDITABLES**: WhatsApp, productos, precios, pesos y costos de envío.
El español está en el HTML; el inglés, en los atributos `data-en`.

- **WhatsApp:** `WHATSAPP` tiene un número de prueba de JMA Digital. Cambiarlo por el del cliente al publicar.
- **Fotos de Medio ambiente:** reemplazar `assets/img/ambiente-1.webp` (4:3) y activar `ambiente-2.webp` (16:9), que está comentada en el HTML.

## Tienda
El carrito se guarda en el navegador del visitante y el pedido se envía armado por WhatsApp. No cobra en línea ni maneja inventario: para eso hace falta conectar una pasarela de pago y un servidor.

Para compartir directo en inglés: agregar `?lang=en` a la dirección.

## Versión en inglés (Amazon)
En inglés no hay calculadora ni quetzales: los botones llevan a la ficha de Amazon. El precio en dólares y las características se escriben en el objeto `AMAZON` del `<script>`. Lo que esté vacío no se muestra.

## Antes de publicar el sitio oficial
- Quitar `<meta name="robots" content="noindex">`.
- Cambiar el número de WhatsApp de prueba.
- Confirmar con el cliente: precios vigentes e IVA, y tarifas de envío.
- Confirmar la licencia comercial de los jingles.

Propuesta de JMA Digital.
