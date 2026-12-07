# ExpenseTracker — Progressive Web App (Sprint 2 & Sprint 3)

Proyecto de la materia **Programación III** (2do año, 2do cuatrimestre).  
Progressive Web App (PWA) construida con **React + Vite**, equivalente a la aplicación móvil de **React Native (Expo)**, con soporte instalable, Service Worker offline, persistencia local de ajustes (`localStorage`) y sincronización en tiempo real de gastos con **Cloud Firestore** + caché offline en **IndexedDB**.

> 🌐 **URL pública desplegada (HTTPS — Vercel):** [https://expense-tracker-s2.vercel.app/](https://expense-tracker-s2.vercel.app/)  
> 📄 **Documentación de persistencia y pruebas offline (Sprint 3):** [Ver `PERSISTENCIA.md`](./PERSISTENCIA.md)

---

## Objetivos alcanzados

### Sprint 2 — Progressive Web App
- Replicar las pantallas, flujos de navegación (`React Router`) y diseño móvil de la versión de React Native.
- Configurar identidad e instalabilidad PWA mediante `public/manifest.json`, íconos responsivos (`192x192`, `512x512`, `maskable`, `apple-touch-icon`) y metaetiquetas móviles.
- Implementar `usePWAInstall` e `InstallBanner` para instalación en Android/Chrome y guía manual para iOS.
- Configurar Service Worker con `vite-plugin-pwa` y reglas SPA en `vercel.json` para soporte offline y recarga en rutas profundas (`/expenses/:id`).

### Sprint 3 — Persistencia local y Cloud Firestore (Offline-First)
- Centralizar gastos y ajustes en `ExpensesContext` (`ExpensesProvider` + `useExpenses`), desacoplando las pantallas del mecanismo de almacenamiento.
- Persistir ajustes del dispositivo en **Capa 1 (`localStorage`)** bajo la clave `@expensetracker/settings` (unificada con `AsyncStorage` de React Native) mediante `src/services/storage.js` con lectura/escritura protegidas en `try/catch`.
- Conectar la colección compartida `expenses` en **Cloud Firestore** con `initializeFirestore(app, { localCache: persistentLocalCache({}) })` (IndexedDB), lectura en tiempo real (`onSnapshot`), **Optimistic UI** en el alta (`addDoc` + `serverTimestamp`), baja con confirmación (`deleteDoc`) y badge **"Pendiente de sincronizar"** (`hasPendingWrites`).
- Validar las 4 pruebas offline de la **US #6** y la sincronización en tiempo real entre React Native y la PWA. Todo el detalle técnico y las evidencias se encuentran en [`PERSISTENCIA.md`](./PERSISTENCIA.md).

---

## Tecnologías Utilizadas

- **React 19** & **Vite 8**
- **React Router DOM 7**
- **Firebase SDK 13** (**Cloud Firestore** con `persistentLocalCache` sobre IndexedDB)
- **vite-plugin-pwa** (generación y registro automático del Service Worker)
- **CSS3 / Mobile-First** (Flexbox, CSS variables, `100dvh`, `env(safe-area-inset-*)`)
- **Web APIs & PWA**: `localStorage`, Web App Manifest, Service Workers, `<dialog>`, `beforeinstallprompt`, `navigator.standalone`.

---

## 📁 Estructura del Proyecto

```text
ExpenseTracker-S2/
├── Evidencias/                    # Capturas de pruebas offline (US #6) y video de sincronización
├── public/
│   ├── favicon.svg
│   ├── icons.svg
│   ├── manifest.json              # Configuración de identidad PWA
│   └── icons/                     # Íconos PWA (192x192, 512x512, maskable, apple-touch-icon)
├── src/
│   ├── assets/                    # Recursos visuales
│   ├── components/                # Componentes reutilizables
│   │   ├── CategoryBadge.jsx / .css
│   │   ├── ExpenseCard.jsx        # Tarjeta de gasto con badge "Pendiente de sincronizar"
│   │   ├── InstallBanner.jsx / .css
│   │   └── NewExpenseModal.jsx / .css  # Modal <dialog> con Optimistic UI
│   ├── context/
│   │   └── ExpensesContext.jsx    # Estado global: Firestore (gastos) + localStorage (ajustes)
│   ├── data/
│   │   ├── categories.js          # Catálogo de categorías (colores e íconos)
│   │   └── mockExpenses.js        # Datos iniciales heredados del Sprint 2 (sin uso activo)
│   ├── hooks/
│   │   └── usePWAInstall.js       # Captura de beforeinstallprompt y detección standalone/iOS
│   ├── layouts/
│   │   └── MainLayout.jsx / .css  # Layout persistente con Bottom Navigation Bar
│   ├── pages/
│   │   ├── HomeScreen.jsx / .css          # Bienvenida y resumen en tiempo real
│   │   ├── ExpensesScreen.jsx / .css      # Listado de gastos
│   │   ├── ExpenseDetailScreen.jsx / .css # Detalle de gasto (/expenses/:id) y eliminación
│   │   └── SettingsScreen.jsx / .css      # Preferencias locales (vía Context)
│   ├── router/
│   │   └── AppRouter.jsx          # Enrutador SPA (/, /expenses, /expenses/:id, /settings)
│   ├── services/
│   │   ├── firebase.js            # Inicialización de Firebase y Firestore con IndexedDB
│   │   └── storage.js             # Wrapper seguro de localStorage (loadJSON / saveJSON)
│   ├── App.jsx / App.css
│   ├── index.css                  # Estilos globales y reset
│   └── main.jsx                   # Punto de entrada (monta ExpensesProvider)
├── .env.example                   # Plantilla de variables VITE_FIREBASE_* (sin secretos)
├── .gitignore                     # Excluye .env, node_modules y dist
├── index.html                     # HTML con viewport-fit=cover, metas iOS y manifest
├── package.json
├── PERSISTENCIA.md                # Documentación de arquitectura, pruebas offline y comparativa
├── README.md
├── vercel.json                    # Rewrite SPA (/(.*) -> /index.html) para Vercel
└── vite.config.js                 # Configuración de Vite y VitePWA
```

---

## Instalación y Ejecución Local

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/maia2303/ExpenseTracker-S2.git
   cd ExpenseTracker-S2
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Configurar variables de entorno de Firebase:**
   Copiá `.env.example` como `.env` en la raíz del proyecto y completá las credenciales de tu app web de Firebase:
   ```env
   VITE_FIREBASE_API_KEY=
   VITE_FIREBASE_AUTH_DOMAIN=
   VITE_FIREBASE_PROJECT_ID=
   VITE_FIREBASE_STORAGE_BUCKET=
   VITE_FIREBASE_MESSAGING_SENDER_ID=
   VITE_FIREBASE_APP_ID=
   ```
   *(El archivo `.env` está ignorado en `.gitignore` y no se sube al repositorio. En producción, estas variables se configuran en Vercel).*

4. **Iniciar el servidor de desarrollo:**
   ```bash
   npm run dev
   ```
   Abrí `http://localhost:5173` en tu navegador.

5. **Generar y previsualizar el build de producción (con Service Worker activo):**
   ```bash
   npm run build
   npm run preview
   ```

---

## Persistencia y pruebas offline (Sprint 3)

Toda la documentación solicitada en el Sprint 3 —arquitectura por capas (`localStorage` + Cloud Firestore), hidratación y rol de `isLoaded`, caché offline con `persistentLocalCache`, resultados de las 4 pruebas sin conexión con capturas, comparativa React Native vs. PWA y video de sincronización en tiempo real— se encuentra en:

👉 **[`PERSISTENCIA.md`](./PERSISTENCIA.md)**

---

## Tabla Comparativa: React Native vs. React Web (PWA)

| Concepto / Componente | React Native (Expo) | React Web (PWA) |
| :--- | :--- | :--- |
| **Punto de entrada y Context** | `App.js` (`ExpensesProvider` + `NavigationContainer`) | `src/main.jsx` (`ExpensesProvider` + `App` / `BrowserRouter`) |
| **Navegación en pila (Stack)** | `StackNavigator.js` | `src/router/AppRouter.jsx` (`<Routes>`) |
| **Pestañas / Menú inferior** | `TabNavigator.js` | `src/layouts/MainLayout.jsx` (`<Outlet>` + `<NavLink>`) |
| **Formulario Modal** | `screens/NewExpenseModal.js` (`presentation: 'modal'`) | `src/components/NewExpenseModal.jsx` (`<dialog>` + `createPortal`) |
| **Detalle y rutas profundas** | `navigation.navigate('ExpenseDetail', { id })` + Context | `<Link to="/expenses/:id">` + `useParams()` + Context + `vercel.json` |
| **Confirmar eliminación** | `Alert.alert()` | `window.confirm()` |
| **Estilos y áreas seguras** | `StyleSheet.create()` + `<SafeAreaView>` | Archivos `.css` + `env(safe-area-inset-*)` |
| **Almacenamiento local (Capa 1)** | `AsyncStorage` (asíncrono) | `localStorage` (síncrono) vía `src/services/storage.js` |
| **Variables de entorno** | `.env` con prefijo `EXPO_PUBLIC_` | `.env` con prefijo `VITE_` (y variables en Vercel) |
| **Caché offline de Firestore** | En memoria (`getFirestore`) | Persistente en disco / IndexedDB (`persistentLocalCache`) |
| **Distribución** | Expo Go / tiendas móviles | Navegador moderno e instalable por HTTPS ([Vercel](https://expense-tracker-s2.vercel.app/)) |
