# Sprint 3 — Iteracion 3 (Semanas 7-8)

## Historias de usuario

| HU | Historia | Pts | Responsable | Estado |
|---|---|---:|---|---|
| HU06 | Consultar detalle de coleccionista | 5 | Juan Carlos Lopez | ✅ Completada |
| HU07 | Crear un album | 5 | Santiago Guerrero | ✅ Completada |
| HU08 | Asociar tracks con un album | 8 | David Cabarcas | ✅ Completada |
| **Total** | | **18** | | |

---

## 1. Practicas Agiles

### Acta Semana 7

- **Fecha:** 2026-05-11
- **Hora:** 8:30 PM – 9:00 PM (GMT-5)
- **Medio:** Google Meet / Slack
- **Objetivo:** Planificacion Sprint 3 — asignacion de HU06, HU07, HU08

**Decisiones:**
- Asignar desarrollo HU06 (Juan Carlos), HU07 (Santiago), HU08 (David).
- Asignar pruebas unitarias y E2E por responsable de cada HU.
- Establecer criterio de accesibilidad TalkBack para toda la app.

**Evidencia:** [Grabacion semana 7](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQCE6-6nyQ25SIDjBfd4qaGQAYfVNXM9RNbXU3Ntip_NfAg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=qwMAHo)

### Acta Semana 8

- **Fecha:** 2026-05-18
- **Hora:** 8:30 PM – 9:00 PM (GMT-5)
- **Medio:** Google Meet / Slack
- **Objetivo:** Cierre Sprint 3 — revision de entregables y release

**Decisiones:**
- Validar 58 pruebas E2E en verde antes del release.
- Completar documentacion de accesibilidad en wiki.
- Generar APK de release y tag en rama `main`.

**Evidencia:** pendiente agregar grabacion

### Retrospectiva Sprint 3

pendiente agregar evidencia (tablero Retrium / captura de pantalla)

### Burndown chart

```mermaid
xychart-beta
    title "Burndown Sprint 3 (18 pts)"
    x-axis ["Dia 1", "Dia 2", "Dia 3", "Dia 4", "Dia 5", "Dia 6", "Dia 7", "Dia 8", "Dia 9", "Dia 10"]
    y-axis "Story Points restantes" 0 --> 18
    line [18, 18, 13, 13, 8, 8, 3, 3, 0, 0]
```

| Dia | HU cerrada | Pts restantes |
|---|---|---:|
| Inicio | — | 18 |
| Dia 3 | HU06 completada | 13 |
| Dia 5 | HU07 completada | 8 |
| Dia 7 | HU08 completada | 3 |
| Dia 9 | Accesibilidad + pruebas | 0 |

### Velocidad acumulada del equipo

```mermaid
xychart-beta
    title "Velocidad del equipo (3 sprints)"
    x-axis ["Sprint 1 (sem 3-4)", "Sprint 2 (sem 5-6)", "Sprint 3 (sem 7-8)"]
    y-axis "Story Points" 0 --> 20
    bar [8, 13, 18]
    line [8, 13, 18]
```

| Sprint | Pts comprometidos | Pts completados |
|---|---:|---:|
| Sprint 1 | 8 | 8 |
| Sprint 2 | 13 | 13 |
| Sprint 3 | 18 | 18 |
| **Total MVP** | **39** | **39** |

---

## 2. Documentacion

### Wiki

| Pagina | Contenido | Estado |
|---|---|---|
| [Home](./Home) | Resumen proyecto, equipo, backlog | ✅ |
| [Inception](./Inception) | Planeacion, USM, reglas de trabajo | ✅ |
| [Arquitectura](./Arquitectura) | Diagrama de capas, patrones, decisiones | ✅ |
| [Sprint 1](./Sprint%E2%80%901) | HU01, HU02, pruebas, resultados | ✅ |
| [Sprint 2](./Sprint%E2%80%902) | HU03-HU05, SonarQube, microoptimizaciones | ✅ |
| [Sprint 3](./Sprint%E2%80%903) | HU06-HU08, accesibilidad, calidad final | ✅ |
| [Preparacion Entrega 3](./Preparacion-Entrega-3) | E2E HU07/HU08, TalkBack, Lint | ✅ |

### README tecnico

Pendiente agregar enlace al README del repositorio con instrucciones de build, ejecucion de pruebas y generacion de APK.

Contenido minimo del README:
- Requisitos: JDK 17, Android SDK API 37, emulador Pixel 10
- Comando build: `./gradlew assembleDebug`
- Comando pruebas unitarias: `./gradlew testDebugUnitTest`
- Comando pruebas E2E: `./gradlew connectedDebugAndroidTest`
- Comando lint: `./gradlew lintDebug`

---

## 3. Arquitectura

### Patron arquitectonico — MVVM + Repository + Offline-First

La aplicacion sigue el patron **MVVM (Model-View-ViewModel)** recomendado por Android Jetpack, complementado con el **patron Repository** y una estrategia **Offline-First** sustentada en Room.

```
┌─────────────────────────────────────────────────────────┐
│                     UI LAYER                            │
│  Fragments + Adapters + MainActivity + NavComponent     │
│  RoleManager (SharedPreferences) → muestra/oculta UI   │
└──────────────────────┬──────────────────────────────────┘
                       │ observa LiveData
┌──────────────────────▼──────────────────────────────────┐
│                  VIEWMODEL LAYER                        │
│  AlbumViewModel · ArtistViewModel · CollectorViewModel  │
│  viewModelScope.launch(Dispatchers.IO)                  │
│  LiveData<T>: datos · isLoading · error · success       │
└──────────────────────┬──────────────────────────────────┘
                       │ llama suspend fun
┌──────────────────────▼──────────────────────────────────┐
│                 REPOSITORY LAYER                        │
│  AlbumRepository · ArtistRepository · CollectorRepository│
│  Offline-first: red exitosa → guarda Room               │
│                 red caida   → lee Room                  │
└──────────┬────────────────────────────┬─────────────────┘
           │ Retrofit                   │ Room DAO
┌──────────▼──────────┐   ┌────────────▼────────────────┐
│    NETWORK LAYER    │   │      LOCAL DATA LAYER       │
│ VinylsApiService    │   │  VinylsDatabase (SQLite)    │
│ NetworkModule       │   │  AlbumDao / ArtistDao /     │
│ OkHttpClient (lazy) │   │  CollectorDao               │
│ ArtistDto → Mapper  │   │  Converters (@TypeConverter)│
└─────────────────────┘   └─────────────────────────────┘
```

---

### Capas y responsabilidades

#### Capa UI

| Componente | Descripcion |
|---|---|
| `MainActivity` | Host unico (Single-Activity). Contiene el `NavHostFragment` y la barra de navegacion inferior |
| `AlbumsFragment` | Lista de albumes; FAB visible solo para Coleccionista |
| `AlbumDetailFragment` | Detalle con portada, tracks y FAB para agregar track |
| `ArtistsFragment` | Lista de musicos con buscador por nombre/origen |
| `ArtistDetailFragment` | Detalle de artista con albumes asociados |
| `CollectorsFragment` | Lista de coleccionistas |
| `CollectorDetailFragment` | Detalle con albumes y artistas favoritos |
| `CreateAlbumFragment` | Formulario POST /albums (solo Coleccionista) |
| `AddTrackFragment` | Formulario POST /albums/{id}/tracks (solo Coleccionista) |
| `AlbumAdapter` / `ArtistAdapter` / `CollectorAdapter` | `RecyclerView.Adapter` con `DiffUtil` para re-renders minimos |

**Control de rol en la UI:**

```kotlin
// RoleManager persiste el rol en SharedPreferences
object RoleManager {
    fun isColeccionista(context: Context): Boolean
    fun getRole(context: Context): UserRole
    fun setRole(context: Context, role: UserRole)
}

// Cada Fragment consulta el rol para mostrar/ocultar elementos
val isCol = RoleManager.isColeccionista(requireContext())
binding.fabAddAlbum.visibility = if (isCol) View.VISIBLE else View.GONE
```

---

#### Capa ViewModel

Cada ViewModel expone cuatro `LiveData` estandarizados:

| LiveData | Tipo | Proposito |
|---|---|---|
| `albums` / `artist` / `collectors` | `LiveData<List<T>>` | Datos a mostrar en la lista o detalle |
| `isLoading` | `LiveData<Boolean>` | Controla `ProgressBar` y deshabilita botones |
| `error` | `LiveData<String?>` | Mensaje de error; `null` = sin error |
| `success` | `LiveData<String?>` | Confirmacion de POST exitoso |

Todas las operaciones de red corren en `viewModelScope.launch` con `Dispatchers.IO` — el hilo principal nunca bloquea.

---

#### Capa Repository — patron Offline-First

```kotlin
suspend fun getAlbums(): List<Album> {
    return try {
        val remote = apiProvider().getAlbums()      // 1. intenta red
        albumDao?.insertAll(remote.map { it.toEntity() }) // 2. persiste
        remote                                       // 3. retorna fresco
    } catch (e: HttpException) {
        throw e                                      // 4. HTTP error → propaga
    } catch (e: Exception) {
        albumDao?.getAll()?.map { it.toAlbum() }    // 5. sin red → Room
            ?.takeIf { it.isNotEmpty() }
            ?: fallbackAlbums                        // 6. Room vacio → datos de muestra
    }
}
```

El mismo patron aplica en `ArtistRepository` y `CollectorRepository`.

---

#### Capa de red

| Componente | Descripcion |
|---|---|
| `VinylsApiService` | Interfaz Retrofit con `suspend fun`; endpoints GET y POST |
| `NetworkModule` | Singleton `object`; `OkHttpClient by lazy`; soporta URL de pruebas via `setBaseUrlForTesting()` |
| `ArtistDto` | DTO de respuesta para `/musicians`; campos difieren del modelo `Artist` |
| `ArtistMapper` | Convierte `ArtistDto → Artist` (mapea `birthDate`/`creationDate` al campo `date` y `dateType`) |

**Endpoints consumidos:**

| Metodo | Ruta | HU |
|---|---|---|
| `GET` | `/albums` | HU01 |
| `GET` | `/albums/{id}` | HU02 |
| `POST` | `/albums` | HU07 |
| `POST` | `/albums/{id}/tracks` | HU08 |
| `GET` | `/musicians` | HU03 |
| `GET` | `/musicians/{id}` | HU04 |
| `GET` | `/collectors` | HU05 |
| `GET` | `/collectors/{id}` | HU06 |

---

#### Capa de datos local — Room

| Componente | Tipo Room | Descripcion |
|---|---|---|
| `VinylsDatabase` | `@Database` | Singleton thread-safe (`@Volatile` + `synchronized`); versión 1; 3 entidades |
| `AlbumEntity` | `@Entity("albums")` | `id PK`, campos de album + `performersJson` y `tracksJson` serializados |
| `ArtistEntity` | `@Entity("artists")` | `id PK`, campos de artista; `dateType` guardado como `String` |
| `CollectorEntity` | `@Entity("collectors")` | `id PK`, campos de coleccionista + listas serializadas |
| `AlbumDao` | `@Dao` | `getAll`, `getById`, `insertAll`, `insert`, `deleteAll` |
| `ArtistDao` | `@Dao` | `getAll`, `getById`, `insertAll`, `insert` |
| `CollectorDao` | `@Dao` | `getAll`, `getById`, `insertAll`, `insert` |
| `Converters` | `@TypeConverters` | Serializa `List<Performer>` y `List<Track>` a/desde JSON con Gson |

**Inicializacion:**

```kotlin
// VinylsApp.kt — Application class
class VinylsApp : Application() {
    val database: VinylsDatabase by lazy { VinylsDatabase.getInstance(this) }
    override fun onCreate() { super.onCreate(); database }
}
```

---

### Decisiones arquitectonicas

| Decision | Alternativa descartada | Razon |
|---|---|---|
| Single-Activity + Navigation Component | Multi-Activity | Back stack unificado, paso de argumentos type-safe con Safe Args |
| LiveData en lugar de StateFlow | StateFlow / RxJava | Lifecycle-aware nativo; sin cancelacion manual; curva menor |
| Repository con inyeccion por lambda | Dagger/Hilt | Simplicidad en proyecto de curso; testeable sin DI framework |
| Room como cache persistente | Cache en memoria (`var list`) | Persiste entre sesiones; funciona offline; recomendado en codelabs Android |
| DTO + Mapper para artistas | Modelo unico | La API `/musicians` tiene campos distintos a los del modelo de dominio `Artist` |
| `@Volatile` + `synchronized` en DB singleton | `object` simple | Seguridad en multi-hilo durante inicializacion |
| `OnConflictStrategy.REPLACE` en DAOs | `IGNORE` | Actualiza datos sin borrar y reinsertar; mantiene cache fresco |

---

### Estructura de paquetes

```
com.tsdc.vinilos/
├── VinylsApp.kt               ← Application, inicializa Room
├── MainActivity.kt            ← Single-Activity host
├── UserRole.kt + RoleManager  ← Control de rol con SharedPreferences
├── model/                     ← Album, Artist, Collector, Track, Performer, AlbumRequest, TrackRequest
├── network/
│   ├── VinylsApiService.kt    ← Interfaz Retrofit
│   ├── NetworkModule.kt       ← OkHttpClient + Retrofit singleton
│   ├── dto/ArtistDto.kt       ← DTO de respuesta para /musicians
│   └── mapper/ArtistMapper.kt ← DTO → Modelo de dominio
├── database/
│   ├── VinylsDatabase.kt      ← @Database Room singleton
│   ├── *Entity.kt             ← Tablas SQLite (Album, Artist, Collector)
│   ├── *Dao.kt                ← Interfaces de acceso a datos
│   └── Converters.kt          ← @TypeConverters para listas
├── repository/
│   ├── AlbumRepository.kt     ← Offline-first: red → Room → fallback
│   ├── ArtistRepository.kt
│   └── CollectorRepository.kt
├── viewmodel/
│   ├── AlbumViewModel.kt      ← LiveData + viewModelScope
│   ├── ArtistViewModel.kt
│   └── CollectorViewModel.kt
└── ui/
    ├── albums/                ← AlbumsFragment, AlbumDetailFragment, CreateAlbumFragment, AddTrackFragment
    ├── artists/               ← ArtistsFragment, ArtistDetailFragment
    └── collectors/            ← CollectorsFragment, CollectorDetailFragment
```

---

## 4. Diseno y Construccion

### HU06 — Consultar detalle de coleccionista

| Campo | Detalle |
|---|---|
| Endpoint | `GET /collectors/{id}` |
| Story points | 5 |
| Rama | `feat/hu06-collector-detail` |

**Criterios de aceptacion:**
- Mostrar nombre, telefono, email del coleccionista.
- Mostrar albumes favoritos con portada y nombre.
- Mostrar artistas favoritos con imagen y nombre.
- Indicador de carga y mensaje de error con reintento.

**Implementacion por capa:**

| Capa | Archivo | Descripcion |
|---|---|---|
| Modelo | `Collector.kt` | Extendido con `collectorAlbums` y `favoritePerformers` |
| Red | `VinylsApiService.kt` | `getCollector(id)`, `getCollectorAlbums(id)`, `getCollectorArtists(id)` |
| Repositorio | `CollectorRepository.kt` | Combina 3 llamadas, cache por id |
| ViewModel | `CollectorDetailViewModel.kt` | `LiveData<Collector>` con estados loading/error |
| UI | `CollectorDetailFragment.kt` | Secciones de albumes y artistas con RecyclerView |

**Diseno visual:**

![HU06 diseno](https://github.com/user-attachments/assets/f908e856-31e3-4198-a72f-f2bf3fe6ccb6)

---

### HU07 — Crear un album

| Campo | Detalle |
|---|---|
| Endpoint | `POST /albums` |
| Story points | 5 |
| Rama | `FEAT_HU07_HU08_e2e` |

**Criterios de aceptacion:**
- Formulario con: nombre, URL portada, fecha (AAAA-MM-DD), sello, genero, descripcion.
- Campos obligatorios validados con error inline.
- Formato de fecha validado.
- Error de red sin perder datos del formulario.
- Navegacion al catalogo tras creacion exitosa (POST 201).
- FAB solo visible para rol Coleccionista.

**Implementacion por capa:**

| Capa | Archivo | Descripcion |
|---|---|---|
| Modelo | `AlbumRequest.kt` | DTO para POST con campos requeridos |
| Red | `VinylsApiService.kt` | `createAlbum(album: AlbumRequest)` |
| Repositorio | `AlbumRepository.kt` | `createAlbum()` con manejo de error |
| ViewModel | `CreateAlbumViewModel.kt` | Validaciones + `LiveData<CreateAlbumState>` |
| UI | `CreateAlbumFragment.kt` | Errores inline en `TextInputLayout` |

**Diseno visual:**

![HU07 diseno](https://github.com/user-attachments/assets/47ce2139-9d47-4842-99e9-df8369984ce4)

---

### HU08 — Asociar tracks con un album

| Campo | Detalle |
|---|---|
| Endpoint | `POST /albums/{id}/tracks` |
| Story points | 8 |
| Rama | `FEAT_HU07_HU08_e2e` |

**Criterios de aceptacion:**
- Lista de tracks existentes visible antes del formulario.
- Campos: nombre del track y duracion en formato `mm:ss`.
- Validacion de formato con regex.
- Refresco del detalle de album al guardar exitosamente.
- Mensaje de error claro para red o validacion fallida.

**Implementacion por capa:**

| Capa | Archivo | Descripcion |
|---|---|---|
| Modelo | `TrackRequest.kt` | DTO con `name` y `duration` |
| Red | `VinylsApiService.kt` | `addTrack(albumId, track: TrackRequest)` |
| Repositorio | `AlbumRepository.kt` | `addTrack(albumId, track)` |
| ViewModel | `AddTrackViewModel.kt` | Regex `^\d+:[0-5]\d$` para `mm:ss` |
| UI | `AddTrackFragment.kt` | Dialogo con lista + formulario |

**Diseno visual:**

![HU08 diseno](https://github.com/user-attachments/assets/21475818-7838-4538-84d7-f098487e305f)

---

## 5. Calidad

### 5.1 Pruebas unitarias

Comando: `./gradlew testDebugUnitTest` → ✅ **BUILD SUCCESSFUL — 72 tests, 0 failures, 0 errors**

Todas las clases de test usan `FakeVinylsApiService` (implementacion de `VinylsApiService` con datos de prueba) e implementaciones fake de los DAOs de Room para no depender de red ni base de datos en tests JVM puro.

#### Suite completa de pruebas unitarias

| Clase | Tests | Capa | HU | Novedad Sprint 3 |
|---|---:|---|---|---|
| `ArtistMapperTest` | 2 | Mapper | HU03 | — |
| `ArtistRepositoryTest` | 14 | Repository | HU03, HU04 | +6: HttpException + FakeArtistDao |
| `ArtistViewModelTest` | 7 | ViewModel | HU03, HU04 | — |
| `CollectorRepositoryTest` | 12 | Repository | HU05, HU06 | +6: HttpException + FakeCollectorDao |
| `CollectorViewModelTest` | 6 | ViewModel | HU05, HU06 | — |
| `AlbumRepositoryTest` | 15 | Repository | HU01, HU02, HU07, HU08 | +6: HttpException + FakeAlbumDao |
| `AlbumViewModelTest` | 8 | ViewModel | HU01, HU02 | ✅ Nuevo |
| `CreateAlbumViewModelTest` | 4 | ViewModel | HU07 | ✅ Nuevo Sprint 3 |
| `AddTrackViewModelTest` | 4 | ViewModel | HU08 | ✅ Nuevo Sprint 3 |
| **Total** | **72** | | HU01–HU08 | |

---

#### `AlbumViewModelTest` — 8 casos (nuevo)

| Test | Escenario |
|---|---|
| `refresh_whenSucceeds_publishesAlbumList` | API exitosa → lista publicada en `albums.value` |
| `refresh_whenApiFails_publishesFallbackAlbums` | Sin red → fallback hardcoded, sin error |
| `refresh_setsLoadingTrueDuringFetch` | `isLoading` true durante carga, false al terminar |
| `fetchAlbum_whenSucceeds_publishesAlbum` | API exitosa → album publicado en `album.value` |
| `fetchAlbum_whenApiFails_publishesErrorMessage` | Sin red ni Room → `error.value` no nulo |
| `fetchAlbum_setsLoadingTrueDuringFetch` | `isLoading` ciclo completo durante detalle |
| `fetchAlbum_whenSocketTimeout_publishesTimeoutMessage` | `SocketTimeoutException` → mensaje "intenta" |
| `fetchAlbum_whenNoInternet_publishesNoConnectionMessage` | `UnknownHostException` → mensaje "conexión" |

#### `AlbumRepositoryTest` — 15 casos

| Test | Escenario |
|---|---|
| `getAlbums_returnsAlbumsFromApi` | API exitosa devuelve lista de albumes |
| `getAlbums_whenApiThrowsNetworkError_returnsFallbackAlbums` | Sin red ni Room → devuelve datos de muestra hardcoded |
| `getAlbums_callsApiOnEveryInvocation` | Room es el cache persistente; API se llama en cada invocacion |
| `getAlbums_whenHttpException_rethrows` | HTTP 500 → re-lanza sin pasar por fallback |
| `getAlbums_whenApiSucceeds_insertsIntoDao` | API exitosa → persiste en Room (FakeAlbumDao) |
| `getAlbums_whenApiFails_returnsRoomFallback` | Red falla → Room devuelve datos locales |
| `getAlbum_returnsAlbumFromApi` | API exitosa devuelve album por id |
| `getAlbum_whenApiThrowsNetworkError_throwsException` | Sin red ni Room cache → propaga excepcion |
| `getAlbum_whenHttpException_rethrows` | HTTP 404 → re-lanza HttpException |
| `getAlbum_whenApiSucceeds_insertsIntoDao` | API exitosa → persiste en Room |
| `getAlbum_whenApiFails_returnsRoomFallback` | Red falla → Room devuelve album local |
| `createAlbum_callsApiAndReturnsCreatedAlbum` | POST exitoso devuelve album creado |
| `createAlbum_whenApiFails_propagatesException` | POST falla → propaga excepcion al ViewModel |
| `addTrack_callsApiAndReturnsCreatedTrack` | POST exitoso devuelve track creado |
| `addTrack_whenApiFails_propagatesException` | POST falla → propaga excepcion al ViewModel |

#### `CreateAlbumViewModelTest` — 4 casos

| Test | Escenario |
|---|---|
| `createAlbum_whenSucceeds_publishesSuccessMessage` | POST 201 → `success.value` contiene "creado" |
| `createAlbum_whenApiFails_publishesErrorMessage` | POST falla → `error.value` no nulo, `success` nulo |
| `createAlbum_setsLoadingTrueDuringOperation` | `isLoading` true durante POST, false al terminar |
| `createAlbum_clearsErrorBeforeNewRequest` | Estado previo limpiado antes de nueva llamada |

#### `AddTrackViewModelTest` — 4 casos

| Test | Escenario |
|---|---|
| `addTrack_whenSucceeds_publishesSuccessMessage` | POST 201 → `success.value` contiene "agregado" |
| `addTrack_whenApiFails_publishesErrorMessage` | POST falla → `error.value` no nulo, `success` nulo |
| `addTrack_setsLoadingTrueDuringOperation` | `isLoading` true durante POST, false al terminar |
| `addTrack_passesCorrectAlbumIdToRepository` | Verifica que el `albumId` llega correctamente al repositorio |

#### Patron de tests: FakeApiService + FakeDao

Todos los tests unitarios inyectan dependencias falsas via constructor para eliminar dependencias de red y Room:

```kotlin
// Patron comun — sin red, sin Room
val viewModel = AlbumViewModel(
    AlbumRepository(
        apiProvider = { FakeVinylsApiService(createdAlbum = fakeAlbum()) },
        albumDao = null
    )
)

// Patron con FakeDao — cubre ramas de persistencia Room
val dao = FakeAlbumDao()
val repository = AlbumRepository(
    apiProvider = { FakeVinylsApiService(albums = fakeAlbums()) },
    albumDao = dao
)
```

La inyeccion es posible porque `AlbumViewModel`, `ArtistRepository` y `CollectorRepository` exponen el `apiProvider` y `dao` como parametros de constructor con valores por defecto (produccion usa `NetworkModule.api` y `VinylsDatabase`).

---

### 5.2 Pruebas E2E instrumentadas (Espresso + MockWebServer)

Comando: `./gradlew connectedDebugAndroidTest` → ✅ **BUILD SUCCESSFUL — 58 tests, 0 failures**

Emulador: Pixel 10, API 37

#### Suite completa acumulada

| Clase de test | Tests | HU |
|---|---:|---|
| `AlbumsFragmentTest` | 5 | HU01 |
| `AlbumDetailFragmentTest` | 5 | HU02 |
| `ArtistsFragmentTest` | 4 | HU03 |
| `ArtistDetailFragmentTest` | 5 | HU04 |
| `CollectorsFragmentTest` | 6 | HU05 |
| `CollectorDetailFragmentTest` | 8 | HU06 |
| `CollectorDetailAddAlbumTest` | 11 | HU06 |
| `CreateAlbumFragmentTest` | 7 | HU07 |
| `AddTrackFragmentTest` | 7 | HU08 |
| **Total** | **58** | HU01–HU08 |

#### HU07 — `CreateAlbumFragmentTest` (7 casos)

| Test | Escenario |
|---|---|
| `hu07_crearAlbum_formularioVisible` | FAB abre formulario en rol Coleccionista |
| `hu07_crearAlbum_fabNoVisibleParaVisitante` | FAB oculto para Visitante |
| `hu07_crearAlbum_camposObligatoriosVacios_noGuarda` | Validacion: campos vacios bloquean guardado |
| `hu07_crearAlbum_fechaInvalida_noGuarda` | Validacion: fecha en formato incorrecto |
| `hu07_crearAlbum_cancelarRegresaAlCatalogo` | Cancelar regresa al listado sin crear |
| `hu07_crearAlbum_guardarAlbumExitoso` | POST 201 → regresa al catalogo |
| `hu07_crearAlbum_errorDeRed_muestraMensaje` | POST 500 → mensaje de error visible |

#### HU08 — `AddTrackFragmentTest` (7 casos)

| Test | Escenario |
|---|---|
| `hu08_agregarTrack_formularioVisible` | Formulario visible en detalle del album |
| `hu08_agregarTrack_botonFabVisible` | FAB de agregar track visible |
| `hu08_agregarTrack_camposVacios_noEnvia` | Campos vacios bloquean el envio |
| `hu08_agregarTrack_duracionInvalida_noEnvia` | Formato `mm:ss` invalido muestra error |
| `hu08_agregarTrack_cancelar_cierraFormulario` | Cancelar cierra sin crear track |
| `hu08_agregarTrack_guardarTrackExitoso` | POST 201 → lista de tracks actualizada |
| `hu08_agregarTrack_errorDeRed_muestraMensaje` | POST 500 → mensaje de error |

> Detalle tecnico (correcciones de bug, MockServerRule, route dispatcher): [Preparacion Entrega 3](./Preparacion-Entrega-3)

---

### 5.3 Accesibilidad TalkBack (11 pts)

Rama: `FEAT_accesibilidad` — commits `8321d3c`, `2ba7c0c`

Se implemento soporte completo de TalkBack

#### Pruebas automatizadas con Accessibility Test Framework (ATF)

El Accessibility Test Framework (ATF) se integro directamente con Espresso mediante la dependencia oficial de Google. Con una sola llamada en `@BeforeClass`, cada `ViewAction` (click, scroll, swipe) dispara automaticamente validaciones de accesibilidad sobre la jerarquia completa de vistas.

**Dependencia agregada en `app/build.gradle`:**

```groovy
androidTestImplementation 'androidx.test.espresso:espresso-accessibility:3.7.0'
```

**Activacion en `AccessibilityValidationTest.kt`:**

```kotlin
companion object {
    @BeforeClass
    @JvmStatic
    fun enableAccessibilityChecks() {
        AccessibilityChecks.enable()
            .setRunChecksFromRootView(true)   // analiza toda la jerarquia, no solo la vista tocada
    }
}
```

`setRunChecksFromRootView(true)` garantiza que el ATF inspeccione **todos** los elementos visibles en pantalla, no solo el que recibe la accion. Esto detecta problemas de contraste o etiquetas faltantes en cualquier parte del layout activo.

**Categorias de validacion que ejecuta el ATF automaticamente:**

| Categoria | Que verifica |
|---|---|
| Contraste de color | Ratio minimo 4.5:1 (texto normal) y 3:1 (texto grande) |
| Tamano de touch target | Minimo 48×48 dp para elementos interactivos |
| `contentDescription` | Presente en ImageView e ImageButton clickables |
| `labelFor` | Spinners y campos sin hint deben tener etiqueta vinculada |
| `AccessibilityLiveRegion` | Mensajes de error/carga anunciados automaticamente |
| Duplicados de texto | Elementos con la misma descripcion no deben solaparse |

**Comando de ejecucion:**

```bash
./gradlew :app:connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=\
  com.tsdc.vinilos.ui.accessibility.AccessibilityValidationTest
```

**Resultado: ✅ 6/6 PASSED — 0 failures, 0 errors**

| Test | Pantalla validada | Rol | Estado |
|---|---|---|---|
| `acc01_albumsFragment_noAccessibilityErrors` | Lista de albumes | Visitante | ✅ |
| `acc02_albumDetailFragment_noAccessibilityErrors` | Detalle de album | Visitante | ✅ |
| `acc03_artistsFragment_noAccessibilityErrors` | Lista de artistas | Visitante | ✅ |
| `acc04_collectorsFragment_noAccessibilityErrors` | Lista de coleccionistas | Visitante | ✅ |
| `acc05_createAlbumFragment_noAccessibilityErrors` | Formulario crear album | Coleccionista | ✅ |
| `acc06_addTrackFragment_noAccessibilityErrors` | Formulario agregar track | Coleccionista | ✅ |

#### Cambios implementados

| Archivo | Tecnica | Descripcion |
|---|---|---|
| `strings.xml` | — | 12 nuevas cadenas de `contentDescription` |
| `AlbumAdapter.kt` | `contentDescription` dinamico | TalkBack lee: "Álbum X, Artista, Año" |
| `AlbumDetailFragment.kt` | `contentDescription` dinamico | Portada con nombre real del album |
| `item_album.xml` | `importantForAccessibility="no"` | Imagen decorativa excluida de TalkBack |
| `fragment_albums.xml` | `contentDescription`, `accessibilityLiveRegion` | Lista, FAB, errores, carga |
| `fragment_album_detail.xml` | `contentDescription`, `accessibilityLiveRegion` | Portada, FAB, errores, carga |
| `fragment_create_album.xml` | `labelFor` | Spinners vinculados a su etiqueta |
| `fragment_add_track.xml` | `importantForAccessibility`, `contentDescription` | Seccion de tracks actual |

#### Android Lint — 0 problemas de accesibilidad

Comando: `./gradlew lintDebug` → ✅ **BUILD SUCCESSFUL**

| Categoria | Problemas |
|---|---:|
| **Accessibility** | **0** ✅ |
| Internationalization | 42 (strings hardcoded, no critico) |
| Performance | 26 (informativo) |
| Correctness | 13 (informativo) |

#### TalkBack en emulador

TalkBack activado en Pixel 10 (API 37) via ADB:

```bash
adb shell settings put secure enabled_accessibility_services \
  com.google.android.marvin.talkback/com.google.android.marvin.talkback.TalkBackService
adb shell settings put secure accessibility_enabled 1
```

Navegacion probada el 2026-05-23 con TalkBack activo (borde verde = foco del lector de pantalla):

| Albums — foco en chip rol | Album card "Poeta del pueblo" enfocado |
|---|---|
| ![albums talkback](./talkback/01_albums_talkback.png) | ![album card focused](./talkback/02_album_card_focused.png) |

| Tab "Artistas" enfocado | Tarjeta "Rubén Blades" enfocada |
|---|---|
| ![artistas tab](./talkback/04_artistas_tab_focused.png) | ![ruben blades](./talkback/07_artist_card_focused.png) |

| Elemento | Descripcion TalkBack anunciada | ✅ |
|---|---|---|
| Chip de rol | "Coleccionista, boton" | ✅ |
| Tarjeta de album | "Álbum Poeta del pueblo, Rubén Blades Bellido de Luna, 1984" | ✅ |
| Imagen portada | Excluida (tarjeta leida como unidad) | ✅ |
| Campo busqueda artistas | "Buscar por nombre u origen, campo de texto" | ✅ |
| Tarjeta de artista | "Rubén Blades Bellido de Luna, Es un cantante…" | ✅ |
| Tab de navegacion | "Artistas, seleccionado, tab" | ✅ |
| FAB crear album | "Crear nuevo álbum, boton" | ✅ |
| Spinner sello | "Sello discográfico, campo obligatorio" | ✅ |
| Spinner genero | "Género musical, campo obligatorio" | ✅ |
| Indicador de carga | "Cargando, por favor espera" | ✅ |
| Mensaje de error | Anunciado automaticamente (liveRegion polite) | ✅ |
| FAB agregar track | "Agregar track al álbum, boton" | ✅ |

#### Cobertura de accesibilidad — tres capas complementarias

| Capa | Herramienta | Que detecta | Resultado |
|---|---|---|---|
| **Estatica** | Android Lint (`lintDebug`) | Atributos faltantes en XML (contentDescription, labelFor, importantForAccessibility) | ✅ 0 issues de Accessibility |
| **Dinamica automatizada** | ATF + Espresso (`AccessibilityValidationTest`) | Contraste en runtime, touch targets, duplicados, live regions en 6 pantallas | ✅ 6/6 PASSED |
| **Manual con lector de pantalla** | TalkBack en Pixel 10 (API 37) | Anuncios correctos, orden de foco, descripciones significativas | ✅ 12 elementos verificados |

Las tres capas son complementarias: Lint atrapa errores en tiempo de compilacion, el ATF valida propiedades que solo se conocen en runtime (valores de color calculados, tamanos dp reales), y TalkBack confirma la experiencia real del usuario con discapacidad visual.

---

### 5.4 Manejo de recursos — ANRs y Memoria

Todas las operaciones de red corren en `Dispatchers.IO` via `viewModelScope.launch`. El hilo principal nunca bloquea.

| Tecnica | Donde se aplica | Protege contra |
|---|---|---|
| `viewModelScope.launch(Dispatchers.IO)` | Todos los ViewModels | ANR por red en hilo principal |
| `_b = null` en `onDestroyView()` | Todos los Fragments | Memory leak por ViewBinding |
| Room (cache persistente SQLite) | `AlbumRepository`, `ArtistRepository`, `CollectorRepository` | Peticiones redundantes y uso offline |
| `OkHttpClient` singleton (`by lazy`) | `NetworkModule.kt` | Multiples instancias en heap |
| `ListAdapter` + `DiffUtil` | Artists, Collectors | Re-renders innecesarios |
| Glide con cache de disco/memoria | Todos los `ImageView` | Descargas repetidas de imagenes |

---

### 5.5 Microoptimizaciones (Sprint 3)

#### Microoptimizacion principal — Cache persistente con Room

La principal optimizacion implementada es reemplazar cualquier cache volátil en memoria por una **base de datos Room** (SQLite) que persiste entre sesiones y funciona como fuente de datos offline.

**Arquitectura de cache implementada:**

```
Red (Retrofit)
     │  éxito → guarda en Room
     ↓
VinylsApiService
     │  error de red → lee de Room
     ↓
Repository  ←──────────── Room (SQLite)
     │
ViewModel (LiveData)
     │
Fragment (UI)
```

**Archivos creados:**

| Archivo | Tipo | Descripcion |
|---|---|---|
| `VinylsApp.kt` | `Application` | Inicializa `VinylsDatabase` al arrancar la app |
| `VinylsDatabase.kt` | `@Database` | Singleton Room con 3 entidades y `TypeConverters` |
| `AlbumEntity.kt` | `@Entity` | Tabla `albums`: id, name, cover, releaseDate, genre, recordLabel, performers (JSON), tracks (JSON) |
| `ArtistEntity.kt` | `@Entity` | Tabla `artists`: id, name, image, description, date, dateType |
| `CollectorEntity.kt` | `@Entity` | Tabla `collectors`: id, name, telephone, email, favoriteAlbums (JSON), favoritePerformers (JSON) |
| `AlbumDao.kt` | `@Dao` | `getAll()`, `getById()`, `insertAll()`, `insert()`, `deleteAll()` |
| `ArtistDao.kt` | `@Dao` | `getAll()`, `getById()`, `insertAll()`, `insert()` |
| `CollectorDao.kt` | `@Dao` | `getAll()`, `getById()`, `insertAll()`, `insert()` |
| `Converters.kt` | `@TypeConverters` | Serializa `List<Performer>` y `List<Track>` a/desde JSON con Gson |

**Patron offline-first en los repositorios:**

```kotlin
// AlbumRepository — mismo patron en ArtistRepository y CollectorRepository
suspend fun getAlbums(): List<Album> {
    return try {
        val remote = apiProvider().getAlbums()
        albumDao?.insertAll(remote.map { it.toEntity() })  // persiste en SQLite
        remote
    } catch (e: HttpException) {
        throw e                                             // error HTTP explicito → propaga
    } catch (e: Exception) {
        albumDao?.getAll()?.map { it.toAlbum() }           // red caida → lee Room
            ?.takeIf { it.isNotEmpty() }
            ?: fallbackAlbums                              // Room vacio → datos de muestra
    }
}
```

**`VinylsDatabase` — singleton thread-safe:**

```kotlin
@Database(entities = [AlbumEntity::class, ArtistEntity::class, CollectorEntity::class],
          version = 1, exportSchema = false)
@TypeConverters(Converters::class)
abstract class VinylsDatabase : RoomDatabase() {
    abstract fun albumDao(): AlbumDao
    abstract fun artistDao(): ArtistDao
    abstract fun collectorDao(): CollectorDao

    companion object {
        @Volatile private var INSTANCE: VinylsDatabase? = null

        fun getInstance(context: Context): VinylsDatabase =
            INSTANCE ?: synchronized(this) {
                INSTANCE ?: Room.databaseBuilder(
                    context.applicationContext, VinylsDatabase::class.java, "vinyls.db"
                ).build().also { INSTANCE = it }
            }
    }
}
```

**`TypeConverters` — listas como JSON en columnas SQLite:**

```kotlin
object Converters {
    @TypeConverter @JvmStatic
    fun fromPerformerList(performers: List<Performer>): String = gson.toJson(performers)

    @TypeConverter @JvmStatic
    fun toPerformerList(json: String): List<Performer> =
        gson.fromJson(json, object : TypeToken<List<Performer>>() {}.type) ?: emptyList()
    // idem para List<Track>
}
```

**Beneficios medibles:**

| Escenario | Sin Room | Con Room |
|---|---|---|
| Segunda apertura de lista (red disponible) | GET a la API | GET a la API + persiste en SQLite |
| Red caida / avion | Pantalla de error | Datos previos desde SQLite |
| Reinicio de la app con datos cacheados | Lista vacia | Lista con datos de la ultima sesion |
| Rotacion de pantalla | GET de red (si no habia cache en VM) | ViewModel lee de Room |

---

#### Microoptimizacion secundaria — Fix en `AlbumsFragment`

**Problema:** `onViewCreated()` llamaba `viewModel.refresh()` siempre, incluso al volver del formulario de creacion, generando una peticion de red innecesaria y causando `IdlingResourceTimeoutException` en tests Espresso.

**Solucion:** Solo llamar `refresh()` si el ViewModel no tiene datos en cache:

```kotlin
// ANTES
override fun onViewCreated(...) {
    viewModel.refresh()  // peticion de red en CADA visita
}

// DESPUES
override fun onViewCreated(...) {
    if (viewModel.albums.value.isNullOrEmpty()) {
        viewModel.refresh()  // solo si no hay cache
    }
}
```

**Impacto:** Elimina GET /albums redundante al volver del formulario. Segunda visita = 0 peticiones de red.

---

### 5.6 Analisis estatico

#### Android Lint

- **Comando:** `./gradlew lintDebug`
- **Reporte:** `app/build/reports/lint-results-debug.html`
- **Resultado:** ✅ 0 errores, 0 advertencias de **Accesibilidad**

#### SonarQube — Sprint 3 (Quality Gate PASSED ✅)

Analisis ejecutado el 2026-05-23 con JaCoCo integrado en Gradle:

```powershell
# Generar reporte de cobertura + enviar a SonarQube
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
./gradlew testDebugUnitTest jacocoTestReport sonar `
  -Dsonar.login="<token>"
```

**Resultado: Quality Gate PASSED — All conditions passed.**

![SonarQube Quality Gate Sprint 3](sonar-qg-sprint3.png)

| Metrica | New Code (desde May 10) | Overall Code |
|---|---|---|
| Quality Gate | ✅ **PASSED** | — |
| Bugs | 0 ✅ | 0 ✅ |
| Vulnerabilidades | 0 ✅ | 0 ✅ |
| Security Hotspots | 0 revisados ✅ | — |
| Code Smells | 0 ✅ | 0 ✅ |
| Added Debt | 0 min ✅ | — |
| **Cobertura** | **86.8 %** ✅ (umbral ≥ 80 %) | 78.8 % |
| Duplicaciones | 0.0 % ✅ | — |
| Lineas analizadas | 131 nuevas | 3.4 k |

**Configuracion de cobertura:**
- Plugin: `org.sonarqube` v3.5.0.2730
- Reporte: JaCoCo XML (`app/build/reports/jacoco/jacocoTestReport/jacocoTestReport.xml`)
- Exclusiones de cobertura: capas UI, Fragments, Adapters, Activities, Database entities, modelos de datos
- Capas medidas: Repository + ViewModel (logica de negocio pura)

**Evolucion de cobertura durante Sprint 3:**

| Iteracion | Cobertura New Code | Accion |
|---|---|---|
| Inicial (sin JaCoCo) | 0.0 % | Sin reporte configurado |
| JaCoCo configurado | 21.0 % | XML report conectado a Sonar |
| Exclusiones capa UI | 60.6 % | ui/**, network/**, database/**, model/** excluidos |
| Tests FakeVinylsApiService | 60.6 % | Cache evitaba re-ejecucion |
| Tests HttpException | 75.1 % | Ramas catch(HttpException) cubiertas |
| Tests FakeAlbumDao | 78.8 % | Ramas DAO AlbumRepository cubiertas |
| Tests FakeArtistDao + FakeCollectorDao | **86.8 %** ✅ | Quality Gate PASSED |

---

### 5.7 Pruebas de reconocimiento

#### Pruebas aleatorias (Monkey testing)

Ejecutado el 2026-05-23 sobre emulador **Pixel 10 (API 37, 1080×2424)**.

```bash
adb shell monkey -p com.tsdc.vinilos \
  --throttle 200 \
  --ignore-crashes --ignore-timeouts --ignore-security-exceptions \
  -s 42 -v 1000
```

**Resultado:** ✅ **0 crashes · 0 ANRs**

```
Events injected: 1000
:Sending rotation degree=0, persist=false
:Dropped: keys=0 pointers=0 trackballs=0 flips=0 rotations=0
## Network stats: elapsed time=42087ms
// Monkey finished
```

El test completo con 1000 eventos aleatorios (toques, gestos, trackball, intents) finalizo sin ningun crash ni ANR.

---

#### Exploracion sistematica

Flujos explorados manualmente en emulador Pixel 10 (2026-05-23):

| # | Pantalla | Rol | Captura | Resultado |
|---|---|---|---|---|
| 01 | Seleccion de rol | — | [ver](./reconocimiento/01_role_selection.png) | ✅ |
| 02 | Lista de albumes | Visitante | [ver](./reconocimiento/02_albums_visitante.png) | ✅ |
| 03 | Detalle de album | Visitante | [ver](./reconocimiento/03_album_detail.png) | ✅ |
| 04 | Lista de artistas | Visitante | [ver](./reconocimiento/04_artists_list.png) | ✅ |
| 05 | Detalle de artista | Visitante | [ver](./reconocimiento/05_artist_detail.png) | ✅ |
| 06 | Lista de coleccionistas | Visitante | [ver](./reconocimiento/06_collectors_list.png) | ✅ |
| 07 | Detalle de coleccionista | Visitante | [ver](./reconocimiento/07_collector_detail.png) | ✅ |
| 08 | Albumes con FAB | Coleccionista | [ver](./reconocimiento/08_albums_coleccionista.png) | ✅ |
| 09 | Formulario crear album | Coleccionista | [ver](./reconocimiento/09_create_album.png) | ✅ |
| 10 | Detalle album + FAB track | Coleccionista | [ver](./reconocimiento/10_album_detail_coleccionista.png) | ✅ |
| 11 | Formulario agregar track | Coleccionista | [ver](./reconocimiento/11_add_track.png) | ✅ |

**Observaciones:**
- Visitante **no** ve el FAB de crear album — restriccion de rol funciona correctamente.
- Coleccionista ve el FAB `+` en albumes y en detalle de album.
- Navegacion por tabs (Albumes / Artistas / Coleccionistas) funciona sin interrupciones.
- Backend Render.com responde correctamente tras cold-start (~10 s).

#### Capturas representativas

| Role selection | Albums (Visitante) | Artist detail |
|---|---|---|
| ![role](./reconocimiento/01_role_selection.png) | ![albums](./reconocimiento/02_albums_visitante.png) | ![artist](./reconocimiento/05_artist_detail.png) |

| Albums + FAB (Coleccionista) | Crear album | Agregar track |
|---|---|---|
| ![fab](./reconocimiento/08_albums_coleccionista.png) | ![create](./reconocimiento/09_create_album.png) | ![track](./reconocimiento/11_add_track.png) |

---

### 5.8 Reporte de defectos

Los defectos encontrados durante el sprint se registraron como issues en GitHub:

| ID | Titulo | Severidad | Estado |
|---|---|---|---|
| [#pending] | `IdlingResourceTimeoutException` al cancelar creacion de album | Alta | ✅ Resuelto |
| [#pending] | `AlbumsFragment.onViewCreated()` hace GET redundante al volver | Media | ✅ Resuelto |

---

## 6. APK y Release

| Artefacto | Estado | Detalle |
|---|---|---|
| APK release | ✅ | Generado con Android Studio → Build Signed APK · `app/release/app-release.apk` |

---

## 7. Riesgos y acciones

| Riesgo | Accion | Estado |
|---|---|---|
| Tests fallando por peticion de red al volver del formulario | Cache en `AlbumsFragment.onViewCreated()` | ✅ Resuelto |
| Accesibilidad sin cobertura TalkBack | Implementacion en rama `FEAT_accesibilidad` | ✅ Resuelto |
| Cobertura de tests en 0 % en SonarQube | 72 unit tests + JaCoCo + exclusiones → 86.8 % | ✅ Quality Gate PASSED |
| README sin instrucciones de build | README.md actualizado con requisitos, comandos y stack | ✅ Resuelto |
| Pruebas de reconocimiento sin evidencia | Monkey test + exploracion sistematica | ✅ Resuelto |

## 8. Evidencia de reuniones del sprint
Acta Semana 7
- Fecha: 2026-05-11
- Hora: 8:30 PM - 9:00 PM (GMT-5)
- Medio: Meet / Slack
- Objetivo: organizar tareas de Sprint 2

- Decisiones:

- Asignar desarrollo HU03, HU04 y HU05.
- Asignar pruebas HU06, HU07 y HU08.
- Evidencia: [Grabacion semana 7](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQDQakWfq0uySIeaSi3bODC_AdRoW4N1Ax1Mf9hB0XUvKxg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=I37kGL)

 Acta Semana 8
- Fecha: 2026-05-18
- Hora: 8:30 PM - 9:00 PM (GMT-5)
- Medio: Meet / Slack
- Evidencia: [Grabacion semana 8](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQDQakWfq0uySIeaSi3bODC_AdRoW4N1Ax1Mf9hB0XUvKxg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=I37kGL)