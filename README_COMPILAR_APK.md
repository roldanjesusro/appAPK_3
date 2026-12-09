# Forest Studio Wallpaper (Android 4.0.4 / API 15)

Proyecto nativo optimizado para **Samsung Galaxy Tab 10.1 (Android 4.0.4, Tegra 2, 1 GB RAM)**.

## Opción 1 (Más rápida, sin instalar Android Studio): Compilar .apk gratis en GitHub
1. Descomprime este `.zip`.
2. Crea un repositorio nuevo en GitHub (puede ser privado) y sube todo el contenido de la carpeta (incluyendo la carpeta oculta `.github`).
3. Ve a la pestaña **Actions → Build Android APK → Run workflow** (o se ejecuta solo al subir archivos).
4. En ~1–2 minutos descarga el archivo **ForestStudioWallpaper-Android4-apk** con tu `app-debug.apk` listo para instalar en la tablet.

## Opción 2: Con Android Studio (en tu PC)
1. Descomprime este `.zip` y ábrelo en **Android Studio** (**File → Open**).
2. Ve a **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. El `.apk` se generará en `app/build/outputs/apk/debug/app-debug.apk`.

## Instalar en tu Samsung Galaxy Tab 10.1
1. Activa **Ajustes → Seguridad → Orígenes desconocidos** en la tablet.
2. Copia `app-debug.apk` por USB y ábrelo en la tablet (o usa `adb install -r app-debug.apk`).
3. Mantén pulsado el escritorio → **Fondos de pantalla → Fondos animados → Forest Studio Wallpaper**.
4. Toca **Ajustes** para cambiar entre **Por capas (Clásico)** y **Archivo GIF único**.
