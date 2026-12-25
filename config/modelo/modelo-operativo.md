# Modelo operativo con IA: notas de estudio

Notas para el track "Modelo operativo" del radar. Las arma Martín (con Claude) a partir de:
- Gartner, *Strategic Technology Operating Model Transformation* (Chet Geschickter, 2026), la
  presentación que compartió Jey. En las notas: "Gartner".
- Matthew Skelton y Manuel Pais, *Team Topologies* (IT Revolution, 2019). Material de los autores:
  https://teamtopologies.com/videos-and-slides
- AWS, AI-Driven Development Lifecycle (AI-DLC), de Raja SP:
  https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/ y la versión para servicios
  financieros: https://aws.amazon.com/blogs/industries/ai-driven-development-lifecycle-for-financial-services/
- Derick Chen, blog Build with DC: "AI-Driven Development Lifecycle: A Methodology for Balanced
  Human-AI Collaboration" (7 oct. 2025):
  https://buildwithdc.co/posts/ai-driven-development-lifecycle-a-methodology-for-balanced-human-ai-collaboration/
  y "How AI-DLC Implements Spec-Driven Development: From Technique to Complete Methodology"
  (12 nov. 2025):
  https://buildwithdc.co/posts/how-ai-dlc-implements-spec-driven-development-from-technique-to-complete-methodology/
- Marty Cagan, *Transformed: Moving to the Product Operating Model* (Wiley, 2024). Resumen de su
  charla: https://www.mindtheproduct.com/transformed-moving-to-the-product-model-by-marty-cagan/
- ADKAR (Prosci) y el modelo de cambio de John Kotter, para la lección de cambio.
- El borrador del modelo operativo de Itaú: `config/itau-modelo-operativo.md`.

Son resúmenes propios, no texto de las fuentes. Lo que no está en estas notas no se debe presentar
como dato de las fuentes.

<a id="m1-que-es"></a>
## Lección 1. Qué es un modelo operativo

**Definición corta.** Gartner lo resume como "cómo hacemos las cosas acá". Es la traducción de la
estrategia en trabajo diario: quién hace qué, con qué herramientas, con qué reglas de decisión y
cómo se mide.

**Por qué cambia el marco clásico.** Durante décadas se habló de personas, procesos y tecnología.
Gartner sostiene que ese marco quedó corto con la IA: las personas ya no son las únicas que
trabajan (hay agentes), el "proceso" no refleja cómo se trabaja de forma dinámica, y la tecnología
ya no es solo la base, también actúa.

**El marco nuevo de Gartner: actores, activos y enfoque.**
- **Actores (quién):** personas, partners y agentes de IA; también estructuras de equipo y lugares.
  Subcomponentes: talento, estructuras, agentes, sourcing y partnerships.
- **Activos (con qué):** plataformas y sistemas, herramientas, datos y modelos, financiamiento.
- **Enfoque (cómo):** formas de trabajar, derechos de decisión y gobierno, gestión del desempeño.

**De afuera hacia adentro.** El modelo operativo no se diseña en el vacío: depende del entorno
(regulación, competencia, tecnología, economía) y de decisiones de la empresa (ambición con la IA,
apetito de riesgo, soberanía, cuánto se democratiza la tecnología). En un banco, el riesgo y la
regulación pesan mucho.

**De determinista a probabilístico.** Los sistemas clásicos dan siempre la misma salida para la
misma entrada. Los agentes varían según el contexto. Por eso Gartner pide adaptar cultura y
comportamientos: más verificación, más decisiones humanas explícitas.

**Para el caso Itaú.** El borrador de modelo operativo es un documento de "enfoque" (gates,
decisiones, validación) con partes de "actores" (roles nuevos) y de "activos" (catálogo, validación
automática).

<a id="m2-arquetipos"></a>
## Lección 2. Los arquetipos de IT 2030 y dónde está Itaú

**Oferta y demanda.** Gartner parte de una tensión: la demanda de tecnología crece (volumen,
velocidad, calidad), IT puede volverse más eficiente con IA, y el negocio quiere hacer cosas por su
cuenta (democratización).

**Cuatro arquetipos para 2030**, comparados con IT 2026 (100 unidades de trabajo de IT):
- **Lean IT:** "hacer lo mismo con menos". Misma demanda, IT más chica y eficiente.
- **Amplified IT:** "hacer más con lo mismo". IT del mismo tamaño produce unas 130 unidades.
- **Democratized IT:** "habilitar a otros para que hagan más". IT con 130 unidades y el negocio
  aportando unas 30 propias. IT facilita, entrena y pone reglas.
- **Dual Builder IT:** "comprar menos, construir más". Todos construyen; el negocio aporta unas 50
  unidades e IT unas 150.

Las cifras son ilustrativas de la presentación, no mediciones.

**Qué ve el negocio.** En Lean y Amplified, el negocio ve a IT igual que antes. En Democratized y
Dual Builder, siente que IT lo ayuda a transformarse.

**Cómo se llega.** Gartner lo dibuja como puentes. Para llegar a Democratized IT en el sector
privado menciona: herramientas de IA para IT, pasar de proyecto a producto, plataformas como
producto, financiar equipos de producto, fusion teams y tiny teams, SDLC ágil, IA agéntica y
gobierno adaptativo.

**Itaú.** Lo que propuso la comunidad Engajar Clientes (el negocio abre y refina demandas, Dados
Online gobierna y evoluciona la plataforma) es Democratized IT aplicado a integraciones.

<a id="m3-tipos-de-equipo"></a>
## Lección 3. Cuánto se delega en los agentes: los cuatro tipos de equipo

Gartner describe cuatro arquetipos de fusion team según cuánto trabajo hacen los agentes. Se eligen
con tres variables: complejidad de los requisitos, perfil de riesgo y control del comportamiento
del agente.

| Tipo | Quién hace qué | Complejidad | Riesgo | Control del agente | Ejemplo de Gartner |
| --- | --- | --- | --- | --- | --- |
| End-to-end | Las personas interpretan, ejecutan y gestionan | Alta | Bajo | Bajo | Adjudicación de siniestros |
| Design & control | IT define restricciones y gobierna a escala | Media | Bajo | Medio | Inversiones |
| Flexible intervention | Los agentes ejecutan, IT adapta e interviene | Baja | Medio | Alto | Reposición de inventario |
| Define & delegate | Los agentes ejecutan con mínima supervisión de IT | Baja | Alto | Alto | Turnos de personal |

Los dos primeros son "equipos tradicionales" con agentes; los dos últimos son "tiny teams".

**Idea clave.** No se elige un tipo para toda la empresa: se elige por tipo de trabajo. Cuanto más
control se tenga sobre el comportamiento del agente, más se puede delegar.

**Itaú.** Para integraciones críticas de un banco el objetivo realista es design & control: el
negocio refina con el Digital Worker y Dados Online aprueba en los gates. Flexible intervention
puede llegar después para casos simples y repetidos.

<a id="m4-roles-comprimidos"></a>
## Lección 4. Roles comprimidos

**La idea.** Con IA, los límites entre roles se borran: varios roles de un equipo ágil se juntan en
menos roles, cada uno con más alcance. Gartner lo muestra con el caso de CBRE.

| Equipo ágil | Equipo AI-native | Qué hace |
| --- | --- | --- |
| UX researcher + UX designer | Product designer | Define journeys, da contexto de usuario a la IA, valida usabilidad |
| Product manager + solution architect | Product architect | Dueño de objetivos y prioridades, define arquitectura, traduce necesidades a planos técnicos |
| Product owner + software engineer | Product engineer | Traduce intención de negocio a lógica ejecutable, orquesta agentes, revisa la salida de la IA |
| Quality engineer | Quality and context engineer | Impulsa test-driven development, cuida la calidad de los datos e insumos de la IA, valida la salida |
| Scrum master | Scrum master | Dependencias entre equipos, riesgos de entrega, alineación |

**Tiny teams en CBRE.** Después del cambio: equipos de 3 a 4 personas con agentes, un product
architect y un scrum master compartidos entre equipos, y equipos de platform engineering abajo,
dando soporte. Gartner dice que los equipos se diseñan por habilidades, no por roles.

**El rol nuevo que más importa.** El quality and context engineer: no solo prueba, también cuida
el contexto que recibe la IA (datos, reglas, memoria). Es la respuesta natural a "quién aprueba lo
que entra en la memoria organizacional".

**Itaú.** En el borrador, el analista que traducía requisitos se reparte entre el dueño de negocio
(intención y reglas) y el ingeniero de integración (que ahora revisa lo que genera el Digital
Worker).

<a id="m5-team-topologies-tipos"></a>
## Lección 5. Team Topologies I: cuatro tipos de equipo y carga cognitiva

**El libro.** *Team Topologies* (Skelton y Pais, 2019) es la referencia más usada para organizar
equipos de tecnología orientados al flujo de trabajo rápido.

**Ley de Conway.** Los sistemas terminan pareciéndose a la estructura de comunicación de la
organización que los construye. La "maniobra inversa de Conway" es diseñar los equipos según la
arquitectura que se quiere tener.

**Carga cognitiva.** Un equipo solo puede manejar cierta cantidad de cosas a la vez. Si se le carga
demasiado (dominios, herramientas, sistemas), se vuelve lento. Diseñar equipos es, en buena parte,
limitar su carga cognitiva.

**Los cuatro tipos de equipo:**
- **Stream-aligned:** alineado a un flujo de valor (un producto, un tipo de cliente). Es el tipo
  principal; los demás existen para ayudarlo.
- **Enabling:** especialistas que ayudan a los stream-aligned a adquirir una capacidad nueva, por
  un tiempo, y después se retiran.
- **Complicated-subsystem:** se ocupa de una parte que requiere conocimiento muy especializado.
- **Platform:** ofrece servicios internos que los demás usan en autoservicio, para bajarles la
  carga cognitiva.

**Itaú.** Cartões, Pix y Crédito son los equipos stream-aligned. Dados Online es el platform team.
El FDE de Digibee funciona como enabling team.

<a id="m6-team-topologies-interaccion"></a>
## Lección 6. Team Topologies II: modos de interacción y el FDE como enabling team

**Tres modos de interacción entre equipos:**
- **Collaboration:** dos equipos trabajan juntos y de cerca por un tiempo para descubrir algo
  nuevo. Es intenso y caro; no debería ser permanente.
- **X-as-a-Service:** un equipo consume lo que otro ofrece, con poca coordinación. Es el modo
  normal frente a una plataforma madura.
- **Facilitating:** un equipo ayuda a otro a aprender o a destrabarse. Es el modo típico del
  enabling team.

**Los modos evolucionan.** Una relación arranca en collaboration mientras se descubre cómo trabajar
y pasa a X-as-a-Service cuando lo que se ofrece está claro. Cambiar de modo es una decisión
explícita, no algo que pasa solo.

**Team API.** Cada equipo debería explicitar cómo se trabaja con él: qué ofrece, cómo pedirle cosas,
qué documentación tiene, en qué está trabajando.

**El FDE como enabling team.** La meta de un enabling team es que el otro equipo no lo necesite. En
el caso Itaú: en la fase 1 el FDE facilita y modela; en la fase 2 entrena y revisa; en la fase 3 se
retira. Si el cliente sigue dependiendo del FDE, el modelo no se transfirió.

**Itaú.** Entre el negocio y Dados Online, el modo arranca en collaboration (sesiones de discovery
conjuntas) y debería ir hacia X-as-a-Service (el negocio abre demandas en el Digital Worker y Dados
Online responde por gates).

<a id="m7-plataforma-producto"></a>
## Lección 7. Plataforma como producto

**La idea.** Una plataforma interna se gestiona como un producto: tiene usuarios (los otros
equipos), un dueño, una hoja de ruta, y se mide por si la usan y les sirve, no por cuántas cosas
tiene.

**Thinnest viable platform.** Team Topologies propone la plataforma más delgada que sirva: a veces
alcanza con una buena documentación y un conjunto de estándares, antes de construir herramientas.

**Autoservicio.** El valor de una plataforma es que los equipos hagan cosas sin pedir permiso para
cada una, dentro de reglas que la plataforma ya resolvió (seguridad, nombres, patrones).

**Gartner** pone "plataformas como producto" y "financiar equipos de producto" en el camino hacia
Democratized IT, y señala que las plataformas evolucionan hacia aplicaciones "headless" y que los
"agent harnesses" (el marco que controla a los agentes en ejecución) se vuelven esenciales.

**Itaú.** Dados Online pasa de ejecutar pedidos a ser la plataforma: estándares en la memoria
organizacional, catálogo de integraciones (tópicos Kafka, pipelines) y reglas de preparación. El
catálogo y la validación automática de prerrequisitos son "la plataforma" que pide la comunidad.

<a id="m8-ai-dlc"></a>
## Lección 8. AI-DLC de AWS: el SDLC con IA en el centro

**Qué es.** AI-DLC (AI-Driven Development Lifecycle) es una metodología que presentó AWS (Raja SP)
en 2025. Parte de que agregar IA como asistente a los rituales de siempre limita lo que puede hacer
y conserva las ineficiencias viejas.

**El modelo mental.** La IA crea un plan, pide aclaraciones, y solo implementa después de que las
personas validan. Las personas toman las decisiones importantes.

**Tres fases:**
- **Inception:** la IA convierte la intención de negocio en requisitos, historias y unidades de
  trabajo mediante "Mob Elaboration": el equipo entero valida las preguntas y propuestas de la IA.
- **Construction:** con el contexto validado, la IA propone arquitectura lógica, modelos de
  dominio, código y tests, mediante "Mob Construction": el equipo aclara decisiones técnicas en el
  momento.
- **Operations:** la IA aplica el contexto acumulado para infraestructura como código y despliegue,
  con supervisión del equipo.

**En servicios financieros.** El blog de AWS para la industria insiste en que los agentes generan
planes, código y tests, pero las personas verifican y aprueban antes de que se avance. El rol del
desarrollador pasa de escribir código a gestionar y validar lo que genera la IA.

**Paralelo con el Digital Worker.** Mob Elaboration se parece al discovery que lidera el Digital
Worker con negocio e ingeniería en la misma sesión; la SPEC aprobada cumple el papel del contexto
validado de Inception. Es vocabulario reconocido para hablar con Jey y con Itaú.

<a id="m8b-ai-dlc-sdd"></a>
## Lección 8b. AI-DLC y spec-driven development: de técnica a metodología

Fuente: los dos artículos de Derick Chen (Build with DC, octubre y noviembre de 2025).

**Entre dos extremos.** Chen ubica AI-DLC entre el desarrollo "AI-Managed" (vibe coding: la IA
maneja todo y se pierde el control estratégico) y el "AI-Assisted" (la IA ayuda pero hay que
supervisarla en cada tarea rutinaria y no se aprovecha su potencial).

**Las tres fases, en detalle:**
- **Inception:** (1.1) elaborar la intención como historias de usuario, criterios de aceptación y
  specs; (1.2) planificar el trabajo en unidades que un solo equipo cohesionado puede construir y
  operar, con secuencia y estimaciones.
- **Construction:** (2.1) modelo conceptual con Domain-Driven Design; (2.2) modelo lógico de
  arquitectura e interfaces; (2.3) generación de código y tests; (2.4) despliegue con
  infraestructura como código y tests en ambientes que no son producción.
- **Operation:** (3.1) despliegue a producción con infraestructura como código, monitoreo y
  rollback asistidos por IA; (3.2) gestión de incidentes con personas supervisando lo crítico.

**El ciclo de cada paso: planificar, ejecutar, validar.** La IA hace preguntas y redacta el plan, y
las personas lo verifican antes de ejecutar (ahí se corrige el rumbo temprano). La IA ejecuta lo
rutinario y las personas deciden los trade-offs y juzgan la calidad. La validación es continua para
que un error chico o un hueco de contexto no crezca.

**Los artefactos son la memoria.** Cada paso deja artefactos que registran las decisiones, se
guardan en el repositorio y son la entrada del paso siguiente.

**Spec-driven development es una técnica; AI-DLC es una metodología.** En el segundo artículo, Chen
dice que SDD usa la spec como "super prompt" versionado y referencia para validar
(spec → diseño → implementación), pero está pensado para un desarrollador y un artefacto central, y
no resuelve la coordinación del equipo ni la adopción en la organización. AI-DLC aplica los mismos
principios a escala: Inception crea las specs en colaboración, Construction las usa para diseñar y
generar, Operation trata la infraestructura como código y el monitoreo como la spec del
comportamiento en producción. Según Chen, AI-DLC se creó en noviembre de 2024 y SDD lo formalizó
más tarde el equipo de Kiro de Amazon.

**Equipos y gates.** Chen menciona equipos multifuncionales ("Taxi Teams") que trabajan en
ceremonias en grupo (mob), con analistas de negocio, líderes técnicos y QA juntos, y gates de
validación entre fases para evitar retrabajo caro. Las specs evolucionan de forma iterativa; no se
perfeccionan al principio.

**Cuándo alcanza cada uno (según Chen).** SDD solo: desarrolladores individuales o equipos muy
chicos, proyectos simples, pruebas de concepto, organizaciones que todavía no están listas para un
cambio mayor. AI-DLC completo: equipos multifuncionales, proyectos complejos con requisitos que
cambian, organizaciones que buscan una transformación sistemática.

**Para el caso Itaú.** Es justo el salto que pide Jey: el Digital Worker ya trabaja con la SPEC en
el centro (la técnica); el modelo operativo es la parte de metodología, con roles, ceremonias en
grupo y gates que lo llevan de un equipo a toda la comunidad.

<a id="m9-decisiones-raci"></a>
## Lección 9. Derechos de decisión y RACI para agentes

**RACI.** Una matriz que dice, para cada actividad, quién la hace (Responsible), quién responde por
el resultado (Accountable, uno solo), a quién se consulta (Consulted) y a quién se informa
(Informed).

**RACI para agentes.** Gartner dice que los derechos de decisión pasan a incluir RACI para agentes
y que aparecen los "guardian agents" (agentes que vigilan a otros agentes). La regla práctica: un
agente puede ser Responsible de redactar, revisar o generar, pero nunca Accountable. Siempre hay una
persona con nombre que responde.

**Derechos de decisión por arquetipo (Gartner).** En Lean IT la decisión está centralizada. En
Amplified IT se delega a equipos de IT con supervisión central. En Democratized IT la autoridad se
distribuye, IT pone los estándares y los equipos eligen dentro de ese marco. En Dual Builder las
decisiones bajan a los dueños de capacidades del negocio.

**Gates.** Un gate es un punto donde una persona decide si el trabajo avanza. Convierte el RACI en
algo operativo: cada gate tiene un dueño, criterios y un registro de la decisión.

**Itaú.** El borrador tiene seis gates humanos (entendimiento, preparación, topología, revisión,
producción, curaduría) y una tabla de RACI para el Digital Worker: redacta, pregunta, verifica,
genera y revisa; no aprueba gates, no escribe en la memoria sin aprobación y no libera a producción.

<a id="m10-definition-of-ready"></a>
## Lección 10. Definition of ready y prerrequisitos que se vuelven reglas

**Definition of ready.** Práctica difundida en equipos ágiles (no forma parte de la Scrum Guide
oficial): un acuerdo sobre qué tiene que cumplir un pedido antes de que el equipo empiece a
trabajarlo. Evita arrancar con huecos que aparecen tarde.

**Riesgo.** Si se vuelve una lista larga y burocrática, frena todo. Tiene que ser corta, concreta y
revisada con el uso.

**De la lista a la regla.** El camino natural: primero una checklist manual, después se escribe de
forma precisa, y recién ahí se automatiza. La idea de "policy as code" (reglas escritas como código
que una máquina evalúa, con herramientas como Open Policy Agent) lleva esto al extremo.

**Por qué no automatizar primero.** Automatizar reglas que nadie probó produce un sistema que
rechaza cosas válidas o deja pasar las inválidas. La checklist manual es la especificación de la
automatización.

**Itaú.** La "validación automática de prerrequisitos" que pide la comunidad necesita trabajo de
Producto. Mientras tanto, el quality and context engineer corre una checklist manual en el gate de
preparación (tópico disponible, esquemas, datos de staging, reglas de DataSync). Si se escribe bien,
Producto recibe una lista de reglas probadas.

<a id="m11-memoria"></a>
## Lección 11. Memoria organizacional: quién decide qué se aprende

**El problema.** El conocimiento del equipo (estándares, patrones, decisiones y su razón) suele
estar en la cabeza de algunas personas. Con IA, ese conocimiento puede pasar a una memoria que el
agente usa en cada trabajo. Eso lo vuelve poderoso y también riesgoso: lo que entra mal se repite
en todo.

**Context engineering.** Gartner habla de asegurar la calidad de los datos e insumos de la IA. Es
la tarea del quality and context engineer: cuidar qué contexto recibe el agente.

**Reglas de una memoria sana:**
- Todo lo que entra tiene un aprobador con nombre, un dueño y una fecha.
- Entran estándares, patrones y decisiones validadas en casos reales; no entran borradores ni
  soluciones completas de un caso puntual.
- Se revisa periódicamente para sacar lo viejo o contradictorio.
- Se separa por alcance: estándares de toda la plataforma y contexto de cada área.

**Itaú.** En el borrador, el Digital Worker propone candidatos al final de cada integración, el
quality and context engineer los revisa cada dos semanas con el arquitecto, y cada trimestre se
revisa la memoria completa.

<a id="m12-proyecto-producto"></a>
## Lección 12. De proyecto a producto

**El cambio.** En el modelo de proyecto, el negocio pide algo, IT lo entrega y el equipo se
disuelve; se mide por cumplir alcance, plazo y costo. En el modelo de producto, equipos estables
resuelven problemas a lo largo del tiempo y se miden por resultados (outcomes), no por entregables.

**Cagan y el product operating model.** En *Transformed* (2024), Marty Cagan sostiene que el modelo
de producto no es un proceso, una receta ni un framework, sino un modelo conceptual: un conjunto de
principios enfocados en resultados. Describe cambios en cómo se construye, cómo se resuelven
problemas y cómo se decide qué problemas resolver.

**Gartner** pone "de proyecto a producto" en todos los puentes hacia los arquetipos de 2030, y dice
que la gestión del desempeño sigue pasando de medir esfuerzo y proceso a medir resultados.

**Lo que cuesta.** Pasar a producto cambia el financiamiento (de proyectos a equipos), el rol de
los managers y la relación con el negocio. Por eso es lento.

**Itaú.** Hoy Dados Online funciona en modo pedido y entrega. El modelo con el Digital Worker
empuja hacia producto: cada área de negocio con su flujo estable, y Dados Online midiendo si la
plataforma les sirve.

<a id="m13-cambio"></a>
## Lección 13. Gestión del cambio: la parte humana

**Por qué falla una transformación.** Rara vez por la herramienta. Falla porque la gente no
entiende por qué cambiar, siente que pierde algo, o no sabe cómo trabajar distinto.

**ADKAR (Prosci).** Un modelo de cambio individual en cinco pasos: Awareness (entender por qué hace
falta el cambio), Desire (querer participar), Knowledge (saber cómo), Ability (poder hacerlo en la
práctica) y Reinforcement (sostenerlo). Sirve para diagnosticar dónde se traba cada persona.

**Kotter.** John Kotter propuso un proceso de cambio organizacional en ocho pasos. Las ideas más
usadas: crear sentido de urgencia, armar una coalición que lo impulse y buscar victorias tempranas
visibles.

**Qué pierde cada rol.** Conviene preguntarlo de frente. En un modelo con agentes, el ingeniero
puede sentir que pierde la parte de construir; el analista, su rol de traductor; el manager, el
control. Hay que mostrar qué ganan: más arquitectura, más criterio, menos idas y vueltas.

**Itaú.** La comunidad Engajar Clientes ya tiene el "deseo" (propuso la visión). El riesgo está en
Dados Online: hay que explicar que su rol crece hacia plataforma y gobierno. La primera integración
bien hecha es la victoria temprana.

<a id="m14-plan-fases"></a>
## Lección 14. Fases, brechas y métricas: armar el plan

**Análisis de brechas (Gartner).** Para cada pilar (actores, activos, enfoque) se escribe: situación
actual, objetivo, brechas principales y acciones. Ejemplo de Gartner: en enfoque, de "plan, build,
run sin considerar agentes" a "equipos de producto con DevSecOps y gobierno para personas y IA".

**Evolucionar por temas.** Gartner recomienda avanzar por temas que den valor temprano, no
transformar todo a la vez. En sus ejemplos, cada tema tiene un objetivo de negocio y tres o cuatro
pasos numerados repartidos entre actores, activos y enfoque.

**Plan de acción para CIOs (Gartner).**
- El lunes: identificar el arquetipo objetivo y asignar un responsable de la transición.
- Próximos 90 días: medir las brechas y armar un plan con fases para 12 a 18 meses.
- Próximos 12 meses: la efectividad de la fase 1 define los pasos siguientes; diseñar para la
  evolución continua.

**Métricas.** Medir resultados, no actividad: tiempo de trabajo contra tiempo de espera, retrabajo
después de la aprobación, pendientes que escapan a homologación. Esperar la curva J: al principio
el rendimiento puede bajar antes de subir.

**Itaú.** El borrador tiene tres fases (piloto, negocio en el Digital Worker, autoservicio) con dos
gates de salida: "método probado" y "el negocio lo opera". Las fases se abren por criterios, no por
fechas.
