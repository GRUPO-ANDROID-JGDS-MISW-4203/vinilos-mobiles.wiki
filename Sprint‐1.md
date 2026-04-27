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

- Arquitectura disponible en [Arquitectura](./Arquitectura.md).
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

- Unitarias:
  - ViewModel (estado loading/success/error).
  - Repository (fallback/error de red).
- E2E (Espresso):
  - HU01: listar albumes, scroll, render inicial.
  - HU02: navegar de lista a detalle y visualizar campos.

### Componentes esperados de la estrategia

- Objetivo de pruebas por HU.
- Tipos de prueba (unitaria, E2E).
- Datos de prueba (assets/mocks).
- Criterios de salida (pass/fail, defectos abiertos).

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

Estrategia y artefactos referenciados: [Documento de estrategia Sprint 1](https://uniandes-my.sharepoint.com/:w:/g/personal/d_cabarcasb_uniandes_edu_co/IQC_icqx1Wb5R5niKC__FU2rAQMqWx9edbwdMl2luhOxglU?e=IA4Snc)

Resultados locales:

- `gradle assembleDebug`: PASS
- `gradle test`: PASS
- `gradle lint`: PASS
- `gradle connectedAndroidTest`: PASS

Cobertura HU02 automatizada en Espresso (agregada en rama HU02):

- navegación catálogo -> detalle de álbum
- visualización de datos principales del álbum
- estado de loading en detalle
- estado de error y opción de reintento

## APK y release

- APK: generado localmente con `gradle assembleDebug`.
- Release: pendiente crear tag en `main` para version entregable.
- Estado actual del criterio:
  - APK disponible en repo: generado localmente, pendiente publicación en artefactos del sprint.
  - Tag release en `main`: pendiente.
  - Codigo definitivo en `main`: pendiente integración vía PR desde rama HU02.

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

**Fecha:** Pendiente confirmar  
**Hora:** Pendiente confirmar  
**Medio:** Meet / Slack  
**Asistentes:** Pendiente confirmar

**Objetivo sugerido:** seguimiento de cierre de Sprint 1, estado HU01/HU02, resultados de pruebas y plan de entrega.

**Decisiones:**
- Validar estado final de HU01 y HU02 en rama objetivo.
- Consolidar evidencia de pruebas ejecutadas (`test`, `connectedAndroidTest`, `lint`).
- Confirmar evidencia de APK y estrategia de release/tag.

**Evidencia (agregar link real):**
- Grabacion semana 4: `PENDIENTE_LINK_SHAREPOINT_SEMANA_4`
- Soporte adicional (acta/bitacora/capturas): `PENDIENTE_LINK_SOPORTE`

**Estado criterio practicas agiles (Sprint 1):**
- Semana 3: con evidencia.
- Semana 4: estructura lista; pendiente reemplazar enlaces placeholder por links reales.

## Riesgos y acciones

- Riesgo: divergencia entre arquitectura documentada y codigo en rama principal.
- Accion: integrar avances HU01/HU02 y publicar evidencia de pruebas por sprint.
