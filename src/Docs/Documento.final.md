# GolShop — Documento final

**Proyecto final · Desarrollo de Software · UAO**
**Autor:** Julián Montoya

## 1. Descripción

GolShop es una aplicación móvil de comercio electrónico para camisetas de fútbol y accesorios. Conecta a clientes con un vendedor: los clientes compran y conversan en vivo, y el vendedor administra el catálogo, los pedidos y las conversaciones.

## 2. Alcance del sistema

**Incluido**

- Registro e inicio de sesión reales con correo y contraseña.
- Dos roles: cliente (`user`) y vendedor (`admin`), con rutas protegidas.
- Catálogo en tiempo real con búsqueda y filtros por equipo y talla.
- Detalle del producto con selección de talla.
- Carrito persistente en el dispositivo, separado por usuario.
- Compra mediante transacción: valida y descuenta stock, y registra el pedido.
- Historial y seguimiento de pedidos en tiempo real.
- Chat en tiempo real entre cliente y vendedor, con bandeja de conversaciones para el vendedor.
- Perfil con foto (cámara o galería) y dirección (geolocalización).
- Panel de administración: crear, editar y eliminar productos; cambiar el estado de los pedidos.
- Empaquetado como app Android.

**No incluido (trabajo futuro)**

- Pasarela de pago real (la compra registra el pedido, pero no cobra).
- Notificaciones push.
- Favoritos y reseñas de productos.
- Selección de la dirección del perfil durante la compra.
- Devolución automática de stock al cancelar un pedido.
- Backend propio (por ejemplo, Cloud Functions) para mover la lógica sensible fuera del cliente.

## 3. Roles

| Rol | Puede |
|---|---|
| Cliente | Ver catálogo, comprar, ver sus pedidos, chatear con la tienda, editar su perfil |
| Vendedor (admin) | Todo lo anterior, más gestionar productos, cambiar estados de pedidos y responder chats |

## 4. Tecnologías utilizadas

| Capa | Tecnología | Uso |
|---|---|---|
| Interfaz | React 19, Ionic React 9, SCSS Modules | Componentes y estilos |
| Navegación | React Router 6 con `IonRouterOutlet` | Rutas de usuario y admin |
| Empaquetado | Vite, Capacitor | Build web y app Android |
| Autenticación | Firebase Authentication | Registro e inicio de sesión |
| Base de datos remota | Cloud Firestore | Productos, pedidos, chats, usuarios (tiempo real y transacciones) |
| Base de datos local | Dexie (IndexedDB) | Carrito persistente |
| Sensores | Capacitor Camera y Geolocation | Foto de perfil y ubicación |
| Servicios externos | Nominatim (OpenStreetMap) | Dirección a partir de coordenadas |
| Diseño | Lovable (IA) | Prototipo visual |

## 5. Arquitectura

- **Contextos** (`AuthContext`, `ProductsContext`, `CartContext`) mantienen el estado global y una sola conexión en tiempo real a los productos.
- **Hooks** personalizados (`useAuth`, `useProducts`, `useCart`, `useOrders`, `useChat`, `useProfile`) encapsulan el acceso a datos.
- **Helpers** concentran la lógica de negocio fuera de las pantallas (por ejemplo, `createOrder` con `runTransaction`).
- **Rutas:** `AppRoutes` combina las rutas de `UserRoutes` y `AdminRoutes`, protegidas por `ProtectedRoute` según el rol.

## 6. Modelo de datos (Firestore)

| Colección | Contenido |
|---|---|
| `users/{uid}` | nombre, correo, rol, foto, dirección, ubicación |
| `products/{id}` | nombre, equipo, categoría, precio, tallas, stock, descripción, colores de la ilustración |
| `orders/{id}` | número, usuario, productos (con precio al comprar), subtotal, envío, total, estado, fecha |
| `chats/{uid}` | resumen de la conversación (último mensaje y hora) |
| `chats/{uid}/messages/{id}` | texto, emisor (`user` o `seller`), fecha |

## 7. Seguridad

Las reglas de Firestore garantizan que:

- Solo los usuarios autenticados leen el catálogo; solo el admin lo modifica.
- Los clientes solo pueden bajar el stock (al comprar), nunca subirlo ni editar otros campos.
- Un usuario solo lee sus propios pedidos y su propio chat; el admin lee todos.
- Los mensajes solo se crean (no se editan ni se borran) y su emisor se valida según el rol.
- Nadie puede cambiarse a sí mismo el rol.

Las claves de Firebase viven en un archivo `.env` fuera del repositorio.

## 8. Temas del curso aplicados

| Tema | Dónde |
|---|---|
| React | Componentes, hooks, contextos y rutas |
| Sensores | Cámara y geolocalización en el perfil |
| Memoria | Carrito persistente con Dexie |
| Bases de datos | Firestore (remota) y IndexedDB (local) |
| Firebase | Authentication y Firestore |
| Comunicación en tiempo real | Chat, catálogo y seguimiento de pedidos con `onSnapshot` |
| Transacción de datos | Compra con `runTransaction` |

## 9. Limitaciones conocidas

- La validación del descuento de stock se hace desde el cliente con reglas de seguridad; en producción debería ejecutarse en un backend.
- El servicio público de Nominatim tiene límites de uso y es adecuado para un proyecto académico.
- Las fotos de perfil se guardan reducidas dentro del documento del usuario, para no depender de un almacenamiento de pago.