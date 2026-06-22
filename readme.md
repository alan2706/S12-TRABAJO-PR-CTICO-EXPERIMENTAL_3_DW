API de Usuarios — Node.js + Express + PostgreSQL

API REST básica para gestionar usuarios, construida con Node.js, Express y PostgreSQL. Permite registrar y listar usuarios mediante endpoints HTTP.

Tecnologías utilizadas
-Node.js 
-Express 
-PostgreSQL 
-pg 
-cors — middleware para permitir peticiones desde otros orígenes (por ejemplo, un frontend en otro puerto)


Requisitos previos
-Node.js instalado (v16 o superior recomendado)
-PostgreSQL instalado, junto con pgAdmin 4
-Postman (Para probar los endpoints)


Instalación
Clona o descarga este proyecto y entra a la carpeta:
cd api-usuarios

Instala las dependencias:
npm install
Esto instalará express, cors y pg según lo definido en package.json.

Configuración de la base de datos
Abrimos pgAdmin 4 y conéctamos al servidor local de PostgreSQL.
Creamos una nueva base de datos llamada usuarios_db:

Clic derecho en Databases, despues en create y por ultimo en Database
Nombre: usuarios_db
Abrimos el Query Tool sobre usuarios_db y ejecutamos lo siguiente:
sql   CREATE TABLE usuarios (
       id SERIAL PRIMARY KEY,
       nombre VARCHAR(50),
       correo VARCHAR(100),
       contraseña VARCHAR(100)
   );


Nos vamos luego a la carpeta y en el archivo db.js del proyecto, reemplazamos la contraseña con la que configuraste al instalar PostgreSQL:

javascript   const pool = new Pool({
     user: 'postgres',
     host: 'localhost',
     database: 'usuarios_db',
     password: 'TU_CONTRASEÑA_AQUI',
     port: 5432,
   });

Ejecución del servidor
Desde la carpeta del proyecto, ejecuta:
node server.js

Si todo salio correcto, se verá en la terminal:
Servidor corriendo en http://localhost:3000

Puedes verificarlo abriendo http://localhost:3000 en el navegador, donde debería aparecer el mensaje "Servidor funcionando correctamente".

Endpoints disponibles
GET /
Verifica que el servidor está corriendo.

POST /usuarios
Registra un nuevo usuario.

Body (JSON):
json{
  "nombre": "Alan",
  "correo": "alan@correo.com",
  "contraseña": "12345"
}

Respuesta exitosa (201 Created):
json{
  "id": 1,
  "nombre": "Alan",
  "correo": "alan@correo.com",
  "contraseña": "12345"
}

GET /usuarios
Devuelve la lista de todos los usuarios registrados.

Respuesta exitosa (200 OK):
json[
  {
    "id": 1,
    "nombre": "Alan",
    "correo": "alan@correo.com",
    "contraseña": "12345"
  }
]

Probar con Postman
Crea una nueva petición.
Selecciona el método (POST o GET) y escribe la URL correspondiente ( http://localhost:3000/usuarios).
Para POST, ve a la pestaña Body → raw → JSON y pega el cuerpo de la petición.
Haz clic en Send y revisa la respuesta.