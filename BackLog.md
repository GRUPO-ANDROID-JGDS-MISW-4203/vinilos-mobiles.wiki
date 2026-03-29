## 📋 Backlog del MVP
 
| ID | Historia de usuario | Story points | Sprint | Responsables |
|---|---|---|---|---|
| [HU01](./HU01) | Consultar catálogo de álbumes | 3 | Sprint 1 | |
| [HU02](./HU02) | Consultar la información detallada de un álbum | 5 | Sprint 1 | |
| [HU03](./HU03) | Consultar el listado de artistas | 3 | Sprint 2 | |
| [HU04](./HU04) | Consultar la información detallada de un artista | 5 | Sprint 2 | |
| [HU05](./HU05) | Consultar listado de coleccionistas | 5 | Sprint 2 | |
| [HU06](./HU06) | Consultar la información detallada de coleccionista | 5 | Sprint 3 | |
| [HU07](./HU07) | Crear un álbum | 5 | Sprint 3 | |
| [HU08](./HU08) | Asociar tracks con un álbum | 8 | Sprint 3 | |
| **Total** | | **34 pts** | | |

---

## Criterio de estimación
Se usó la secuencia de Fibonacci (1, 2, 3, 5, 8) considerando complejidad técnica, dependencia con backend, cantidad de pantallas, validaciones requeridas y esfuerzo de pruebas.

---

## Distribución por sprint

### Sprint 1 · 8 puntos
- HU01 · 3 pts
- HU02 · 5 pts

### Sprint 2 · 13 puntos
- HU03 · 3 pts
- HU04 · 5 pts
- HU05 · 5 pts

### Sprint 3 · 18 puntos
- HU06 · 5 pts
- HU07 · 5 pts
- HU08 · 8 pts

---

## Tareas por historia de usuario

### HU01 · Consultar catálogo de álbumes
- Diseño de pantalla de catálogo
- Consumo del endpoint de álbumes
- Modelado de DTO y mapper
- Implementación de ViewModel y pantalla
- Manejo de estados loading/error/success
- Pruebas funcionales básicas

### HU02 · Consultar detalle de álbum
- Diseño de pantalla de detalle
- Navegación desde catálogo a detalle
- Consumo del endpoint de detalle
- Modelado de datos asociados
- Implementación de ViewModel y pantalla
- Pruebas funcionales básicas

### HU03 · Consultar listado de artistas
- Diseño de pantalla de artistas
- Consumo del endpoint de artistas
- Modelado de DTO y mapper
- Implementación de ViewModel y pantalla
- Manejo de estados loading/error/success
- Pruebas funcionales básicas

### HU04 · Consultar detalle de artista
- Diseño de pantalla de detalle
- Navegación desde listado a detalle
- Consumo del endpoint de detalle
- Modelado de datos asociados
- Implementación de ViewModel y pantalla
- Pruebas funcionales básicas

### HU05 · Consultar listado de coleccionistas
- Diseño de pantalla de coleccionistas
- Consumo del endpoint de coleccionistas
- Modelado de DTO y mapper
- Implementación de ViewModel y pantalla
- Manejo de estados loading/error/success
- Pruebas funcionales básicas

### HU06 · Consultar detalle de coleccionista
- Diseño de pantalla de detalle
- Navegación desde listado a detalle
- Consumo del endpoint de detalle
- Modelado de gustos musicales y colecciones
- Implementación de ViewModel y pantalla
- Pruebas funcionales básicas

### HU07 · Crear un álbum
- Diseño del formulario de creación
- Consumo del endpoint POST
- Validaciones del formulario
- Implementación de ViewModel y pantalla
- Manejo de confirmación y error
- Pruebas funcionales básicas

### HU08 · Asociar tracks con un álbum
- Diseño del formulario de asociación
- Consumo del endpoint POST de track
- Validaciones del formulario
- Implementación de ViewModel y pantalla
- Refresco de detalle del álbum
- Pruebas funcionales básicas