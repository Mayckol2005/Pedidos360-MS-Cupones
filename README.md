# Pedidos360-MS-Cupones — Cupones y descuentos

> **FullSport360 / Pedidos360** · Microservicio backend · Puerto predeterminado: **8089**

## Descripción

Administra cupones promocionales y valida fechas, vigencia, disponibilidad de usos y porcentajes de descuento. Calcula descuentos para órdenes sin consumir el cupón en la operación de consulta.

Este repositorio forma parte de una arquitectura de microservicios de comercio electrónico. Documentación elaborada a partir del código incluido en la entrega del proyecto; no implica por sí sola que una instancia AWS esté actualmente desplegada.

## Tecnologías

- **Java 21** y **Spring Boot 4.1.3**.
- Spring Web y Spring Data JPA.
- MySQL.
- Microsoft Entra ID / JWT.
- Validación Jakarta Bean Validation.

- **Maven** para construcción y **Dockerfile** para contenerización.

## Funcionalidades principales

Administra cupones promocionales y valida fechas, vigencia, disponibilidad de usos y porcentajes de descuento. Calcula descuentos para órdenes sin consumir el cupón en la operación de consulta.

## API

Ruta base y contratos identificados en los controladores del repositorio:

| Método | Endpoint | Responsabilidad |
|---|---|---|
| `POST` | `/api/cupones` | Crear cupón |
| `GET` | `/api/cupones` | Listar cupones |
| `GET` | `/api/cupones/{id}` | Consultar cupón |
| `GET` | `/api/cupones/validar/{codigo}` | Validar cupón |
| `POST` | `/api/cupones/calcular` | Calcular descuento sin registrar uso |
| `POST` | `/api/cupones/aplicar` | Aplicar cupón y contabilizar un uso (operación administrativa) |
| `PATCH` | `/api/cupones/{id}/desactivar` | Desactivar cupón |

> Para verificar formatos exactos de solicitud, respuesta y códigos HTTP, consultar los DTO y controladores correspondientes en `src/main/java/`. Las rutas pueden requerir autorización.

## Datos y persistencia

Entidad `Cupon`, persistida mediante `CuponRepository` en MySQL.

## Comunicación con otros servicios

MS-Orders consulta este microservicio por HTTP para calcular los descuentos de la orden.

## Seguridad

Las rutas de creación, aplicación y desactivación están sujetas a controles de rol `ADMIN` en `SecurityConfig.java`; las restantes requieren autenticación según su configuración.

## Arquitectura del código

```text
src/main/
├── java/          # Controladores, servicios, configuración e integraciones
└── resources/
    └── application.properties
pom.xml           # Dependencias y construcción Maven
Dockerfile        # Imagen de contenedor
```

Los paquetes específicos disponibles varían según el servicio; el repositorio contiene las implementaciones de negocio y comunicación mencionadas anteriormente.

## Configuración para despliegue en AWS

El proyecto incluye un `Dockerfile` y configuraciones en `application.properties` que pueden adaptarse a la infraestructura oficial. Para el despliegue es necesario proporcionar las direcciones de otros servicios, credenciales y conexiones externas según el entorno.

**Propiedades relevantes observadas en el proyecto:** `spring.datasource.url`, `spring.datasource.username`, `spring.datasource.password`.

- Gestionar contraseñas, tokens y secretos fuera del repositorio (por ejemplo, variables de entorno o un gestor de secretos).
- Utilizar direcciones accesibles desde la red de los microservicios para MySQL, RabbitMQ, Kafka u otros servicios que correspondan.
- Configurar correctamente IAM, permisos y conectividad para recursos de AWS cuando apliquen.
- Confirmar el despliegue en EC2 u otros servicios con evidencia operativa; el `Dockerfile` no demuestra por sí mismo que un servicio esté publicado.

**Nota:** no se incluyen valores de contraseñas, claves ni URLs privadas en este documento.

## Consideraciones y límites actuales

La ruta `/aplicar` está documentada en el código como operación administrativa y aún no queda vinculada a una orden ni al pago confirmado. No se debe presentar como consumo automático al comprar.

## Mantenimiento

Mantener este README actualizado cuando cambien los endpoints, reglas de negocio, dependencias o arquitectura desplegada. Las pruebas de integración y la configuración operativa de AWS deben verificarse en cada entorno.
