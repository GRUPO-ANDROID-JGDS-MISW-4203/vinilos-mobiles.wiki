# Reglas de Trabajo

## Reglas de trabajo en equipo

1. La reunión fija del equipo será todos los **lunes de 08:00 PM a 09:00 PM (GMT-5)**. La asistencia es obligatoria.
2. El canal principal de comunicación será **Slack** y el canal oficial de código será **GitHub**.
3. La rama de integración del equipo será **`develop`**. La rama estable será **`main`**. La rama **`release`** se usará para preparación de entregas.
4. Toda implementación debe hacerse en ramas `feature/HUxx-nombre-corto`.
5. Todo cambio debe entrar a `develop` mediante **Pull Request**.
6. Todo Pull Request debe ser revisado y aprobado por al menos **un compañero** antes del merge.
7. La modalidad de merge será **squash and merge**.
8. Toda tarea debe existir previamente como **issue** y estar asociada a sprint, responsable y labels.
9. Antes de hacer push, cada desarrollador debe ejecutar pruebas locales y revisar que el proyecto compile correctamente.
10. Los commits seguirán la convención: `feat(HU01): descripción breve del cambio`.
11. Si un integrante tiene un bloqueo, debe comunicarlo al equipo con anticipación por Slack y dejar evidencia en el issue correspondiente.
12. La documentación de decisiones relevantes del proyecto debe quedar registrada en la wiki.
13. Al cierre de cada semana se realizará una revisión de avance y al cierre de cada iteración una retrospectiva.

---

## Contrato de equipo

### Compromiso
Cada integrante se compromete a cumplir con las tareas asignadas y a informar oportunamente cualquier riesgo de retraso.

### Comunicación
Toda decisión técnica o funcional que afecte al equipo debe comunicarse por el canal oficial y quedar trazable en GitHub o en la wiki.

### Calidad
No se hará merge de cambios sin revisión mínima, sin asociar issue y sin validar compilación local.

### Respeto
Las revisiones de código y retroalimentaciones deben hacerse con enfoque técnico, respeto y disposición de mejora.

### Responsabilidad compartida
Aunque cada historia tenga un líder, el resultado del sprint es responsabilidad del equipo completo.