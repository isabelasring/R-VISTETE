# R-VISTETE

R-VISTETE es una plataforma web para la gestión de publicaciones de moda, ventas, alquileres y recomendaciones personalizadas basadas en preferencias y análisis de sentimiento.

## Estructura de carpetas

```
fashion_app/
    alquileres/
    compras/
    posts/
    recommendations/
    sentiment_analysis/
    transactions/
    users/
    static/
    templates/
    media/
    sql/
    db.sqlite3
    manage.py
    requirements.txt
    .env
```

## Configuración de la base de datos

1. **Crea la base de datos en PostgreSQL**  
   Abre tu cliente de PostgreSQL (pgAdmin, DBeaver, o terminal) y ejecuta:
   ```sql
   CREATE DATABASE rvistete;
   ```

2. **Carga el esquema**  
   Importa el archivo `database.sql` en tu nueva base de datos para crear todas las tablas y relaciones:
   - Desde pgAdmin: Haz clic derecho en la base de datos > "Query Tool" > copia y pega el contenido de `database.sql` > ejecuta.
   - Desde terminal:
     ```sh
     psql -U tu_usuario -d rvistete -f database.sql
     ```

3. **Agrega datos de prueba**  
   Puedes insertar datos manualmente o crear un script adicional para poblar la base de datos.

## Instalación y ejecución del proyecto

1. **Activa el entorno virtual**
   ```sh
   python -m venv venv
   venv\Scripts\activate
   ```

2. **Instala las dependencias**
   ```sh
   pip install -r requirements.txt
   ```

3. **Configura las variables de entorno**  
   Edita el archivo `.env` con los datos de conexión a tu base de datos PostgreSQL.

4. **Realiza las migraciones (si usas Django)**
   ```sh
   python manage.py migrate
   ```

5. **Ejecuta el servidor**
   ```sh
   python manage.py runserver
   ```

6. **Accede a la aplicación**  
   Abre tu navegador en [http://localhost:8000](http://localhost:8000)

## Uso

- Regístrate y crea tu perfil.
- Publica prendas para venta o alquiler.
- Recibe recomendaciones personalizadas.
- Interactúa con otras publicaciones (likes, dislikes, comentarios, favoritos).

## Créditos

Desarrollado por el equipo de R-VISTETE.

## Licencia

Este proyecto utiliza una licencia abierta. Consulta el archivo LICENSE para más detalles.