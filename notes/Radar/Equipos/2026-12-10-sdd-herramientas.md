---
fecha: 2026-12-10
tipo: practica-del-dia
fuente: https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
origen: pedido
tags: [radar-ia, equipos, digital-worker]
temas: [spec-driven-development, herramientas, especificacion]
---
# Especial · Spec-driven development: Kiro, spec-kit y Tessl

**Artículo:** [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), Birgitta Böckeler (Thoughtworks), martinfowler.com, octubre de 2025.

> [!summary] En dos líneas
> Spec-driven development todavía es un término difuso: la autora distingue tres niveles (spec-first, spec-anchored, spec-as-source) y compara tres herramientas. Valora escribir la especificación antes, pero advierte cinco riesgos: un flujo pesado para tareas chicas, mucho markdown para revisar, falsa sensación de control, una separación confusa entre lo funcional y lo técnico, y un usuario objetivo poco claro.

## Las ideas principales
- **Tres niveles:** spec-first (la spec sirve para la tarea actual), spec-anchored (se mantiene para evolucionar la funcionalidad) y spec-as-source (solo se edita la spec, nunca el código). Todas las herramientas que encontró son spec-first; el mantenimiento suele quedar vago.
- **Spec y memoria son distintas:** la memoria (reglas, contexto del producto) aplica a todas las sesiones; la spec, solo a las tareas que crean o cambian una funcionalidad.
- **Kiro:** requisitos, diseño y tareas en tres documentos; criterios de aceptación en formato dado/cuando/entonces.
- **spec-kit (GitHub):** constitución, especificación, plan y tareas; checklists como definición de terminado. Crea una rama por spec, así que en la práctica es spec-first.
- **Tessl (beta privada):** apunta a spec-anchored y explora spec-as-source; el código generado no se edita. Regenerando desde la misma spec, el resultado variaba.

## Sus críticas, y cómo responde el Digital Worker (conexión propia)
| Crítica | En el Digital Worker |
| --- | --- |
| Un mismo flujo para todos los tamaños | Corregir a mano o delegar: lo chico y local, a mano y de vuelta a la SPEC |
| Revisar mucho markdown | Alta fidelidad, no máximo detalle; una SPEC sobreespecificada no se puede revisar |
| Falsa sensación de control | Revisión de prontitud, cruce en dos direcciones y gates con dueño |
| Funcional contra técnico | Fases: primero el negocio, después la mecánica y la arquitectura |
| ¿Quién es el usuario? | El conocimiento de negocio tiene que estar en el equipo, opere quien opere |

**Spec-as-source y el no determinismo:** la autora lo compara con el desarrollo dirigido por modelos, que fracasó por rigidez; los LLM agregan no determinismo. En el Worker, la respuesta pasa por los building blocks validados, la actualización incremental y los escenarios de aceptación.

## Para recordar
- El Worker está entre spec-first y spec-anchored: la SPEC es la fuente de verdad durante la vida de la integración.
- La spec da dirección; la verificación da control.
- Las cinco críticas sirven como checklist de lo que el método tiene que mostrar resuelto.

## Pregunta para pensar
Si un cliente te leyera este artículo en voz alta, ¿cuál de las cinco críticas te costaría más responder con lo que hoy hace el Worker?

## Temas
[[spec-driven-development]] · [[digital-worker]] · [[especificacion]]
