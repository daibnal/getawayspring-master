# API Gateway - EcoMarket SPA

## Descripción del proyecto
El API Gateway es el punto de entrada principal de la arquitectura de microservicios de EcoMarket SPA. Su función es centralizar las solicitudes realizadas por los clientes y redirigirlas al microservicio correspondiente, simplificando el acceso al sistema y evitando que los usuarios deban conocer la dirección de cada servicio.

## Integrantes
- Dairys Bernal
- Rocio Bustos
- Amaru Burdiles

## Microservicios implementados
- API Gateway
- Usuarios
- Inventario
- Catálogo
- Cupones
- Pedidos
- Ventas
- Envíos
- Reportes y Soporte

## Rutas principales
| Microservicio | Ruta |
|--------------|------|
| Inventario | `/api/ecomarket/v1/inventarios/**` |
| Catálogo | `/api/ecomarket/v1/catalogos/**` |
| Cupones | `/api/ecomarket/v1/cupones/**` |
| Pedidos | `/api/ecomarket/v1/pedido/**` |
| Ventas | `/api/ventas/**` |
| Usuarios | `/api/v1/usuarios/**` |
| Envíos | `/api/v1/envios/**` |
| Reportes | `/api/v1/reportes/**` |

## Documentación Swagger
El API Gateway no posee documentación Swagger propia, ya que su función es únicamente enrutar las solicitudes hacia los diferentes microservicios.

La documentación Swagger se encuentra disponible en cada microservicio:
- Inventario: `http://localhost:8081/doc/swagger-ui.html`
- Catálogo: `http://localhost:8090/doc/swagger-ui.html`
- Cupones: `http://localhost:8083/doc/swagger-ui.html`
- Ventas: `http://localhost:8084/doc/swagger-ui.html`
- Pedidos: `http://localhost:8085/doc/swagger-ui.html`
- Usuarios: `http://localhost:8086/doc/swagger-ui.html`
- Envíos: `http://localhost:8087/doc/swagger-ui.html`
- Reportes: `http://localhost:8088/doc/swagger-ui.html`

## Ejecución local
1. Clonar el repositorio.
2. Verificar que los microservicios estén configurados con sus respectivos puertos.
3. Ejecutar el proyecto API Gateway.
4. Verificar que el Gateway se encuentre disponible en el puerto **8080**.
5. Acceder a los distintos microservicios utilizando las rutas configuradas en el Gateway.

## Ejecución remota
Una vez iniciado el API Gateway y los microservicios asociados, todas las solicitudes pueden realizarse a través del puerto **8080**, el cual redirige automáticamente las peticiones al servicio correspondiente.
