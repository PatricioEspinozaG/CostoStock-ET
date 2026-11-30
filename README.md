# CostoStock

**Marketplace móvil de excedentes comerciales**

Examen Transversal (ET) · Desarrollo Móvil (DSY1105) · Duoc UC · 2026

[**APK de demostración local**](./CostoStock-DemoLocal-release.apk) · [**APK conectado a AWS**](./CostoStock-AWS-release.apk)

Abre el APK que deseas utilizar y presiona **Download raw file** (botón de descarga de GitHub) para guardar el archivo.

---

## 1. Presentación del caso

CostoStock es una aplicación móvil desarrollada para el caso de COSTO STOCK SpA. Su propósito es facilitar la comercialización de productos excedentes que todavía pueden aprovecharse, conectando a los comercios con personas interesadas en adquirirlos a precios reducidos.

La solución busca reducir el desperdicio de productos, facilitar su retiro y ofrecer a los comercios una alternativa para recuperar parte del valor de sus excedentes.

## 2. Solución propuesta

La aplicación permite que los proveedores publiquen ofertas con disponibilidad limitada, que los compradores las encuentren y adquieran, y que los administradores supervisen las cuentas y las publicaciones de la plataforma.

El proceso de compra incluye la validación del stock, el pago simulado y la generación de un voucher para retirar el producto. La aplicación incorpora además una estimación de CO₂ equivalente evitado, geolocalización y una consulta de las condiciones meteorológicas del punto de retiro.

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

Las siguientes capturas corresponden al funcionamiento de CostoStock con datos de demostración.

### Acceso a la aplicación

El inicio de sesión permite utilizar cuentas de prueba de comprador, proveedor y administrador o registrar una nueva cuenta.

<p align="center">
  <img src="docs/capturas/01-login.png" width="240" alt="Pantalla de inicio de sesión de CostoStock con acceso a los tres perfiles">
</p>

### Comprador

| Inicio y catálogo | Explorar ofertas | Detalle de oferta |
| :---: | :---: | :---: |
| <img src="docs/capturas/02-inicio.png" width="220" alt="Inicio del comprador con ofertas destacadas, búsqueda y categorías"> | <img src="docs/capturas/03-explorar.png" width="220" alt="Mapa de ofertas cercanas con filtro de distancia"> | <img src="docs/capturas/04-detalle-oferta.png" width="220" alt="Detalle de producto con precio, vigencia, stock, retiro y clima"> |
| Ofertas destacadas, búsqueda y categorías. | Ubicación de comercios y filtros por distancia. | Precio, disponibilidad, punto de retiro y pronóstico meteorológico. |

| Confirmación de compra | Voucher digital |
| :---: | :---: |
| <img src="docs/capturas/05-compra.png" width="240" alt="Resumen de compra y selección del medio de pago simulado"> | <img src="docs/capturas/06-voucher.png" width="240" alt="Voucher de una compra aprobada con código QR para el retiro"> |
| Resumen de la orden, dirección de retiro y pago simulado. | Voucher generado tras la compra, con estado y código QR para el retiro. |

### Proveedor

| Panel del proveedor | Publicación de oferta | Detalle de ventas |
| :---: | :---: | :---: |
| <img src="docs/capturas/07-proveedor.png" width="220" alt="Panel de proveedor con sus ofertas, stock e indicadores"> | <img src="docs/capturas/08-publicar-oferta.png" width="220" alt="Formulario para crear una oferta con categoría, precio, stock y vigencia"> | <img src="docs/capturas/09-ventas.png" width="220" alt="Detalle de ventas con indicadores de ingresos, unidades y vouchers por retirar"> |
| Administración de ofertas y stock. | Registro de productos, precios, vigencia y disponibilidad. | Indicadores comerciales y de impacto ambiental. |

### Administrador

El administrador revisa las solicitudes de proveedores y las publicaciones pendientes para aprobarlas o rechazarlas.

<p align="center">
  <img src="docs/capturas/10-administrador.png" width="240" alt="Panel de administración con proveedores y ofertas pendientes de aprobación">
</p>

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

El diagrama representa el flujo de la versión conectada al backend. En el modo local, la compra y el pago se simulan utilizando los datos almacenados en el dispositivo.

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

## 6. Diagrama general de la solución

CostoStock se presenta en dos modalidades. La versión conectada utiliza un backend de cuatro microservicios en AWS; la versión de demostración utiliza datos ficticios almacenados en el dispositivo con Room, lo que permite explorar las funcionalidades principales sin depender del servidor.

```mermaid
flowchart TD
    A["Aplicación Android · CostoStock"] --> B{"Versión instalada"}
    B -->|Demo local| C["Room · Datos de demostración"]
    B -->|AWS| D["Servidor AWS EC2 · Nginx"]

    D --> E["Usuarios"]
    D --> F["Ofertas"]
    D --> G["Compras"]
    D --> H["Pagos"]
```

Los servicios complementarios de mapas y clima requieren conexión a Internet.

## 7. Tecnologías utilizadas

| Capa | Tecnologías |
| --- | --- |
| Aplicación móvil | Kotlin, Jetpack Compose, Material 3 y Navigation Compose |
| Arquitectura y datos | MVVM, ViewModel, repositorios, Room, Flow y DataStore |
| Comunicación | Retrofit, API REST y JSON |
| Backend | Java 17, Spring Boot, JPA y H2, con configuración opcional para MySQL |
| Servicios complementarios | Open-Meteo, OpenStreetMap y códigos QR |
| Infraestructura | Docker Compose, Nginx y AWS EC2 |

## 8. Validación del desarrollo

La aplicación incorpora validaciones de formularios, gestión de estados de carga y error, autenticación, control de stock, prevención de compras duplicadas y manejo de estados de pago.

Los pagos y las estimaciones ambientales son simulados para fines académicos.

## 9. Descarga e instalación

El repositorio incluye dos versiones firmadas de la aplicación:

| Versión | APK | Requisitos |
| --- | --- | --- |
| **Demo local** | [CostoStock-DemoLocal-release.apk](./CostoStock-DemoLocal-release.apk) | No requiere el backend de AWS. Usa cuentas, ofertas y pagos simulados almacenados en el dispositivo. |
| **Conectada a AWS** | [CostoStock-AWS-release.apk](./CostoStock-AWS-release.apk) | Requiere conexión a Internet y que el backend de evaluación en AWS EC2 esté disponible. |

### Pasos de instalación

1. Abrir la página del APK correspondiente y presionar **Download raw file** (icono de descarga de GitHub).
2. Abrir el archivo en un dispositivo Android compatible (Android 7.0 / API 24 o superior).
3. Autorizar la instalación desde el origen de descarga, si el sistema lo solicita.
4. Instalar y abrir CostoStock.

Para probar la versión local, se pueden utilizar las cuentas de demostración incluidas en la pantalla de inicio de sesión. Los datos se mantienen en el dispositivo y no se sincronizan entre teléfonos.

Ambas versiones utilizan el mismo identificador de aplicación, por lo que no se pueden instalar simultáneamente en un mismo dispositivo. Al cambiar de versión, es recomendable utilizar una instalación limpia en un equipo de pruebas para evitar mezclar los datos locales. Desinstalar una aplicación elimina sus datos locales.

Los pagos son simulados para fines académicos. No se deben ingresar datos de tarjetas reales.

---

**CostoStock · Examen Transversal de Desarrollo Móvil · Duoc UC**
