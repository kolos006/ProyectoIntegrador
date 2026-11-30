# PrestaKey

Aplicación Android para la gestión y el préstamo de llaves de aulas de U-Tad, desarrollada como Proyecto Integrador del Grupo 3.

El objetivo es permitir consultar la disponibilidad de las llaves, identificar cada llave mediante NFC, asociarla a una persona mediante su código de barras y gestionar préstamos, devoluciones e incidencias.

Actualmente, el proyecto combina pantallas de demostración con un flujo implementado de lectura NFC y escaneo de códigos. La gestión completa de los préstamos y la persistencia de los datos están pendientes.

## Estado actual

| Apartado | Implementación actual |
| --- | --- |
| Navegación | Navegación entre las cinco pantallas mediante Navigation Compose y barra inferior. |
| Acceso | Formulario con datos de ejemplo. El botón «Acceder» abre el panel sin validar credenciales. |
| Panel de llaves | Seis tarjetas de ejemplo, contadores y representación visual de los estados. |
| Búsqueda y filtros | Interfaz diseñada; todavía no realiza búsquedas ni filtra el catálogo. |
| Préstamos | Dos tarjetas de ejemplo con información de docentes, asignaturas y horarios. |
| Devoluciones | Botones visibles, sin lógica de devolución. |
| Lectura NFC | Captura del UID de etiquetas mediante el lector NFC del dispositivo. |
| Escaneo de códigos | Apertura del escáner de Google Code Scanner después de detectar una etiqueta NFC. |
| Confirmación | Mensaje temporal con el contenido del código escaneado. Todavía no registra un préstamo. |
| Incidencias | Formulario de demostración, sin edición efectiva ni envío de reportes. |
| Salida | Opción en el menú del usuario que devuelve a la pantalla de acceso. |
| Almacenamiento | Datos de ejemplo en memoria, sin base de datos ni conexión a un backend. |

## Pantallas

### Acceso

Presenta la interfaz de entrada para docentes, con correo, contraseña, opción de recordar sesión y texto de recuperación de contraseña.

Los campos muestran valores de ejemplo. Actualmente no se comprueban las credenciales, no se valida el dominio del correo y no se conserva una sesión de usuario.

### Panel de llaves

Muestra un resumen visual de disponibilidad y seis tarjetas de aulas o espacios:

- Laboratorio Mac.
- Aula B12.
- Plató de Animación.
- Biblioteca Central.
- Sala de Profesores.
- Taller de Robótica.

Incluye los estados disponible, prestada y en revisión. Las tarjetas y los contadores utilizan datos estáticos de la interfaz y todavía no están conectados al repositorio.

### Préstamos

Muestra ejemplos de préstamos con aula, docente, asignatura, hora de recogida y límite de devolución.

Los botones de devolución están preparados visualmente, pero todavía no modifican datos ni cambian el estado de las llaves.

### Lectura NFC y códigos de barras

Implementa el siguiente flujo:

1. El dispositivo detecta una etiqueta NFC.
2. La aplicación obtiene su UID y lo envía a `NfcViewModel`.
3. Al mostrar la pantalla NFC, se abre el escáner de códigos.
4. Se escanea el código de barras de la persona.
5. Aparece el mensaje «Esta llave ha sido prestada a…» con el contenido leído.
6. El mensaje desaparece después de cinco segundos y el estado se reinicia.

Si el escaneo se cancela, falla o devuelve un contenido vacío, se reinicia el flujo.

Esta confirmación es visual: todavía no comprueba que la etiqueta corresponda a una llave del catálogo, no identifica al usuario en una base de datos y no guarda el préstamo.

### Incidencias

Presenta un formulario con llave afectada, tipo de incidencia, asunto, descripción y datos del docente.

La pantalla utiliza valores de ejemplo. La selección, la edición y el envío de incidencias están pendientes de implementación.

## Organización del código

El paquete principal es `com.example.prestakey`.

| Ruta | Contenido |
| --- | --- |
| `MainActivity.kt` | Inicio de la aplicación, configuración del lector NFC y entrega de las etiquetas detectadas. |
| `data/model/` | Modelos y estados del dominio. |
| `data/repository/` | Repositorio en memoria con llaves de ejemplo y búsqueda por UID NFC. |
| `ui/components/` | Barras de navegación, tarjetas auxiliares, indicadores de estado y otros componentes compartidos. |
| `ui/navigation/` | Rutas y grafo de navegación. |
| `ui/screens/auth/` | Pantalla de acceso. |
| `ui/screens/keys/` | Panel de llaves. |
| `ui/screens/loans/` | Pantalla de préstamos. |
| `ui/screens/nfc/` | Pantalla NFC, estado del escaneo y ViewModel. |
| `ui/screens/incidents/` | Formulario de incidencias. |
| `ui/theme/` | Colores, tipografía y tema visual. |
| `app/src/main/res/` | Textos, imágenes, iconos y recursos Android. |

La interfaz está construida con funciones `@Composable`. El flujo NFC utiliza un `ViewModel` y expone su estado mediante `StateFlow`.

La separación entre interfaz, estado y datos está iniciada. El resto de las pantallas todavía utiliza principalmente contenido estático.

## Modelos y repositorio

Actualmente están definidos:

- `KeyItem`: identificador de la llave, código y nombre del aula, UID NFC, estado, ubicación y descripción.
- `KeyStatus`: estados `AVAILABLE`, `BORROWED` e `IN_REVIEW`.

Los archivos `TeacherUser.kt`, `Loan.kt`, `Incident.kt` e `IncidentType.kt` contienen comentarios con la estructura prevista, pero sus tipos todavía no están implementados.

`PrestaKeyRepository` contiene seis llaves de ejemplo y expone el catálogo mediante `StateFlow`. También dispone del método `findKeyByNfcTag`, que busca una llave ignorando mayúsculas, minúsculas y separadores de dos puntos.

El repositorio todavía no está conectado a las pantallas ni al flujo de préstamo por NFC.

## Tecnologías y configuración

| Elemento | Configuración del repositorio |
| --- | --- |
| Lenguaje | Kotlin |
| Interfaz | Jetpack Compose y Material 3 |
| Navegación | Navigation Compose |
| Estado del flujo NFC | ViewModel y StateFlow |
| Lectura NFC | API `NfcAdapter` de Android |
| Escaneo de códigos | Google Code Scanner |
| Compilación | Gradle con Kotlin DSL y catálogo de versiones |
| Android Gradle Plugin | 9.5.1 |
| Gradle Wrapper | 9.8.2 |
| Plugin de Compose | 2.2.10 |
| SDK mínimo | 24 — Android 7.0 |
| SDK de compilación y destino | 37 |
| JVM del daemon de Gradle | Java 25 |
| Compatibilidad del código Java | Java 11 |

## Preparación y ejecución

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/Md0609/ProyectoIntegrador.git
   cd ProyectoIntegrador
   ```

2. Abrir la carpeta raíz en una versión de Android Studio compatible con la configuración del proyecto.

3. Instalar Android SDK 37 y configurar la JVM de Gradle de acuerdo con `gradle/gradle-daemon-jvm.properties`, que especifica Java 25.

4. Comprobar que `sdk.dir` en `local.properties` apunta al SDK Android del equipo local.

5. Sincronizar Gradle y ejecutar el módulo `app` en un emulador o dispositivo compatible.

Para compilar una APK de depuración desde la terminal:

```bash
# macOS / Linux
./gradlew assembleDebug
```

```powershell
# Windows
.\gradlew.bat assembleDebug
```

La APK se genera en:

```text
app/build/outputs/apk/debug/app-debug.apk
```

### Prueba del flujo NFC

Para probar el flujo completo se necesita:

- Un dispositivo Android con NFC disponible y activado.
- Una etiqueta NFC compatible.
- Cámara operativa.
- Google Play Services con el componente de escaneo disponible.
- Un código de barras o QR con contenido legible.

El manifiesto declara NFC y cámara como características opcionales, por lo que no se exige su presencia para instalar la aplicación.

## Trabajo pendiente

- Implementar autenticación y gestión de sesión.
- Conectar el catálogo, los contadores, la búsqueda y los filtros al repositorio.
- Completar los modelos de usuarios, préstamos e incidencias.
- Relacionar el UID NFC con una llave registrada y el código escaneado con una persona.
- Registrar préstamos y devoluciones, actualizando la disponibilidad.
- Habilitar la edición y el envío de incidencias.
- Incorporar almacenamiento persistente.
- Añadir pruebas específicas de los flujos de la aplicación.
