# CostoStock

**Marketplace móvil de excedentes comerciales**

Examen Transversal (ET) · Desarrollo Móvil (DSY1105) · Duoc UC · 2026

[**Descargar APK firmado (Android)**](./app-release.apk?raw=true)

---

## 1. Presentación del caso

CostoStock es una aplicación móvil desarrollada para el caso de COSTO STOCK SpA. Su propósito es facilitar la comercialización de productos excedentes que todavía pueden aprovecharse, conectando a los comercios con personas interesadas en adquirirlos a precios reducidos.

La solución busca reducir el desperdicio de productos, facilitar su retiro y ofrecer a los comercios una alternativa para recuperar parte del valor de sus excedentes.

## 2. Solución propuesta

La aplicación permite que los proveedores publiquen ofertas con disponibilidad limitada, que los compradores las encuentren y adquieran, y que los administradores supervisen las cuentas y las publicaciones de la plataforma.

El proceso de compra incluye la reserva de stock, el pago simulado y la generación de un voucher para retirar el producto. La aplicación incorpora además una estimación de CO₂ equivalente evitado, geolocalización y una consulta de las condiciones meteorológicas del punto de retiro.

### Funcionalidades por perfil

| Comprador | Proveedor | Administrador |
| --- | --- | --- |
| Explorar y buscar ofertas | Publicar, editar y eliminar ofertas | Validar solicitudes de proveedores |
| Consultar ubicación y clima del retiro | Gestionar disponibilidad y stock | Aprobar o rechazar ofertas |
| Reservar y realizar compras | Consultar ventas e indicadores | Gestionar cuentas de compradores y proveedores |
| Consultar historial y voucher de retiro | Validar y canjear vouchers | Supervisar la plataforma |

## 3. Equipo de desarrollo

| Integrante | Responsabilidades principales |
| --- | --- |
| **Patricio Espinoza** | Interfaz y navegación, integración de compras, Retrofit, pruebas, Docker, despliegue en AWS, firma del APK y documentación. |
| **Renato Figueroa** | Gestión de ofertas, reservas de stock, pagos simulados, medios de pago, gestión de cuentas y administración. |
| **José Ramos** | Registro e inicio de sesión, gestión de usuarios, aprobación de proveedores y consumo de la API de clima. |

## 4. Galería de la aplicación

Capturas de pantalla de la versión final pendientes de incorporar.

<!--
Insertar aquí las capturas reales de:
- Inicio de sesión.
- Catálogo y detalle de oferta con mapa o clima.
- Compra, pago simulado y voucher QR.
- Panel de ofertas, ventas y canje de proveedor.
- Panel de administración.
Usar imágenes sin información personal ni credenciales.
-->

## 5. Flujos de navegación

La navegación cambia según el rol del usuario autenticado. El siguiente diagrama resume los recorridos principales de la aplicación.

```mermaid
flowchart TD
    A["Inicio de sesión / Registro"] --> B{"Rol del usuario"}
    B -->|Comprador| C["Inicio y catálogo"]
    C --> D["Detalle de oferta"]
    D --> E["Compra y pago simulado"]
    E --> F["Historial y voucher QR"]
    C --> G["Perfil y cuenta"]

    B -->|Proveedor| H["Panel de proveedor"]
    H --> I["Publicar y administrar ofertas"]
    H --> J["Ventas e indicadores"]
    H --> K["Canjear voucher"]
    H --> L["Perfil y cuenta"]

    B -->|Administrador| M["Panel de administración"]
    M --> N["Validar proveedores"]
    M --> O["Gestionar usuarios"]
    M --> P["Aprobar o rechazar ofertas"]
```

### Flujo de compra y retiro

```mermaid
flowchart TD
    A["Seleccionar una oferta"] --> B["Confirmar unidades y medio de pago"]
    B --> C{"¿Stock disponible?"}
    C -->|No| D["Informar falta de disponibilidad"]
    C -->|Sí| E["Reservar unidades"]
    E --> F["Procesar pago simulado"]
    F --> G{"Resultado del pago"}
    G -->|Pendiente| H["Esperar autorización"]
    H --> G
    G -->|Rechazado o cancelado| I["Liberar reserva"]
    G -->|Aprobado| J["Confirmar reserva y compra"]
    J --> K["Emitir voucher QR"]
    K --> L["Retirar producto en el comercio"]
    L --> M["Proveedor valida y canjea voucher"]
    M --> N["Retiro registrado"]
```

## 6. Arquitectura de la solución

La aplicación Android utiliza Kotlin, Jetpack Compose y el patrón MVVM. Los ViewModels gestionan el estado de las pantallas y los repositorios coordinan el acceso a la API REST mediante Retrofit y el almacenamiento local mediante Room. DataStore conserva la información de sesión.

El backend está compuesto por cuatro microservicios Spring Boot independientes. La configuración de evaluación utiliza Nginx en AWS EC2 para enrutar las solicitudes hacia los servicios correspondientes.

```mermaid
flowchart TD
    subgraph Android["Aplicación Android"]
        UI["Interfaz · Jetpack Compose"] <--> VM["ViewModel"]
        VM <--> R["Repositorios"]
        R <--> ROOM[("Room")]
        R <--> DS[("DataStore")]
        R <--> RET["Retrofit"]
    end

    RET <-->|API REST| NG["Nginx · AWS EC2"]
    RET <-->|Consulta meteorológica| MET["Open-Meteo API"]

    subgraph Backend["Backend · Spring Boot"]
        NG <--> U["ms-usuarios"]
        NG <--> O["ms-ofertas"]
        NG <--> C["ms-compras"]
        NG <--> P["ms-pagos"]
        C <--> O
        C <--> P
        U <--> DU[("BD usuarios")]
        O <--> DO[("BD ofertas")]
        C <--> DC[("BD compras")]
        P <--> DP[("BD pagos")]
    end
```

| Microservicio | Responsabilidad |
| --- | --- |
| Usuarios | Registro, autenticación, perfiles y administración de cuentas. |
| Ofertas | Catálogo, publicaciones, aprobación y control de stock. |
| Compras | Órdenes, reservas, historial, vouchers e indicadores de ventas. |
| Pagos | Medios de pago y procesamiento de pagos en una pasarela simulada. |

## 7. Tecnologías utilizadas

| Capa | Tecnologías |
| --- | --- |
| Aplicación móvil | Kotlin, Jetpack Compose, Material 3 y Navigation Compose |
| Arquitectura y datos | MVVM, ViewModel, repositorios, Room, Flow y DataStore |
| Comunicación | Retrofit, API REST y JSON |
| Backend | Java 17, Spring Boot, JPA y H2, con configuración opcional para MySQL |
| Servicios complementarios | Open-Meteo, OpenStreetMap y códigos QR |
| Infraestructura | Docker Compose, Nginx y AWS EC2 |
| Pruebas | JUnit, MockK, Mockito, MockMvc y JaCoCo |

## 8. Validación del desarrollo

La aplicación incorpora validaciones de formularios, gestión de estados de carga y error, autenticación, control de stock, prevención de compras duplicadas y manejo de estados de pago.

En la entrega de desarrollo se documentaron las siguientes pruebas de la aplicación:

- 209 pruebas unitarias.
- 14 pruebas instrumentadas de componentes Compose.
- 94,3 % de cobertura de líneas en repositorios, ViewModels y utilidades, según el alcance del informe JaCoCo. Este porcentaje no corresponde a la totalidad del código fuente.

Los pagos y las estimaciones ambientales son simulados para fines académicos.

## 9. Descarga e instalación

El APK release firmado está incluido en este repositorio.

1. [Descargar el APK firmado](./app-release.apk?raw=true).
2. Abrir el archivo en un dispositivo Android compatible (Android 7.0 / API 24 o superior).
3. Autorizar la instalación desde el origen de descarga, si el sistema lo solicita.
4. Instalar y abrir CostoStock.

Para utilizar las funciones conectadas, el backend de evaluación debe estar disponible. El acceso de demostración puede coordinarse con el equipo de desarrollo. No se deben ingresar datos de tarjetas reales.

---

**CostoStock · Examen Transversal de Desarrollo Móvil · Duoc UC**
