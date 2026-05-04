# Sprint 2 (Semanas 5-6)

## Objetivo del sprint

Extender la aplicacion con HU03, HU04 y HU05 manteniendo consistencia arquitectonica y cobertura de pruebas.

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
| HU03 | Pendiente | Pendiente |
| HU04 | Pendiente | Pendiente |
| HU05 | Pendiente | Pendiente |

## Resultados de pruebas

Pendiente consolidar resultados en formato:

- `./gradlew test`: PASS/FAIL
- `./gradlew connectedAndroidTest`: PASS/FAIL
- `./gradlew lint`: PASS/FAIL

## APK y release

- APK del sprint: pendiente documentar enlace o ruta de artefacto.
- Tag release: pendiente cuando se cierre iteracion.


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

- Objetivo: Pendiente

- Riesgo: no consolidar evidencia de resultados de prueba por HU.
- Accion: publicar matriz HU -> caso automatizado -> resultado.
