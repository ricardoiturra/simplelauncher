# SimpleLauncher

Launcher Android de pantalla completa con fondo de imagen, color o web.
Desliza hacia arriba para abrir las apps y hacia abajo para mostrar las
notificaciones. El menú permite organizar apps por categorías y favoritos.

Descarga el APK firmado desde [Releases](../../releases/latest). Requiere
Android 8.0 o posterior. Para usarlo como inicio, selecciónalo en los ajustes
de apps predeterminadas de Android.

## Caso de uso en TCL 9469X y MLAB 9339

### 1. Instalar el APK

1. Descarga `SimpleLauncher-1.0.0.apk` desde [la versión 1.0.0](../../releases/tag/v1.0.0).
2. Activa **Depuración USB** en las opciones de desarrollador, conecta ambos
   dispositivos y acepta la autorización de depuración que aparezca en pantalla.
3. Desde la carpeta donde guardaste el APK, ejecuta:

   ```bash
   adb devices -l
   adb -s SERIAL_TCL install -r SimpleLauncher-1.0.0.apk
   adb -s SERIAL_MLAB install -r SimpleLauncher-1.0.0.apk
   ```

   Reemplaza `SERIAL_TCL` y `SERIAL_MLAB` por los seriales que muestra
   `adb devices -l`. Identifica cada equipo por su modelo, `9469X` o
   `MLAB_9339`. ADB debe mostrar `Success` en ambos. La opción `-r`
   permite actualizar una instalación con la misma firma sin borrar sus datos.

4. En cada dispositivo abre **Ajustes → Apps → SimpleLauncher** para confirmar
   que está instalado. Estas capturas muestran la ficha real tras la instalación.

| TCL 9469X | MLAB 9339 |
| --- | --- |
| <img src="docs/tcl-instalado.png" width="300" alt="Ficha de SimpleLauncher instalado en la TCL"> | <img src="docs/mlab-instalado.png" width="300" alt="Ficha de SimpleLauncher instalado en el MLAB"> |

### 2. Elegir SimpleLauncher como inicio del sistema

1. Abre **Ajustes → Apps → Apps predeterminadas → App de inicio**. El nombre
   exacto del menú puede variar. Si no lo encuentras, ábrelo directamente con
   `adb -s SERIAL shell am start -a android.settings.HOME_SETTINGS`.
2. Selecciona **SimpleLauncher** en la lista. En la TCL aparece junto a
   **Pantalla de aplicaciones** y en el MLAB junto a **Quickstep**.
3. Pulsa **Inicio** para abrir SimpleLauncher. Desliza hacia arriba desde el
   borde inferior para abrir el menú de apps.

| TCL 9469X | MLAB 9339 |
| --- | --- |
| <img src="docs/tcl-inicio.png" width="300" alt="SimpleLauncher seleccionado como app de inicio de la TCL"> | <img src="docs/mlab-inicio.png" width="300" alt="SimpleLauncher seleccionado como app de inicio del MLAB"> |

Para volver al launcher del fabricante, abre el mismo menú y selecciona
**Pantalla de aplicaciones** en la TCL o **Quickstep** en el MLAB.
