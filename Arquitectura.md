# Diseño Arquitectónico

> Patrón arquitectónico: **MVVM** · Patrones adicionales: **Repository**, **Service Adapter (Retrofit)**, **Observer (LiveData)**  
> Stack: Kotlin · Android SDK · Retrofit · Room · Navigation Component · LiveData

---

## Vista general de la arquitectura

<img width="703" height="633" alt="image" src="https://github.com/user-attachments/assets/514728e7-d8fe-4ceb-a6c5-de4882edc6cb" />

---

# Consideraciones y decisiones de Arquitectura

## MVVM

Android destruye y recrea las pantallas constantemente — al rotar el teléfono, al recibir una llamada, al cambiar de app. Con patrones como MVP o MVC, eso significa perder el estado de la pantalla y empezar de cero. El ViewModel de Jetpack sobrevive a esos eventos porque no tiene ninguna referencia directa a la pantalla. Elegimos MVVM para eliminar esa categoría de bugs sin esfuerzo adicional.

---

## LiveData

LiveData sabe cuándo la pantalla está visible y cuándo no. Si el Fragment se destruye, deja de emitir datos automáticamente — evitando el crash más común en Android, que es intentar actualizar una vista que ya no existe. La alternativa (RxJava) es más poderosa pero tiene una curva de aprendizaje alta y más riesgo de fugas de memoria. Para un equipo de cuatro personas en ocho semanas, LiveData es más seguro y productivo.

---

## Repository

Sin Repository, cada ViewModel tendría que decidir solo si llama a la API o usa datos guardados — esa lógica se repetiría cinco veces. El Repository centraliza esa decisión: primero busca en el dispositivo (rápido), y si no tiene datos frescos, llama al servidor. Si el backend cambia mañana, solo se toca el Repository. El resto del código no se entera.

---

## Retrofit

Retrofit convierte la API en una interfaz Kotlin con anotaciones simples (`@GET`, `@POST`). La alternativa más cercana, OkHttp directo, obliga a escribir manualmente todo el código de conexión para cada endpoint. Volley, la opción de Google, no soporta coroutines y obliga a usar callbacks anidados que son difíciles de leer y mantener. Retrofit con `suspend fun` es limpio, directo y estándar en el ecosistema Android.

---

## Room

El backend de Vinilos corre en un plan gratuito (Heroku) y puede tardar hasta 30 segundos en responder tras un período inactivo. Sin caché, el usuario vería una pantalla de carga eterna en cada arranque. Room guarda los datos de la última consulta exitosa y los muestra de inmediato mientras la app actualiza en segundo plano. También permite usar las pantallas de consulta sin conexión a internet.

---

## Navigation Component

Manejar la navegación manualmente en Android es verboso y propenso a errores — el back stack, los argumentos entre pantallas y las transiciones hay que gestionarlos a mano. Navigation Component define todo el flujo de navegación en un solo archivo, garantiza que los argumentos entre pantallas sean tipados y seguros, y maneja el botón de retroceso automáticamente. Para ocho pantallas con flujos cruzados, esto ahorra tiempo y evita bugs.

---

## Organizar el código por capas

Se eligió organizar los paquetes por capa (`ui/`, `viewmodel/`, `repository/`...) en lugar de por funcionalidad (`albums/`, `artists/`...) porque el equipo trabaja en paralelo. Cada integrante trabaja en su capa sin pisar el código del otro, reduciendo los conflictos al hacer merge. También facilita encontrar bugs — si el problema es de datos, se busca en `repository/`; si es visual, en `ui/`.

---
---

# Diagramas de Arquitectura

> Diagramas de componentes, paquetes y clases que complementan las decisiones anteriores y reflejan la implementación de las 8 historias de usuario del MVP (HU01–HU08), organizados por sprint.

---

## 1. Diagrama de Componentes

Muestra las capas MVVM, la dirección del flujo de datos y las fuentes de datos externas.

```mermaid
flowchart TB
    subgraph View["Capa de Vista - View"]
        direction LR
        Fragments["Fragments\n─────────────────\nAlbumsFragment\nAlbumDetailFragment\nCreateAlbumFragment\nAddTrackFragment\nArtistsFragment\nArtistDetailFragment\nCollectorsFragment\nCollectorDetailFragment"]
        Adapters["Adapters\n─────────────\nAlbumAdapter\nArtistAdapter\nCollectorAdapter"]
        NavComp["Navigation\nComponent\n─────────────\nnav_graph.xml\nSafe Args"]
    end

    subgraph VMLayer["Capa ViewModel"]
        ViewModels["ViewModels + LiveData\n──────────────────────\nAlbumViewModel\nCreateAlbumViewModel\nArtistViewModel\nCollectorViewModel\nAddTrackViewModel"]
    end

    subgraph DataLayer["Capa de Datos - Repository"]
        Repos["Repositories\n──────────────\nAlbumRepository\nArtistRepository\nCollectorRepository"]
    end

    subgraph Sources["Fuentes de Datos"]
        direction LR
        API["Retrofit + API REST\n──────────────────\nVinylsApiService\nNetworkModule\n──────────────────\nGET / POST /albums\nGET /musicians /bands\nGET /collectors"]
        Cache["Room - Cache Local\n──────────────────\nAlbumDao\nArtistDao\nVinylsRoomDatabase"]
    end

    subgraph Model["Modelo - Compartido por todas las capas"]
        DataClasses["Data Classes\n───────────────\nAlbum - Track\nArtist - Collector\nComment - CollectorAlbum"]
    end

    Fragments -->|"observe LiveData"| ViewModels
    Fragments -->|"navigate / Safe Args"| NavComp
    Fragments -->|"bind data"| Adapters
    ViewModels -->|"solicita datos"| Repos
    Repos -->|"HTTP GET / POST"| API
    Repos -->|"query / insert"| Cache
    Model -.->|"usado por"| View
    Model -.->|"usado por"| VMLayer
    Model -.->|"usado por"| DataLayer
```

### Flujo de datos

```
API REST → JSON → Retrofit deserializa → data class (model/)
→ Repository → ViewModel (LiveData) → Fragment → UI

Caché: Repository consulta Room primero → si no hay datos frescos → llama API → guarda en Room
```

---

## 2. Diagrama de Paquetes

Estructura de paquetes bajo `com.tsdc.vinilos`, organizada por capas.

```mermaid
graph TD
    subgraph root["com.tsdc.vinilos"]
        MA["MainActivity"]
        UR["UserRole - RoleManager"]

        subgraph ui["ui/"]
            subgraph ui_albums["albums/"]
                AF["AlbumsFragment"]
                ADF["AlbumDetailFragment"]
                CAF["CreateAlbumFragment"]
                ATF["AddTrackFragment"]
                AA["AlbumAdapter"]
            end
            subgraph ui_artists["artists/"]
                ArF["ArtistsFragment"]
                ArDF["ArtistDetailFragment"]
                ArA["ArtistAdapter"]
            end
            subgraph ui_collectors["collectors/"]
                CF["CollectorsFragment"]
                CDF["CollectorDetailFragment"]
                CA["CollectorAdapter"]
            end
        end

        subgraph viewmodel["viewmodel/"]
            AVM["AlbumViewModel"]
            CAVM["CreateAlbumViewModel"]
            ArVM["ArtistViewModel"]
            CVM["CollectorViewModel"]
            ATVM["AddTrackViewModel"]
        end

        subgraph repository["repository/"]
            AR["AlbumRepository"]
            ArR["ArtistRepository"]
            CR["CollectorRepository"]
        end

        subgraph network["network/"]
            VAS["VinylsApiService"]
            NM["NetworkModule"]
        end

        subgraph model["model/"]
            Album["Album"]
            Artist["Artist"]
            Collector["Collector"]
            Track["Track"]
            Comment["Comment"]
            CollAlbum["CollectorAlbum"]
        end
    end

    ui --> viewmodel
    viewmodel --> repository
    repository --> network
    model -.-> ui
    model -.-> viewmodel
    model -.-> repository
```

### Responsabilidad de cada paquete

| Paquete | Responsabilidad |
|---|---|
| `ui/` | Fragments y Adapters. Observan LiveData del ViewModel y renderizan la UI. No contienen lógica de negocio ni acceso a datos. |
| `viewmodel/` | Exponen datos a la vista mediante LiveData. Sobreviven a la destrucción/recreación del Fragment. Delegan la obtención de datos al Repository. |
| `repository/` | Única fuente de verdad. Deciden si los datos vienen de la API o del caché local (Room). Abstraen la fuente de datos del ViewModel. |
| `network/` | Configuración de Retrofit y definición de endpoints REST como interfaz Kotlin. |
| `model/` | Data classes compartidas por todas las capas. Sin lógica de negocio. Representan las entidades del dominio. |

---

## 3. Diagramas de Clases

### 3.1 Sprint 1 — HU01: Catálogo de álbumes · HU02: Detalle de álbum

```mermaid
classDiagram
    direction TB

    class Album {
        <<data class>>
        +Int id
        +String name
        +String cover
        +String releaseDate
        +String description
        +String genre
        +String recordLabel
    }

    class Track {
        <<data class>>
        +Int id
        +String name
        +String duration
    }

    class VinylsApiService {
        <<interface Retrofit>>
        +getAlbums() List~Album~
        +getAlbum(id Int) Album
    }

    class NetworkModule {
        <<object>>
        -String BASE_URL
        -Retrofit instance
        +getApiService() VinylsApiService
    }

    class AlbumRepository {
        -Application application
        -VinylsApiService apiService
        +suspend getAlbums() List~Album~
        +suspend getAlbum(albumId Int) Album
    }

    class AlbumViewModel {
        <<AndroidViewModel>>
        -AlbumRepository repository
        -MutableLiveData _albums
        -MutableLiveData _album
        -MutableLiveData _isLoading
        -MutableLiveData _eventNetworkError
        +LiveData albums
        +LiveData album
        +LiveData isLoading
        +LiveData eventNetworkError
        +refreshAlbums()
        +getAlbumDetail(albumId Int)
    }

    class AlbumsFragment {
        <<Fragment HU01>>
        -FragmentAlbumsBinding binding
        -AlbumViewModel viewModel
        -AlbumAdapter adapter
        +onCreateView()
        +onViewCreated()
        +onActivityCreated()
    }

    class AlbumDetailFragment {
        <<Fragment HU02>>
        -FragmentAlbumDetailBinding binding
        -AlbumViewModel viewModel
        -Int albumId
        +onCreateView()
        +onViewCreated()
    }

    class AlbumAdapter {
        <<RecyclerView.Adapter>>
        -List~Album~ albums
        +onCreateViewHolder() ViewHolder
        +onBindViewHolder(holder, position)
        +getItemCount() Int
    }

    Album "1" *-- "*" Track : tracks
    AlbumsFragment ..> AlbumViewModel : observe LiveData
    AlbumsFragment --> AlbumAdapter : bind data
    AlbumDetailFragment ..> AlbumViewModel : observe LiveData
    AlbumViewModel --> AlbumRepository : delega
    AlbumRepository --> VinylsApiService : HTTP calls
    NetworkModule ..> VinylsApiService : provee instancia
    AlbumAdapter --> Album : renderiza
```

| HU | Clase de Vista | ViewModel | Repository | API Endpoint | Modelo |
|---|---|---|---|---|---|
| HU01 | AlbumsFragment + AlbumAdapter | AlbumViewModel | AlbumRepository | `GET /albums` | Album |
| HU02 | AlbumDetailFragment | AlbumViewModel | AlbumRepository | `GET /albums/{id}` | Album, Track |

---

## 4. Diagrama de Clases — Modelo de Datos Completo

Muestra todas las data classes y sus relaciones, correspondientes a las entidades del backend BackVynils.

```mermaid
classDiagram
    direction LR

    class Album {
        <<data class>>
        +Int id
        +String name
        +String cover
        +String releaseDate
        +String description
        +String genre
        +String recordLabel
    }

    class Track {
        <<data class>>
        +Int id
        +String name
        +String duration
    }

    class Artist {
        <<data class>>
        +Int id
        +String name
        +String image
        +String description
        +String birthDate
    }

    class Collector {
        <<data class>>
        +Int id
        +String name
        +String telephone
        +String email
    }

    class Comment {
        <<data class>>
        +Int id
        +String description
        +Int rating
    }

    class CollectorAlbum {
        <<data class>>
        +Int id
        +Int price
        +String status
    }

    Album "1" *-- "*" Track : tracks
    Album "*" <-- "*" Artist : performers
    Album "1" *-- "*" Comment : comments
    Album "1" -- "*" CollectorAlbum : collectorAlbums
    Collector "1" *-- "*" Comment : comments
    Collector "1" -- "*" CollectorAlbum : collectorAlbums
    Collector "*" --> "*" Artist : favoritePerformers
```

---

## 5. Diagrama de Clases - Capa de Red (Network)

Interfaz Retrofit completa con todos los endpoints consumidos por las 8 HUs.

```mermaid
classDiagram
    direction TB

    class VinylsApiService {
        <<interface Retrofit>>
        +getAlbums() List~Album~
        +getAlbum(id Int) Album
        +createAlbum(album Album) Album
        +addTrackToAlbum(albumId Int, track Track) Track
        +getMusicians() List~Artist~
        +getMusician(id Int) Artist
        +getCollectors() List~Collector~
        +getCollector(id Int) Collector
    }

    class NetworkModule {
        <<object Singleton>>
        -String BASE_URL
        -Retrofit retrofitInstance
        -VinylsApiService apiService
        +getInstance() NetworkModule
        +getApiService() VinylsApiService
    }

    class AlbumRepository {
        -Application application
        -VinylsApiService apiService
        +suspend getAlbums() List~Album~
        +suspend getAlbum(albumId Int) Album
        +suspend createAlbum(album Album) Album
        +suspend addTrack(albumId Int, track Track) Track
    }

    class ArtistRepository {
        -Application application
        -VinylsApiService apiService
        +suspend getArtists() List~Artist~
        +suspend getArtist(artistId Int) Artist
    }

    class CollectorRepository {
        -Application application
        -VinylsApiService apiService
        +suspend getCollectors() List~Collector~
        +suspend getCollector(collectorId Int) Collector
    }

    NetworkModule --> VinylsApiService : crea y provee
    AlbumRepository --> VinylsApiService : usa
    ArtistRepository --> VinylsApiService : usa
    CollectorRepository --> VinylsApiService : usa
```

---

## 6. Mapeo Completo: Historias de Usuario → Componentes Arquitectónicos

| HU | Historia | Sprint | Fragment | Adapter | ViewModel | Repository | API Endpoint | Modelos |
|---|---|---|---|---|---|---|---|---|
| HU01 | Catálogo de álbumes | 1 | AlbumsFragment | AlbumAdapter | AlbumViewModel | AlbumRepository | `GET /albums` | Album |
| HU02 | Detalle de álbum | 1 | AlbumDetailFragment | — | AlbumViewModel | AlbumRepository | `GET /albums/{id}` | Album, Track |
| HU03 | Listado de artistas | 2 | ArtistsFragment | ArtistAdapter | ArtistViewModel | ArtistRepository | `GET /musicians` | Artist |
| HU04 | Detalle de artista | 2 | ArtistDetailFragment | — | ArtistViewModel | ArtistRepository | `GET /musicians/{id}` | Artist, Album |
| HU05 | Listado de coleccionistas | 2 | CollectorsFragment | CollectorAdapter | CollectorViewModel | CollectorRepository | `GET /collectors` | Collector |
| HU06 | Detalle de coleccionista | 3 | CollectorDetailFragment | — | CollectorViewModel | CollectorRepository | `GET /collectors/{id}` | Collector, CollectorAlbum, Comment, Artist |
| HU07 | Crear álbum | 3 | CreateAlbumFragment | — | CreateAlbumViewModel | AlbumRepository | `POST /albums` | Album |
| HU08 | Asociar tracks | 3 | AddTrackFragment | — | AddTrackViewModel | AlbumRepository | `POST /albums/{id}/tracks` | Track |

### Componentes transversales (usados en todos los sprints)

| Componente | Ubicación | Rol |
|---|---|---|
| `MainActivity` | `com.tsdc.vinilos` | Activity host. Contiene NavHostFragment, BottomNavigation y gestión de roles (Visitante/Coleccionista). |
| `UserRole` | `com.tsdc.vinilos` | Enum con los roles disponibles: VISITANTE, COLECCIONISTA. |
| `RoleManager` | `com.tsdc.vinilos` | Singleton que persiste el rol seleccionado en SharedPreferences. |
| `NetworkModule` | `network/` | Singleton que configura Retrofit y provee la instancia de VinylsApiService. |
| `VinylsApiService` | `network/` | Interfaz Retrofit con todos los endpoints REST del backend. |
| `nav_graph.xml` | `res/navigation/` | Grafo de navegación con Safe Args. Define destinos, acciones y argumentos tipados. |

---

## 7. Patrones Implementados

```mermaid
flowchart LR
    subgraph MVVM["MVVM"]
        V["View\n Fragment"] -->|observe| VM["ViewModel\n LiveData"]
        VM -->|solicita| R["Repository"]
    end

    subgraph RepoPattern["Repository Pattern"]
        R -->|decide fuente| API["API REST"]
        R -->|decide fuente| DB["Room Cache"]
    end

    subgraph ServiceAdapter["Service Adapter"]
        API -->|Retrofit| BE["Backend\nBackVynils"]
    end
```

| Patrón | Cómo se aplica |
|---|---|
| **MVVM** | Fragments observan LiveData expuesto por ViewModels. Los ViewModels no tienen referencia a la vista, sobreviven a la recreación del Fragment. |
| **Repository** | Centraliza la decisión de usar datos de la API o del caché local. El ViewModel no sabe de dónde vienen los datos. |
| **Service Adapter** | Retrofit abstrae la comunicación HTTP. Los endpoints se definen como métodos en una interfaz Kotlin (`VinylsApiService`), desacoplando la lógica de red del resto de la app. |
| **Observer** | LiveData implementa el patrón Observer. Los Fragments se suscriben a cambios en los datos y actualizan la UI automáticamente, respetando el ciclo de vida de Android. |
 