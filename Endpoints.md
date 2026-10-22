<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Endpoints de la API</span></h1><p><span>La API permite consultar el catálogo de artículos del almacén mediante peticiones GET.</span></p><p><span>La dirección base es </span><code><span>http://localhost:8080</span></code><span>.</span></p><h2><span>1. Listado de artículos</span></h2><p><strong><span>Ruta:</span></strong><span> </span><code><span>GET /api/articulos</span></code></p><p><span>Devuelve todos los artículos del almacén, incluyendo su identificador, nombre, precio, stock y categoría.</span></p><h3><span>Petición</span></h3><pre><code><span>curl -i http://localhost:8080/api/articulos</span></code></pre><h3><span>Ejemplo de respuesta</span></h3><p><strong><span>Código HTTP: 200 OK</span></strong></p><pre><code><span>[
  {
    "id": 1,
    "nombre": "Bolígrafo azul",
    "precio": 0.45,
    "stock": 500,
    "categoria": "papelería"
  },
  {
    "id": 3,
    "nombre": "Grapadora metálica",
    "precio": 8.95,
    "stock": 0,
    "categoria": "oficina"
  }
]</span></code></pre><p><span>El endpoint devuelve todos los artículos, aunque alguno tenga el stock a cero.</span></p><h2><span>2. Datos básicos de un artículo</span></h2><p><strong><span>Ruta:</span></strong><span> </span><code><span>GET /api/articulos/{id}/basico</span></code></p><p><span>Permite consultar el identificador, nombre y stock de un artículo concreto.</span></p><p><span>El parámetro </span><code><span>{id}</span></code><span> se sustituye por el identificador del artículo.</span></p><h3><span>Petición</span></h3><pre><code><span>curl -i http://localhost:8080/api/articulos/1/basico</span></code></pre><h3><span>Ejemplo de respuesta</span></h3><p><strong><span>Código HTTP: 200 OK</span></strong></p><pre><code><span>{
  "id": 1,
  "nombre": "Bolígrafo azul",
  "stock": 500
}</span></code></pre><h3><span>Artículo agotado</span></h3><p><span>Si el producto tiene stock 0, la respuesta añade el mensaje "Agotado".</span></p><pre><code><span>curl -i http://localhost:8080/api/articulos/3/basico</span></code></pre><p><strong><span>Código HTTP: 200 OK</span></strong></p><pre><code><span>{
  "id": 3,
  "nombre": "Grapadora metálica",
  "stock": 0,
  "mensaje": "Agotado"
}</span></code></pre><h3><span>Artículo inexistente</span></h3><p><span>Si solicitamos un artículo que no existe:</span></p><pre><code><span>curl -i http://localhost:8080/api/articulos/99/basico</span></code></pre><p><span>La API debe devolver </span><strong><span>404 Not Found</span></strong><span>.</span></p><h2><span>Resumen de los endpoints</span></h2>
Método | Ruta | Respuesta
-- | -- | --
GET | /api/articulos | 200 - Listado completo
GET | /api/articulos/{id}/basico | 200 - Datos básicos
GET | /api/articulos/{id}/basico | 404 - Artículo inexistente

<p><span>Todas las respuestas con datos se devuelven en formato JSON.</span></p></body></html><!--EndFragment-->
</body>
</html>