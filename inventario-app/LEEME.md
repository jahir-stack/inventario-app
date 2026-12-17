# Inventario (Capacitor)

## Opción A: APK en la nube (sin instalar nada)
1. Crea un repositorio en GitHub y sube TODO el contenido de esta carpeta (incluida .github).
2. Pestaña Actions > "Build APK" (corre solo al subir; o "Run workflow").
3. Al terminar, descarga el artefacto "inventario-apk" -> contiene app-debug.apk.
4. Pásalo al celular e instálalo (permite "instalar apps de orígenes desconocidos").

## Opción B: en tu PC (Node 18+, Java 17, Android Studio/SDK)
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug      (en Windows: gradlew.bat assembleDebug)
APK: android/app/build/outputs/apk/debug/app-debug.apk
