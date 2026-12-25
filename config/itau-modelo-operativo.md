# Caso Itaú: borrador del modelo operativo con el Digital Worker

Resumen del borrador que Martín armó para Jey y Gerson (diciembre 2026). Es el caso de práctica del
track "Modelo operativo".

## Contexto
- Cliente: Itaú, comunidad Engajar Clientes (coordinadora: Nathalia). Equipo técnico: Dados Online.
- Áreas de negocio: Cartões, Pix, Crédito.
- Después del workshop piloto, la comunidad propuso que el Digital Worker habilite el autoservicio
  del negocio, para que ingeniería se concentre en arquitectura, gobierno y plataforma.
- Pedidos de alta prioridad: portal de autoservicio, refinamiento de requisitos liderado por el
  Digital Worker, validación automática de prerrequisitos, memoria organizacional con estándares,
  catálogo de integraciones (tópicos Kafka, pipelines).
- Jey lo llamó el primer "transform engagement" y pidió un modelo operativo inicial: forma de
  trabajar, roles, qué pasos son del Digital Worker, quién aprueba la memoria, cómo validan, y cómo
  se ve la estructura con roles comprimidos, alcanzada de forma iterativa.

## Lo que propone el borrador
- Objetivo: arquetipo Democratized IT (Gartner) con equipos tipo design & control.
- SDLC de diez etapas: entrada de la demanda, discovery, validación de prerrequisitos, reuso,
  diseño, construcción, verificación, producción, operación, aprendizaje.
- Seis gates humanos: entendimiento, preparación, topología, revisión, producción, curaduría.
- El Digital Worker redacta, pregunta, verifica, genera y revisa; nunca aprueba.
- Roles: dueño de negocio, solicitante de negocio, arquitecto de integración, ingeniero de
  integración, quality and context engineer (rol nuevo), dueño de la forma de trabajar (probable:
  Nathalia, a confirmar), enabling team (FDE de Digibee, temporal).
- Memoria: el quality and context engineer aprueba lo que entra; curaduría cada dos semanas.
- Fases: piloto → negocio en el Digital Worker → autoservicio. Gates de salida: "método probado" y
  "el negocio lo opera".
- Dependencias de Producto: catálogo de integraciones y validación automática de prerrequisitos.
- Primeros casos: solo integraciones nuevas.
