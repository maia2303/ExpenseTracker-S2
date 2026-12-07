# Persistencia — PWA (ExpenseTracker, Sprint 3)

Documentación de la arquitectura de persistencia local y remota implementada en la Progressive Web App de **ExpenseTracker** (`https://expense-tracker-s2.vercel.app/`), junto con los resultados de las pruebas offline de la **US #6** y la comparativa técnica frente a la versión de **React Native (Expo)**.

---

## 1. Arquitectura de persistencia por capas

Siguiendo la arquitectura de persistencia por capas trabajada en el Sprint 3, la aplicación separa qué datos pertenecen exclusivamente al dispositivo y cuáles deben sincronizarse entre plataformas:

| Dato | Almacenamiento | Capa | Motivo |
| :--- | :--- | :--- | :--- |
| **Ajustes** (`notificaciones`, `recordatorioDiario`, `resumenSemanal`) | `localStorage` (`@expensetracker/settings`) | **Capa 1 — Local (preferencias del dispositivo)** | Son configuraciones propias de cada dispositivo/navegador, de tamaño mínimo, acceso clave-valor simple y que no necesitan compartirse en la nube. |
| **Gastos** (colección `expenses`) | **Cloud Firestore** + caché offline en **IndexedDB** | **Capa remota — Compartida entre apps** | Son los datos principales del usuario: deben sobrevivir al cierre de la app, al reinicio y al cambio de dispositivo, además de sincronizarse en tiempo real entre la PWA y React Native. |

> **Evolución dentro del Sprint 3:** En la Etapa 1 (US #4), los gastos se persistían localmente en `localStorage` bajo la clave `@expensetracker/expenses`. Al integrar Cloud Firestore (US #5), los gastos migraron a la capa remota (con caché offline gestionada por el SDK de Firestore) y `localStorage` quedó reservado únicamente para los ajustes. La constante `STORAGE_KEYS.expenses` permanece declarada en `src/services/storage.js` por consistencia de claves con React Native, pero ya no se lee ni se escribe.

### Encapsulación del acceso al almacenamiento

Las pantallas nunca acceden de forma directa a `localStorage` ni a Firestore:

- **`src/services/storage.js`**: único módulo que interactúa con `window.localStorage`. Define las claves unificadas con React Native (`STORAGE_KEYS.settings = '@expensetracker/settings'`) y exporta `loadJSON(key, fallback, isValid)` y `saveJSON(key, value)`. Ambas operaciones están protegidas con bloques `try/catch`: si el JSON guardado está dañado, no cumple el esquema esperado (`isValidSettings`) o el navegador bloquea el almacenamiento (modo privado / cuota llena), la app registra el error en consola y continúa funcionando con los valores por defecto (`DEFAULT_SETTINGS`) sin romperse.
- **`src/context/ExpensesContext.jsx`**: centraliza el estado global y las operaciones sobre gastos (`expenses`, `isLoaded`, `addExpense`, `removeExpense`) y ajustes (`settings`, `updateSetting`).
- **`src/pages/SettingsScreen.jsx`**: consume únicamente `settings` y `updateSetting` mediante `useExpenses()`, sin tocar `localStorage`.

### Modelo de datos compartido

Ambas aplicaciones (PWA y React Native) leen y escriben sobre el mismo proyecto de Firebase y la misma colección `expenses`, respetando el modelo unificado:

```js
{
  id: docSnapshot.id,          // ID generado automáticamente por Firestore
  title: "Luz",                // string
  amount: 250000,              // number (no texto)
  category: "Servicios",       // string
  notes: "",                   // string
  createdAt: serverTimestamp() // Timestamp de servidor (normalizado a ISO en el Context)
}
```

El color y el ícono de cada categoría **no se almacenan** en Firestore: se resuelven en cliente a partir de `src/data/categories.js`.

---

## 2. Hidratación y rol de la bandera `isLoaded`

### Hidratación síncrona de ajustes en `localStorage`

En la PWA, `window.localStorage.getItem()` es **síncrono**: devuelve el valor inmediatamente durante la ejecución del render. Por eso, en `ExpensesContext.jsx` los ajustes se hidratan directamente en el inicializador *lazy* de `useState`:

```js
const [settings, setSettings] = useState(() =>
  loadJSON(STORAGE_KEYS.settings, DEFAULT_SETTINGS, isValidSettings)
);
```

De este modo, el primer render ya dispone de las preferencias reales del usuario sin mostrar un estado intermedio vacío. Luego, un `useEffect` persiste cualquier modificación con `saveJSON(STORAGE_KEYS.settings, settings)`.

### Por qué en React Native (`AsyncStorage`) no se puede hacer lo mismo

A diferencia de `localStorage`, **`AsyncStorage` es asíncrono**: `AsyncStorage.getItem()` devuelve una `Promise`, no el valor directo. Si se intentara llamarlo dentro del valor inicial de `useState`, React inicializaría el estado con una promesa en lugar de los datos reales.

Por esa razón, en React Native es indispensable:
1. Inicializar el estado vacío (`[]` o valores por defecto) y definir una bandera `isLoaded` en `false`.
2. Hidratar dentro de un `useEffect` de montaje con `async/await` y pasar `isLoaded` a `true` recién cuando termina la lectura.
3. Condicionar el `useEffect` de guardado a `if (!isLoaded) return;`. **Sin ese resguardo**, el efecto de guardado se dispararía en el primer render con el arreglo inicial vacío `[]` antes de que finalice la lectura asíncrona, sobrescribiendo y perdiendo todos los gastos almacenados previamente.

### Para qué sirve `isLoaded` hoy en la PWA con Cloud Firestore

Aunque los ajustes en `localStorage` se cargan de manera síncrona, **los gastos llegan de forma asíncrona desde Cloud Firestore** a través de `onSnapshot()`. En `ExpensesContext.jsx`, `isLoaded` arranca en `false` y cambia a `true` al recibir el primer snapshot (proveniente de la caché local de IndexedDB o del servidor, y también en el manejador de errores para no bloquear la interfaz).

Las pantallas consumen `isLoaded` para evitar estados engañosos antes de la primera entrega de datos:

- **`src/pages/HomeScreen.jsx`**: muestra `"Cargando gastos..."` en la tarjeta de resumen en lugar de mostrar `$ 0` y `"Todavía no registraste gastos."` de manera prematura.
- **`src/pages/ExpensesScreen.jsx`**: muestra `"Cargando gastos..."` evitando el falso estado vacío `"No tenés gastos registrados todavía. ¡Agregá el primero!"`.
- **`src/pages/ExpenseDetailScreen.jsx`**: muestra `"Cargando gasto..."` antes de buscar `expenses.find((item) => item.id === id)`. Esto es clave en la web al abrir o recargar rutas profundas (`/expenses/:id`), ya que sin `isLoaded` se renderizaría un falso `"Gasto no encontrado"` antes de que llegue el primer snapshot. Además, `vercel.json` redirige `/(.*)` hacia `/index.html` para que el enrutado SPA funcione en cualquier recarga directa.

---

## 3. Conexión a Cloud Firestore, tiempo real y caché offline

### Configuración y credenciales (`src/services/firebase.js`)

La instancia de Firebase lee sus 6 credenciales desde variables de entorno con prefijo `VITE_FIREBASE_*` definidas en `.env` (ignorado en `.gitignore` y documentado con claves vacías en `.env.example`). Las mismas variables están configuradas en el panel de **Vercel** para el despliegue en producción (`https://expense-tracker-s2.vercel.app/`).

Firestore se inicializa habilitando caché local persistente en **IndexedDB**:

```js
export const db = initializeFirestore(app, {
  localCache: persistentLocalCache({}),
});
```

Esta configuración permite que el SDK almacene en disco tanto los documentos sincronizados como la cola local de escrituras pendientes (*Sync Queue*), sobreviviendo a recargas y cierres completos de pestaña o de la PWA instalada.

### Escucha en tiempo real, Optimistic UI y estado de sincronización

- **Lectura en tiempo real (`onSnapshot`):** `ExpensesContext.jsx` suscribe un listener sobre `query(collection(db, 'expenses'), orderBy('createdAt', 'desc'))` dentro de un `useEffect` y ejecuta `unsubscribe()` en el cleanup al desmontar.
- **Estimación de timestamps (`serverTimestamps: 'estimate'`):** al crear un gasto con `createdAt: serverTimestamp()`, el campo vale `null` mientras la escritura no fue confirmada por el servidor (especialmente estando offline). Al leer cada documento con `docSnapshot.data({ serverTimestamps: 'estimate' })`, Firestore provee una marca de tiempo estimada inmediata para mantener el orden y mostrar la fecha sin errores.
- **Alta sin bloqueo (Optimistic UI):** `addExpense()` llama a `addDoc()` con `serverTimestamp()`. En `src/components/NewExpenseModal.jsx`, `guardarGasto` invoca `addExpense(...)` **sin `await` bloqueante** y limpia/cierra el `<dialog>` de inmediato. Como la promesa de `addDoc()` no se resuelve sin conexión hasta que el servidor confirma la operación, no esperar ese `await` evita que el formulario quede colgado; mientras tanto, `onSnapshot()` emite el documento de forma instantánea desde la caché local.
- **Eliminación (`deleteDoc`):** `removeExpense(id)` ejecuta `deleteDoc(doc(db, 'expenses', id))`, invocado desde `ExpenseDetailScreen.jsx` luego de confirmar con `window.confirm()`.
- **Indicador de cola pendiente (`hasPendingWrites`):** cada gasto mapeado en `ExpensesContext` incluye `hasPendingWrites: docSnapshot.metadata.hasPendingWrites`. Cuando vale `true`, `src/components/ExpenseCard.jsx` muestra el badge **"Pendiente de sincronizar"**, exponiendo visualmente la *Sync Queue* de Firestore hasta que la escritura se confirma en la nube.

---

## 4. Resultados de las pruebas sin conexión (US #6)

Las pruebas se ejecutaron sobre la PWA desplegada en producción (`https://expense-tracker-s2.vercel.app/expenses`) utilizando Chrome DevTools (`Network → Offline / No throttling`) y verificando en **Firebase Console**.

### Resumen de resultados

| # | Prueba | Acción en la PWA | Resultado obtenido |
| :-: | :--- | :--- | :--- |
| **1** | Crear un gasto sin conexión | `DevTools → Network → Offline` y alta de `"Luz"` ($250.000) | Apareció al instante en el listado con el badge **"Pendiente de sincronizar"** (Optimistic UI). |
| **2** | Volver a conectar | Cambiar a `No throttling` | El badge desapareció, Firestore devolvió `200` y `"Luz"` ($250.000) quedó guardado en Firestore Console y sincronizado en React Native. |
| **3** | Crear sin conexión, cerrar la app y reabrir con conexión | Crear `"internet"` ($54.000) en `Offline`, cerrar completamente la pestaña y reabrir online | **Se conservó y se sincronizó (`200`)** al reabrir gracias a `persistentLocalCache` (IndexedDB). |
| **4** | Recargar la app desde cero sin conexión | Recargar `/expenses` con `DevTools → Offline` | El *app shell* cargó con `200` desde `(ServiceWorker)` y todo el listado de gastos se mostró desde la caché local. |

---

### Prueba 1 — Alta de gasto sin conexión (`DevTools → Offline`)

Con la pestaña **Network** en modo `Offline`, se registró el gasto **"Luz"** por **$ 250.000** (categoría `Servicios`). Gracias a que `NewExpenseModal.jsx` no espera el `await` de `addDoc()`, el modal se cerró al instante y el gasto apareció primero en el listado con el badge **"Pendiente de sincronizar"** (`docSnapshot.metadata.hasPendingWrites === true`).

> *Nota:* No se guardó una captura independiente de este paso previo a la reconexión; el mismo comportamiento de alta offline con el badge **"Pendiente de sincronizar"** se observa en la captura inicial de la Prueba 3 (`./Evidencias/prueba offline 3.png`), y la confirmación de `"Luz"` al volver online se evidencia a continuación en la Prueba 2.

---

### Prueba 2 — Reconexión y confirmación en Firestore Console

Al desactivar el modo `Offline` (`No throttling`), el SDK de Firestore reintentó automáticamente la cola pendiente: las peticiones al canal de Firestore pasaron a devolver código **`200`**, el badge **"Pendiente de sincronizar"** desapareció de **"Luz"** ($250.000) y el documento quedó persistido en **Cloud Firestore** (`expenses/wVbvBM5DybwEuMhMs9PW`).

**PWA reconectada (`No throttling`, peticiones `200` y `"Luz"` sincronizado):**

![Prueba 2 - Reconexión en la PWA](./Evidencias/prueba%20offline%202.png)

**Documento `"Luz"` ($250.000) confirmado en Firebase Console (Cloud Firestore):**

![Prueba 2 - Documento Luz en Firestore Console](./Evidencias/prueba%20offline%202..png)

---

### Prueba 3 — Alta sin conexión, cierre completo y reapertura con conexión

1. Con DevTools en modo **`Offline`**, se registró el gasto **"internet"** por **$ 54.000** (categoría `Servicios`). Apareció inmediatamente en el listado con el badge **"Pendiente de sincronizar"**:

![Prueba 3 - Gasto internet creado en modo Offline](./Evidencias/prueba%20offline%203.png)

2. Sin restaurar la conexión, se **cerró por completo la pestaña** del navegador. Luego se restableció la red (`No throttling`) y se volvió a abrir `https://expense-tracker-s2.vercel.app/expenses`: el gasto **"internet"** ($54.000) **se conservó**, se sincronizó automáticamente con estado **`200`** en Network y dejó de mostrar el badge pendiente:

![Prueba 3 - Gasto internet conservado y sincronizado tras reabrir](./Evidencias/prueba%203%20offline.png)

#### ¿Por qué la Prueba 3 da resultados distintos entre la PWA y React Native?

La diferencia está en **dónde vive la caché offline de Firestore en cada plataforma**:

- En la **PWA**, inicializamos Firestore con `persistentLocalCache({})`, lo que le indica al SDK web que guarde los datos cacheados y la cola de escrituras pendientes en **IndexedDB**, una base de datos del navegador persistida en disco. Al cerrar la pestaña o la PWA instalada, esa cola sigue intacta en el disco; cuando el usuario vuelve a abrir la app con internet, Firestore retoma las escrituras pendientes y las envía al servidor, por lo que `"internet"` ($54.000) se conserva y se sincroniza sin pérdida.
- En **React Native (Expo Go)**, utilizamos el mismo SDK web de Firebase pero con `getFirestore(app)`, porque **IndexedDB no existe en el entorno de React Native**. En consecuencia, Firestore solo dispone de una **caché en memoria RAM**: mientras la aplicación móvil permanece abierta sin conexión, el gasto se ve en pantalla y espera para sincronizarse; sin embargo, al cerrar la app desde el selector de aplicaciones, el sistema operativo libera la memoria RAM del proceso y cualquier escritura que no haya llegado al servidor desaparece — que es exactamente lo que ocurrió en la prueba móvil con el gasto **"Luz"** ($350.000).

---

### Prueba 4 — Recarga completa en modo Offline

Con DevTools configurado en **`Offline`**, se recargó por completo la URL `https://expense-tracker-s2.vercel.app/expenses`. Como se observa en la pestaña **Network**, el **Service Worker** (generado con `vite-plugin-pwa`) sirvió el *app shell* (`expenses`, `index-BdmkSoQ-.js`, `index-c3WEIMkF.css`, `registerSW.js`) con código **`200`** desde `(ServiceWorker)`. Aunque las llamadas de red hacia Firestore fallaron por ausencia de conexión, el listado completo de gastos (`internet`, `Luz`, `Gas`, `Limpieza`, etc.) se visualizó normalmente leyendo desde la caché local en **IndexedDB**:

![Prueba 4 - Recarga offline servida por Service Worker e IndexedDB](./Evidencias/prueba%204%20pwa.png)

---

## 5. Comparativa: React Native (Expo) vs. PWA (React + Vite)

| Aspecto | React Native (Expo) | PWA (React + Vite) |
| :--- | :--- | :--- |
| **Almacenamiento local (Capa 1)** | `AsyncStorage` (**asíncrono**, basado en promesas) | `localStorage` (**síncrono**) |
| **Clave de ajustes** | `@expensetracker/settings` | `@expensetracker/settings` (unificada) |
| **Hidratación de ajustes** | `useEffect` de montaje con `await` + resguardo con `isLoaded` | Síncrona en el inicializador de `useState(() => loadJSON(...))` |
| **Montaje del `ExpensesProvider`** | `App.js`, envolviendo `NavigationContainer` | `src/main.jsx`, envolviendo `App` (`AppRouter` / `BrowserRouter`) |
| **Indicador de carga (`isLoaded`)** | `ActivityIndicator` mientras `isLoaded` es `false` | Mensaje de estado (`role="status"`) en Inicio, Listado y Detalle antes del primer snapshot |
| **Confirmación de eliminación** | `Alert.alert()` nativo con botones | `window.confirm()` |
| **Detalle y rutas profundas** | Navegación pasando el `id` y búsqueda en Context | `useParams()` + búsqueda en Context + rewrite SPA en `vercel.json` |
| **Variables de entorno** | `.env` con prefijo `EXPO_PUBLIC_` | `.env` con prefijo `VITE_` (cargadas también en Vercel) |
| **Inicialización de Firestore** | `getFirestore(app)` | `initializeFirestore(app, { localCache: persistentLocalCache({}) })` |
| **Caché offline de Firestore** | **En memoria RAM** (IndexedDB no existe en RN) | **Persistente en disco (IndexedDB)** |
| **Resultado Prueba 3 (alta offline + cierre)** | El gasto pendiente (`"Luz"` $350.000) se pierde al cerrar la app | El gasto pendiente (`"internet"` $54.000) se conserva y sincroniza al reabrir |
| **Resultado Prueba 4 (arranque sin conexión)** | Abre el bundle nativo, sin persistencia en disco de Firestore | El Service Worker sirve el *app shell* (`200`) e IndexedDB provee los gastos cacheados |

---

## 6. Sincronización en tiempo real entre React Native y la PWA

Para validar la sincronización bidireccional en tiempo real a través de la colección compartida `expenses` en Cloud Firestore, se grabó un video con ambas aplicaciones abiertas simultáneamente mostrando cómo el gasto **"Limpieza"** por **$ 200.000** aparece de manera instantánea en la otra plataforma sin necesidad de recargar:

- 🎬 [Ver video de sincronización en tiempo real (`SINCPWA-RN.mp4`)](./Evidencias/SINCPWA-RN.mp4)
