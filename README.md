# GeoTaxi — App Android (Kotlin + Jetpack Compose)

Proyecto generado a partir de las especificaciones de **UAJMS 2026 – Proyecto GeoTaxi basado en GPS**,
implementando las 13 pantallas descritas en el documento con una interfaz moderna (Material 3).

## Requisitos

- **Android Studio Otter | 2025.2.1** (o superior)
- JDK 17 (incluido en Android Studio)
- Conexión a internet la primera vez que se abre el proyecto (para que Gradle descargue dependencias)

## Cómo abrir el proyecto

1. Descomprime el archivo `GeoTaxi.zip`.
2. En Android Studio: **File → Open...** y selecciona la carpeta `GeoTaxi`.
3. Espera a que termine el **Gradle Sync** (barra inferior). Si Android Studio pide actualizar el
   Gradle Wrapper, acepta — el proyecto ya trae `gradle-wrapper.jar` apuntando a Gradle 8.9,
   compatible con AGP 8.7.3 / Kotlin 2.0.21 / compileSdk 35.
4. Ejecuta la app con el botón ▶ (Run 'app') sobre un emulador o dispositivo físico con **Android 8.0 (API 26)** o superior.

## Configuración del backend

El registro universitario (`regUniversitario`) y la URL base del API están definidos como
`buildConfigField` en `app/build.gradle.kts`:

```kotlin
buildConfigField("int", "REG_UNIVERSITARIO", "111")
buildConfigField("String", "BASE_URL", "\"https://tallerweb.uajms.edu.bo/api/v2/\"")
```

Cambia el `111` por tu registro universitario asignado por el docente, y reconstruye el proyecto
(`Build → Rebuild Project`) para que `BuildConfig` se regenere.

## Estructura del proyecto

```
app/src/main/java/com/uajms/geotaxi/
 ├─ data/                  → Modelos, ApiService (Retrofit), Repository
 ├─ ui/theme/               → Colores, tipografía y tema Material 3
 ├─ ui/components/          → Componentes reutilizables (botones, campos, banner de mensajes, mapa OSM)
 ├─ ui/navigation/          → Rutas y NavHost (Jetpack Navigation Compose)
 ├─ ui/screens/             → Las 13 pantallas del proyecto + sus ViewModels
 ├─ MainActivity.kt
 └─ GeoTaxiApp.kt           → Inicializa osmdroid (mapas OpenStreetMap)
```

## Pantallas implementadas (mapeo 1:1 con el PDF)

| # | Pantalla | Endpoint |
|---|----------|----------|
| Menú | Menú Principal | — |
| 1 | Lista Conductores de Taxi | `GET /driver/{regUniversitario}` |
| 2 | Lista Conductores sin Taxi | `GET /driver/sinvehicle/{regUniversitario}` |
| 3 | Adicionar nuevo Conductor | `POST /driver` |
| 4 | Modificar Datos del Conductor | `GET /driver/id/{id}` + `PUT /driver/{id}` |
| 5 | Eliminar Conductor | `DELETE /driver/{id}` |
| 6 | Habilitar Conductor | `DELETE /driver/{id}` (ver nota en `ApiService.kt`) |
| 7 | Lista datos de Taxis y conductores | `GET /vehicle` |
| 8 | Ubicación de Taxis y conductores Libres | `GET /vehicle` (mapa OSM) |
| 9 | Ubicar a un Taxi Libre | `GET /vehicle/{id}` (mapa OSM) |
| 10 | Adicionar datos Taxi con su conductor | `POST /vehicle` |
| 11 | Modificar datos Taxi con su conductor | `GET /vehicle/{id}` + `PUT /vehicle/{id}` |
| 12 | Asignar Cliente a un Taxi | `PUT /vehicle/busy/{id}` |
| 13 | Marcar Taxi como Libre | `POST /vehicle/location/{id}` (usa GPS del dispositivo) |

## Notas importantes

- **Restricción "sin hard-coding" (punto 7-b del PDF):** todos los mensajes de éxito/error que ve el
  usuario (`ServerMessageBanner`) provienen del campo `message` de la respuesta del backend — no hay
  textos fijos en el código para esos casos.
- **Validaciones (punto 7-a):** los botones de guardar/modificar permanecen deshabilitados hasta que
  los campos obligatorios estén completos.
- **Pantallas #5 y #6 (Eliminar / Habilitar Conductor):** en el PDF ambas capturas muestran la misma
  petición `DELETE /driver/{id}?regUniversitario=...`, solo cambia el mensaje. Se replicó tal cual;
  si tu backend real usa una ruta distinta para habilitar, ajústala en `ApiService.kt` (está señalado
  con un comentario).
- **Mapas:** se usa `osmdroid` con `AndroidView` dentro de Compose, tal como pide la sección 4 del PDF
  (sin costos de licenciamiento, tiles de OpenStreetMap).
- **Permisos:** la app solicita `ACCESS_FINE_LOCATION` en tiempo de ejecución únicamente en la
  pantalla "Marcar Taxi como Libre" (Taxista), donde se necesita la posición GPS del chofer.

## Modificar el código (defensa del proyecto)

Todas las pantallas siguen el mismo patrón: un `ViewModel` (`DriverViewModel` / `VehicleViewModel`)
expone estado con `mutableStateOf`, y las funciones llaman al `GeoTaxiRepository`, que a su vez llama
a `ApiService` (Retrofit). Para modificar validaciones, campos o el flujo de una pantalla, edita
directamente el archivo `.kt` correspondiente dentro de `ui/screens/`.
