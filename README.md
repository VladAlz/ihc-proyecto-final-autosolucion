# Proyecto final de IHC · Evaluación de IA AutoSolución

Evaluación de usabilidad y accesibilidad del sistema web **IA AutoSolución — Autotrónica Diego Acosta** con los métodos vistos en clase
(tareas, prueba con usuarios, heurísticas de Nielsen, recorrido cognitivo y WCAG 2.1), matrices de hallazgos y mejoras,
y una **interfaz mejorada construida con IA** a partir de lo evaluado, validada antes/después.

**Universidad Técnica de Ambato · FISEI · Ingeniería de Software · Interacción Humano-Computador · Grupo 4**

| Integrante | GitHub | Rol |
|---|---|---|
| González Álvarez Vladimir Humberto | @VladAlz | QA · Soporte técnico |
| Mora Beltrán Santiago Sebastián | @Santio13-code | Moderador |
| Vinces Cueva Boris Yussef | @Yussef2403 | Cronometrista · Inspector |
| Acaro Ibujés Pedro Sebastián | @Sebastianyiyi | Observador · Analista |

## Resultados
| Indicador (ISO 9241-11) | v1 · sistema actual | v2 · prototipo |
|---|---|---|
| Éxito sin ayuda (8 tareas × 3 participantes) | 14/24 (58,3 %) | 23/24 (95,8 %) |
| Con ayuda / fracaso | 7 / 3 | 1 / 0 |
| Errores totales | 43 | 8 |
| SEQ medio (1–7) | 3,38 | 5,71 |
| SUS medio (referencia 68) | 45,0 | 78,3 |
| Hallazgos heurísticos abiertos | 20 (1 crítico, 9 mayores) | 2 parciales |

## Estructura
| Carpeta | Contenido |
|---|---|
| [`evaluacion/`](evaluacion/) | 1 plan · 2 tareas · 3 instrumentos · 4 métricas · 5 heurística · 6 recorrido cognitivo · 7 accesibilidad · 8 hallazgos y triangulación · 9 backlog · 10 validación v2 · `resultados.csv` · `sus.csv` |
| [`evidencias/antes/`](evidencias/antes/) | 41 capturas del sistema actual (datos personales difuminados) |
| [`evidencias/despues/`](evidencias/despues/) | 20 capturas del prototipo |
| [`evidencias/comparativas/`](evidencias/comparativas/) | 8 comparaciones antes/después |
| [`prototipo/`](prototipo/) | Interfaz mejorada (`index.html`, abrir con doble clic) y su trazabilidad |
| [`docs/`](docs/) | Informe final en PDF y Word (formato UTA) |

## Cómo revisar
1. Abrir `prototipo/index.html` en el navegador y pulsar **«Mejoras IHC»** para recorrer los 20 cambios.
2. Leer `evaluacion/` en orden (01 → 10).
3. Informe completo: `docs/Informe_Proyecto_Final_IHC_AutoSolucion.pdf`.

## Privacidad y limitaciones
- La evaluación se hizo con la cuenta asignada por el docente, sin crear ni borrar registros. Las credenciales no se publican
  y los datos personales visibles en las capturas (cédulas, celulares, correos, nombres) están difuminados; el prototipo usa datos ficticios.
- Las sesiones con usuarios P01–P03 corresponden a un ejercicio académico con **participantes simulados**, construidos a partir de
  los perfiles del taller y de los problemas observados en la inspección; sus métricas son ilustrativas y no se generalizan.
- No se probó con lectores de pantalla ni con usuarios reales del taller (pendiente B-P3).
