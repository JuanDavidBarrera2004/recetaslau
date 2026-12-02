# RecetasLau: cómo convertirlo en app de iPhone y Android

La app está hecha con tecnología web (carpeta `www/`) y se empaqueta como app nativa con **Capacitor**. Con el mismo código salen las dos versiones: la de Play Store y la de App Store.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `www/index.html` | La app completa |
| `www/manifest.json`, `www/sw.js` | Permiten instalarla desde el navegador y usarla sin internet |
| `capacitor.config.json` | Nombre de la app e identificador para las tiendas |
| `package.json` | Lista de dependencias de Capacitor |
| `resources/icon.png`, `resources/splash.png` | Ícono (1024×1024) y pantalla de inicio |

## Antes de empezar: cambia el nombre y el identificador

En `capacitor.config.json`:
- `appName`: el nombre que verán los usuarios debajo del ícono.
- `appId`: un identificador único al revés de un dominio, por ejemplo `com.recetaslau.app` (ya viene puesto así; cámbialo si prefieres otro). **Después de publicar ya no se puede cambiar.**

## Lo que necesitas

- **Node.js** (versión LTS) → nodejs.org
- **Android:** Android Studio (Windows, Mac o Linux) y una cuenta de Google Play Console (tiene un pago único de registro).
- **iPhone:** un **Mac** con Xcode y una cuenta del Apple Developer Program (suscripción anual). Sin un Mac no se puede compilar para iOS; si no tienes uno, puedes usar un servicio de compilación en la nube como Ionic Appflow o Codemagic.

Consulta los precios actuales en la página de cada tienda.

## Paso 1: instalar las dependencias

Abre una terminal en esta carpeta y ejecuta:

```bash
npm install
npx cap add android
npx cap add ios        # solo en Mac
npm run assets         # genera los íconos y la pantalla de inicio en todos los tamaños
npx cap sync
```

## Paso 2: Android (Play Store)

```bash
npx cap open android
```

1. Se abre Android Studio. Espera a que termine de sincronizar (la barra de abajo).
2. Para probarla: conecta tu celular con la depuración USB activada y pulsa ▶ Run.
3. Para publicarla: **Build → Generate Signed App Bundle / APK → Android App Bundle**. Crea una llave de firma (keystore) y **guárdala muy bien junto con su contraseña**: sin ella no podrás publicar actualizaciones.
4. Se genera un archivo `.aab`. Súbelo en play.google.com/console → Crear app → Producción (o primero a Prueba interna).

## Paso 3: iPhone (App Store)

```bash
npx cap open ios
```

1. Se abre Xcode. Selecciona el proyecto **App** → pestaña **Signing & Capabilities** → elige tu equipo (Team) de Apple Developer.
2. Para probarla: conecta tu iPhone y pulsa ▶.
3. Para publicarla: elige **Any iOS Device** como destino → **Product → Archive** → **Distribute App → App Store Connect**.
4. En appstoreconnect.apple.com completa la ficha (capturas, descripción, política de privacidad) y envíala a revisión. Puedes probarla antes con TestFlight.

## Lo que piden las tiendas en la ficha

- Capturas de pantalla del celular (puedes tomarlas del emulador).
- Descripción corta y larga, categoría (**Comida y bebida**), ícono.
- **Política de privacidad** (una URL). Esta app guarda todo en el teléfono y no envía datos a ningún servidor, así que la política puede ser corta: decirlo tal cual.
- En Play Console, el formulario de **Seguridad de los datos**: responde que la app no recopila ni comparte datos.

## Cada vez que cambies la app

Edita `www/index.html` y luego:

```bash
npx cap sync
```

Sube el número de versión (en Android Studio: `versionCode` y `versionName` en `android/app/build.gradle`; en Xcode: *Version* y *Build*) y vuelve a generar el paquete.

## Opción sin tiendas (gratis e inmediata)

Sube la carpeta `www/` a cualquier hosting con HTTPS (Netlify, Cloudflare Pages, GitHub Pages). Desde el celular:
- **iPhone:** ábrela en Safari → Compartir → *Agregar a pantalla de inicio*.
- **Android:** ábrela en Chrome → menú ⋮ → *Instalar app*.

Queda con su ícono y funciona sin internet, aunque no aparece en las tiendas.

## Ideas para la versión 2

- Cuentas de usuario y sincronización en la nube (por ejemplo con Firebase o Supabase) para tener las recetas en varios dispositivos.
- Compartir con el menú nativo del teléfono (`@capacitor/share`).
- Temporizadores en los pasos del modo cocina.
- Importar recetas desde un enlace de una página web.
