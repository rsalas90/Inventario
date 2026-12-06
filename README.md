# Mi despensa 🥫

Inventario de la comida de casa (despensa, nevera y congelador) con su propia lista de la compra.
Se aloja gratis en **GitHub Pages** y guarda los datos en **Firebase Firestore**, compartidos entre los móviles que elijas.

---

## Archivos del repositorio

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa |
| `manifest.webmanifest` | Permite instalarla como app en el móvil |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Iconos de la app |
| `firestore.rules` | Reglas de seguridad (se pegan en la consola de Firebase) |
| `README.md` | Esta guía |

---

## Paso 1 · Crear el proyecto en Firebase

1. Entra en <https://console.firebase.google.com> con tu cuenta de Google.
2. **Crear un proyecto** → nombre, por ejemplo `mi-despensa` → puedes desactivar Google Analytics → **Crear**.

## Paso 2 · Activar el inicio de sesión con Google

1. Menú lateral: **Compilación → Authentication → Comenzar**.
2. Pestaña **Método de inicio de sesión** → **Google** → **Habilitar** → elige tu correo de asistencia → **Guardar**.
3. Pestaña **Configuración → Dominios autorizados → Agregar dominio** → escribe `TU-USUARIO.github.io` (tu usuario de GitHub, sin `https://` ni carpetas).

## Paso 3 · Crear la base de datos Firestore

1. Menú lateral: **Compilación → Firestore Database → Crear base de datos**.
2. Ubicación: **eur3 (europe-west)** o `europe-southwest1` (Madrid). No se puede cambiar después.
3. Empieza en **modo de producción** → **Crear**.
4. Pestaña **Reglas**: borra lo que haya y pega el contenido de `firestore.rules`.
5. Cambia los dos correos de ejemplo por los vuestros (las cuentas de Google con las que vais a entrar). Puedes añadir más separándolos por comas.
6. **Publicar**.

## Paso 4 · Copiar la configuración de Firebase

1. Icono ⚙️ (arriba a la izquierda) → **Configuración del proyecto**.
2. En **Tus apps**, pulsa el icono **`</>`** (Web) → apodo `despensa` → **Registrar app** (no hace falta Firebase Hosting).
3. Copia el bloque `const firebaseConfig = { ... }`.

## Paso 5 · Pegar la configuración en `index.html`

Abre `index.html` y busca, al principio del `<script>`:

```js
const FIREBASE_CONFIG = null;
```

Sustitúyelo por tus datos (fíjate en que el nombre es `FIREBASE_CONFIG`):

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "mi-despensa.firebaseapp.com",
  projectId: "mi-despensa",
  storageBucket: "mi-despensa.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

`HOGAR = 'casa'` puede quedarse así: es el nombre del inventario que compartís.

> La `apiKey` de Firebase puede estar en un repositorio público: no es secreta. La seguridad la ponen las reglas de Firestore con la lista de correos.

## Paso 6 · Subirlo a GitHub

1. En <https://github.com> → **New repository** → nombre `despensa` → **Public** → **Create repository**.
2. **uploading an existing file** → arrastra todos los archivos de esta carpeta → **Commit changes**.
3. **Settings → Pages** → *Source*: **Deploy from a branch** → *Branch*: `main` y `/ (root)` → **Save**.
4. En uno o dos minutos estará en `https://TU-USUARIO.github.io/despensa/`.

## Paso 7 · Instalarla en el móvil

1. Abre la dirección anterior y pulsa **Entrar con Google**.
2. iPhone (Safari): **Compartir → Añadir a pantalla de inicio**. Android (Chrome): **⋮ → Instalar aplicación**.
3. Repite en el móvil de tu pareja con su cuenta (tiene que estar en `firestore.rules`).

---

## Cómo funciona

**Inventario**
- Pestañas Todo / Despensa / Nevera / Congelador, buscador y alimentos agrupados por tipo con iconos.
- **Unidad única** (un bote, una botella): botón **Gastado**. **Por cantidad**: botones − y +; con 0 unidades se da por gastado.
- Fecha de **congelación** (congelador) o de **compra** (frescos) y **caducidad**. Avisos si algo caduca en 3 días o lleva más de 3 meses congelado.
- Al gastarse, se añade solo a la lista de la compra (se puede desactivar en cada alimento).
- **Gastados**: botón **No gastado** para recuperarlo y **🧹 Limpiar** para borrar el historial. En la ficha de cada alimento, el estado **En casa / Gastado**.

**Compra**
- Añadir productos con tienda (desplegable). Tocando el nombre se edita producto, cantidad y tienda.
- Tiendas editables en ⚙️ Ajustes (añadir, renombrar, ordenar, borrar).
- Al meter cada cosa en el carro eliges **Despensa, Nevera o Congelador**. **Terminar compra** lo guarda todo en el inventario con la fecha de hoy.

**Deshacer**: casi todas las acciones muestran un aviso con **Deshacer** durante unos segundos.

---

## Datos en Firestore

```
inventario/{HOGAR}/items/{id}
  nombre, zona (despensa|nevera|congelador), categoria, tipo (unico|cantidad),
  cantidad, unidad, cantidadHabitual, caducidad (AAAA-MM-DD|null),
  fechaEntrada (compra o congelación, AAAA-MM-DD|null), tienda,
  alAcabar (bool), estado (disponible|agotado), actualizado

inventario/{HOGAR}/compra/{id}
  nombre, cantidad (texto), tienda, categoria, zona, itemId|null, comprado (bool), creado

inventario/{HOGAR}/ajustes/general
  tiendas (lista ordenada)
```

## Si algo falla

| Problema | Solución |
|---|---|
| Sale *«Tu cuenta no tiene permiso»* | El correo no está en `firestore.rules`, o no has pulsado **Publicar** en las reglas. |
| Error `auth/unauthorized-domain` al entrar | Falta `TU-USUARIO.github.io` en Authentication → Dominios autorizados. |
| Sigue saliendo *«Modo demo»* | No has pegado `FIREBASE_CONFIG` en `index.html`, o GitHub aún muestra la versión anterior (espera un par de minutos y recarga). |
| En iPhone no se abre la ventana de Google | La app cambia sola a inicio de sesión por redirección; vuelve a pulsar **Entrar con Google**. |
| Página en blanco | Revisa que al pegar la configuración no falte una llave `}` o una coma. |
