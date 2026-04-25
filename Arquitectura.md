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

### Diagrama de clases (Sprint 1: HU01/HU02)

```mermaid
classDiagram
    class Album
    class Track
    class AlbumViewModel
    class AlbumRepository
    class VinylsApiService
    class AlbumsFragment
    class AlbumDetailFragment
    AlbumsFragment --> AlbumViewModel
    AlbumDetailFragment --> AlbumViewModel
    AlbumViewModel --> AlbumRepository
    AlbumRepository --> VinylsApiService
    Album --> Track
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
