# Auditoría Gauntlet del avance U01–U04

Fecha: 02/12/2026. **Estado global: PARCIAL, NO APROBADO COMO CURSO COMPLETO.**

El encargo conserva 30 unidades y 300 horas. Hay cuatro fuentes de unidad redactadas (34 horas previstas), veinte ejercicios principales, doce tareas integradas y veinte preguntas. No se cuenta una unidad planificada como desarrollada ni un mapa conceptual como lámina anatómica naturalista.

| Puerta | Resultado actual | Evidencia y límite |
|---|---|---|
| G0 Alcance y fuentes | PARCIAL | alcance.json y fuentes.md; referencias posteriores sin completar |
| G1 Diseño alineado | PARCIAL | plan-rm45.json: 18 000 minutos; matriz de 150 lecciones, 20 desarrolladas en 4 unidades |
| G2 Producción | FAIL global | U01–U04 con fuentes; faltan U05–U30 y recursos del alcance |
| G3 Edición | PARCIAL | revisión de fuentes y render de borradores; corrección ANAT-001; revisión externa pendiente |
| G4 Evaluación | PARCIAL | 5×3 por cada unidad redactada, claves razonadas; faltan 130 preguntas y evaluación final |
| G5 Técnica y función | NO PROBADO global | generador RM43 y --check pasan en el piloto de 4 unidades; navegador local no disponible; no equivale a curso probado |
| G6 Visual | PARCIAL | borradores DOCX renderizados; vistas generales y páginas seleccionadas inspeccionadas; no se ha completado revisión a tamaño de lectura de todas las páginas |
| G7 Entrega | FAIL global | paquete de continuidad parcial; no existe ZIP final ni curso completo publicado |

## Controles originales ejecutados

RM45/RM52 U01–U04: salida estructural satisfactoria. RM53 por unidad, informes r4: PASS_ESTRUCTURAL. Sus salidas dicen expresamente que no acreditan calidad pedagógica, visual ni funcional. Los auditores proceden del paquete Élite Visual 5.4.0 y no han sido modificados.

La auditoría global original se ejecutó manteniendo el alcance de 300 horas y 30 unidades. Resultado: FAIL, retorno 1. Los informes completos de entrega-global-r1/r2 se conservan en el paquete privado de continuidad. No se redujo el manifiesto principal a cuatro unidades para obtener un aprobado global.

## Defectos encontrados y correcciones

- RM45 detectó desarrollo insuficiente en práctica U04: 1590 palabras frente a su umbral estructural de 1848. Se añadieron comprobaciones específicas de copia, crítica, edición, cambio de postura, clasificación y defensa. Nueva ejecución: supera el control. El umbral es heurístico, no prueba de duración ni de calidad.
- ANAT-001: la descripción de Commons de Gray220 era contradictoria. Inicialmente se trasladó derecha/volar a las fuentes; la inspección de la imagen mostró extensores e interóseos dorsales. Se contrastó el pie original y se corrigió a izquierda/dorsal en teoría, actividades, clave de pregunta 4, resumen, infografía, inventario, campus y borradores. Véanse ANAT-001.md y nota-fuente-A04.md. Revisión externa definitiva pendiente.
- Primer intento de generar el campus: faltaba estilo.css. Se incorporó el CSS oficial sin modificar y se repitieron generación y --check: PASS_ESTRUCTURAL en ambos.
- Chromium instalado como lanzador carecía del ejecutable; Playwright tampoco tenía el navegador descargado. Su descarga estándar devolvió HTTP 403. No se acreditan pruebas de cuestionarios, persistencia, tamaños ni teclado. No se alteraron restricciones para obtener un aprobado.
- La URL prevista de GitHub Pages devolvió HTTP 404 el 02/12/2026 antes de la sincronización. No se declara publicada ni funcional.

## Revisiones aún obligatorias

Exactitud anatómica y claves por revisión independiente; desarrollo íntegro del resto; calidad universitaria del atlas y tutoriales; inspección final de todas las páginas Word/PDF; cuestionarios, bloqueo, omisiones, persistencia, teclado, reflow, impresión y tamaños de pantalla; licencias por recurso; publicación y comprobación de la URL final.

## Ejecuciones globales adicionales

Se ejecutaron también validar_curso.py, control_rm52.py --completo, produccion_rm45.py --completo y la Fábrica oficial en modo completo con el alcance íntegro de 300 horas y 30 unidades. Se conservan salidas y retornos en controles-globales-adicionales.json y los logs asociados. Los fallos por preguntas/unidades/controles ausentes se mantienen como pendientes, sin falsear fuentes ni modificar auditores. Los dos comprobadores de navegador originales se intentaron con el lanzador disponible y no acreditan pruebas funcionales.
