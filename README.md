# Post Contenido 1 - Unidad 7

Aplicación CRUD de productos construida con Spring Boot 3.2, MVC y Thymeleaf. El proyecto usa una lista en memoria como persistencia temporal y aplica el patrón Post/Redirect/Get para evitar reenvíos de formularios.

## Estructura

- `src/main/java/com/universidad/productosweb/ProductosWebApplication.java`: punto de entrada de la aplicación.
- `src/main/java/com/universidad/productosweb/model/Producto.java`: modelo de dominio.
- `src/main/java/com/universidad/productosweb/service/ProductoService.java`: repositorio en memoria con operaciones CRUD.
- `src/main/java/com/universidad/productosweb/controller/ProductoController.java`: rutas web de productos.
- `src/main/resources/templates/productos/lista.html`: vista de listado.
- `src/main/resources/templates/productos/formulario.html`: vista de alta y edición.
- `src/main/resources/application.properties`: configuración básica.

## Requisitos

- Java 17 o superior
- Maven 3.8+ o wrapper de Maven

## Ejecución

```bash
mvn spring-boot:run
```

O con wrapper:

```bash
./mvnw spring-boot:run
```

Luego abre:

```text
http://localhost:8080/productos
```

## Funcionalidad

- Lista 3 productos precargados al iniciar.
- Permite crear productos nuevos.
- Permite editar productos existentes.
- Permite eliminar productos.
- Redirige al listado después de guardar o eliminar.

## Capturas

### Listado de productos

![Listado de productos](Img/LISTA.png)

### Formulario vacío

![Formulario vacío](Img/FORMULARIO_VACIO.png)

### Edición de producto

![Editar producto](Img/EDITAR.png)

### Producto editado

![Producto editado](Img/PRODUCTO_EDITADO.png)

