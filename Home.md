<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🎵 Vinilos App Nativa Android — Wiki del proyecto</h1>
<p>[Descripción breve de la aplicación y su propósito]. Desarrollada en [lenguaje] como parte del curso <strong>[Nombre del curso]</strong> · [Universidad].</p>
<blockquote>
<p><strong>Stack:</strong> [Tecnología 1] · [Tecnología 2] · [Patrón arquitectural] · [Librería HTTP] · [Base de datos local] · [Navegación]
<strong>Backend:</strong> [Nombre del backend] · URL base: <code>[URL base de la API]</code></p>
</blockquote>
<hr>
<h2>📊 Resumen del proyecto</h2>

Item | Detalle
-- | --
Historias de usuario (MVP) | 8 (HU01 – HU08)
Story points totales | [N] puntos
Sprints de desarrollo | 3 iteraciones de 2 semanas
Inception| 1 iteraciones de 2 semanas
Duración total | 8 semanas
Equipo | 4 integrantes
Repositorio del proyecto | [Ver Repositorio](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles) |
Tablero GitHub Projects | [Ver tablero](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/projects?query=is%3Aopen) |
Repositorio backend BackVynils | [github.com/TheSoftwareDesignLab/BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) |

<!--<hr>
<h2>📁 Estructura del repositorio</h2>
<pre><code>vinilos-mobiles/
├── [carpeta principal]/
│   └── [ruta al código fuente]/
│       ├── [paquete 1]/     → [descripción]
│       ├── [paquete 2]/     → [descripción]
│       ├── [paquete 3]/     → [descripción]
│       └── [paquete 4]/     → [descripción]
├── README.md                → [descripción]
└── wiki/                    → [descripción]
</code></pre>
<hr>-->
</body></html>
</body>
</html>

---

## 👥 Equipo de desarrollo

| Integrante | Rol | GitHub |
|---|---|---|
| Juan Carlos Lopez |Dev| [@juanka0129](https://github.com/juanka0129)|
| Giovanny Canasto |Dev| [@giova555](https://github.com/giova555) |
| Santiago Guerrero |Dev| [@DSantiagoGuerrero](https://github.com/DSantiagoGuerrero) |
| David Cabarcas |Dev| [@dcabarcasb](https://github.com/dcabarcasb) |

**Reunión fija:** Lunes · 12:00 PM – 12:30:PM (GMT-5)  
**Canal de comunicación:** Slack
**Canal de código:** GitHub · rama `Main` como integración principal

---

## 🗂️ Secciones del proyecto

### [Inception](./Inception) · Semanas 1–2
Planeación del proyecto, backlog de producto, diseño UX/UI y configuración del equipo.
- ⬜ Repositorio GitHub con GitFlow configurado (./Inception/pag1)
- ⬜ Backlog HU01–HU08 con estimación en story points (Fibonacci) (./Inception/doc1)
- ⬜ Prototipo UX/UI navegable con las 8 pantallas del MVP (./Inception/doc2)
- ⬜ Reglas de trabajo y franja de reunión del equipo (./Inception/doc3)
---

### [Sprint 1](./Sprint-1) · Semanas 3–4 · 8 story points
Consulta del catálogo y detalle de álbumes. Base de navegación y consumo de la API.
 
| HU | Historia | Pts |
|---|---|---|
| HU01 | Consultar catálogo de álbumes | 3 |
| HU02 | Consultar la información detallada de un álbum | 5 |

**Entregables:** [Lista de entregables del sprint]

---

### [Sprint 2](./Sprint-2) · Semanas 5–6 · 13 story points
Directorio de artistas y comunidad de coleccionistas. Análisis de desempeño.
 
| HU | Historia | Pts |
|---|---|---|
| HU03 | Consultar el listado de artistas | 3 |
| HU04 | Consultar la información detallada de un artista | 5 |
| HU05 | Consultar listado de coleccionistas | 5 |

**Entregables:** [Lista de entregables del sprint]

---

### [Sprint 3](./Sprint-3) · Semanas 7–8 · 13 story points
Detalle de coleccionista y operaciones de escritura. Pruebas de accesibilidad y exploración sistemática.
 
| HU | Historia | Pts |
|---|---|---|
| HU06 | Consultar la información detallada de coleccionista | 5 |
| HU07 | Crear un álbum | 5 |
| HU08 | Asociar tracks con un álbum | 8 |

**Entregables:** [Lista de entregables del sprint]


## 📋 Backlog del MVP
 
| ID | Historia de usuario | Story points | Sprint |
|---|---|---|---|
| [HU01](./HU01-Consultar-catalogo-de-albumes) | Consultar catálogo de álbumes | 3 | Sprint 1 |
| [HU02](./HU02-Consultar-detalle-de-album) | Consultar la información detallada de un álbum | 5 | Sprint 1 |
| [HU03](./HU03-Consultar-listado-de-artistas) | Consultar el listado de artistas | 3 | Sprint 2 |
| [HU04](./HU04-Consultar-detalle-de-artista) | Consultar la información detallada de un artista | 5 | Sprint 2 |
| [HU05](./HU05-Consultar-listado-de-coleccionistas) | Consultar listado de coleccionistas | 5 | Sprint 2 |
| [HU06](./HU06-Consultar-detalle-de-coleccionista) | Consultar la información detallada de coleccionista | 5 | Sprint 3 |
| [HU07](./HU07-Crear-un-album) | Crear un álbum | 5 | Sprint 3 |
| [HU08](./HU08-Asociar-tracks-con-un-album) | Asociar tracks con un álbum | 8 | Sprint 3 |
| **Total** | | **34 pts** | |

---

## ⚙️ Reglas de trabajo en equipo

1. Asistencia obligatoria a la reunión de los lunes..
2. Todo PR debe ser revisado y aprobado por al menos un compañero antes de hacer merge. Modalidad: **squash and merge**.
3. Toda tarea debe estar registrada como issue en el tablero antes de comenzar la implementación.
4. El código debe pasar todas las pruebas locales antes de hacer push a `develop`.
5. Los commits siguen el formato: `feat(HU01): descripción breve del cambio`.
6. Respetar los tiempos de entrega acordados. Informar al equipo con anticipación si hay bloqueos.
 

---

## 🔗 Recursos y referencias

| Recurso | Enlace |
|---|---|
| [Nombre del recurso] | [URL] |
| [Nombre del recurso] | [URL] |
| [Nombre del recurso] | [URL] |
| [Nombre del recurso] | [URL] |
| [Nombre del recurso] | [URL] |
