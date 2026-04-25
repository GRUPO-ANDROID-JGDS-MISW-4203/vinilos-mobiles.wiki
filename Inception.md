# Inception (Semanas 1-2)

## Objetivo de la iteracion

Definir el contexto del proyecto, backlog HU01-HU08, arquitectura inicial, reglas de trabajo y planeacion de sprints.

## Seccion por criterios de calificacion

### 1) Practicas agiles

- Repositorio y board creados.
- Definicion de flujo GitFlow (`main`, `develop`, `release`, `feature/*`).
- Reuniones semanales acordadas y actas de semana 1 y 2 registradas.
- Retrospectiva de inception documentada con acciones de mejora.

### 2) Documentacion

- Wiki organizada por iteraciones (`Inception`, `Sprint 1`, `Sprint 2`, `Sprint 3`).
- Backlog del MVP y distribucion por sprint.
- Seccion de arquitectura centralizada en [Arquitectura](./Arquitectura.md).

### 3) Diseno y construccion

- Definicion de stack (Kotlin, Android nativo, MVVM, Retrofit, Room).
- Modelado inicial de componentes y mapeo HU -> capas.

### 4) Calidad

- Definicion de estrategia base de pruebas (unitarias + E2E).
- Identificacion de riesgos tempranos (falta de CI, falta de evidencia sistematica de pruebas).

## Entregables de Inception

- Repositorio publico y tablero.
- Backlog HU01-HU08 con estimacion.
- Reglas de trabajo y contrato de equipo.
- Arquitectura inicial (ver [Arquitectura](./Arquitectura.md)).
- Prototipo UX/UI navegable.
- Retrospectiva de inception.

## Estado de avance esperado (semana 1)

- [x] Wiki con secciones por sprint
- [x] Backlog del producto y distribucion por iteraciones
- [x] Story points por historia
- [x] Reglas de trabajo y franja fija del lunes
- [x] Tablero con columnas requeridas
- [x] Issues por tarea con milestone y responsable
- [x] Prototipo UX/UI navegable de las 8 historias

![Avance inception](https://github.com/user-attachments/assets/b30e24a6-dd66-4947-993b-dfb8d81cf8f0)

## Evidencias

- Acta semana 1: [Video semana 1](https://uniandes-my.sharepoint.com/personal/g_canasto_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fg%5Fcanasto%5Funiandes%5Fedu%5Fco%2FDocuments%2FInception%2FAplicaciones%20Moviles%20Inception%2D20260329%5F192359%2DGrabaci%C3%B3n%20de%20la%20reuni%C3%B3n%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E453197e0%2D543f%2D401e%2D8ffb%2D944785d9e77f)
- Acta semana 2: [Video semana 2](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQB3uxkrnJ5lQ7x0WBdS3WPmARH6eUAnQm7px3nMbC6jOSg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=9KqPKu)
- Retrospectiva de inception: registrada.
- Evidencia de semana 3 y 4: se documenta en [Sprint 1](./Sprint-1.md).

## Acta Semana 1

**Fecha:** 2026-03-29  
**Hora:** 12:00 PM - 1:00 PM (GMT-5)  
**Medio:** Meet / Slack  
**Asistentes:** Juan Carlos Lopez, Giovanny Canasto, Santiago Guerrero, David Cabarcas

### Objetivo

Definir organizacion inicial del equipo, reglas de trabajo, backlog MVP y estructura del repositorio.

### Temas tratados

1. Confirmacion de integrantes.
2. Definicion de franja fija de reunion.
3. Acuerdo de GitFlow (`main`, `develop`, `release`, `feature/*`).
4. Distribucion inicial HU01-HU08 por sprint.
5. Revision backend BackVynils.
6. Definicion de tareas e issues.
7. Revision de prototipo UX/UI inicial.

### Decisiones

- Se adopta MVVM como patron principal.
- Se define Kotlin Android nativo como stack base.
- Se define tablero con columnas ToDo, Diseno, InProgress, Implementacion, Pruebas, Integracion y Done.

### Riesgos

- Falta de issues por tarea fina.
- Falta de workflow CI inicial.

### Evidencia

- Grabacion: [Semana 1](https://uniandes-my.sharepoint.com/personal/g_canasto_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fg%5Fcanasto%5Funiandes%5Fedu%5Fco%2FDocuments%2FInception%2FAplicaciones%20Moviles%20Inception%2D20260329%5F192359%2DGrabaci%C3%B3n%20de%20la%20reuni%C3%B3n%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E453197e0%2D543f%2D401e%2D8ffb%2D944785d9e77f)
- Prototipo (estado inicial): [Vinilos prototipo](https://stitch.withgoogle.com/projects/10446915342060921466)

## Acta Semana 2

**Fecha:** 2026-04-06  
**Hora:** 8:30 PM - 9:00 PM (GMT-5)  
**Medio:** Meet / Slack  
**Asistentes:** Juan Carlos Lopez, Giovanny Canasto, Santiago Guerrero, David Cabarcas

### Objetivo

Definir organizacion para tareas pendientes de la entrega 1.

### Decisiones

- Usar wireframes para prototipo navegable.
- Reasignar responsables por issues.
- Consolidar evidencia audiovisual de reuniones.

### Evidencia

- Grabacion: [Semana 2](https://uniandes-my.sharepoint.com/:v:/g/personal/d_cabarcasb_uniandes_edu_co/IQB3uxkrnJ5lQ7x0WBdS3WPmARH6eUAnQm7px3nMbC6jOSg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=9KqPKu)
- Prototipo navegable: [Vinilos prototipo](https://stitch.withgoogle.com/projects/10446915342060921466)

## Retrospectiva de Inception

<img width="999" alt="image" src="https://github.com/user-attachments/assets/b91542ad-483b-40cc-9aa1-5ec4fe417d52" />
<img width="976" height="481" alt="image" src="https://github.com/user-attachments/assets/69991fed-ad11-47ed-bbf6-679ba2b81061" />

### Metodologia

Se aplico la tecnica Estrella de Mar (Keep, More, Less, Start, Stop).

### Hallazgos

- Fortalezas: comunicacion efectiva, trabajo colaborativo, cumplimiento de entregas.
- Oportunidades: mayor claridad de entregables, gestion de tiempos, reducir cambios de ultimo momento.

### Acciones de mejora

- Asignar tareas equilibradas por capacidad.
- Hacer revision semanal contra la rubrica.

## User Story Map

![User story map](https://github.com/user-attachments/assets/c8d35ab8-884a-4301-80a5-0d7d652696d0)

## Reglas de trabajo

### Reglas de trabajo en equipo

1. La reunion fija del equipo es todos los lunes de 08:00 PM a 09:00 PM (GMT-5).
2. El canal principal de comunicacion es Slack y el canal oficial de codigo es GitHub.
3. La rama de integracion del equipo es `develop`; la rama estable es `main`; `release` se usa para preparacion de entregas.
4. Toda implementacion debe hacerse en ramas `feature/HUxx-nombre-corto`.
5. Todo cambio entra a `develop` mediante Pull Request.
6. Todo Pull Request debe ser revisado y aprobado por al menos un companero antes del merge.
7. La modalidad de merge es squash and merge.
8. Toda tarea debe existir previamente como issue y estar asociada a sprint, responsable y labels.
9. Antes de hacer push, cada desarrollador debe ejecutar pruebas locales y revisar compilacion.
10. Los commits siguen la convencion `feat(HU01): descripcion breve del cambio`.
11. Si un integrante tiene un bloqueo, debe comunicarlo por Slack y dejar evidencia en el issue.
12. La documentacion de decisiones relevantes del proyecto debe quedar registrada en la wiki.
13. Al cierre de cada semana se realiza revision de avance y al cierre de cada iteracion una retrospectiva.

### Contrato de equipo

#### Compromiso

Cada integrante se compromete a cumplir las tareas asignadas e informar oportunamente riesgos de retraso.

#### Comunicacion

Toda decision tecnica o funcional que afecte al equipo debe comunicarse por el canal oficial y quedar trazable en GitHub o la wiki.

#### Calidad

No se hace merge de cambios sin revision minima, sin issue asociado y sin validar compilacion local.

#### Respeto

Las revisiones de codigo y retroalimentaciones se hacen con enfoque tecnico, respeto y disposicion de mejora.

#### Responsabilidad compartida

Aunque cada historia tenga un lider, el resultado del sprint es responsabilidad del equipo completo.

## Riesgos y acciones

- Riesgo: documentacion extensa pero desordenada por criterio.
- Accion: mantener estructura fija por iteracion y por rubrica.
