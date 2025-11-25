Frontend - README.md
# Green Bunny Store - Frontend

## Descripción
Este es el proyecto frontend de **Green Bunny Store**, una tienda online que utiliza **React** para la interfaz de usuario. Está diseñado para ser utilizado junto con el backend de **Spring Boot**.

## Tecnologías utilizadas
- **React 19**
- **Vite 7** (para desarrollo)
- **React Router DOM 7**
- **Axios** para las peticiones a la API REST
- **Bootstrap 5** para el diseño y la estructura
- **React Testing Library y Jest** para las pruebas unitarias
- **Bootstrap Icons** para los iconos

## Instalación

1. Clona el repositorio del frontend:

   ```bash
   git clone https://github.com/tu-usuario/green-bunny-frontend.git
   cd green-bunny-frontend


Instala las dependencias:

npm install


Para ejecutar el proyecto en modo desarrollo:

npm run dev


El frontend estará disponible en http://localhost:5173/.

Ejecución de pruebas

Para ejecutar las pruebas unitarias:

npm test


Esto ejecutará los tests configurados con Jest y React Testing Library.

Configuración de entorno

Crea el archivo .env en la raíz del proyecto con la siguiente variable:

VITE_API_URL=http://localhost:8080

Scripts

Desarrollo: npm run dev

Build (producción): npm run build

Vista previa: npm run preview

Linter: npm run lint

Pruebas: npm test

Documentación de la API

La documentación de la API está disponible a través de Swagger en la siguiente URL:

Swagger UI

Testing en React

Configuración en frontend/package.json para Jest.

Setup: frontend/src/setupTests.js (para Jest DOM y polyfill).

Pruebas ubicadas en frontend/src/__tests__/.

Cobertura de pruebas:

Validación de correo/contraseña en registro.

Totales de carrito.

Verificación de boleta.

Cálculo de cupones en el checkout.

Problemas frecuentes

Error de conexión a la API (CORS):

Verifica que el puerto del frontend esté incluido en la configuración de CORS del backend.

Asegúrate de que la API esté corriendo en http://localhost:8080.

Error 401/403 en carrito o boletas:

Inicia sesión y confirma que el token de autorización esté presente en las peticiones.

Si la página no carga correctamente:

Verifica que todas las dependencias estén correctamente instaladas. Corre npm install de nuevo si es necesario.

Producción (orientación rápida)

Backend: Para empaquetar el backend con Maven, usa el comando mvn package y despliega el archivo .jar.

Frontend: Para producción, corre el siguiente comando para crear el build optimizado:

npm run build


Y luego puedes servirlo con un servidor estático.

Configuración de Proxy:
Para evitar problemas de CORS y manejar ambos proyectos bajo un único dominio, configura un proxy o un reverse proxy para los dos servidores frontend y backend.

Subidas de archivos

Los archivos públicos se sirven desde app.uploads.dir en el backend, que están mapeados como /uploads/**.

Problemas frecuentes

Error de conexión a MySQL:

Verifica que el servicio de MySQL esté en funcionamiento y que las credenciales sean correctas.

CORS bloqueado:

Asegúrate de que el puerto del frontend esté configurado en las reglas de CORS del backend.
