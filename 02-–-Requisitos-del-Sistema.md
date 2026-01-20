## Introducción

El presente documento describe los **requisitos funcionales y no funcionales** del proyecto **El Monje**, una plataforma web orientada a la gestión integral de una cafetería con tienda digital, pedidos en línea y administración operativa.

Esta documentación sirve como base para el desarrollo, validación y evaluación académica del proyecto, asegurando trazabilidad entre las necesidades del negocio, la solución técnica implementada y los estándares de calidad establecidos.

---

<h2>Requisitos Funcionales</h2>

<table border="1" cellpadding="6" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>ID</th>
      <th>Módulo</th>
      <th>Descripción</th>
      <th>Prioridad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>RF-01</td>
      <td>Contenido Institucional</td>
      <td>Administración de páginas informativas, historia del café, contacto y blog.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-02</td>
      <td>Categorías</td>
      <td>Clasificación jerárquica y filtrado visual del menú de productos.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-03</td>
      <td>Productos</td>
      <td>Gestión de fichas de productos con precio, imágenes y disponibilidad.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-04</td>
      <td>Variaciones y Adicionales</td>
      <td>Personalización de pedidos con opciones adicionales y sobrecostos.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-05</td>
      <td>Menú Digital</td>
      <td>Visualización interactiva del menú con diseño responsivo.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-06</td>
      <td>Inventario</td>
      <td>Control automático de stock y alertas por bajo inventario.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-07</td>
      <td>Búsqueda y Filtros</td>
      <td>Localización rápida de productos mediante buscador y filtros.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-08</td>
      <td>Galería Multimedia</td>
      <td>Gestión de imágenes optimizadas para productos.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-09</td>
      <td>Carrito de Compras</td>
      <td>Gestión de productos antes del pago con actualización en tiempo real.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-10</td>
      <td>Propinas</td>
      <td>Opción de agregar propina voluntaria en el proceso de pago.</td>
      <td>SHOULD</td>
    </tr>
    <tr>
      <td>RF-11</td>
      <td>Horarios de Servicio</td>
      <td>Gestión de horarios, franjas horarias y tipo de entrega.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-12</td>
      <td>Envíos</td>
      <td>Cálculo automático de costos por zona y retiro en local.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-13</td>
      <td>Cupones y Promociones</td>
      <td>Aplicación de descuentos y promociones configurables.</td>
      <td>SHOULD</td>
    </tr>
    <tr>
      <td>RF-14</td>
      <td>Checkout</td>
      <td>Finalización segura de compra con validación de datos.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-15</td>
      <td>Pagos en Línea</td>
      <td>Procesamiento de pagos electrónicos mediante pasarela local.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-16</td>
      <td>Pagos Offline</td>
      <td>Pago contra entrega con restricciones configurables.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-17</td>
      <td>Notificaciones</td>
      <td>Envío automático de correos sobre pedidos y estados.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-18</td>
      <td>Gestión de Pedidos</td>
      <td>Administración del ciclo de vida del pedido.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-19</td>
      <td>Reservas (Futuro)</td>
      <td>Reserva de mesas con control de horarios y aforo.</td>
      <td>COULD</td>
    </tr>
    <tr>
      <td>RF-20</td>
      <td>Cuentas de Cliente</td>
      <td>Área privada con historial de pedidos y direcciones.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-21</td>
      <td>Reseñas</td>
      <td>Valoraciones verificadas de productos.</td>
      <td>SHOULD</td>
    </tr>
    <tr>
      <td>RF-22</td>
      <td>Roles y Seguridad</td>
      <td>Control de accesos y protección del sistema.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RF-23</td>
      <td>Analítica y Reportes</td>
      <td>Visualización y exportación de datos de ventas.</td>
      <td>SHOULD</td>
    </tr>
  </tbody>
</table>

---

<h2>Requisitos No Funcionales (ISO 9126)</h2>

<table border="1" cellpadding="6" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>ID</th>
      <th>Atributo de Calidad</th>
      <th>Descripción</th>
      <th>Prioridad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>RNF-01</td>
      <td>Seguridad</td>
      <td>Uso obligatorio de HTTPS y cifrado TLS.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RNF-02</td>
      <td>Seguridad</td>
      <td>Implementación de roles y permisos diferenciados.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RNF-03</td>
      <td>Integridad</td>
      <td>Validación de formato y tamaño de imágenes.</td>
      <td>SHOULD</td>
    </tr>
    <tr>
      <td>RNF-04</td>
      <td>Rendimiento</td>
      <td>Tiempo de respuesta menor a 2 segundos.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RNF-05</td>
      <td>Rendimiento</td>
      <td>Uso de paginación y carga diferida.</td>
      <td>SHOULD</td>
    </tr>
    <tr>
      <td>RNF-06</td>
      <td>Usabilidad</td>
      <td>Diseño completamente responsivo.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RNF-07</td>
      <td>Usabilidad</td>
      <td>Navegación intuitiva en máximo 3 clics.</td>
      <td>SHOULD</td>
    </tr>
    <tr>
      <td>RNF-08</td>
      <td>Compatibilidad</td>
      <td>Compatibilidad con navegadores modernos.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RNF-09</td>
      <td>Mantenibilidad</td>
      <td>Escalabilidad sin afectar funcionalidades existentes.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RNF-10</td>
      <td>Integridad</td>
      <td>Consistencia de datos en compras y stock.</td>
      <td>MUST</td>
    </tr>
    <tr>
      <td>RNF-11</td>
      <td>Accesibilidad</td>
      <td>Cumplimiento de estándares WCAG AA.</td>
      <td>COULD</td>
    </tr>
  </tbody>
</table>
