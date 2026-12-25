---
fecha: 2026-12-25
tipo: modelo-operativo-especial
fuente: "AI-Driven Development Lifecycle (AI-DLC) Method Definition, Raja SP, Amazon Web Services"
tags: [radar-ia, modelo-operativo, ai-dlc]
---
# Especial · El paper del AI-DLC (AWS)

> [!summary] En dos líneas
> AWS propone reimaginar el ciclo de desarrollo con la IA como colaboradora central: la IA conduce, descompone y propone; las personas aprueban en puntos críticos.
> Vocabulario: intención → unidades → bolts. Fases: Inception (Mob Elaboration), Construction (Mob Construction), Operations.

## Principios que más importan
- **Reimaginar, no adaptar:** ciclos de horas o días; story points y velocidad pierden sentido.
- **Invertir la conversación:** la IA inicia y conduce; las personas validan y deciden (analogía de Google Maps).
- **Diseño en el centro:** versión con Domain-Driven Design; variantes previstas con BDD y TDD.
- **Alinearse con la IA de hoy:** no es confiable sola; los desarrolladores mantienen la responsabilidad final.
- **Retener lo útil:** historias de usuario como contrato y registro de riesgos.
- **Pocas validaciones, bien ubicadas:** funcionan como "función de pérdida" que corta desperdicio temprano.
- **Roles mínimos:** product owner y desarrolladores se mantienen; las especialidades se funden.
- **Sin flujos fijos:** la IA propone el plan de nivel 1 según la intención; las personas lo moderan.

## Artefactos y fases
- **Intención, unidad, bolt.** La IA propone unidades y bolts; personas validan.
- **Inception / Mob Elaboration:** sala única, pantalla compartida, facilitador. Salidas: PRFAQ, historias, requisitos no funcionales, riesgos, criterios de medición, bolts sugeridos.
- **Construction / Mob Construction:** modelo de dominio → diseño lógico con ADRs → código y tests ejecutados por la IA. En sistemas existentes, primero modelos estáticos y dinámicos del código.
- **Operations:** la IA analiza telemetría, propone acciones de runbooks y ejecuta solo con aprobación.
- **Memoria de contexto:** todos los artefactos quedan guardados y enlazados, con trazabilidad.

## Adopción
Aprender practicando los rituales en casos reales y embeber el método en las herramientas internas.

## Aplicado a Itaú (propuesta)
- El Digital Worker con la SPEC ya es un AI-DLC para integraciones.
- El paper deja fuera lo que resuelve low-code: refuerza que el negocio refine e ingeniería apruebe.
- "Aprender practicando" respalda que la fase 1 sea con integraciones reales.

## Pregunta para pensar
¿Qué especialidades de Dados Online se funden en el ingeniero de integración y cuáles conviene mantener separadas en un banco?
