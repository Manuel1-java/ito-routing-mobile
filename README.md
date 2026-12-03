# ITO Routing Mobile (Android)

Aplicación móvil híbrida para navegación peatonal y accesible dentro del campus del **Instituto Tecnológico de Oaxaca (ITO)**, compilada para Android mediante **Capacitor** y **Gradle CLI**.

## Características principales
- **Mapa interactivo multinivel:** Visualización de edificios, aulas (`PB`, `P1`, `P2`) y trazado de rutas en 2D/3D.
- **Ruteo peatonal y accesible:** Cálculo de rutas óptimas evitando escaleras cuando se activa el modo de accesibilidad.
- **Guía paso a paso con GPS:** Seguimiento en tiempo real con detección de desvíos y recálculo automático.
- **Modo Offline (IndexedDB):** Sincronización versionada de edificios, salones y tramos de ruta mediante `campusSync.js` para operar sin conexión.
- **Eventos y puntos de interés:** Consulta de eventos por edificio/salón y guardado de ubicaciones personales.

## Requisitos de compilación
- Node.js 18+
- JDK 17 o 21 y Android SDK (`ANDROID_HOME` configurado)

## Instalación y compilación del APK (CLI)

1. Instalar dependencias y configurar variables de entorno:

    cp .env.example .env
    npm install

2. Compilar el bundle web y sincronizar con el proyecto nativo de Android:

    npm run build
    npx cap sync android

3. Generar el APK de depuración mediante Gradle:

    cd android
    chmod +x gradlew
    ./gradlew assembleDebug

El instalador generado quedará en `android/app/build/outputs/apk/debug/app-debug.apk`.
