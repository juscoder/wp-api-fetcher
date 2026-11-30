# WordPress API Fetcher

Herramienta web de una sola página que consulta la API REST pública de cualquier sitio WordPress y lista los enlaces de los elementos devueltos (posts, páginas, categorías, etc.).

No requiere instalación, build ni backend: es un único archivo `index.html` que se abre en el navegador.

## Características

- Consulta la API REST de WordPress v2 de cualquier dominio.
- Selector de tipo de contenido: `posts`, `pages`, `categories`, `tags`, `users`, `media`, `comments`.
- Lista de enlaces que se abren en una pestaña nueva.
- Contador de resultados.
- Indicador de carga con spinner y botón bloqueado mientras dura la petición (evita peticiones duplicadas).
- Timeout de 15 segundos para dominios que no responden.
- Mensajes de error claros según el código HTTP (401/403, 404, 400) y para fallos de red/CORS.
- Reintento automático con `per_page=10` si el sitio rechaza el límite de 100.
- Diseño responsive (mobile-first) y renderizado seguro de los datos de la API.
- Envío del formulario con Enter, sin recargar la página.

## Requisitos

- Un navegador moderno (Chrome, Firefox, Edge, Safari).
- Conexión a internet: Tailwind CSS se carga desde su CDN.
- El sitio WordPress de destino debe tener la API REST habilitada y accesible públicamente.

## Uso

1. Abre `index.html` en el navegador (doble clic o arrástralo a una pestaña).
2. Escribe la URL del dominio, por ejemplo `https://tusitio.com`.
3. Elige el tipo de datos a obtener.
4. Pulsa **Get URLs**.
5. Los enlaces aparecerán listados bajo el formulario.

Opcionalmente, sirve el archivo con un servidor local:

```bash
npx serve .
# o
python -m http.server 8000
```

## Cómo funciona

La petición se construye así:

```
https://tusitio.com/wp-json/wp/v2/posts?per_page=100
```

Para cada elemento se usa `item.link`; si no existe, se genera una URL de respaldo con el `slug` o el `id`:

```
https://tusitio.com/posts/mi-post
```

## Manejo de errores

| Situación | Mensaje mostrado |
| --- | --- |
| 401 / 403 | El sitio no permite acceso público a este endpoint |
| 404 | La API REST no está disponible en ese dominio |
| 400 | El sitio rechazó la petición (puede limitar el número de resultados) |
| Sin respuesta en 15 s | El sitio no respondió a tiempo |
| Fallo de red / CORS | No se pudo conectar |
| Respuesta que no es una lista | La respuesta no tiene el formato esperado |

## Limitaciones

- Solo se obtienen los primeros **100 elementos**; no hay paginación.
- Si el sitio bloquea peticiones externas por **CORS**, el navegador no permitirá leer la respuesta.
- Solo funciona con la API REST **pública**; endpoints que requieren autenticación no están soportados.
- El dominio debe incluir el protocolo (`https://`). No se añade automáticamente.
- La herramienta solo lee datos: no crea, modifica ni elimina contenido.

## Estructura del proyecto

```
wp-api-fetcher/
├── index.html   # Interfaz, estilos (Tailwind CDN) y lógica en un solo archivo
└── README.md    # Documentación del proyecto
```

## Tecnologías

- HTML5
- Tailwind CSS (vía CDN, sin build)
- JavaScript vanilla (Fetch API, AbortController, DOM API)

## Seguridad

Los datos devueltos por la API se insertan con `textContent`, nunca con `innerHTML`, y solo se generan enlaces `http:`/`https:` con `rel="noopener noreferrer"`. Así un sitio malicioso no puede inyectar HTML ni ejecutar JavaScript en la página.
