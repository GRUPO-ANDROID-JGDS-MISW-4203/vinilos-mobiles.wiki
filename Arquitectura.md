# Diseno Arquitectonico

> Patron principal: MVVM  
> Patrones complementarios: Repository, Service Adapter (Retrofit), Observer (LiveData)

## Vista general

<img width="703" height="633" alt="image" src="https://github.com/user-attachments/assets/514728e7-d8fe-4ceb-a6c5-de4882edc6cb" />

---

```mermaid
flowchart TB
    subgraph viewLayer [View]
        Fragments[Fragments]
        Adapters[Adapters]
        Nav[Navigation Component]
    end
    subgraph vmLayer [ViewModel]
        VM[ViewModels + LiveData]
    end
    subgraph dataLayer [Data]
        Repo[Repositories]
        Api[Retrofit API]
        Room[Room DAO]
    end
    Fragments -->|observe| VM
    VM -->|request| Repo
    Repo --> Api
    Repo --> Room
    Nav --> Fragments
    Adapters --> Fragments
```

## Consideraciones y decisiones de arquitectura

### MVVM

Se adopta para separar UI y logica de negocio, y para conservar estado de pantalla ante cambios de ciclo de vida.

### LiveData

Se usa como mecanismo observable lifecycle-aware, reduciendo errores por actualizacion de vistas destruidas.

### Repository

Centraliza acceso a datos para desacoplar ViewModel de fuentes remotas/locales y permitir estrategia de cache.

### Service Adapter + Retrofit

Encapsula llamadas HTTP y mapeo de respuestas para mantener el dominio aislado de detalles de red.

### Room

Provee cache local y soporte offline parcial en consultas.

### Navigation Component

Estandariza navegacion, argumentos tipados y control de back stack.

## Diagramas de arquitectura

### Diagrama de componentes

```mermaid
flowchart LR
    UI[UI Fragments] --> VM[ViewModels]
    VM --> REPO[Repositories]
    REPO --> API[VinylsApiService]
    REPO --> DB[Room DAOs]
```

### Diagrama de paquetes

```mermaid
flowchart TD
    root[com.tsdc.vinilos]
    root --> ui[ui]
    root --> viewmodel[viewmodel]
    root --> repository[repository]
    root --> network[network]
    root --> model[model]
```

### Diagrama de clases — Sprint 1 (HU01 / HU02)

```mermaid
classDiagram
    class AlbumsFragment {
        -viewModel: AlbumViewModel
        +onViewCreated()
    }
    class AlbumDetailFragment {
        -viewModel: AlbumViewModel
        +onViewCreated()
    }
    class AlbumViewModel {
        +albums: LiveData~List~Album~~
        +album: LiveData~Album~
        +isLoading: LiveData~Boolean~
        +error: LiveData~String~
        +fetchAlbums()
        +fetchAlbum(id: Int)
    }
    class AlbumRepository {
        -cache: List~Album~?
        +getAlbums(): List~Album~
        +getAlbum(id: Int): Album
        +clearCache()
    }
    class VinylsApiService {
        <<interface>>
        +getAlbums(): List~Album~
        +getAlbum(id: Int): Album
        +getArtists(): List~ArtistDto~
        +getArtist(id: Int): ArtistDto
        +getCollectors(): List~Collector~
        +getCollector(id: Int): Collector
    }
    class Album {
        +id: Int
        +name: String
        +cover: String
        +releaseDate: String
        +description: String
        +genre: String
        +recordLabel: String
        +performers: List~Performer~
        +tracks: List~Track~
    }
    class Track {
        +id: Int
        +name: String
        +duration: String
    }
    class Performer {
        +id: Int
        +name: String
    }

    AlbumsFragment --> AlbumViewModel
    AlbumDetailFragment --> AlbumViewModel
    AlbumViewModel --> AlbumRepository
    AlbumRepository --> VinylsApiService
    Album --> Track
    Album --> Performer
```

---

### Diagrama de clases — Sprint 2 (HU03 / HU04 / HU05)

```mermaid
classDiagram
    class ArtistsFragment {
        -viewModel: ArtistViewModel
        +onViewCreated()
    }
    class ArtistDetailFragment {
        -viewModel: ArtistViewModel
        +onViewCreated()
    }
    class ArtistViewModel {
        +artists: LiveData~List~Artist~~
        +artist: LiveData~Artist~
        +artistAlbums: LiveData~List~Album~~
        +isLoading: LiveData~Boolean~
        +albumsLoading: LiveData~Boolean~
        +error: LiveData~String~
        +refresh()
        +fetchArtistDetail(id: Int)
        +fetchArtistAlbums(artistName: String)
    }
    class ArtistRepository {
        -cachedArtists: List~Artist~?
        -artistCache: Map~Int, Artist~
        -cachedAlbums: List~Album~?
        +getArtists(): List~Artist~
        +getArtist(id: Int): Artist
        +getAlbumsByArtist(name: String): List~Album~
        +clearCache()
    }
    class Artist {
        +id: Int
        +name: String
        +image: String
        +description: String
        +date: String
        +dateType: ArtistDateType
    }
    class ArtistDateType {
        <<enumeration>>
        BIRTH
        CREATION
    }

    class CollectorsFragment {
        -viewModel: CollectorViewModel
        +onViewCreated()
    }
    class CollectorViewModel {
        +collectors: LiveData~List~Collector~~
        +collector: LiveData~Collector~
        +isLoading: LiveData~Boolean~
        +error: LiveData~String~
        +fetchCollectors()
        +fetchCollector(id: Int)
        +refresh()
    }
    class CollectorRepository {
        -cache: List~Collector~?
        +getCollectors(): List~Collector~
        +getCollector(id: Int): Collector
        +clearCache()
    }
    class Collector {
        +id: Int
        +name: String
        +telephone: String
        +email: String
    }
    class VinylsApiService {
        <<interface>>
        +getArtists(): List~ArtistDto~
        +getArtist(id: Int): ArtistDto
        +getCollectors(): List~Collector~
        +getCollector(id: Int): Collector
    }

    ArtistsFragment --> ArtistViewModel
    ArtistDetailFragment --> ArtistViewModel
    ArtistViewModel --> ArtistRepository
    ArtistRepository --> VinylsApiService
    Artist --> ArtistDateType

    CollectorsFragment --> CollectorViewModel
    CollectorViewModel --> CollectorRepository
    CollectorRepository --> VinylsApiService
```

---

### Diagrama de paquetes — vision completa (HU01–HU05)

```mermaid
flowchart TD
    root[com.tsdc.vinilos]

    root --> ui
    root --> viewmodel
    root --> repository
    root --> network
    root --> model

    ui --> albums[ui.albums\nAlbumsFragment\nAlbumDetailFragment\nAlbumAdapter]
    ui --> artists[ui.artists\nArtistsFragment\nArtistDetailFragment\nArtistAdapter]
    ui --> collectors[ui.collectors\nCollectorsFragment\nCollectorAdapter]

    viewmodel --> avm[AlbumViewModel]
    viewmodel --> arvm[ArtistViewModel]
    viewmodel --> cvm[CollectorViewModel]

    repository --> ar[AlbumRepository]
    repository --> arr[ArtistRepository]
    repository --> cr[CollectorRepository]

    network --> api[VinylsApiService]
    network --> nm[NetworkModule]
    network --> dto[dto\nArtistDto]
    network --> mapper[mapper\ntoArtist]

    model --> malb[Album · Track · Performer]
    model --> mart[Artist · ArtistDateType]
    model --> mcol[Collector]
```

---

### Diagrama de componentes — flujo de datos HU01–HU05

```mermaid
flowchart LR
    subgraph UI["Vista (Fragments + Adapters)"]
        AF[AlbumsFragment]
        ADF[AlbumDetailFragment]
        ARF[ArtistsFragment]
        ARDF[ArtistDetailFragment]
        CF[CollectorsFragment]
    end

    subgraph VM["ViewModel (LiveData)"]
        AVM[AlbumViewModel]
        ARVM[ArtistViewModel]
        CVM[CollectorViewModel]
    end

    subgraph REPO["Repository (cache + red)"]
        AR[AlbumRepository]
        ARR[ArtistRepository]
        CR[CollectorRepository]
    end

    subgraph NET["Red (Retrofit)"]
        API[VinylsApiService\nNetworkModule singleton]
    end

    subgraph BACK["Backend"]
        BE[backvynils API REST]
    end

    AF & ADF --> AVM
    ARF & ARDF --> ARVM
    CF --> CVM

    AVM --> AR
    ARVM --> ARR
    CVM --> CR

    AR & ARR & CR --> API
    API --> BE
```

## Mapeo HU -> componentes

| HU | Sprint | View | ViewModel | Repository | API |
|---|---|---|---|---|---|
| HU01 | 1 | AlbumsFragment | AlbumViewModel | AlbumRepository | `GET /albums` |
| HU02 | 1 | AlbumDetailFragment | AlbumViewModel | AlbumRepository | `GET /albums/{id}` |
| HU03 | 2 | ArtistsFragment | ArtistViewModel | ArtistRepository | `GET /musicians` |
| HU04 | 2 | ArtistDetailFragment | ArtistViewModel | ArtistRepository | `GET /musicians/{id}` |
| HU05 | 2 | CollectorsFragment | CollectorViewModel | CollectorRepository | `GET /collectors` |
| HU06 | 3 | CollectorDetailFragment | CollectorViewModel | CollectorRepository | `GET /collectors/{id}` |
| HU07 | 3 | CreateAlbumFragment | CreateAlbumViewModel | AlbumRepository | `POST /albums` |
| HU08 | 3 | AddTrackFragment | AddTrackViewModel | AlbumRepository | `POST /albums/{id}/tracks` |
