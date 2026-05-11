# Sprint 1 (Semanas 3-4)

## Objetivo del sprint

Implementar HU01 y HU02 con base en arquitectura MVVM, consumo de API REST y pruebas automatizadas iniciales.

## Historias de usuario comprometidas

- HU01 - Consultar catalogo de albumes.
- HU02 - Consultar detalle de album.

| HU | Historia | Puntos |
|---|---|---:|
| HU01 | Consultar catalogo de albumes | 3 |
| HU02 | Consultar detalle de album | 5 |

## Seccion por criterios de calificacion

### 1) Practicas agiles (15 pts)

- Repositorio accesible: si.
- Evidencia de reunion semana 3: registrada.
- Evidencia de reunion semana 4: pendiente consolidar.
- Retrospectiva de inception: ya registrada (referencia de continuidad).
- Evidencia semana 3: [Video semana 3](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQCSmDg3Ol4kSJ46o5IfO9AcAWcmHzU5i5Qf8uhlFcRqmBI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=fWwDGc)

### 2) Documentacion (5 pts)

- Arquitectura disponible en [Arquitectura](./Arquitectura).
- Estrategia de pruebas del sprint documentada en esta pagina[Estrategia de pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/d_cabarcasb_uniandes_edu_co/IQC_icqx1Wb5R5niKC__FU2rAQMqWx9edbwdMl2luhOxglU?e=IA4Snc).
- Orden de wiki por iteraciones: aplicado.

### 3) Diseno y construccion (40 pts)

- Arquitectura objetivo: MVVM + Repository + Service Adapter.
- API objetivo sprint:
  - `GET /albums`
  - `GET /albums/{id}`
- Coherencia arquitectura-codigo:
  - Hay evidencia en ramas HU01/HU02.
  - `main` aun requiere integrar completamente esos avances.

### 4) Calidad de la aplicacion (40 pts)

- Estrategia de pruebas definida (unitarias + E2E).
- Casos automatizados observados en ramas HU01/HU02.
- Falta consolidar resultados de ejecucion en repo/wiki.

## Trazabilidad de ramas HU01/HU02

Ver detalle consolidado en [HU01-HU02-Trace](./HU01-HU02-Trace.md).

### Ramas remotas identificadas

- `origin/FEAT_HU01_Albumes`
- `origin/FEAT_HU02_DetalleAlbum`
- `origin/feature/HU02-detalle-album`

### Evidencia de implementacion observada

- En `origin/FEAT_HU01_Albumes`:
  - `app/src/main/java/com/tsdc/vinilos/network/VinylsApiService.kt`
  - `app/src/main/java/com/tsdc/vinilos/repository/AlbumRepository.kt`
  - `app/src/main/java/com/tsdc/vinilos/viewmodel/AlbumViewModel.kt`
  - `app/src/androidTest/java/com/tsdc/vinilos/ui/albums/AlbumsFragmentTest.kt`
- En `origin/FEAT_HU02_DetalleAlbum`:
  - evidencias anteriores + `TrackAdapter` y modelos `Track`/`Performer`
  - `app/src/main/res/layout/fragment_album_detail.xml` actualizado

### Gaps detectados en rama actual `main`

- HU01/HU02 aun aparecen con placeholders en UI principal local.
- No hay trazabilidad de resultados de pruebas en README/Wiki.
- No hay tag release creado en el estado local.

## Estrategia de pruebas (Sprint 1)

### Objetivo

Verificar que HU01 y HU02 funcionan correctamente en dispositivos Android desde la version L (API 21), validando flujos de navegacion, visualizacion de datos, estados de carga y manejo de errores de red.

### Tipo de pruebas

Pruebas **E2E instrumentadas** con Espresso y MockWebServer. No se implementan pruebas unitarias en este sprint.

### Mecanismo de aislamiento de red

Las pruebas aíslan la red mediante `MockServerRule` (OkHttp `MockWebServer`), encolando respuestas JSON desde `src/androidTest/assets/` sin depender del backend real.

### Datos de prueba (assets)

| Archivo | Contenido |
|---|---|
| `albums.json` | Listado de albumes para HU01 |
| `album_detail_1.json` | Detalle de album para HU02 |
| `albums_error.json` | Respuesta HTTP 500 para escenario de error |

### Inventario de casos de prueba

| ID | HU | Clase | Escenario | Tipo |
|---|---|---|---|---|
| TC01 | HU01 | `AlbumsFragmentTest` | RecyclerView visible al cargar | E2E automatizado |
| TC02 | HU01 | `AlbumsFragmentTest` | Click en item navega a detalle | E2E automatizado |
| TC03 | HU01 | `AlbumsFragmentTest` | Progress bar visible durante carga | E2E automatizado |
| TC04 | HU01 | `AlbumsFragmentTest` | Barra de navegacion inferior visible | E2E automatizado |
| TC05 | HU01 | `AlbumsFragmentTest` | Toolbar visible en pantalla principal | E2E automatizado |
| TC06 | HU02 | `AlbumDetailFragmentTest` | Navegacion catalogo → detalle exitosa | E2E automatizado |
| TC07 | HU02 | `AlbumDetailFragmentTest` | Titulo, genero, sello y descripcion visibles | E2E automatizado |
| TC08 | HU02 | `AlbumDetailFragmentTest` | tvError y btnRetry visibles ante HTTP 500 | E2E automatizado |
| TC09 | HU02 | `AlbumDetailFragmentTest` | Estado de carga visible con respuesta diferida | E2E automatizado |

### Criterios de salida

- Todos los casos automatizados ejecutan en PASS.
- La app compila sin errores (`assembleDebug`).
- Lint no reporta errores bloqueantes.
- Sin defectos abiertos al cierre del sprint.

## HU01 - Consultar catalogo de albumes

### Descripcion

Como usuario visitante quiero navegar el catalogo de albumes para escoger los que mas me interesan.

| Campo | Detalle |
|---|---|
| ID | HU01 |
| Sprint | Sprint 1 |
| Endpoint | `GET /albums` |

### Criterios de aceptacion

- Lista con portada, nombre, artista y anio.
- Carga desde API al entrar a la pantalla.
- Indicador de carga visible.
- Mensaje de error claro si falla API.
- Navegacion a HU02 al tocar un album.

### Tareas tecnicas

| Capa | Tarea |
|---|---|
| Modelo | `Album` y mappers |
| Red | Endpoint `GET /albums` en `VinylsApiService` |
| Repositorio | `AlbumRepository.getAlbums()` |
| ViewModel | `AlbumViewModel` con estados |
| UI | `AlbumsFragment`, RecyclerView, `AlbumAdapter` |
| Pruebas | Espresso: listado, scroll, navegacion |

### Diseno visual (evidencia)

![HU01 diseno](https://github.com/user-attachments/assets/1f9613cd-eaed-4e64-a404-8a4afb2c4f25)

## HU02 - Consultar detalle de album

### Descripcion

Como usuario visitante quiero ver el detalle de un album para ampliar la informacion.

| Campo | Detalle |
|---|---|
| ID | HU02 |
| Sprint | Sprint 1 |
| Endpoint | `GET /albums/{id}` |

### Criterios de aceptacion

- Portada, nombre, genero, sello, fecha y descripcion.
- Lista de tracks y artistas asociados.
- Indicador de carga y error de red.
- Boton volver funcional a HU01.

### Tareas tecnicas

| Capa | Tarea |
|---|---|
| Modelo | `Track`, `Performer`, extension de `Album` |
| Red | Endpoint `GET /albums/{id}` |
| Repositorio | `AlbumRepository.getAlbum(id)` |
| ViewModel | Carga detalle por `albumId` |
| UI | `AlbumDetailFragment` + lista de tracks |
| Pruebas | Espresso: navegacion y detalle |

### Diseno visual (evidencia)

![HU02 diseno](https://github.com/user-attachments/assets/89c5323e-da51-4e78-874b-fe4ab6e7943d)

## Resultados de pruebas

Fecha de ejecucion: 2026-04-25

### Resumen de ejecucion

| Comando | Resultado |
|---|---|
| `./gradlew assembleDebug` | PASS |
| `./gradlew test` | PASS |
| `./gradlew lint` | PASS |
| `./gradlew connectedAndroidTest` | PASS |

### Reporte de defectos

No se encontraron defectos durante la ejecucion de las pruebas automatizadas. Todos los casos de prueba pasaron exitosamente en emulador con Android API 21 (Lollipop) y superior.

Casos automatizados implementados:

**`AlbumsFragmentTest`** (HU01 — `src/androidTest/.../ui/albums/AlbumsFragmentTest.kt`):

| Metodo | Descripcion |
|---|---|
| `albumsFragment_showsRecyclerView()` | RecyclerView de albumes visible al cargar |
| `albumsFragment_navigatesToAlbumDetailOnItemClick()` | Click en item navega al detalle |
| `albumsFragment_showsProgressBarInitially()` | Progress bar visible durante carga con delay |
| `albumsFragment_showsBottomNavigation()` | Barra de navegacion inferior visible |
| `albumsFragment_showsToolbar()` | Toolbar visible en pantalla principal |

**`AlbumDetailFragmentTest`** (HU02 — `src/androidTest/.../ui/albums/AlbumDetailFragmentTest.kt`):

| Metodo | Descripcion |
|---|---|
| `hu02_navegacionDesdeCatalogo_muestraDetalleAlbum()` | Navegacion catalogo → detalle exitosa |
| `hu02_detalleAlbum_visualizaDatosPrincipales()` | Titulo, genero, sello y descripcion visibles |
| `hu02_detalleAlbum_muestraEstadoError()` | tvError y btnRetry visibles ante HTTP 500 |
| `hu02_detalleAlbum_muestraLoading()` | Estado de carga visible con respuesta diferida |

## APK y release

- APK: publicado en GitHub Release del sprint.
- Release: tag creado en `main`.
- Estado actual del criterio:
  - APK disponible en repo: [release](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/releases/tag/release).
  - Tag release en `main`: creado.
  - Codigo definitivo en `main`: integrado vía PR desde ramas HU01/HU02.

## Evidencia de reuniones del sprint

### Acta Semana 3

**Fecha:** 2026-04-13  
**Hora:** 8:30 PM - 9:00 PM (GMT-5)  
**Medio:** Meet / Slack  
**Objetivo:** organizar tareas de Sprint 1

**Decisiones:**
- Asignar desarrollo HU01 y HU02.
- Asignar pruebas HU01 y HU02.

**Evidencia:** [Grabacion semana 3](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQCSmDg3Ol4kSJ46o5IfO9AcAWcmHzU5i5Qf8uhlFcRqmBI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=fWwDGc)

### Acta Semana 4

**Fecha:** 2026-04-20  
**Hora:** 8:30 PM - 9:00 PM (GMT-5)  
**Medio:** Meet / Slack  

**Objetivo:** seguimiento de cierre de Sprint 1, estado HU01/HU02, resultados de pruebas y plan de entrega.

**Decisiones:**
- Validar estado final de HU01 y HU02 en rama objetivo.
- Consolidar evidencia de pruebas ejecutadas (`test`, `connectedAndroidTest`, `lint`).
- Confirmar evidencia de APK y estrategia de release/tag.

**Evidencia:** [Grabación semana 4](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQA44fm_y98NQooemL_17PsGAZqRZNEiSWly5c31GWHym5I?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=6IKdlI)

## Reflexion sobre la estimacion de la iteracion 1

### Compromisos vs entrega

| HU | Historia | Puntos estimados | Puntos entregados | Estado |
|----|----------|----------------:|------------------:|--------|
| HU01 | Consultar catalogo de albumes | 3 | 3 | ✅ Completada |
| HU02 | Consultar detalle de album | 5 | 5 | ✅ Completada |
| **Total** | | **8** | **8** | **100 %** |

### ¿Que tan precisas fueron las estimaciones?

El equipo comprometio **8 puntos de historia** y entrego **8 puntos**, logrando una precision del 100 %. Sin embargo, esta exactitud no refleja necesariamente la facilidad del trabajo: HU02 presentó mayor complejidad de la esperada en el manejo de estados de carga y error, y parte del esfuerzo se absorbio ajustando la arquitectura base (configuracion de Retrofit, Navigation Component, ViewBinding) que no se habia estimado explicitamente.

### Lecciones aprendidas de la estimacion

| Leccion | Detalle |
|---------|---------|
| **Subestimar setup inicial** | La configuracion de la arquitectura base (Retrofit, Navigation, Room) consume tiempo que no se refleja en los puntos de una HU individual |
| **HU tecnicas vs HU de negocio** | HU02 (detalle) era mas compleja que HU01 (lista) aunque la diferencia de 2 puntos parecia pequena |
| **Pruebas no estimadas separadamente** | El esfuerzo de las pruebas E2E con MockWebServer se incluyo dentro de los puntos de cada HU, lo que genero presion al final del sprint |
| **Velocidad de referencia establecida** | Con Sprint 1 completado, el equipo tiene una velocidad base de **8 puntos/sprint** para calibrar compromisos futuros |

### Ajuste para Sprint 2

En Sprint 2 el equipo incremento el compromiso a **13 puntos** (HU03=3, HU04=5, HU05=5) confiando en que la arquitectura base ya estaba consolidada. Este incremento resulto acertado: las tres HU se entregaron completas dentro del sprint.

---

## Grafica de velocidad

La grafica muestra los puntos de historia comprometidos y completados por sprint.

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

## Riesgos y acciones

- Riesgo: divergencia entre arquitectura documentada y codigo en rama principal.
- Accion: integrar avances HU01/HU02 y publicar evidencia de pruebas por sprint.

# Acuerdos y Retrospectiva Sprint1
<img width="1044" alt="image" src="https://github.com/user-attachments/assets/0ed91d5b-a75b-4af8-a3db-29d26e03519f" />
<img width="1033" alt="image" src="https://github.com/user-attachments/assets/d3b85b61-f025-4d5a-b313-34ccb73d388e" />

**Compromisos del Equipo**
Nos comprometemos a mantener una comunicación clara, respetando los tiempos asignados y solicitando colaboración de forma oportuna; en especial, notificaremos al grupo si enfrentamos un bloqueo de más de 2 horas. Asimismo, acordamos validar las dudas antes de desarrollar, actualizar el progreso de las tareas continuamente y respetar el esquema de GitFlow para mantener nuestro repositorio limpio.

**Acciones de Mejora**
Para el siguiente sprint, implementaremos dos acciones principales con seguimiento semanal: primero, la consolidación de nuestro flujo DevOps asegurando el uso correcto de ramas, Pull Requests y releases; segundo, una comunicación de valor donde informaremos el estado real de las tareas para tomar decisiones de entrega más acertadas.

**Resultados de la Retrospectiva**
Decidimos conservar nuestras fortalezas, como el trabajo colaborativo y la buena distribución de tareas. Por el contrario, dejaremos de trabajar "a la carrera", evitaremos dejar pendientes para última hora y dejaremos de omitir comentarios o alertas de SonarQube. Para madurar técnicamente, haremos más pruebas unitarias, revisiones de código y sincronizaciones constantes con la rama principal. Finalmente, empezaremos a gestionar nuestra deuda técnica y a documentar mejor el proyecto mediante guías de usuario y vistas de arquitectura.

