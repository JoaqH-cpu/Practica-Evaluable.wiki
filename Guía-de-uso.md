# Guía de uso de la API del Almacén

Esta guía explica cómo interactuar con la API REST del almacén de papelería para consultar el catálogo y el estado de los artículos.

## 1. ¿Cómo arrancar la API?
Para poder usar la API, primero debes arrancarla en tu ordenador. Abre una terminal en la carpeta del proyecto y ejecuta:
`./mvnw spring-boot:run`

La API estará escuchando en: `http://localhost:8080`

## 2. ¿Cómo consumir la API?

### A. Desde el navegador
Puedes probar los endpoints que devuelven datos (GET) directamente poniendo la URL en tu navegador web (Chrome, Firefox, etc.).
- Ejemplo catálogo: `http://localhost:8080/api/articulos`
- Ejemplo artículo básico: `http://localhost:8080/api/articulos/1/basico`

### B. Desde la terminal con `curl`
Si eres un usuario avanzado o quieres ver las cabeceras de la respuesta, usa `curl`.

- **Ver todo el catálogo:**
  `curl http://localhost:8080/api/articulos`

- **Ver un artículo básico que SÍ existe (ej. id 1):**
  `curl http://localhost:8080/api/articulos/1/basico`

- **Ver un artículo AGOTADO (ej. id 3):**
  `curl http://localhost:8080/api/articulos/3/basico`

- **Probar un artículo que NO existe (ej. id 99):**
  `curl -i http://localhost:8080/api/articulos/99/basico`
  *(El parámetro `-i` nos muestra que el servidor responde con un error 404 Not Found).*

### C. Desde Postman
1. Abre Postman y crea una nueva petición.
2. Cambia el método a **GET**.
3. Pega la URL (ej. `http://localhost:8080/api/articulos/1/basico`).
4. Haz clic en **Send**. Verás el JSON de respuesta en la parte inferior.

## 3. Errores frecuentes (Solución de problemas)

- **Error: Connection refused (Conexión rechazada)**
  - *Causa:* La API no está arrancada.
  - *Solución:* Revisa que el comando `./mvnw spring-boot:run` esté ejecutándose sin errores en tu terminal.

- **Error 404 Not Found**
  - *Causa:* Estás pidiendo un artículo que no existe en la base de datos o has escrito mal la URL.
  - *Solución:* Verifica el ID en la URL (prueba con el 1 o el 3 que sí existen).

- **Error 500 Internal Server Error**
  - *Causa:* Suele ser un fallo en la base de datos (PostgreSQL no está arrancado o la contraseña es incorrecta).
  - *Solución:* Revisa la variable de entorno `DB_PASSWORD` y que el servicio de PostgreSQL esté activo.