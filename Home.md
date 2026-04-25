# Vinilos App Nativa Android - Wiki del proyecto (HOME)

Aplicacion movil nativa Android para la plataforma **Vinilos**, desarrollada en **Kotlin** como parte del curso de Ingenieria de Software para Aplicaciones Moviles de la Maestria en Ingenieria de Software (MISO) - Universidad de los Andes.

> Stack: Kotlin · Android SDK · MVVM · Retrofit · Room · Navigation Component · LiveData  
> Backend de referencia: BackVynils  
> Repositorio backend: `https://github.com/TheSoftwareDesignLab/BackVynils`  
> URL base API: `https://backvynils-q6yc.onrender.com/`

---

## Resumen del proyecto

| Item | Detalle |
|---|---|
| MVP | 8 historias de usuario (HU01-HU08) |
| Story points totales | 34 puntos |
| Iteracion actual | Sprint 1 |
| Sprints de desarrollo | 3 iteraciones de 2 semanas |
| Duracion total | 8 semanas |
| Equipo | 4 integrantes |
| Repositorio | [Ver repositorio](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles) |
| Tablero | [Ver tablero](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/projects) |
| Wiki | [Ver wiki](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki) |
| Backend | [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) |

---

## Equipo de desarrollo

| Integrante | Rol | GitHub |
|---|---|---|
| Juan Carlos Lopez | Developer | [@juanka0129](https://github.com/juanka0129) |
| Giovanny Canasto | Developer | [@giova555](https://github.com/giova555) |
| Santiago Guerrero | Developer | [@DSantiagoGuerrero](https://github.com/DSantiagoGuerrero) |
| David Cabarcas | Developer | [@dcabarcasb](https://github.com/dcabarcasb) |

---

## Secciones del proyecto

### [Inception](./Inception.md) - Semanas 1-2

Planeacion del proyecto, backlog de producto, diseno UX/UI, reglas de trabajo y configuracion del repositorio.

- [x] Repositorio GitHub publico
- [x] Milestones de Sprint 1, Sprint 2 y Sprint 3
- [x] Wiki con secciones por iteracion
- [x] Backlog HU01-HU08 con story points
- [x] Reglas de trabajo y franja fija del lunes
- [x] User Story Map
- [x] Arquitectura inicial
- [x] Prototipo UX/UI navegable
- [x] Issues por tarea de implementacion

### [Sprint 1](./Sprint-1.md) - Semanas 3-4 - 8 story points

Consulta del catalogo y detalle de albumes. Base de navegacion y consumo de la API.

| HU | Historia | Pts | Responsable lider |
|---|---|---:|---|
| HU01 | Consultar catalogo de albumes | 3 | Giovanny Canasto |
| HU02 | Consultar la informacion detallada de un album | 5 | Juan Carlos Lopez |

**Entregables del sprint:** estrategia de pruebas, artefactos de prueba, enlace al repositorio, APK, README tecnico y documentos de diseno/arquitectura.

### [Sprint 2](./Sprint-2.md) - Semanas 5-6 - 13 story points

Directorio de artistas y comunidad de coleccionistas. Consolidacion de integracion y primeras validaciones de desempeno.

| HU | Historia | Pts | Responsable lider |
|---|---|---:|---|
| HU03 | Consultar el listado de artistas | 3 | Santiago Guerrero |
| HU04 | Consultar la informacion detallada de un artista | 5 | David Cabarcas |
| HU05 | Consultar listado de coleccionistas | 5 | Giovanny Canasto |

**Entregables del sprint:** estrategia de pruebas, artefactos de prueba, enlace al repositorio, APK, README tecnico y documentos de diseno/arquitectura.

### [Sprint 3](./Sprint-3.md) - Semanas 7-8 - 18 story points

Detalle de coleccionista y operaciones de escritura. Pruebas de accesibilidad, calidad y cierre funcional del MVP.

| HU | Historia | Pts | Responsable lider |
|---|---|---:|---|
| HU06 | Consultar la informacion detallada de coleccionista | 5 | Juan Carlos Lopez |
| HU07 | Crear un album | 5 | Santiago Guerrero |
| HU08 | Asociar tracks con un album | 8 | David Cabarcas |

**Entregables del sprint:** estrategia de pruebas, artefactos de prueba, enlace al repositorio, APK, README tecnico y documentos de diseno/arquitectura.

---

## Backlog

Ver detalle de historias por iteracion en:

- [Inception](./Inception.md)
- [Sprint 1](./Sprint-1.md)
- [Sprint 2](./Sprint-2.md)
- [Sprint 3](./Sprint-3.md)

## Backlog del MVP

| ID | Historia de usuario | Story points | Sprint | Responsables |
|---|---|---:|---|---|
| HU01 | Consultar catalogo de albumes | 3 | Sprint 1 | Giovanny Canasto |
| HU02 | Consultar la informacion detallada de un album | 5 | Sprint 1 | Juan Carlos Lopez |
| HU03 | Consultar el listado de artistas | 3 | Sprint 2 | Santiago Guerrero |
| HU04 | Consultar la informacion detallada de un artista | 5 | Sprint 2 | David Cabarcas |
| HU05 | Consultar listado de coleccionistas | 5 | Sprint 2 | Giovanny Canasto |
| HU06 | Consultar la informacion detallada de coleccionista | 5 | Sprint 3 | Juan Carlos Lopez |
| HU07 | Crear un album | 5 | Sprint 3 | Santiago Guerrero |
| HU08 | Asociar tracks con un album | 8 | Sprint 3 | David Cabarcas |
| **Total** |  | **34** |  |  |

### Criterio de estimacion

Se uso la secuencia de Fibonacci (1, 2, 3, 5, 8), considerando complejidad tecnica, dependencias de backend, volumen UI y esfuerzo de pruebas.

### Distribucion por sprint

- Sprint 1: HU01 (3) + HU02 (5) = 8
- Sprint 2: HU03 (3) + HU04 (5) + HU05 (5) = 13
- Sprint 3: HU06 (5) + HU07 (5) + HU08 (8) = 18

---

## Arquitectura y trazabilidad

- [Arquitectura](./Arquitectura.md)
- [Trazabilidad HU01-HU02](./HU01-HU02-Trace.md)

---

## Evidencias legacy (Wiki GitHub original)

Estos enlaces se conservan para mantener trazabilidad completa con la documentacion historica del equipo:

- [Inception (legacy)](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki/Inception)
- [Sprint 1 (legacy)](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki/Sprint-1)
- [Sprint 2 (legacy)](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki/Sprint-2)
- [Sprint 3 (legacy)](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki/Sprint-3)
- [BackLog (legacy)](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki/BackLog)
- [ReglasTrabajo (legacy)](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki/ReglasTrabajo)
- [Arquitectura (legacy)](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki/Arquitectura)
- [User Story Map (legacy)](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki/User-Story-Map)
- [Acta Semana 1 (legacy)](https://github.com/GRUPO-ANDROID-JGDS-MISW-4203/vinilos-mobiles/wiki/Acta-Semana-1)

### Evidencias visuales historicas

![Avance inception](https://github.com/user-attachments/assets/b30e24a6-dd66-4947-993b-dfb8d81cf8f0)
![User story map](https://github.com/user-attachments/assets/c8d35ab8-884a-4301-80a5-0d7d652696d0)

---

## Criterios transversales de evaluacion

1. Practicas agiles (repositorio, actas, retrospectiva, seguimiento).
2. Documentacion (orden por iteracion, arquitectura, estrategia de pruebas).
3. Diseno y construccion (coherencia arquitectura-codigo, patrones, API REST, README tecnico).
4. Calidad (estrategia de pruebas, pruebas automatizadas, ejecucion, resultados reportados).

---

## Recursos y referencias

- [Repositorio backend BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils)
- [Dribbble - Mobile App](https://dribbble.com/search/mobile%20app)
- [Dribbble - Material Design](https://dribbble.com/search/material%20design)
- [Libro Mobile App Development - Chapter 1](https://uniandes-se4ma.gitlab.io/books/chapter1.html)
- [Wireframe, Mockup, Prototype: What is What?](https://uxplanet.org/wireframe-mockup-prototype-what-is-what-8cf2966e5a8b)
