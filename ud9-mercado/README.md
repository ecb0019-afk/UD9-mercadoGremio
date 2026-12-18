1.Instalación: Consiste en copiar la carpeta del proyecto dentro del directorio www/ de Docker y arrancar los contenedores con docker compose. Después se importa el script mercado_gremio.sql para crear y rellenar la base de datos, pudiendo repetir este paso siempre que se necesite reiniciar los datos de prueba

2.Qué hay que programar: Detalla los archivos y métodos específicos que deben completarse buscando los comentarios TODO: conexión, filtros y operaciones CRUD, inicio de sesión, e importación CSV junto a compras transaccionales. Los pasos restantes ya funcionan automáticamente tras completar el primero

3.Reglas del módulo: Establece las normas obligatorias de seguridad: usar siempre sentencias preparadas con PDO sin concatenar variables, encriptar y verificar contraseñas con password_hash()/password_verify(), escapar toda salida HTML con e() y utilizar db como nombre de host para conectar con MySQL

4.Usuarios de prueba: Proporciona las credenciales válidas para comprobar el funcionamiento del login seguro en la tabla aventureros. Se pueden utilizar los usuarios brunilda, elira, tomas, sor_ines, lio o admin, compartiendo todos la contraseña gremio123

5.Contraste con Node.js + TypeScript: Incluye una carpeta adicional (node/) que ejecuta la misma consulta del catálogo pero desarrollada en Node.js y TypeScript mediante mysql2. Está pensada para ejecutarse localmente fuera de Docker conectándose a la base de datos a través del puerto 3307

Estructura: Describe la organización interna del proyecto, separando la configuración, la conexión y utilidades, la lógica de acceso a datos, las plantillas visuales, las páginas numeradas de cada ejercicio, los ficheros CSV de prueba datos y el script SQL

Uso de la IA: Aparte de usar ayuda de la ia en el NotebookLM tengo que decir que tambien me he apoyado en la ia para resolver algunos problemas en los que me he quedado estancado como al contar insertados y actualizados en la importación CSV al usar INSERT ... ON DUPLICATE KEY UPDATE en el MySQL, tambien al gestionar el flujo de excepciones y bloqueos en la transacción de compra en el paso 6 y por ultimo en la sintaxis de MySQL 8.4 en ON DUPLICATE KEY UPDATE y manejo de NULL / false en el CRUD
