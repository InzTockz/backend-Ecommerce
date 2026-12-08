# Backend E-commerce · API REST con arquitectura hexagonal

API REST para una tienda en línea de productos de tecnología: catálogo de productos con imágenes, categorías, usuarios y órdenes de compra.

Lo central del proyecto es su **arquitectura hexagonal** (puertos y adaptadores): la lógica de negocio no depende de Spring ni de la base de datos, y la persistencia se conecta desde afuera mediante interfaces.

## Funcionalidades

- **Productos** (administración): crear, editar, listar y eliminar productos con imagen. Al subir una imagen nueva se borra la anterior. Si no se sube ninguna, se usa una por defecto.
- **Categorías** (administración): CRUD de categorías.
- **Órdenes**: registrar una orden con varios productos, consultarla, listar las órdenes de un usuario y cambiar su estado (`CONFIRMED` o `CANCELLED`). El total de la orden lo calcula el modelo de dominio.
- **Usuarios**: registro y consulta, con tipo `ADMIN` o `USER`.
- Fechas de creación y actualización automáticas en todas las entidades.

## Tecnologías

- **Java 17** y **Spring Boot 3.3** (Spring Web, Spring Data JPA)
- **PostgreSQL**
- **MapStruct** para convertir entre el modelo de dominio y las entidades JPA
- **Lombok**
- **Maven** (incluye Maven Wrapper)

## Arquitectura

```mermaid
flowchart LR
    subgraph Infraestructura
        R[rest/<br/>Controllers]
        A[adapter/<br/>CrudRepositoryImpl]
        E[entity/<br/>Entidades JPA]
        M[mapper/<br/>MapStruct]
        C[config/<br/>BeanConfiguration]
    end
    subgraph Aplicación
        S[Services<br/>casos de uso]
    end
    subgraph Dominio
        D[model/<br/>Product, Order, User...]
        P[port/<br/>IProductRepository...]
    end
    R --> S
    S --> D
    S --> P
    A -. implementa .-> P
    A --> M
    M --> E
    E --> DB[(PostgreSQL)]
```

- **Dominio** (`domain/`): modelos de negocio (`Product`, `Order`, `OrderProduct`, `User`, `Category`) y **puertos**, que son las interfaces de los repositorios. No conoce JPA ni Spring.
- **Aplicación** (`application/`): servicios con los casos de uso. Son clases Java comunes, sin anotaciones de Spring, y solo dependen de los puertos.
- **Infraestructura** (`infrastructure/`): todo lo que habla con el exterior:
  - `rest/`: controladores HTTP.
  - `adapter/`: implementaciones de los puertos sobre Spring Data JPA.
  - `entity/`: entidades JPA, separadas de los modelos de dominio.
  - `mapper/`: conversión entre dominio y entidades con MapStruct.
  - `config/`: `BeanConfiguration`, donde se crean e inyectan los servicios.

Así, cambiar PostgreSQL por otra base, o JPA por otra tecnología, solo implica escribir un nuevo adaptador, sin tocar el dominio ni los casos de uso.

## Estructura del proyecto

```
src/main/java/com/proyecto/ecommerce/backend/
├── domain/
│   ├── model/          # Product, Order, OrderProduct, User, Category, OrderState, UserType
│   └── port/           # IProductRepository, IOrderRepository, IUserRepository, ICategoryRepository
├── application/        # ProductService, OrderService, UserService, CategoryService, UploadFile
└── infrastructure/
    ├── rest/           # Controllers
    ├── adapter/        # Implementaciones de los puertos con Spring Data JPA
    ├── entity/         # Entidades JPA
    ├── mapper/         # Mappers de MapStruct
    └── config/         # Configuración de beans
src/main/resources/
├── application.properties
├── application-dev.properties
└── static/images/      # Imágenes de los productos
```

## Requisitos

- Java 17
- PostgreSQL

## Cómo levantarlo

1. Crea la base de datos:

   ```sql
   CREATE DATABASE ecommerce;
   ```

2. Revisa la conexión en `src/main/resources/application-dev.properties` y ajusta el usuario y la contraseña a los de tu PostgreSQL. Las tablas se crean solas al arrancar (`ddl-auto=update`).

3. Ejecuta el proyecto:

   ```bash
   ./mvnw spring-boot:run        # En Windows: .\mvnw.cmd spring-boot:run
   ```

La API queda disponible en `http://localhost:8085`. Las imágenes de los productos se sirven en `http://localhost:8085/images/<archivo>`.

La API acepta peticiones desde un frontend en `http://localhost:4200` (CORS configurado en los controladores de administración).

## Endpoints

### Productos · `/api/v1/admin/products`

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/v1/admin/products` | Lista los productos |
| `GET` | `/api/v1/admin/products/{id}` | Busca un producto |
| `POST` | `/api/v1/admin/products` | Crea o actualiza un producto (`multipart/form-data`) |
| `DELETE` | `/api/v1/admin/products/{id}` | Elimina un producto y su imagen |

Campos del `POST`: `id` (`0` para crear), `name`, `code`, `description`, `price`, `urlImage`, `userId`, `categoryId` e `image` (archivo, opcional).

```bash
curl -X POST http://localhost:8085/api/v1/admin/products \
  -F id=0 -F name="Logitech M510" -F code="LOG-M510" -F description="Mouse inalámbrico" \
  -F price=89.90 -F urlImage="" -F userId=1 -F categoryId=1 \
  -F image=@mouse.jpg
```

### Categorías · `/api/v1/admin/categories`

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/v1/admin/categories` | Lista las categorías |
| `GET` | `/api/v1/admin/categories/{id}` | Busca una categoría |
| `POST` | `/api/v1/admin/categories` | Crea o actualiza una categoría |
| `DELETE` | `/api/v1/admin/categories/{id}` | Elimina una categoría |

### Órdenes · `/api/v1/orders`

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/v1/orders` | Registra una orden |
| `GET` | `/api/v1/orders` | Lista todas las órdenes |
| `GET` | `/api/v1/orders/{id}` | Busca una orden |
| `GET` | `/api/v1/orders/by-user/{userId}` | Órdenes de un usuario |
| `POST` | `/api/v1/orders/update/state/order?id=&state=` | Cambia el estado de una orden |

Ejemplo de orden:

```json
{
  "userId": 1,
  "orderState": "CONFIRMED",
  "orderProducts": [
    { "productId": 3, "quantity": 2, "price": 89.90 },
    { "productId": 5, "quantity": 1, "price": 1299.00 }
  ]
}
```

### Usuarios · `/api/v1/users`

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/v1/users` | Registra un usuario |
| `GET` | `/api/v1/users/{id}` | Busca un usuario |

## Pendientes y mejoras

- **Seguridad**: autenticación con Spring Security y JWT, rutas `/admin` restringidas al rol `ADMIN`, y contraseñas cifradas con BCrypt (hoy se guardan en texto plano).
- **DTOs de respuesta**: hoy la API devuelve el modelo de dominio tal cual, incluida la contraseña del usuario.
- **Corregir el cambio de estado de una orden**: `updateStateById` compara un `String` con un `enum`, así que la comparación nunca es verdadera y la orden siempre queda `CONFIRMED`.
- **Almacenamiento de imágenes**: se guardan dentro de `src/main/resources`, lo que solo funciona en desarrollo. Deberían ir a una carpeta configurable o a un servicio de almacenamiento, sin depender del largo de la URL para obtener el nombre del archivo.
- Manejo centralizado de errores (`@ControllerAdvice`) con códigos HTTP correctos, por ejemplo `404` cuando algo no existe.
- Validación de datos de entrada (`@Valid`).
- Pruebas unitarias de los casos de uso: la arquitectura hexagonal lo facilita, porque los puertos se pueden simular.
- Mover las credenciales de la base de datos a variables de entorno.

## Autor

**Fredy Hurtado** · [GitHub @InzTockz](https://github.com/InzTockz)
