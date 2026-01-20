## Arquitectura y Diseño del Sistema

### Introducción

La arquitectura del sistema **El Monje** ha sido diseñada con el objetivo de garantizar estabilidad, escalabilidad y facilidad de mantenimiento. La solución se encuentra alojada en una infraestructura web centralizada, integrando la interfaz de usuario, la lógica del negocio, la persistencia de datos y servicios externos en un solo entorno controlado.

El diseño del sistema prioriza la separación de responsabilidades, la integración segura de servicios y una experiencia de usuario consistente en diferentes dispositivos.

---

## Arquitectura General

El sistema **El Monje** implementa una **arquitectura en capas**, donde cada capa cumple una función específica dentro del flujo de operación del sistema:

- **Capa de Presentación**: Interfaz web accesible desde navegadores.
- **Capa de Lógica de Negocio**: Procesamiento de reglas, pedidos y validaciones.
- **Capa de Persistencia**: Almacenamiento y gestión de datos.
- **Servicios Externos**: Integración con pasarela de pagos local.

Esta arquitectura permite una mejor organización del sistema y facilita su mantenimiento y evolución.

---

## Componentes de la Arquitectura

### Capa de Presentación (Frontend)

- Aplicación web responsiva.
- Acceso desde computadoras, tablets y dispositivos móviles.
- Funcionalidades principales:
  - Visualización del catálogo de productos
  - Gestión del carrito de compras
  - Registro e inicio de sesión de usuarios
  - Consulta de pedidos

---

### Capa de Aplicación (Backend)

- Gestiona la lógica del negocio del sistema.
- Controla los procesos de:
  - Gestión de usuarios y roles
  - Gestión de productos e inventarios
  - Procesamiento de pedidos
  - Integración con la pasarela de pagos
- Expone servicios mediante API para la comunicación con el frontend.

---

### Capa de Datos

- Base de datos centralizada.
- Almacena información del sistema:
  - Usuarios
  - Productos
  - Pedidos
  - Transacciones
- Garantiza la integridad y consistencia de los datos.

---

### Servicios Externos

#### Pasarela de Pagos Local

- Servicio externo integrado al sistema.
- Permite el procesamiento de pagos electrónicos.
- Valida y confirma transacciones.
- Comunicación segura mediante HTTPS.

---

## Diseño del Sistema

### Diseño Modular

El sistema se organiza en módulos independientes, entre ellos:

- Gestión de usuarios
- Catálogo de productos
- Carrito de compras
- Gestión de pedidos
- Pagos en línea
- Administración del sistema

Este diseño facilita la escalabilidad y el mantenimiento del sistema.

---

### Diseño Responsivo

La interfaz del sistema fue desarrollada bajo principios de **diseño responsivo**, garantizando una experiencia de usuario adecuada en distintos dispositivos y resoluciones de pantalla.

---

### Diseño de Seguridad

El sistema implementa mecanismos de seguridad como:

- Autenticación y autorización basada en roles
- Comunicación cifrada mediante HTTPS
- Validación de datos en frontend y backend

---

## Infraestructura del Sistema

El sistema se encuentra alojado en una infraestructura web centralizada que incluye:

- Servidor web para la aplicación
- Base de datos en la nube
- Servicios de seguridad y certificados SSL
- Integración con servicios externos

---

## Justificación de la Arquitectura

La arquitectura propuesta es adecuada para el alcance actual del proyecto **El Monje**, ya que:

- Se adapta a las necesidades del negocio
- Reduce la complejidad del despliegue
- Facilita la integración con servicios externos
- Permite futuras ampliaciones del sistema

---

## Tecnologías Utilizadas

- **Frontend**: HTML, CSS y JavaScript
- **Backend**:  PHP, MySQL, Servicio API (defecto)
- **Base de Datos**: Base de datos en la nube
- **Hosting**: Servidor web centralizado
- **Pasarela de Pagos**: Pasarela de pagos local 

---

## Ventajas de la Arquitectura

- Arquitectura clara y organizada
- Facilidad de mantenimiento
- Escalabilidad progresiva
- Integración segura de pagos
- Experiencia de usuario consistente
