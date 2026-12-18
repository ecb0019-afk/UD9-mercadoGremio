# Respuestas · UD9 Mercado del Gremio (RA6)

## Paso 3 · Modos de fetch

1. **Con `FETCH_NUM`, ¿qué índice tiene la primera columna? El temario dice `$row[1]`: ¿es correcto?**
   No es correcto. En PHP los arrays indexados empiezan en `0`, por lo que `PDO::FETCH_NUM` coloca la primera columna devuelta en **`$row[0]`** (`$row[1]` corresponde a la segunda columna).

2. **¿Qué modo usarías para rellenar un `<select>` con `id` y `nombre`?**
   Usaría **`PDO::FETCH_KEY_PAIR`** sobre una consulta con dos columnas (`SELECT id, nombre FROM objetos ORDER BY nombre`). Devuelve directamente un array asociativo `[id => nombre]`, lo que permite generar las etiquetas `<option>` con un simple `foreach ($objetos as $id => $nombre)`.

---

## Paso 5 · Inyección SQL y login seguro

**¿Por qué entran en el login inseguro los dos ataques probados?**

El login inseguro construye la consulta concatenando directamente la entrada del formulario en el SQL:
```sql
SELECT id, usuario FROM legado_usuarios WHERE usuario = '$usuario' AND password = '$clave'
```

- **Ataque 1 (Usuario `admin' -- ` y cualquier contraseña):** La comilla simple cierra el literal `'admin'` y `-- ` (con espacio al final) inicia un comentario en MySQL. El motor ignora toda la condición `AND password = '...'` y ejecuta `SELECT id, usuario FROM legado_usuarios WHERE usuario = 'admin'`, iniciando sesión como administrador sin conocer su clave.
- **Ataque 2 (Contraseña `' OR '1'='1`):** La comilla simple cierra la cadena de `password` y `OR '1'='1` añade una condición que siempre es verdadera (`TRUE`). Como el operador `AND` tiene mayor precedencia que `OR`, la cláusula `WHERE` queda `(... AND ...) OR TRUE`, evaluándose como verdadera para toda la tabla y devolviendo la primera fila (`admin`).

El login seguro bloquea ambos ataques porque separa la estructura SQL de los datos mediante una sentencia preparada (`WHERE usuario = :usuario`) y comprueba la contraseña en PHP con `password_verify()` frente al hash almacenado.

---

## Paso 6 · La compra como transacción

**¿Qué ocurre cuando se marca "Simular fallo tras cobrar" + "Hacerlo SIN transacción"?**

Sin transacción, PDO opera en modo *autocommit* y confirma cada sentencia en el momento en que se ejecuta. Al lanzarse la excepción tras la primera escritura (`UPDATE aventureros SET oro = oro - ...`), el descuento de oro ya es definitivo en la base de datos, mientras que las tres operaciones posteriores (restar stock, añadir al zurrón y registrar la compra) no llegan a ejecutarse. El resultado es un **estado inconsistente** en el que el aventurero pierde su oro sin recibir el objeto. Cuando se usa una transacción (`beginTransaction()` / `rollBack()`), el error revierte también el cobro del oro garantizando la atomicidad (*todo o nada*).

---

## Capturas de funcionamiento

- **Paso 1 · Conexión con PDO:**
  ![Paso 1](capturas/paso1.png)

- **Paso 2 · Catálogo con filtros:**
  ![Paso 2](capturas/paso2.png)

- **Paso 4 · Alta, modificación y baja de objetos:**
  ![Paso 4](capturas/paso4.png)

- **Paso 5 · Inyección SQL y login seguro:**
  ![Paso 5](capturas/paso5.png)

- **Paso 6 · Compra con transacción:**
  ![Paso 6](capturas/paso6.png)

- **Paso 7 · Importar catálogo desde CSV:**
  ![Paso 7](capturas/paso7.png)

---

## Reflexión final

- **Qué me ha costado más y cómo lo he resuelto:** La parte que más atención me exigió fue el control de errores y transacciones en la importación CSV (Paso 7), asegurando que cualquier error de validación en una línea intermedia provocase el `rollBack()` completo sin dejar inserciones parciales y cerrando siempre el descriptor de fichero en `finally`, además de distinguir correctamente el valor devuelto por `rowCount()` en `ON DUPLICATE KEY UPDATE` (`1` para fila nueva y `2` para fila actualizada). Lo validé ejecutando primero `catalogo_con_error.csv` para comprobar que no se alteraba la base de datos y después `catalogo_nuevo.csv` verificando el recuento de 3 nuevos y 2 actualizados en el catálogo.
- **Uso de IA:** Se ha utilizado un asistente de IA como apoyo para revisar la estructura de las consultas preparadas, el manejo de transacciones en PDO y la redacción de la documentación técnica, verificando manualmente cada prueba funcional en el entorno Docker local.
