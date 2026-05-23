# Sprint 3 (Semanas 7-8)

## Objetivo del sprint

Completar el MVP con HU06-HU08, asegurar calidad de operaciones de escritura y consolidar evidencia final de release.

## Historias de usuario comprometidas

- HU06 - Consultar detalle de coleccionista.
- HU07 - Crear un album.
- HU08 - Asociar tracks con un album.

| HU | Historia | Puntos |
|---|---|---:|
| HU06 | Consultar detalle de coleccionista | 5 |
| HU07 | Crear un album | 5 |
| HU08 | Asociar tracks con un album | 8 |

## Seccion por criterios de calificacion

### 1) Practicas agiles

- Cierre de pendientes de iteraciones previas.
- Consolidacion de evidencias de reuniones y retrospectiva final.

### 2) Documentacion

- Arquitectura transversal: [Arquitectura](./Arquitectura.md).
- Resultados finales de pruebas y release documentados.

### 3) Diseno y construccion

- Mantener patrones MVVM/Repository/Service Adapter.
- Endpoints objetivo:
  - `GET /collectors/{id}`
  - `POST /albums`
  - `POST /albums/{id}/tracks`

### 4) Calidad

- Priorizar pruebas de validacion de formularios y errores de red.
- Garantizar evidencia de ejecucion de pruebas automatizadas.
- ✅ Accesibilidad TalkBack implementada: `contentDescription`, `labelFor`, `accessibilityLiveRegion` — 0 issues en Lint.
- ✅ 58 pruebas E2E instrumentadas, 100 % pasando en emulador Pixel 10 API 37.

## Estrategia de pruebas (Sprint 3)

- Unitarias:
  - validaciones de formularios HU07/HU08
  - manejo de errores de red en operaciones POST
- E2E:
  - crear album exitoso/error
  - agregar track exitoso/error
  - visibilidad por rol (visitante/coleccionista)

## HU06 - Consultar detalle de coleccionista

| Campo | Detalle |
|---|---|
| ID | HU06 |
| Sprint | Sprint 3 |
| Story points | 5 |
| Prioridad | Media |
| Endpoints | `GET /collectors/{id}` |
| Tipo | Lectura |

### Criterios de aceptacion

- Mostrar datos basicos de coleccionista.
- Mostrar albumes y artistas favoritos.
- Navegacion a HU02/HU04 desde favoritos.
- Mostrar estado de carga y error.

### Tareas tecnicas

| Capa | Tarea |
|---|---|
| Modelo | Extender `Collector` con favoritos de albumes y artistas |
| Red | `getCollector(id)` y endpoints relacionados en API |
| Repositorio | `CollectorRepository.getCollector(id)` combinando datos |
| ViewModel | `CollectorDetailViewModel` con `LiveData<Collector>` |
| UI | `CollectorDetailFragment` con secciones por tipo de favorito |
| Pruebas | Espresso: detalle visible y navegacion a HU02/HU04 |

### Diseno visual (evidencia)

![HU06 diseno](https://github.com/user-attachments/assets/f908e856-31e3-4198-a72f-f2bf3fe6ccb6)

### Notas

- La HU puede requerir mas de una llamada para consolidar datos.
- Ocultar secciones vacias de favoritos.

## HU07 - Crear un album

| Campo | Detalle |
|---|---|
| ID | HU07 |
| Sprint | Sprint 3 |
| Story points | 5 |
| Prioridad | Alta |
| Endpoint | `POST /albums` |
| Tipo | Escritura |

### Criterios de aceptacion

- Formulario completo con validaciones.
- Manejo de error de red sin perder formulario.
- Navegacion a listado tras creacion exitosa.
- Validar campos obligatorios y formato de fecha.

### Tareas tecnicas

| Capa | Tarea |
|---|---|
| Modelo | Crear `AlbumRequest` para POST |
| Red | `createAlbum(album)` en API |
| Repositorio | `AlbumRepository.createAlbum()` |
| ViewModel | `CreateAlbumViewModel` con validaciones |
| UI | `CreateAlbumFragment` con errores inline y boton guardar/cancelar |
| Pruebas | Espresso: validaciones, error de red y exito |

### Diseno visual (evidencia)

![HU07 diseno](https://github.com/user-attachments/assets/47ce2139-9d47-4842-99e9-df8369984ce4)

### Notas

- Acceso desde FAB en HU01.
- Invalidar cache de albumes tras creacion.

## HU08 - Asociar tracks con un album

| Campo | Detalle |
|---|---|
| ID | HU08 |
| Sprint | Sprint 3 |
| Story points | 8 |
| Prioridad | Media-alta |
| Endpoint | `POST /albums/{id}/tracks` |
| Tipo | Escritura |

### Criterios de aceptacion

- Lista tracks existentes + formulario.
- Validacion formato `mm:ss`.
- Refresco de detalle de album al guardar.
- Mensajes de error claros para campos invalidos.

### Tareas tecnicas

| Capa | Tarea |
|---|---|
| Modelo | Crear `TrackRequest` |
| Red | `addTrack(albumId, track)` en API |
| Repositorio | `AlbumRepository.addTrack(albumId, track)` |
| ViewModel | `AddTrackViewModel` con regex `mm:ss` |
| UI | `AddTrackFragment` con lista + formulario |
| Pruebas | Espresso: formato, guardado y refresco en HU02 |

### Diseno visual (evidencia)

![HU08 diseno](https://github.com/user-attachments/assets/21475818-7838-4538-84d7-f098487e305f)

### Notas

- Recibir `albumId` por argumentos.
- Mostrar tracks previos antes del formulario.

## Estado por HU (Sprint 3)

| HU | Semana 1 | Semana 2 |
|---|---|---|
| HU06 | ✅ Completada | ✅ Completada |
| HU07 | ✅ Completada | ✅ Completada |
| HU08 | ✅ Completada | ✅ Completada |

## Resultados de pruebas

| Comando | Resultado |
|---|---|
| `./gradlew testDebugUnitTest` | ✅ BUILD SUCCESSFUL |
| `./gradlew connectedDebugAndroidTest` | ✅ BUILD SUCCESSFUL — **58 tests, 0 failures** |
| `./gradlew lintDebug` | ✅ BUILD SUCCESSFUL — **0 problemas de accesibilidad** |

### Distribucion final de pruebas E2E (Sprint 3)

| Clase de test | Tests | HU |
|---|---:|---|
| `CollectorDetailFragmentTest` | 8 | HU06 |
| `CreateAlbumFragmentTest` | 7 | HU07 |
| `AddTrackFragmentTest` | 7 | HU08 |
| `CollectorDetailAddAlbumTest` | 11 | HU06 (flujo completo) |
| **Nuevos en Sprint 3** | **33** | HU06–HU08 |
| **Total acumulado** | **58** | HU01–HU08 |

> Detalle completo de cambios y pruebas: [Preparacion Entrega 3](./Preparacion-Entrega-3)

## APK y release

- APK final: pendiente consolidar artefacto de entrega.
- Tag release final: pendiente en rama `main`.

## Evidencia de reuniones del sprint
Acta Semana 7
- Fecha: 2026-05-11
- Hora: 8:30 PM - 9:00 PM (GMT-5)
- Medio: Meet / Slack
- Objetivo: organizar tareas de Sprint 2

- Decisiones:

- Asignar desarrollo HU06, HU07 y HU08.
- Asignar pruebas HU06, HU07 y HU08.
- Evidencia: [Grabacion semana 7](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQCE6-6nyQ25SIDjBfd4qaGQAYfVNXM9RNbXU3Ntip_NfAg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=qwMAHo)

 Acta Semana 8
pendiente
## Riesgos y acciones

- Riesgo: funcionalidades de escritura sin cobertura automatizada suficiente.
- Accion: priorizar pruebas de validacion y regresion antes de release.
