# STALL VPN 0.4.1

Proyecto fuente Android en Kotlin. Esta entrega corrige el flujo de autorización: tanto el botón de activar como el de guardar/reiniciar solicitan primero el permiso del sistema para crear el perfil VPN.

## Funciones
- Perfil VPN local mediante `VpnService`.
- Filtro DNS para consultas IPv4/UDP.
- Lista de dominios bloqueados, incluyendo subdominios.
- Selección de aplicaciones que se enrutan por el perfil. Si no se selecciona ninguna, Android enruta todas las aplicaciones por el perfil.
- Registro local de actividad y contadores.

## Límites importantes
- Solo procesa DNS IPv4/UDP; no procesa DNS sobre TCP, IPv6, DoH ni DoT.
- No inspecciona HTTPS, no oculta ni cambia la IP pública y no ofrece un servidor VPN remoto.
- El DNS permitido se consulta a Cloudflare (`1.1.1.1`).
- Aplicaciones con DNS cifrado propio pueden evitar el filtro.
- El código todavía requiere compilación y pruebas en un dispositivo real antes de considerarse apto para uso diario.

## Requisitos de compilación
- Android Studio reciente.
- JDK 17.
- Android SDK Platform 35 y Build Tools instalados desde SDK Manager.
- Conexión a internet para que Gradle descargue Android Gradle Plugin 8.7.3 y Kotlin 2.0.21.

## Generar APK
1. Descomprime el ZIP y abre la carpeta `STALL_VPN_0_4` en Android Studio.
2. Espera a que termine la sincronización de Gradle.
3. Selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Android Studio generará el APK de depuración en `app/build/outputs/apk/debug/app-debug.apk`.
5. Instala el APK en Android 8.0 o posterior y acepta el diálogo del sistema para crear la conexión VPN.

Si la sincronización o compilación falla, revisa el mensaje de Gradle y las versiones de JDK/SDK. Para detener el filtro, usa el botón **DETENER VPN** o desconecta el perfil desde Ajustes > VPN.
