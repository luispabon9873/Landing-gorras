# Norte Caps – Landing page animada

Landing page de venta de gorras snapback con gorra en 3D (three.js), galería de modelos, carrito de pedido por WhatsApp, guía de tallas y cuenta regresiva de oferta.

**Tecnologías:** HTML5, CSS3, JavaScript, three.js r128. Sin frameworks ni servidor: es un sitio estático.

## Estructura

```
index.html              Página principal (todo el diseño y la lógica)
404.html                Página de error
favicon.svg             Ícono de la pestaña
three.min.js        Copia local de three.js (respaldo si el CDN falla)
og-image.jpg            Imagen que aparece al compartir el enlace
robots.txt              Permite que Google indexe el sitio
```

## Configurar para un cliente

Abre `index.html` y busca el bloque **CONFIGURACIÓN** al inicio del script:

- `whatsapp`: número con código de país, sin `+` ni espacios (ej. `50499998888`)
- `whatsappTexto`: el número como se muestra en la página
- `instagram`: usuario de Instagram
- `precio` y `precioMayor`: precio normal y precio desde 2 gorras
- `ofertaFin`: fecha real en que termina la oferta. Cuando pasa, el contador se oculta solo.

Reseñas: agrégalas en `REVIEWS` **solo si son reales**. Si la lista está vacía, la sección no aparece.

Modelos y colores: lista `MODELS` (nombre, descripción y colores).

Busca también los textos marcados como "de ejemplo" (políticas, tallas, precios) y cámbialos por los reales.

## Publicar en GitHub Pages

1. Sube **todo el contenido de esta carpeta** a la raíz del repositorio.
2. Ve a Settings → Pages → *Deploy from a branch* → `main` / `(root)` → Save.
3. Espera 1–3 minutos. El sitio queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

**Vista previa en WhatsApp y Facebook:** cuando ya tengas el enlace, cambia en `index.html` la ruta de
`og:image` por la dirección completa, por ejemplo
`https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/og-image.jpg           `.

---
Desarrollado por Luis Pabón.
