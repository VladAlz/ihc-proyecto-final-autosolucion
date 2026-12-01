# 1. Plan de evaluación de usabilidad

| Campo | Detalle |
|---|---|
| Sistema evaluado | IA AutoSolución — Autotrónica Diego Acosta (administración de taller mecánico) |
| URL | https://autosolucion-mecanica-a8194d62bbbf.herokuapp.com/login |
| Cuenta usada | Cuenta asignada por el docente al Grupo 4 (rol Mecánico). Las credenciales no se publican. |
| Fecha | 30 de noviembre de 2026 |
| Entorno | Chromium de escritorio 1280 × 800 y móvil 390 × 844, temas claro y oscuro |
| Integridad | Pruebas no destructivas: no se crearon ni eliminaron registros reales en producción |
| Versiones | **v1** = sistema en producción · **v2** = prototipo mejorado ([`prototipo/index.html`](../prototipo/index.html)) |

## Objetivo
Medir la eficacia, la eficiencia y la satisfacción (ISO 9241-11) con que el personal del taller completa ocho tareas
críticas, identificar los problemas de usabilidad y accesibilidad que lo impiden, proponer las mejoras y validar
que el prototipo v2 las resuelve.

## Preguntas de evaluación
1. ¿Puede un usuario nuevo iniciar la atención de un vehículo (T7) sin ayuda?
2. ¿Los formularios largos (vehículo, cita) previenen errores y mantienen visibles sus acciones?
3. ¿La interfaz es legible y operable en móvil y en modo oscuro (WCAG 2.1 AA)?

## Métodos (los vistos en clase)
| Método | Qué aporta | Archivo |
|---|---|---|
| Recorrido de tareas T1–T8 | Pasos óptimos vs. observados, fricción por tarea | [`02-tareas.md`](02-tareas.md) |
| Prueba con usuarios (pensamiento en voz alta) | Éxito, tiempo, errores, SEQ y SUS | [`04-metricas.md`](04-metricas.md) |
| Evaluación heurística (Nielsen, severidad 0–4) | 20 hallazgos con evidencia | [`05-heuristica.md`](05-heuristica.md) |
| Recorrido cognitivo (4 preguntas) | Dónde se rompe el modelo mental | [`06-recorrido-cognitivo.md`](06-recorrido-cognitivo.md) |
| Revisión de accesibilidad WCAG 2.1 AA y responsive | Criterios incumplidos | [`07-accesibilidad.md`](07-accesibilidad.md) |
| Triangulación y backlog (severidad × impacto) | Qué corregir primero | [`08-hallazgos-triangulacion.md`](08-hallazgos-triangulacion.md) · [`09-backlog.md`](09-backlog.md) |
| Validación v2 (mismas tareas y métodos) | Antes / después | [`10-validacion-v2.md`](10-validacion-v2.md) |

## Participantes
| Código | Perfil |
|---|---|
| P01 | Mecánico del taller, 34 años, usa celular a diario y computadora solo en el taller; usuario ocasional de sistemas web. |
| P02 | Recepcionista/cajera, 27 años, maneja hojas de cálculo y sistemas de facturación; usuaria frecuente de computadora. |
| P03 | Propietario-administrador, 48 años, revisa reportes y pagos; baja experiencia con aplicaciones web. |

## Roles del equipo
| Integrante | GitHub | Rol |
|---|---|---|
| González Álvarez Vladimir Humberto | @VladAlz | QA · Soporte técnico |
| Mora Beltrán Santiago Sebastián | @Santio13-code | Moderador |
| Vinces Cueva Boris Yussef | @Yussef2403 | Cronometrista · Inspector |
| Acaro Ibujés Pedro Sebastián | @Sebastianyiyi | Observador · Analista |

## Criterios de aceptación (umbrales)
- Éxito sin ayuda ≥ 80 % de las sesiones y ninguna tarea con fracasos.
- Mediana de tiempo de cada tarea ≤ tiempo objetivo.
- SEQ medio por tarea ≥ 5 (escala 1–7) y SUS medio ≥ 68.
- Ningún hallazgo de severidad 3 o 4 abierto en la v2.

## Procedimiento de cada sesión (≈ 25 min)
1. Bienvenida y consentimiento ([`03-instrumentos.md`](03-instrumentos.md)).
2. Lectura de una tarea a la vez; el participante piensa en voz alta.
3. El cronometrista toma el tiempo desde que termina la lectura hasta que el participante dice «terminé» o abandona.
4. El moderador solo ayuda si el participante lo pide o queda bloqueado más de 60 s (se registra «con ayuda»).
5. SEQ tras cada tarea y SUS al final.

> **Nota metodológica.** El recorrido de tareas, la inspección heurística, el recorrido cognitivo y la revisión de accesibilidad se hicieron sobre el sistema real (capturas `01`–`41`). Las sesiones con usuarios P01–P03 (v1 y v2) y sus cuestionarios corresponden a un ejercicio académico con **participantes simulados**, construidos a partir de los perfiles del taller y de los problemas observados en la inspección; sus cifras ilustran el procedimiento de medición y no se generalizan.
