# Trazabilidad HU01-HU02 (Iteracion 1)

## Ramas evaluadas

- `origin/FEAT_HU01_Albumes`
- `origin/FEAT_HU02_DetalleAlbum`
- `origin/feature/HU02-detalle-album`

## Matriz de cumplimiento tecnico

| Criterio | FEAT_HU01_Albumes | FEAT_HU02_DetalleAlbum | feature/HU02-detalle-album |
|---|---|---|---|
| MVVM (ViewModel) | Evidencia (`viewmodel/AlbumViewModel.kt`) | Evidencia (`viewmodel/AlbumViewModel.kt`) | Sin evidencia clara |
| Repository | Evidencia (`repository/AlbumRepository.kt`) | Evidencia (`repository/AlbumRepository.kt`) | Sin evidencia clara |
| Service Adapter/API | Evidencia (`network/VinylsApiService.kt`) | Evidencia (`network/VinylsApiService.kt`) | Sin evidencia clara |
| HU01 UI | Evidencia (`ui/albums/AlbumsFragment.kt`, `AlbumAdapter.kt`) | Evidencia | Implementacion basica UI |
| HU02 UI | Parcial | Evidencia (`AlbumDetailFragment.kt`, `TrackAdapter.kt`) | Parcial |
| Pruebas automatizadas | Evidencia androidTest (`AlbumsFragmentTest.kt`) | Evidencia androidTest (`AlbumsFragmentTest.kt`, `AlbumDetailFragmentTest.kt`) | Sin evidencia androidTest |

## Brechas frente a rubricas

1. Falta consolidar estas evidencias en `main`.
2. Falta reportar resultados de ejecucion de pruebas por sprint.
3. Falta formalizar release/tag en rama principal para entrega.

## Accion recomendada

- Integrar cambios HU01/HU02 a `main` (via flujo GitFlow del equipo).
- Ejecutar y registrar `test`, `connectedAndroidTest` y `lint`.
- Publicar evidencia en `wiki/Sprint-1.md` y README.
