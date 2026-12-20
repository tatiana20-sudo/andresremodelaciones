# Andrés Remodelaciones · Vistas del sistema de gestión

Prototipo de interfaz para la plataforma web de gestión y comercialización de materiales de construcción **Andrés Remodelaciones**, elaborado a partir de la *Especificación de Requisitos de Software*.

- **Solo HTML5 + CSS moderno.** Sin JavaScript, sin librerías, sin fuentes externas ni dependencias de red.
- **Diseño responsivo** (escritorio, tableta y móvil) con navegación, filtros, modales, conversaciones y notificaciones resueltos únicamente con CSS.
- **Dos portales:** Cliente y Administrador, con sus vistas de confirmación y pantallas públicas de acceso.

---

## Cómo visualizarlo

1. Abre `index.html` en un navegador moderno (Chrome, Edge, Firefox o Safari actualizados).
2. También puedes servir la carpeta con un servidor estático, por ejemplo:

   ```bash
   python -m http.server 8000
   ```

   y abrir `http://localhost:8000`.

3. En `login.html` encontrarás **accesos de demostración** (Portal cliente / Portal administrador) que abren cada portal sin validar credenciales. Dentro de cualquier portal puedes cambiar de rol desde el menú de usuario (arriba a la derecha) → *Ir al portal Cliente / Administrador*.

> No se necesita instalar nada. Todo el prototipo funciona sin conexión.

---

## Mapa de vistas

| Vista | Archivo | Rol | Contenido principal |
|---|---|---|---|
| Inicio público | `index.html` | Visitante | Hero, categorías, catálogo destacado, servicios, cómo funciona, contacto |
| Iniciar sesión | `login.html` | Público | Formulario de acceso, recuperación de contraseña, accesos demo |
| Registro de cliente | `registro.html` | Público | Formulario de registro (RF01) con datos personales, contacto y acceso |
| Recuperar contraseña | `recuperar.html` | Público | Solicitud de restablecimiento (RNF01) |
| Confirmación de pedido | `confirmacion-pedido.html` | Cliente | Pedido registrado, resumen, pasos siguientes (CU04) |
| Confirmación de cotización | `confirmacion-cotizacion.html` | Cliente | Solicitud enviada, tiempos y seguimiento (CU05) |
| Confirmación de visita | `confirmacion-visita.html` | Cliente | Visita programada y pasos siguientes (CU06) |
| Panel del cliente | `cliente/panel.html` | Cliente | Resumen de pedidos, solicitudes, recomendados y actividad |
| Catálogo | `cliente/catalogo.html` | Cliente | 12 productos, filtros por categoría y disponibilidad, agregar al pedido |
| Detalle de producto | `cliente/producto.html` | Cliente | Ficha técnica, precio, stock, cantidad, relacionados |
| Nuevo pedido (carrito) | `cliente/carrito.html` | Cliente | Materiales, cantidades, entrega, pago y resumen (RF09–RF11) |
| Mis pedidos | `cliente/pedidos.html` | Cliente | Filtros por estado, detalle desplegable y línea de tiempo |
| Cotizaciones | `cliente/cotizaciones.html` | Cliente | Historial de solicitudes, seguimiento y formulario de nueva cotización |
| Visitas técnicas | `cliente/visitas.html` | Cliente | Selector de fechas y franjas disponibles, datos de la visita, mis visitas |
| Mensajes y documentos | `cliente/mensajes.html` | Cliente | Conversaciones asociadas a solicitudes, adjuntos e historial |
| Mi perfil | `cliente/perfil.html` | Cliente | Datos personales, seguridad, preferencias y resumen de cuenta |
| Panel administrativo | `admin/panel.html` | Administrador | KPIs, pedidos recientes, solicitudes por atender, inventario crítico, mensajes |
| Usuarios | `admin/usuarios.html` | Administrador | Tabla con filtros por rol/estado, modales de registro, edición e inactivación |
| Productos | `admin/productos.html` | Administrador | Tabla con filtros, modales de crear, editar y eliminar |
| Categorías | `admin/categorias.html` | Administrador | Tarjetas por categoría, modales de crear, editar y eliminar |
| Inventario | `admin/inventario.html` | Administrador | Existencias, niveles, filtros, registro de movimientos e historial |
| Pedidos | `admin/pedidos.html` | Administrador | Filtros por estado, detalle expandible y actualización de estado |
| Cotizaciones | `admin/cotizaciones.html` | Administrador | Bandeja de solicitudes, detalle y formulario de respuesta |
| Visitas técnicas | `admin/visitas.html` | Administrador | Agenda con filtros, gestión de visitas y configuración de disponibilidad |
| Mensajes y documentos | `admin/mensajes.html` | Administrador | Bandeja de consultas, hilos por cliente, respuestas y adjuntos |

---

## Interacciones resueltas solo con CSS

| Interacción | Técnica CSS / HTML |
|---|---|
| Filtros de catálogo (categoría y «solo disponibles») | Radios/checkbox visualmente ocultos + `:has(:checked)` para ocultar productos que no coinciden |
| Filtros de tablas (productos, inventario, usuarios, pedidos, cotizaciones, visitas) | Radios con `:checked + label` y reglas `:has()` sobre atributos `data-*` de cada fila |
| Modales de crear / editar / eliminar | `:target` con fondo enlazado para cerrar, animación de entrada y `html:has(.modal:target)` para bloquear el desplazamiento |
| Detalle de pedidos y visitas en tablas administrativas | Filas `.fila-detalle` que se muestran con `:target` y se cierran con un enlace a la sección |
| Paneles desplegables de pedidos, cotizaciones y respuestas | `<details>` / `<summary>` nativos |
| Cambio de conversación en mensajería | Radios ocultos + `:has()` para mostrar el hilo y el compositor correspondientes |
| Notificaciones de guardado | Elementos `.toast` que se muestran con `:target` después de enviar el formulario |
| Selector de fechas, franjas y opciones | Radios/checkbox personalizados; opciones agotadas con `disabled` |
| Validación de formularios | Atributos nativos (`required`, `type`, `pattern`, `minlength`, `min`, `max`) y estilos `:user-invalid`, `:focus-visible` |
| Menús de usuario y navegación móvil | `<details>` y barra lateral convertida en franja horizontal desplazable |
| Animaciones | `@keyframes` y transiciones, desactivadas con `prefers-reduced-motion` |

---

## Cobertura de requisitos

### Requisitos funcionales

| Código | Requisito | Dónde se refleja |
|---|---|---|
| RF01 | Registro de usuarios | `registro.html` |
| RF02 | Inicio de sesión | `login.html`, cierre de sesión en ambos portales |
| RF03 | Gestión de perfiles | `cliente/perfil.html`, `admin/usuarios.html` |
| RF04 | Control de acceso por rol | Portales separados, avisos de permisos y menú de demostración |
| RF05 | Consulta de productos | `index.html`, `cliente/catalogo.html`, `cliente/producto.html` |
| RF06 | Gestión de productos (crear, consultar, actualizar, eliminar) | `admin/productos.html` |
| RF07 | Gestión de categorías | `admin/categorias.html` |
| RF08 | Control de inventario | `admin/inventario.html`, indicadores en `admin/panel.html` |
| RF09 | Selección de materiales | `cliente/catalogo.html`, `cliente/carrito.html` |
| RF10 | Registro de pedidos | `cliente/carrito.html`, `confirmacion-pedido.html`, `admin/pedidos.html` |
| RF11 | Restricción de compra a usuarios autenticados | Avisos en `index.html`, `cliente/carrito.html` y acceso desde `login.html` |
| RF12 | Solicitud de cotización | `cliente/cotizaciones.html`, `confirmacion-cotizacion.html` |
| RF13 | Programación de visitas en fechas disponibles | `cliente/visitas.html`, `confirmacion-visita.html` |
| RF14 | Gestión de solicitudes de cotización y visitas | `admin/cotizaciones.html`, `admin/visitas.html` |
| RF15 | Mensajería interna | `cliente/mensajes.html`, `admin/mensajes.html` |
| RF16 | Intercambio de documentos | Adjuntos en los hilos de mensajería y en las solicitudes |
| RF17 | Seguimiento y trazabilidad | Historial de mensajes, líneas de tiempo y estados conservados |

### Requisitos no funcionales y reglas de negocio

- **Seguridad y control de acceso (RNF01, RNF02, RN01, RN09):** portales diferenciados, avisos de rol, formularios de acceso y cambio de contraseña.
- **Usabilidad y diseño responsivo (RNF03, RNF05):** sistema de diseño consistente, navegación clara, adaptación verificada a escritorio y móvil.
- **Compatibilidad (RNF04):** HTML5 y CSS moderno (`:has()`, custom properties, grid, flexbox, `clamp()`); sin dependencias externas.
- **Integridad y trazabilidad (RNF06, RN07, RN08, RN10):** los mensajes siempre se asocian a una solicitud; se conservan historiales; el catálogo se alimenta del inventario; las cuentas se inactivan en lugar de eliminarse.
- **Mantenibilidad (RNF07):** CSS dividido por responsabilidad (`base`, `componentes`, `portal`, `publico`) con tokens y componentes reutilizables.
- **Base de datos y arquitectura (RNF08, RNF09):** fuera del alcance de este prototipo estático; las vistas están preparadas para conectarse a la API REST del backend Python/MySQL descrito en la especificación.

---

## Estructura del proyecto

```text
andres remodelaciones/
├── index.html
├── login.html
├── registro.html
├── recuperar.html
├── confirmacion-pedido.html
├── confirmacion-cotizacion.html
├── confirmacion-visita.html
├── cliente/
│   ├── panel.html
│   ├── catalogo.html
│   ├── producto.html
│   ├── carrito.html
│   ├── pedidos.html
│   ├── cotizaciones.html
│   ├── visitas.html
│   ├── mensajes.html
│   └── perfil.html
├── admin/
│   ├── panel.html
│   ├── usuarios.html
│   ├── productos.html
│   ├── categorias.html
│   ├── inventario.html
│   ├── pedidos.html
│   ├── cotizaciones.html
│   ├── visitas.html
│   └── mensajes.html
└── css/
    ├── base.css         # Tokens de diseño, reset, tipografía y utilidades
    ├── componentes.css  # Botones, badges, tarjetas, formularios, tablas, filtros, modales, timeline
    ├── portal.css       # Shell de portales y módulos de cliente/administrador
    └── publico.css      # Sitio público y pantallas de acceso
```

Los iconos y las ilustraciones de producto son SVG en línea incluidos en cada página (sin peticiones externas).

---

## Notas del prototipo

- **Sin backend:** los formularios envían por `GET` a páginas estáticas de confirmación o a anclas de notificación (`:target`). No hay persistencia real de datos.
- **Datos de ejemplo:** clientes, pedidos, cotizaciones, visitas, productos y conversaciones son ficticios y coherentes entre vistas (por ejemplo, Tatiana Rodríguez, COT-2026-018, VIS-2026-006).
- **Modales de edición:** al ser un prototipo estático, los botones «Editar» de usuarios, productos y categorías abren el modal con datos de ejemplo precargados.
- **Producción:** las operaciones reales deben procesarse con `POST`, autenticación y validación de roles en el servidor. Aunque la especificación contempla JavaScript para el frontend, estas vistas se desarrollaron **sin JavaScript** siguiendo la indicación del cliente; las interacciones se resuelven con CSS y HTML nativo.
- **Fechas de referencia:** el prototipo sitúa la fecha actual el sábado 19 de diciembre de 2026, coherente con los datos de ejemplo.
