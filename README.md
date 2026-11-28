# GolShop ⚽

Marketplace móvil de camisetas de fútbol y accesorios. Proyecto final de la materia de Desarrollo de Software (UAO).

Los clientes exploran el catálogo, compran y hablan en vivo con el vendedor. El vendedor (rol admin) gestiona productos, pedidos y chats desde la misma app.

## Integrantes

| Integrante | Rol | GitHub |
|---|---|---|
| Julián Montoya | Desarrollo completo (trabajo individual) | [@Julian-Montoya-G](https://github.com/Julian-Montoya-G) |

## Enlaces

- **Repositorio de la app:** https://github.com/Julian-Montoya-G/golshop-app
- **Prototipo (Lovable):** https://lovable.dev/preview/1t9OjbY2Db3mKTrC9vlRN97jaYhaFpJv
- **Repositorio del prototipo:** https://github.com/Julian-Montoya-G/golshop-f-tbol-store
- **Documento final (alcance y tecnologías):** [docs/Documento_Final.md](docs/Documento_Final.md)

## Tecnologías

React 19 · Ionic React 9 · Vite · SCSS Modules · React Router 6 · Firebase (Authentication y Firestore) · Dexie (IndexedDB) · Capacitor (Android, cámara y geolocalización).

## APIs de backend consumidas

| Servicio | Uso en la app |
|---|---|
| **Firebase Authentication** | Registro e inicio de sesión con correo y contraseña |
| **Cloud Firestore** | Colecciones `users`, `products`, `orders` y `chats/{uid}/messages`; escuchas en tiempo real (`onSnapshot`) y transacción de compra (`runTransaction`) |
| **Nominatim (OpenStreetMap)** | `GET /reverse`: convierte las coordenadas del GPS en una dirección |
| **Capacitor Camera / Geolocation** | Foto de perfil y ubicación del dispositivo |

## Funcionalidades

- Registro e inicio de sesión reales, con roles `user` y `admin`.
- Catálogo en tiempo real con búsqueda y filtros por equipo y talla.
- Detalle de producto y carrito guardado en el dispositivo (Dexie).
- Compra con transacción: valida y descuenta stock, y crea el pedido de forma atómica.
- Seguimiento de pedidos en tiempo real.
- Chat en tiempo real cliente ↔ vendedor.
- Perfil con foto (cámara) y dirección (GPS).
- Panel admin: CRUD de productos, estados de pedidos y bandeja de chats.

## Estructura del proyecto

```
src/
├── components/   Index/ (CardItem) · Shared/ (Menu, ProductArt, ...) · Chat/ · Admin/
├── context/      AuthContext · ProductsContext · CartContext
├── helpers/      firebase, db (Dexie), orders, chat, geo, datos y utilidades
├── hooks/        useAuth, useProducts, useCart, useOrders, useChat, useProfile, ...
├── pages/        Index, Product, Cart, Orders, Chat, Profile, Login, Admin
├── routes/       AppRoutes · UserRoutes · AdminRoutes
└── styles/       variables y tema global (SCSS)
```

## Cómo ejecutarlo

```bash
npm install --legacy-peer-deps
cp .env.example .env     # completa con las claves de tu proyecto de Firebase
npm run dev
```

Para Android:

```bash
npm run build
npx cap sync
npx cap open android
```

Para ser **admin**, cambia el campo `role` de tu usuario a `admin` en Firestore (colección `users`).

## Flujo de trabajo en Git

Cada módulo se desarrolló en su propia rama (`feature/tema`, `feature/catalogo`, `feature/carrito`, `feature/pedidos`, `feature/chat`, `feature/perfil`, `feature/admin`, `feature/entrega`) y se mezcló en `main` mediante Pull Request.
