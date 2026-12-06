# Subway Jairo → APK

Proyecto Capacitor con el juego (`www/index.html`, versión v14 online).

## Opción A · Sin instalar nada (recomendada)
1. Crea un repositorio en GitHub y sube **todo el contenido de esta carpeta** (incluida `.github`).
2. Ve a la pestaña **Actions → Build APK → Run workflow** (o simplemente haz push).
3. Al terminar (~5 min), abre la ejecución y descarga **subway-jairo-apk** → dentro está `app-debug.apk`.
4. Pásalo al celular e instálalo (permite "instalar apps de orígenes desconocidos").

## Opción B · En tu PC
Requisitos: Node 18+, Java 17 y Android SDK (o Android Studio).
```
npm install
node scripts/vendor.js
npx cap add android
node scripts/patch-android.js
npx cap sync android
cd android && ./gradlew assembleDebug
```
APK en `android/app/build/outputs/apk/debug/app-debug.apk`.
(Con Android Studio: `npx cap open android` → Build → Build APK(s).)

## Notas
- El APK sale firmado con la llave de **debug**: sirve para instalar directo, pero no para subir a Play Store (para eso hay que firmarlo con tu propia llave).
- El modo online usa brokers MQTT públicos, así que necesita internet.
- Las voces (`voices/*.mp3`) no estaban incluidas; si las tienes, ponlas en `www/voices/` y se empaquetan.
