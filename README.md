# Universal Auto Launcher (UAL) — prototipo 0.1.0

## Funciones
- Lista las aplicaciones que exponen una actividad de inicio de Android.
- Busca por nombre o identificador de paquete.
- Abre la aplicación seleccionada.
- No requiere root.

## Limitación importante
Esta versión funciona como lanzador dentro del teléfono. **No se integra como lanzador universal en Android Auto**: Android Auto no ofrece una API pública para mostrar o iniciar arbitrariamente cualquier aplicación del teléfono. Las categorías de aplicaciones para coche están restringidas por Google.

## Requisitos
- Android Studio reciente
- JDK 17
- Android SDK Platform 35

## Compilación local
Ejecuta `gradle assembleDebug` desde la carpeta del proyecto. La APK de depuración se genera en `app/build/outputs/apk/debug/app-debug.apk`.

## Privacidad
El manifiesto declara `QUERY_ALL_PACKAGES` para enumerar aplicaciones. Google Play restringe este permiso y puede exigir justificación. Esta compilación está destinada a pruebas/instalación directa, no es una publicación aprobada por Google Play.
