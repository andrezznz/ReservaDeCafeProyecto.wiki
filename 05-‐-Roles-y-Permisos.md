<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Roles y Permisos</h2><p>El sistema <strong>Reserva de Café – El Monje</strong> implementa un modelo de <strong>Control de Acceso Basado en Roles (RBAC)</strong>, el cual permite restringir el acceso a funcionalidades según el tipo de usuario autenticado.<br>Cada rol define de forma clara las acciones permitidas dentro del sistema, tanto en el portal público como en el panel administrativo.</p><hr><h2>Modelo de Roles</h2><p>El control de permisos se basa en la información de sesión del usuario autenticado.<br>Antes de ejecutar acciones sensibles, el sistema valida que el usuario posea el rol adecuado.</p><ul><li><p>Los <strong>usuarios no autenticados</strong> solo acceden a vistas públicas.</p></li><li><p>Los <strong>usuarios autenticados</strong> acceden a funcionalidades según su rol.</p></li><li><p>Las rutas del <strong>panel administrativo</strong> están protegidas desde la lógica del sistema.</p></li></ul><hr><h2>Roles Definidos en el Sistema</h2>
Rol | Descripción
-- | --
Administrador | Usuario con control total del sistema. Gestiona productos, inventario, pedidos, pagos, reportes y configuración general del negocio.
Empleado | Usuario operativo. Puede gestionar productos, pedidos y actualizar estados, sin acceso a configuraciones críticas.
Cliente | Usuario final del sistema. Puede registrarse, iniciar sesión, realizar reservas o compras, gestionar direcciones y consultar pedidos.
Visitante | Usuario no autenticado. Puede navegar por el catálogo y visualizar información general, sin realizar compras ni reservas.

<hr><h2>Validación Técnica de Permisos</h2><p>La validación de roles se realiza antes de ejecutar acciones sensibles, verificando la sesión activa del usuario y su rol asignado.<br>Si el usuario no cumple con los permisos requeridos, es redirigido a una vista pública del sistema.</p><h3>Ejemplo de Protección de Rutas Administrativas</h3><pre><code class="language-php">if (session_status() !== PHP_SESSION_ACTIVE) session_start();

$rol = $_SESSION["rol"] ?? null;

if (!isset($_SESSION["usuario"]) || !in_array($rol, ["ADMIN", "EMPLEADO"])) {
    header("Location: /");
    exit;
}
</code></pre><hr><h2>Vistas del Sistema según Rol</h2><p>El sistema presenta interfaces diferenciadas según el rol del usuario:</p><h3>Administrador</h3><p>Acceso completo al panel administrativo, incluyendo:</p><ul><li><p>Gestión de productos y categorías</p></li><li><p>Control de inventario</p></li><li><p>Gestión de pedidos</p></li><li><p>Reportes y métricas del negocio</p></li></ul><h3>Empleado</h3><p>Acceso a funciones operativas:</p><ul><li><p>Gestión de productos</p></li><li><p>Actualización de estados de pedidos</p></li><li><p>Consulta limitada de información</p></li></ul><h3>Cliente</h3><p>Interfaz orientada al usuario final:</p><ul><li><p>Navegación del catálogo</p></li><li><p>Reserva o compra de café</p></li><li><p>Gestión de direcciones</p></li><li><p>Consulta del estado de pedidos</p></li></ul><h3>Visitante</h3><p>Acceso público:</p><ul><li><p>Visualización del catálogo</p></li><li><p>Información general del negocio</p></li><li><p>Sin acceso a compras ni datos privados</p></li></ul><hr><h2>Beneficios del Modelo RBAC</h2><ul><li><p>Mayor seguridad del sistema</p></li><li><p>Separación clara de responsabilidades</p></li><li><p>Prevención de accesos no autorizados</p></li><li><p>Escalabilidad para nuevos roles en el futuro</p></li></ul></body></html><!--EndFragment-->
</body>
</html>