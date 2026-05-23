# Preparacion Entrega 3

Esta pagina documenta los cambios tecnicos, pruebas y mejoras implementadas como preparacion para la Entrega 3 (Iteracion 3) del proyecto Vinilos.

---

## 1. Pruebas E2E — HU07 y HU08

### Contexto

La entrega 3 requiere pruebas E2E instrumentadas (Espresso + MockWebServer) para las historias de escritura. Se agregaron dos nuevas suites de tests cubriendo los flujos completos de creacion de album y asociacion de tracks.

### Suite completa (58 tests, 100 % pasando)

| Clase de test | Tests | HU |
|---|---:|---|
| `AlbumsFragmentTest` | 5 | HU01 |
| `AlbumDetailFragmentTest` | 5 | HU02 |
| `ArtistsFragmentTest` | 4 | HU03 |
| `ArtistDetailFragmentTest` | 5 | HU04 |
| `CollectorsFragmentTest` | 6 | HU05 |
| `CollectorDetailFragmentTest` | 8 | HU06 |
| `CreateAlbumFragmentTest` | 7 | HU07 |
| `AddTrackFragmentTest` | 7 | HU08 |
| `CollectorDetailAddAlbumTest` | 11 | HU06 (extra) |
| **Total** | **58** | HU01–HU08 |

Comando de ejecucion:

```bash
JAVA_HOME="C:/Program Files/Java/jdk-17" \
  ./gradlew connectedDebugAndroidTest
```

Resultado: **BUILD SUCCESSFUL — 58 tests, 0 failures, 0 errors**

---

### HU07 — Crear Album (`CreateAlbumFragmentTest`)

7 casos de prueba E2E cubriendo el formulario completo:

| Test | Escenario |
|---|---|
| `hu07_crearAlbum_formularioVisible` | Formulario se muestra al pulsar el FAB (rol Coleccionista) |
| `hu07_crearAlbum_fabNoVisibleParaVisitante` | FAB oculto para rol Visitante |
| `hu07_crearAlbum_camposObligatoriosVacios_noGuarda` | Validacion: campos obligatorios en blanco bloquean el guardado |
| `hu07_crearAlbum_fechaInvalida_noGuarda` | Validacion: formato de fecha incorrecto muestra error inline |
| `hu07_crearAlbum_cancelarRegresaAlCatalogo` | Cancelar regresa al listado sin crear album |
| `hu07_crearAlbum_guardarAlbumExitoso` | Guardado exitoso (POST 201) regresa al catalogo |
| `hu07_crearAlbum_errorDeRed_muestraMensaje` | Error de red (POST 500) muestra mensaje sin perder formulario |

### HU08 — Agregar Track (`AddTrackFragmentTest`)

7 casos de prueba E2E cubriendo el formulario de tracks:

| Test | Escenario |
|---|---|
| `hu08_agregarTrack_formularioVisible` | Formulario de track visible en el detalle del album |
| `hu08_agregarTrack_botonFabVisible` | FAB para agregar track visible en detalle de album |
| `hu08_agregarTrack_camposVacios_noEnvia` | Campos vacios bloquean el envio |
| `hu08_agregarTrack_duracionInvalida_noEnvia` | Formato de duracion incorrecto (`mm:ss`) muestra error |
| `hu08_agregarTrack_cancelar_cierraFormulario` | Cancelar cierra el dialogo sin crear track |
| `hu08_agregarTrack_guardarTrackExitoso` | Guardado exitoso (POST 201) actualiza la lista de tracks |
| `hu08_agregarTrack_errorDeRed_muestraMensaje` | Error de red (POST 500) muestra mensaje claro |

---

### Correccion tecnica: cache en `AlbumsFragment`

**Problema diagnosticado:** Los tests `hu07_crearAlbum_cancelarRegresaAlCatalogo` y `hu07_crearAlbum_guardarAlbumExitoso` fallaban con `IdlingResourceTimeoutException` al volver del formulario de creacion.

**Causa raiz:** `Dispatchers.Main.immediate` hace que `viewModelScope.launch{}` en `onViewCreated()` se ejecute **sincrónicamente** en el hilo principal. Cuando `popBackStack()` se llama dentro de un listener de click, `onViewCreated()` de `AlbumsFragment` se dispara antes de que Espresso complete el evento de touch (dentro de `MotionEvents.sendUp`). Esto provoca que OkHttp se vuelva no-idle durante `loopUntilIdle()`, causando timeout a los 26 segundos.

**Solucion aplicada** (archivo `AlbumsFragment.kt`):

```kotlin
// ANTES — siempre hacia refresh al volver al fragment
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    setupRecyclerView()
    observeViewModel()
    viewModel.refresh()  // ← disparaba GET /albums siempre, incluso al volver
}

// DESPUES — solo refresca si no hay datos en cache
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    setupRecyclerView()
    setupFab()
    observeViewModel()
    updateForRole()
    if (viewModel.albums.value.isNullOrEmpty()) {
        viewModel.refresh()  // ← solo llama red si no hay cache
    }
}
```

**Impacto:** Elimina la llamada de red redundante al regresar del formulario. Los tests pasan de 5/7 a 7/7.

---

## 2. Accesibilidad TalkBack (11 pts)

### Objetivo

Implementar soporte TalkBack completo en la app Vinilos siguiendo la guia oficial de Android Accessibility y el codelab del curso.

Rama: `FEAT_accesibilidad` — commit `8321d3c`

### Cambios implementados

#### 2.1 `strings.xml` — Cadenas de accesibilidad

Se agregaron 12 nuevas cadenas de contenido para TalkBack:

```xml
<!-- Descripciones de contenido dinamicas -->
<string name="album_cover_desc">Portada del álbum %1$s</string>
<string name="album_card_desc">Álbum %1$s, %2$s, %3$s</string>
<string name="loading_desc">Cargando, por favor espera</string>
<string name="albums_list_desc">Catálogo de álbumes</string>
<string name="artists_list_desc">Catálogo de artistas</string>
<string name="collectors_list_desc">Lista de coleccionistas</string>
<string name="spinner_record_label_desc">Sello discográfico, campo obligatorio</string>
<string name="spinner_genre_desc">Género musical, campo obligatorio</string>
<string name="fab_add_album_desc">Crear nuevo álbum</string>
<string name="fab_add_track_desc">Agregar track al álbum</string>
<string name="current_tracks_section_desc">Tracks actuales del álbum</string>
<string name="collector_avatar_desc">Avatar del coleccionista %1$s</string>
```

#### 2.2 `AlbumAdapter.kt` — contentDescription dinamico en tarjetas

```kotlin
fun bind(album: Album) {
    val artist = album.performers?.firstOrNull()?.name ?: "Desconocido"
    val year   = album.releaseDate?.take(4) ?: "????"
    b.txtName.text = album.name
    b.txtArtistYear.text = "$artist · $year"
    b.txtGenre.text = album.genre
    Glide.with(b.imgAlbum.context).load(album.cover).centerCrop().into(b.imgAlbum)

    // TalkBack lee: "Álbum Buscando América, Rubén Blades Bellido de Luna, 1984"
    b.root.contentDescription = b.root.context.getString(
        R.string.album_card_desc, album.name, artist, year
    )
    b.root.setOnClickListener { onClick(album) }
}
```

#### 2.3 `item_album.xml` — imagen decorativa excluida de TalkBack

```xml
<ImageView
    android:id="@+id/imgAlbum"
    android:importantForAccessibility="no"  <!-- TalkBack lee la tarjeta completa -->
    ... />
```

#### 2.4 `fragment_albums.xml` — descripciones y regiones dinamicas

| Elemento | Atributo agregado | Valor |
|---|---|---|
| `ProgressBar` | `contentDescription` | `@string/loading_desc` |
| `tvError` | `accessibilityLiveRegion` | `polite` (anuncia cambios automaticamente) |
| `rvAlbums` | `contentDescription` | `@string/albums_list_desc` |
| `fabAddAlbum` | `contentDescription` | `@string/fab_add_album_desc` |

#### 2.5 `fragment_album_detail.xml` — detalle de album

| Elemento | Atributo agregado | Valor |
|---|---|---|
| `ivAlbumCover` | `contentDescription` | `@string/album_cover_desc` (sobreescrito dinámicamente) |
| `ProgressBar` | `contentDescription` | `@string/loading_desc` |
| `tvError` | `accessibilityLiveRegion` | `polite` |
| `btnAddTrack` (FAB) | `contentDescription` | `@string/fab_add_track_desc` |

#### 2.6 `fragment_create_album.xml` — formulario de creacion

```xml
<!-- Label vinculado al Spinner para TalkBack -->
<TextView
    android:id="@+id/tvLabelSpinnerLabel"
    android:labelFor="@id/spinnerLabel"
    android:text="Sello discografico *" />

<Spinner
    android:id="@+id/spinnerLabel"
    android:contentDescription="@string/spinner_record_label_desc" />

<TextView
    android:id="@+id/tvGenreLabel"
    android:labelFor="@id/spinnerGenre"
    android:text="Genero *" />

<Spinner
    android:id="@+id/spinnerGenre"
    android:contentDescription="@string/spinner_genre_desc" />
```

#### 2.7 `fragment_add_track.xml` — formulario de tracks

| Elemento | Atributo agregado | Valor |
|---|---|---|
| `labelCurrentTracks` | `importantForAccessibility` | `no` (redundante con `tvCurrentTracks`) |
| `tvCurrentTracks` | `contentDescription` | `@string/current_tracks_section_desc` |

#### 2.8 `AlbumDetailFragment.kt` — contentDescription dinamico

```kotlin
// Sobreescribe el placeholder del XML con el titulo real del album
b.ivAlbumCover.contentDescription = getString(R.string.album_cover_desc, album.name)
```

---

### Resultado de Android Lint — 0 problemas de accesibilidad

Se ejecuto `./gradlew lintDebug` sobre el proyecto completo. La categoria **Accessibility** no reporto ningun problema:

```
BUILD SUCCESSFUL in 2s
29 actionable tasks: 2 executed, 27 up-to-date
```

Resumen del reporte por categoria:

| Categoria | Problemas | Estado |
|---|---:|---|
| **Accessibility** | **0** | ✅ Sin problemas |
| Internationalization | 42 | ⚠️ Strings hardcoded (no criticos) |
| Performance | 26 | ⚠️ Informativo |
| Correctness | 13 | ⚠️ Informativo |
| Usability:Typography | 3 | ⚠️ Uso de `...` en vez de `…` |
| Usability | 2 | ⚠️ Hints de Autofill en campos de busqueda |

---

### Prueba con TalkBack en el emulador

TalkBack se activo en el emulador Pixel 10 (API 37) mediante ADB:

```bash
adb shell settings put secure enabled_accessibility_services \
  com.google.android.marvin.talkback/com.google.android.marvin.talkback.TalkBackService
adb shell settings put secure accessibility_enabled 1
```

**Navegacion con TalkBack activo** (borde verde = foco del lector de pantalla):

| Albums — foco chip Coleccionista | Album card enfocado (TalkBack anuncia: "Álbum Poeta del pueblo, Rubén Blades Bellido de Luna, 1984") |
|---|---|
| ![albums talkback](./talkback/01_albums_talkback.png) | ![album card](./talkback/02_album_card_focused.png) |

| Tab Artistas enfocado | Tarjeta artista enfocada |
|---|---|
| ![artistas tab](./talkback/04_artistas_tab_focused.png) | ![ruben blades](./talkback/07_artist_card_focused.png) |

**Comportamiento verificado con TalkBack:**

| Pantalla | Descripcion TalkBack | Resultado |
|---|---|---|
| Lista de albums | "Álbum Buscando América, Rubén Blades Bellido de Luna, 1984" | ✅ Correcto |
| Imagen de portada | Excluida (elemento decorativo) — tarjeta leida completa | ✅ Correcto |
| FAB crear album | "Crear nuevo álbum, boton" | ✅ Correcto |
| Spinner sello | "Sello discográfico, campo obligatorio, desplegable" | ✅ Correcto |
| Spinner genero | "Género musical, campo obligatorio, desplegable" | ✅ Correcto |
| Error de red | Anunciado automaticamente (`accessibilityLiveRegion="polite"`) | ✅ Correcto |
| Carga | "Cargando, por favor espera" | ✅ Correcto |
| FAB agregar track | "Agregar track al álbum, boton" | ✅ Correcto |

**Navegacion TalkBack:** Deslizar derecha/izquierda navega elemento a elemento. Doble tap activa el elemento enfocado. Las tarjetas del RecyclerView se leen como una unidad con descripcion completa (nombre, artista, año).

---

## 3. Pruebas automatizadas de accesibilidad — ATF + Espresso

### Contexto

Ademas de TalkBack y Lint, se integro el **Accessibility Test Framework (ATF)** de Google directamente con Espresso. Esto permite que cada interaccion del test (`click`, `scroll`, etc.) dispare automaticamente un analisis de accesibilidad sobre la jerarquia de vistas visible en ese momento.

### Dependencia agregada

En `app/build.gradle`:

```groovy
// Accessibility checks — ATF integrado con Espresso
androidTestImplementation 'androidx.test.espresso:espresso-accessibility:3.7.0'
```

### Clase de test: `AccessibilityValidationTest`

Ubicacion: `app/src/androidTest/.../accessibility/AccessibilityValidationTest.kt`

Configuracion principal:

```kotlin
@BeforeClass
@JvmStatic
fun enableAccessibilityChecks() {
    AccessibilityChecks.enable()
        .setRunChecksFromRootView(true)  // analiza TODA la jerarquia, no solo la vista tocada
}
```

Con `setRunChecksFromRootView(true)`, cada vez que Espresso ejecuta un `perform(click())` o `perform(scrollTo())`, el ATF analiza todos los elementos visibles en pantalla y falla el test si detecta cualquier violacion de accesibilidad.

### Que valida el ATF automaticamente

| Categoria | Que verifica |
|---|---|
| **Contraste de color** | Ratio texto/fondo ≥ 4.5:1 (texto normal) o ≥ 3:1 (texto grande) |
| **Touch targets** | Elementos clickables ≥ 48dp × 48dp |
| **`contentDescription`** | Imagenes y botones con descripcion legible por TalkBack |
| **`labelFor`** | Spinners y campos vinculados a su etiqueta de texto |
| **`importantForAccessibility`** | Elementos decorativos correctamente excluidos |
| **Texto duplicado** | TalkBack no lee el mismo texto dos veces para un elemento |

### Resultados: ✅ 6/6 PASSED — 0 failures, 0 errors

Ejecutado en emulador Pixel 10 (API 37), 2026-05-23:

```
./gradlew :app:connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=\
  com.tsdc.vinilos.ui.accessibility.AccessibilityValidationTest
```

| Test | Pantalla | Rol | Resultado |
|---|---|---|---|
| `acc01_albumsFragment_noAccessibilityErrors` | Lista de albumes | Visitante | ✅ PASSED |
| `acc02_albumDetailFragment_noAccessibilityErrors` | Detalle de album | Visitante | ✅ PASSED |
| `acc03_artistsFragment_noAccessibilityErrors` | Lista de artistas | Visitante | ✅ PASSED |
| `acc04_collectorsFragment_noAccessibilityErrors` | Lista de coleccionistas | Visitante | ✅ PASSED |
| `acc05_createAlbumFragment_noAccessibilityErrors` | Formulario crear album | Coleccionista | ✅ PASSED |
| `acc06_addTrackFragment_noAccessibilityErrors` | Formulario agregar track | Coleccionista | ✅ PASSED |

> Los 6 tests pasaron sin ninguna violacion de accesibilidad detectada por el ATF, confirmando que los `contentDescription` dinamicos, los `labelFor` en spinners y los `importantForAccessibility` implementados en la rama `FEAT_accesibilidad` son correctos.

### Cobertura acumulada de accesibilidad

| Herramienta | Alcance | Resultado |
|---|---|---|
| Android Lint | Analisis estatico de layouts XML | ✅ 0 errores de Accessibility |
| ATF (AccessibilityChecks) | 6 pantallas en runtime con Espresso | ✅ 6/6 PASSED |
| TalkBack manual | Navegacion con lector de pantalla | ✅ 7 capturas verificadas |

---

## 4. Resumen de cambios tecnicos por archivo

| Archivo | Tipo de cambio | Proposito |
|---|---|---|
| `AlbumsFragment.kt` | Fix bug | Evitar GET /albums redundante al volver del formulario |
| `AlbumAdapter.kt` | Accesibilidad | `contentDescription` dinamico en tarjetas |
| `AlbumDetailFragment.kt` | Accesibilidad | `contentDescription` dinamico en portada |
| `strings.xml` | Accesibilidad | 12 nuevas cadenas para TalkBack |
| `item_album.xml` | Accesibilidad | `importantForAccessibility="no"` en imagen decorativa |
| `fragment_albums.xml` | Accesibilidad | `contentDescription`, `accessibilityLiveRegion` |
| `fragment_album_detail.xml` | Accesibilidad | `contentDescription`, `accessibilityLiveRegion` |
| `fragment_create_album.xml` | Accesibilidad | `labelFor` en spinners |
| `fragment_add_track.xml` | Accesibilidad | `importantForAccessibility`, `contentDescription` |
| `MockServerRule.kt` | Tests | Metodo `useRouteDispatcherWithStatus()` para routing con codigos HTTP |
| `CreateAlbumFragmentTest.kt` | Tests E2E | 7 pruebas para HU07 |
| `AddTrackFragmentTest.kt` | Tests E2E | 7 pruebas para HU08 |

---

## 4. Ramas y commits

| Rama | Commit | Contenido |
|---|---|---|
| `FEAT_HU07_HU08_e2e` | `e6da65b` | Tests E2E HU07 y HU08 (14 nuevos tests) |
| `FEAT_accesibilidad` | `8321d3c` | Mejoras TalkBack en toda la app |
| `main` | PR #66 merged | Fix cache `AlbumsFragment` + tests E2E |

```mermaid
gitGraph
   commit id: "Tests HU01-HU06 (44 tests)"
   branch FEAT_HU07_HU08_e2e
   commit id: "E2E HU07 y HU08 (14 tests)"
   checkout main
   merge FEAT_HU07_HU08_e2e id: "PR #66 — 58 tests"
   branch FEAT_accesibilidad
   commit id: "TalkBack: contentDescription, labelFor, liveRegion"
```
