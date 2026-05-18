# Sprint 2 (Semanas 5-6)

## Objetivo del sprint

Extender la aplicacion con HU03, HU04 y HU05 manteniendo consistencia arquitectonica y cobertura de pruebas.
## Reflexion de la Estimacion Iteracion 1
[Reflexion de la Estimacion Iteracion 1](Sprint‐1#reflexion-sobre-la-estimacion-de-la-iteracion-1)
## Historias de usuario comprometidas

- HU03 - Consultar listado de artistas.
- HU04 - Consultar detalle de artista.
- HU05 - Consultar listado de coleccionistas.

| HU | Historia | Puntos |
|---|---|---:|
| HU03 | Consultar listado de artistas | 3 |
| HU04 | Consultar detalle de artista | 5 |
| HU05 | Consultar listado de coleccionistas | 5 |

## Seccion por criterios de calificacion

### 1) Practicas agiles

- Seguimiento por sprint y asignacion de HU por responsables.
- Evidencias de reuniones y decisiones: consolidar en esta pagina durante la iteracion.

### 2) Documentacion

- Arquitectura transversal: [Arquitectura](./Arquitectura.md).
- Estrategia de pruebas del sprint: definida en esta pagina.

### 3) Diseno y construccion

- Mantener consistencia MVVM + Repository + Service Adapter.
- Endpoints objetivo:
  - `GET /musicians`
  - `GET /musicians/{id}`
  - `GET /collectors`

### 4) Calidad

- Exigir pruebas unitarias por ViewModel/Repository.
- Exigir E2E para navegacion lista -> detalle.

## Estrategia de pruebas (Sprint 2)

- Unitarias:
  - transformaciones y mappers de artista/coleccionista
  - manejo de errores en repositorios
- E2E:
  - navegacion lista artistas -> detalle artista
  - navegacion lista coleccionistas -> detalle coleccionista

## HU03 - Consultar listado de artistas

| Campo | Detalle |
|---|---|
| ID | HU03 |
| Sprint | Sprint 2 |
| Story points | 3 |
| Prioridad | Media-alta |
| Endpoint | `GET /musicians` |
| Tipo | Lectura |

### Criterios de aceptacion

- Lista de artistas con foto y descripcion breve.
- Indicador de carga y manejo de error.
- Navegacion a HU04 al tocar un artista.
- Soporte de scroll sin perder estado.

### Tareas tecnicas

| Capa | Tarea |
|---|---|
| Modelo | Crear `Artist` con `id`, `name`, `image`, `description`, `birthDate` |
| Red | `getArtists()` en `VinylsApiService` (`GET /musicians`) |
| Repositorio | `ArtistRepository.getArtists()` con cache local |
| ViewModel | `ArtistViewModel` con estados de carga y error |
| UI | `ArtistsFragment` + `RecyclerView` + `ArtistAdapter` |
| Pruebas | Espresso: lista visible, scroll y navegacion a detalle |

### Diseno visual (evidencia)

![HU03 diseno](https://github.com/user-attachments/assets/9906b547-d613-4390-8d39-0302302c0519)

### Notas

- Cargar imagen desde `image` usando Glide/Coil.
- Si no hay imagen, mostrar avatar por defecto.

## HU04 - Consultar detalle de artista

| Campo | Detalle |
|---|---|
| ID | HU04 |
| Sprint | Sprint 2 |
| Story points | 5 |
| Prioridad | Media-alta |
| Endpoint | `GET /musicians/{id}` |
| Tipo | Lectura |

### Criterios de aceptacion

- Mostrar foto, nombre, biografia y fecha nacimiento.
- Mostrar albumes asociados.
- Navegar a detalle de album (HU02) desde un album del artista.
- Mostrar manejo de carga y error sin crash.

### Tareas tecnicas

| Capa | Tarea |
|---|---|
| Modelo | Extender `Artist` con `albums: List<Album>` |
| Red | `getArtist(id)` en `VinylsApiService` |
| Repositorio | `ArtistRepository.getArtist(id)` |
| ViewModel | `ArtistDetailViewModel` con `LiveData<Artist>` |
| UI | `ArtistDetailFragment` con biografia y lista de albumes |
| Pruebas | Espresso: detalle visible y navegacion a HU02 |

### Diseno visual (evidencia)

![HU04 diseno](https://github.com/user-attachments/assets/0fa6d8f0-8254-44da-b6ac-b75a1254f50c)

### Notas

- Recibir `artistId` por argumentos de navegacion.
- Renderizar albumes en lista compacta.

## HU05 - Consultar listado de coleccionistas

| Campo | Detalle |
|---|---|
| ID | HU05 |
| Sprint | Sprint 2 |
| Story points | 5 |
| Prioridad | Media |
| Endpoint | `GET /collectors` |
| Tipo | Lectura |

### Criterios de aceptacion

- Lista con nombre, email y resumen.
- Indicador de carga y error.
- Navegacion a HU06.
- Soporte de scroll y regreso sin perder contexto.

### Tareas tecnicas

| Capa | Tarea |
|---|---|
| Modelo | Crear `Collector` con `id`, `name`, `telephone`, `email` |
| Red | `getCollectors()` en `VinylsApiService` (`GET /collectors`) |
| Repositorio | `CollectorRepository.getCollectors()` con cache local |
| ViewModel | `CollectorViewModel` con estado de carga/error |
| UI | `CollectorsFragment` + `RecyclerView` + `CollectorAdapter` |
| Pruebas | Espresso: listado visible, scroll y navegacion |

### Diseno visual (evidencia)

![HU05 diseno](https://github.com/user-attachments/assets/dd7539c7-9607-4870-be2d-17a939c601ca)

### Notas

- Mostrar avatar con iniciales si no hay imagen.
- Incluir dato secundario (email o cantidad de albumes).

## Estado por HU (Sprint 2)

| HU | Semana 1 | Semana 2 |
|---|---|---|
| HU03 | Completada | Completada |
| HU04 | Completada | Completada |
| HU05 | Completada | Completada |

---

## Grafica de velocidad (iteracion 1)

La grafica muestra los puntos de historia comprometidos y completados por sprint acumulando las dos iteraciones.

```mermaid
xychart-beta
    title "Velocidad del equipo por sprint"
    x-axis ["Sprint 1 (sem 3-4)", "Sprint 2 (sem 5-6)"]
    y-axis "Story Points" 0 --> 15
    bar [8, 13]
    line [8, 13]
```

| Sprint | HU cubiertas | Puntos comprometidos | Puntos completados | Velocidad |
|--------|-------------|--------------------:|------------------:|----------:|
| Sprint 1 (sem 3-4) | HU01, HU02 | 8 | 8 | **8** |
| Sprint 2 (sem 5-6) | HU03, HU04, HU05 | 13 | 13 | **13** |
| **Promedio acumulado** | | | | **10.5** |

> La velocidad aumento un **62 %** entre sprints al eliminar el costo de setup inicial de la arquitectura.

---

## Manejo de recursos (requisito iteracion 2)

### Tecnicas aplicadas por HU

| Tecnica | HU aplicada | Detalle |
|---------|------------|---------|
| Corrutinas (`viewModelScope.launch`) | HU01–HU05 | Todas las llamadas de red corren en hilo IO, nunca en el hilo principal. Evita ANRs. |
| Cache en memoria | HU05 (CollectorRepository) | Lista de coleccionistas se guarda en `var cache: List<Collector>?`. Segunda visita no hace peticion de red. |
| `ListAdapter` + `DiffUtil` | HU03, HU05 | `ArtistAdapter` y `CollectorAdapter` usan `DiffUtil.ItemCallback` para actualizar solo los items que cambian, reduciendo re-renders. |
| Glide para imagenes | HU03, HU04 | Carga asincrona con placeholder y cache de disco/memoria integrados. |
| View Binding con null en `onDestroyView` | HU01–HU05 | `_b = null` en cada fragment libera la referencia al binding evitando memory leaks. |
| DTO + Mapper | HU03, HU04 | `ArtistDto` separa el modelo de red del modelo de dominio. El mapper `toArtist()` hace la transformacion fuera del hilo principal. |

### Problemas de rendimiento identificados y estado

| Problema | Archivo | Impacto | Herramienta | Estado |
|----------|---------|---------|-------------|--------|
| `NetworkModule.api` recrea `OkHttpClient` y `Retrofit` en cada llamada | `NetworkModule.kt` | Multiples instancias vivas en heap | Memory Profiler | ✅ Corregido |
| `HttpLoggingInterceptor.Level.BODY` sin condicion de debug | `NetworkModule.kt` | Loggea cuerpo completo de cada respuesta en produccion | SonarQube / Lint | ✅ Corregido |
| Sin cache en `ArtistRepository` | `ArtistRepository.kt` | Peticion de red en cada navegacion a lista/detalle de artista | Network Inspector | ✅ Corregido |
| `getAlbumsByArtist()` descarga todos los albums para filtrar en cliente | `ArtistRepository.kt` | Peticion de red completa en cada visita al detalle de artista | Network Inspector | ✅ Corregido |
| `Log.d()` con datos en produccion (4 ocurrencias) | `ArtistRepository.kt`, `ArtistDetailFragment.kt` | CPU overhead + expone datos en logcat | SonarQube | ✅ Corregido |

### Microoptimizaciones aplicadas

#### Fix A — NetworkModule singleton (`fix/network-module-singleton`)

**Problema:** `val api: VinylsApiService get() { ... }` creaba una nueva instancia de `OkHttpClient` y `Retrofit` en cada acceso, generando objetos innecesarios en el heap.

**Solucion:**

```kotlin
// ANTES — nueva instancia en cada llamada
val api: VinylsApiService
    get() {
        val client = OkHttpClient.Builder()...build()   // nueva instancia
        return Retrofit.Builder()...build().create(...) // nueva instancia
    }

// DESPUES — singleton con lazy, una sola instancia en toda la app
private val client: OkHttpClient by lazy {
    OkHttpClient.Builder()
        .connectTimeout(30, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .addInterceptor(HttpLoggingInterceptor().apply {
            level = if (BuildConfig.DEBUG) Level.BASIC else Level.NONE
        })
        .build()
}

private val productionApi: VinylsApiService by lazy { buildApi(DEFAULT_BASE_URL) }

@Volatile private var testingApi: VinylsApiService? = null

val api: VinylsApiService
    get() = testingApi ?: productionApi  // tests usan testingApi, produccion usa productionApi
```

**Impacto:** Elimina overhead de memoria y CPU. `OkHttpClient` y `Retrofit` se crean una unica vez. Compatible con `MockServerRule` de los tests de integracion.

**Cambio adicional:** `HttpLoggingInterceptor.Level.BODY` → `Level.BASIC` en debug y `Level.NONE` en release. Evita serializar el cuerpo completo de cada respuesta HTTP en produccion.

---

#### Fix B — Cache en `ArtistRepository` (`fix/artist-repository-cache`)

**Problema 1:** `getArtists()` y `getArtist(id)` hacian una peticion de red nueva en cada navegacion.

**Problema 2:** `getAlbumsByArtist()` descargaba **todo el catalogo de albums** via `GET /albums` para luego filtrar en cliente, en cada visita al detalle de artista.

**Solucion:**

```kotlin
// Cache de lista de artistas
private var cachedArtists: List<Artist>? = null

// Cache por id para detalle
private val artistCache = mutableMapOf<Int, Artist>()

// Cache de albums — evita descargar todo el catalogo en cada consulta
private var cachedAlbums: List<Album>? = null

suspend fun getArtists(): List<Artist> {
    return cachedArtists ?: apiProvider().getArtists()
        .map { it.toArtist() }
        .also { cachedArtists = it }  // guarda en cache
}

suspend fun getArtist(id: Int): Artist {
    return artistCache[id] ?: apiProvider().getArtist(id)
        .toArtist()
        .also { artistCache[id] = it }  // guarda en cache por id
}

suspend fun getAlbumsByArtist(artistName: String): List<Album> {
    // reutiliza cachedAlbums — solo descarga la primera vez
    val albums = cachedAlbums ?: apiProvider().getAlbums().also { cachedAlbums = it }
    return albums.filter { album ->
        album.performers.any { it.name.trim().lowercase() == artistName.trim().lowercase() }
    }
}
```

**Impacto:** Segunda visita a lista/detalle de artista → 0 peticiones de red. Visita a detalle de artista con albums → maximo 1 peticion de red adicional (primera vez), luego usa cache.

**Cambio adicional:** Eliminados 4 `Log.d()` de produccion en `ArtistRepository` y `ArtistDetailFragment` (detectados como Security Hotspot en SonarQube).

---

## Analisis estatico con SonarQube
<img width="1205" alt="image" src="https://github.com/user-attachments/assets/5ec9fb25-c071-49fd-bc74-85a443489215" />


### Configuracion

- **Herramienta:** SonarQube Community (instancia local `http://localhost:9000`)
- **Plugin Gradle:** `org.sonarqube` version `3.5.0.2730`
- **Comando de analisis:**

```bash
JAVA_HOME="C:/Program Files/Android/Android Studio/jbr" ./gradlew sonar \
  -Dsonar.projectKey=vinilos-mobiles \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=<token> \
  -Dsonar.projectName=vinilos-mobiles
```

### Metricas generales obtenidas

| Metrica | Valor | Estado |
|---------|-------|--------|
| Bugs | 0 | ✅ |
| Vulnerabilidades | 0 | ✅ |
| Code Smells | 2 | ⚠️ |
| Security Hotspots | 2 | 🔴 Revisar |
| Cobertura de tests | 0.0 % | ❌ Pendiente |
| Duplicacion de codigo | 0.0 % | ✅ |

### Code Smells detectados y corregidos

| Severidad | Regla | Archivo | Linea | Descripcion | Estado |
|-----------|-------|---------|-------|-------------|--------|
| MAJOR | `kotlin:S1172` | `CollectorsFragment.kt` | 32 | Parametro lambda `collector` sin usar — reemplazar por `_` | ✅ Corregido |
| MINOR | `kotlin:S1128` | `CollectorsFragment.kt` | 8 | Import `androidx.navigation.fragment.findNavController` no usado | ✅ Corregido |

**Detalle del fix aplicado** (rama `fix/sonar-code-smells-collectors`):

```kotlin
// ANTES — parametro sin usar y import innecesario
import androidx.navigation.fragment.findNavController  // ← eliminado

adapter = CollectorAdapter { collector ->  // ← 'collector' nunca se usa
    // navegacion comentada
}

// DESPUES — correcto
adapter = CollectorAdapter { _ ->  // ← '_' indica parametro ignorado intencionalmente
    // navegacion comentada — se activara en HU06
}
```

### Security Hotspots detectados

| Probabilidad | Regla | Archivo | Linea | Descripcion | Decision |
|-------------|-------|---------|-------|-------------|----------|
| LOW | `kotlin:S6291` | `UserRole.kt` | 17 | `SharedPreferences` sin cifrado | Won't Fix — solo almacena rol de UI, no datos sensibles |
| LOW | `kotlin:S6291` | `UserRole.kt` | 23 | `SharedPreferences` sin cifrado | Won't Fix — solo almacena rol de UI, no datos sensibles |

**Justificacion Won't Fix:** `RoleManager` persiste unicamente el rol de navegacion (`VISITANTE` / `COLECCIONISTA`). No almacena credenciales, datos personales ni informacion sensible. El uso de `EncryptedSharedPreferences` no aporta valor de seguridad en este contexto.

---

## Suite de pruebas unitarias

Rama: `feat/e2e-hu04-hu05` — commit `f466ff5`

Comando ejecutado:

```bash
JAVA_HOME="C:/Program Files/Android/Android Studio/jbr" \
  ./gradlew testDebugUnitTest --no-daemon
```

Resultado: **BUILD SUCCESSFUL — 29 tests, 0 failures, 0 errors**

### Distribucion de pruebas unitarias

| Clase de test | Tests | Capa | HU cubierta |
|---------------|------:|------|------------|
| `AlbumRepositoryTest` | 3 | Repository | HU01, HU02 |
| `AlbumViewModelTest` | 5 | ViewModel | HU01, HU02 |
| `ArtistRepositoryTest` | 8 | Repository | HU03, HU04 |
| `ArtistViewModelTest` | 7 | ViewModel | HU03, HU04 |
| `CollectorRepositoryTest` | 6 | Repository | HU05 |
| `CollectorViewModelTest` | 6 | ViewModel | HU05 |
| **Total** | **29** | | HU01–HU05 |

### Casos cubiertos por clase

#### `ArtistRepositoryTest` (8 pruebas)

| Test | Escenario |
|------|-----------|
| `getArtists_returnsMappedArtistsFromApi` | Mapeo correcto de `ArtistDto` a modelo de dominio |
| `getArtists_secondCall_returnsCachedResult` | Segunda llamada usa cache — API llamada solo 1 vez |
| `getArtists_afterClearCache_callsApiAgain` | `clearCache()` fuerza nueva peticion a la API |
| `getArtist_returnsMappedArtist` | Mapeo de artista individual con `ArtistDateType` correcto |
| `getArtist_secondCallSameId_returnsCached` | Detalle de artista cacheado por id |
| `getAlbumsByArtist_filtraAlbumsPorNombreDeArtista` | Filtra correctamente albums por nombre de interprete |
| `getAlbumsByArtist_segundaLlamada_reutilizaCacheDeAlbums` | Catalogo de albums descargado solo una vez |
| `getAlbumsByArtist_devuelveListaVacia_cuandoNoHayCoincidencias` | Lista vacia si artista no tiene albums |

#### `ArtistViewModelTest` (7 pruebas)

| Test | Escenario |
|------|-----------|
| `refresh_whenRepositorySucceeds_publishesArtists` | Lista publicada en LiveData al exito |
| `refresh_whenRepositoryFails_publishesErrorAndEmptyList` | Error publicado, lista vacia |
| `refresh_setsLoadingTrueDuringFetch` | `isLoading` transita por `true` durante la carga |
| `fetchArtistDetail_whenSucceeds_publishesArtist` | Detalle de artista publicado |
| `fetchArtistDetail_whenFails_publishesError` | Error publicado al fallar el detalle |
| `fetchArtistAlbums_whenSucceeds_publishesFilteredAlbums` | Albums filtrados publicados correctamente |
| `fetchArtistAlbums_whenFails_publishesEmptyList` | Lista vacia al fallar la carga de albums |

#### `CollectorRepositoryTest` (6 pruebas)

| Test | Escenario |
|------|-----------|
| `getCollectors_returnsCollectorsFromApi` | Lista de coleccionistas obtenida de la API |
| `getCollectors_secondCall_returnsCachedResult` | Cache activo — API llamada solo 1 vez |
| `getCollectors_afterClearCache_callsApiAgain` | `clearCache()` invalida el cache |
| `getCollector_whenInCache_returnsCachedCollector` | Coleccionista recuperado del cache de lista |
| `getCollector_whenNotInCache_fetchesFromApi` | Fetch directo si no esta en cache |
| `getCollectors_whenApiReturnsEmpty_returnsEmptyList` | Lista vacia manejada sin error |

#### `CollectorViewModelTest` (6 pruebas)

| Test | Escenario |
|------|-----------|
| `fetchCollectors_whenSucceeds_publishesCollectorList` | Lista publicada con datos correctos |
| `fetchCollectors_whenFails_publishesErrorMessage` | Mensaje de error publicado en LiveData |
| `fetchCollectors_setsLoadingTrueDuringFetch` | `isLoading` transita por `true` durante la carga |
| `fetchCollector_whenSucceeds_publishesCollector` | Coleccionista individual publicado |
| `fetchCollector_whenFails_publishesError` | Error publicado al fallar el detalle |
| `refresh_limpiaCacheYRecargaListado` | `refresh()` invalida cache y llama a la API dos veces |

### Patron de pruebas aplicado

Todas las pruebas unitarias usan `FakeVinylsApiService` — una implementacion en memoria de `VinylsApiService` que no hace llamadas de red reales:

```kotlin
// Patron comun en todos los test de ViewModel y Repository
val viewModel = CollectorViewModel(
    CollectorRepository { FakeVinylsApiService(collectors = fakeCollectors()) }
)
```

- `InstantTaskExecutorRule` — ejecuta operaciones `LiveData` sincronamente.
- `StandardTestDispatcher` + `Dispatchers.setMain` — controla la ejecucion de corrutinas.
- `advanceUntilIdle()` — avanza el scheduler hasta que todas las corrutinas terminan.
- `observeForever` + lista de estados — verifica transiciones de `isLoading`.

---

## Suite de pruebas E2E (Espresso + MockWebServer)

Rama: `feat/e2e-hu04-hu05` — commit `d632892`

| Clase de test | Tests | HU |
|---------------|------:|----|
| `AlbumsFragmentTest` | 5 | HU01 |
| `AlbumDetailFragmentTest` | 5 | HU02 |
| `ArtistsFragmentTest` | 4 | HU03 |
| `ArtistDetailFragmentTest` | 5 | HU04 |
| `CollectorsFragmentTest` | 6 | HU05 |
| **Total** | **25** | HU01–HU05 |

#### `ArtistDetailFragmentTest` (HU04 — 5 pruebas)

| Test | Escenario |
|------|-----------|
| `hu04_navegacionDesdeListado_muestraDetalleArtista` | Navegar desde lista muestra pantalla de detalle |
| `hu04_detalleArtista_visualizaNombreYBiografia` | Nombre y biografia visibles en detalle |
| `hu04_detalleArtista_muestraAlbumsDelArtista` | Albums del artista visibles en la lista |
| `hu04_detalleArtista_muestraEstadoError` | Estado de error mostrado al fallar la red |
| `hu04_detalleArtista_muestraLoadingYLuegoContenido` | Indicador de carga reemplazado por contenido |

#### `CollectorsFragmentTest` (HU05 — 6 pruebas)

| Test | Escenario |
|------|-----------|
| `hu05_collectorsFragment_showsCollectorList` | Lista de coleccionistas visible |
| `hu05_collectorsFragment_showsCollectorNames` | Nombres de coleccionistas mostrados correctamente |
| `hu05_collectorsFragment_showsCollectorEmails` | Emails de coleccionistas visibles |
| `hu05_collectorsFragment_showsLoadingThenList` | Loading mostrado y luego reemplazado por lista |
| `hu05_collectorsFragment_showsErrorWhenServiceFails` | Mensaje de error mostrado al fallar el servidor |
| `hu05_collectorsFragment_retryButtonReloadsData` | Boton de reintento recarga los datos |

---

## Resultados de pruebas

| Comando | Resultado |
|---------|-----------|
| `./gradlew testDebugUnitTest` | ✅ BUILD SUCCESSFUL — **29 tests, 0 failures** |
| `./gradlew connectedAndroidTest` | Pendiente ejecucion en dispositivo fisico |
| `./gradlew sonar` | ✅ BUILD SUCCESSFUL — 2 code smells, 2 hotspots |

## APK y release

- APK del sprint: pendiente documentar enlace o ruta de artefacto.
- Tag release: pendiente cuando se cierre la iteracion.


## Evidencia de reuniones del sprint
Acta Semana 5
- Fecha: 2026-04-27
- Hora: 8:30 PM - 9:00 PM (GMT-5)
- Medio: Meet / Slack
- Objetivo: organizar tareas de Sprint 2

- Decisiones:

- Asignar desarrollo HU03, HU04 y HU05.
- Asignar pruebas HU03, HU04 y HU05.
- Evidencia: [Grabacion semana 5](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQAWTQNIFxU7TaI2AVkFrv73AQ7IjxkZnTLZl5F_-RyviXM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=pkNeYJ)

 Acta Semana 6
- Fecha: 2026-05-04
- Hora: 8:30 PM - 9:00 PM (GMT-5)
- Medio: Meet / Slack
- Evidencia: [Grabacion semana 6](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQDPrlA4x2FiQYgm78BuBJI0AU-huRcOCMnnznkLQ_bzWNk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=RIAfNH)

| Riesgo | Accion | Estado |
|--------|--------|--------|
| `NetworkModule` sin singleton genera overhead de memoria | Convertido a `by lazy` en rama `fix/network-module-singleton` | ✅ Resuelto |
| `HttpLoggingInterceptor.Level.BODY` en produccion | Cambiado a `Level.BASIC` en debug / `Level.NONE` en release | ✅ Resuelto |
| Sin cache en `ArtistRepository` | Cache agregado en `getArtists()`, `getArtist()` y `getAlbumsByArtist()` | ✅ Resuelto |
| `Log.d()` en produccion en `ArtistRepository` y `ArtistDetailFragment` | Eliminados en rama `fix/artist-repository-cache` | ✅ Resuelto |
| Cobertura de tests en 0% en SonarQube | 29 pruebas unitarias implementadas y en verde; ejecutar `testDebugUnitTest` + `sonar` juntos para reportar cobertura | ✅ Tests listos — sonar pendiente re-ejecutar |

# Acuerdos y Retrospectiva Sprint2

<img width="1170" height="887" alt="retro 2" src="https://github.com/user-attachments/assets/c723c465-835a-4eab-b9d8-70f65f5dbe06" />
<img width="1137" height="827" alt="retro 2 compr" src="https://github.com/user-attachments/assets/d6780861-869b-4655-8b87-5cebed21b7f7" />


