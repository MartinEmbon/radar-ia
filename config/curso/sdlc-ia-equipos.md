# Curso: Design how developers and architects work with AI

Notas de estudio de Martín sobre un curso de Udemy (instructor: Mehmet Ozkaya), armadas a partir
de la transcripción de las clases. Es un resumen propio por lección, no la transcripción. El
curso usa como caso de ejemplo "eShop", una tienda online con un frontend web y tres
microservicios (catálogo, carrito y pedidos) y un equipo Scrum de 9 personas.

La transcripción es automática y tiene errores: nombres y números conviene verificarlos antes de
citarlos (hay notas donde se detectó algo dudoso).

<a id="l1-niveles"></a>
## Lección 1. De autocompletar a agentes: las olas y los niveles

- La IA llegó a los equipos en cuatro olas: autocompletado y chat (la persona hace el trabajo y la
  IA ayuda a tipear), y después agentes y equipos nativos de IA (el agente planifica, edita
  archivos y corre chequeos solo; el equipo y el proceso tienen que cambiar, no solo la
  herramienta).
- Escala de niveles de Dan Shapiro, inspirada en los niveles de autos autónomos (de 0 a 5):
  - Nivel 0, "autocompletado picante": la IA sugiere las próximas palabras.
  - Nivel 1, la IA como pasante: tareas chicas (un test unitario), lo importante lo escribe la persona.
  - Nivel 2, la IA como socio junior: pair programming todo el día, la persona revisa cada línea.
    Según Shapiro, la mayoría de los devs que se dicen "AI native" están acá.
  - Nivel 3: la mayor parte del código lo escribe la IA y la persona pasa a ser revisora a tiempo
    completo. Aparece el **cuello de botella de revisión**: la IA produce cambios más rápido de lo
    que una persona puede leerlos, y el trabajo no llega antes a producción.
  - Nivel 4: la persona escribe las specs y los planes, los agentes construyen durante largos
    períodos, y la persona verifica resultados (por ejemplo, que pasen los tests). Se parece más a
    un product manager que a un developer. Es donde empieza la forma de trabajo nativa de IA.
  - Nivel 5, la "fábrica oscura" (dark factory): entran specs, sale software, nadie revisa el
    código. Lejos de lo que una empresa necesita hoy para sus sistemas core.
- eShop está hoy en nivel 1 a 2: tienen licencias de asistentes, pero trabajan igual que antes.
- Meta del curso: **nivel 4 con personas en cada gate**. Los agentes construyen; las personas
  escriben la intención y la spec y aprueban el trabajo en puntos con nombre, llamados gates. El
  nivel 5 queda en observación porque una empresa necesita que una persona responda por cada
  cambio que llega a producción.

<a id="l2-datos"></a>
## Lección 2. Qué dicen los datos

- Encuesta de desarrolladores de Stack Overflow 2026 (más de 30.000 respuestas, según el curso):
  83% usa herramientas de IA en el trabajo; 66% usa agentes; de quienes usan asistentes o
  agentes, 73% los usa todos los días. El grupo más grande (48%) confía en la salida de la IA
  cuando la puede verificar fácilmente: la confianza depende de qué tan fácil es chequear. El
  problema número uno: **código plausible pero incorrecto**, que parece bien, pasa una revisión
  rápida y hace lo que no debe.
- METR (grupo de investigación independiente), estudio de 2025 con desarrolladores open source
  experimentados en sus propios proyectos: antes esperaban ser 24% más rápidos con IA; después
  creían haber sido 20% más rápidos; medido, fueron más lentos. (La transcripción dice "90% más
  tiempo"; el resultado publicado de METR fue 19% más lento, así que probablemente es un error de
  transcripción: verificar antes de citar.) En 2026 METR publicó una actualización con
  herramientas nuevas: probablemente ahora sí son más rápidos, pero sus datos no permiten decir
  cuánto. Lección: **sentirse más rápido no es ser más rápido; hay que medir**.
- DORA (Google), informe 2025 sobre desarrollo asistido por IA: con IA los equipos entregan más
  rápido, pero baja la estabilidad (más cambios fallan o hay que corregirlos). La ganancia viene
  de las prácticas alrededor de la herramienta: tests automatizados sólidos, buen control de
  versiones y feedback rápido. La IA hace más fuertes a los equipos fuertes y más débiles a los
  débiles. Para arquitectos: los equipos con arquitecturas desacopladas y ciclos de feedback
  rápidos ven las ganancias; los atados a sistemas acoplados, poco o nada.

<a id="l3-cuello"></a>
## Lección 3. El código ya no es el cuello de botella

- Durante décadas, escribir código fue el paso más lento del pipeline (intención → código →
  verificación → release), y los equipos se dimensionaron para codificar: estimaciones, velocidad
  y capacidad de sprint miden lo mismo, la capacidad de escribir código.
- Con agentes, el código es barato (un cambio funcional en minutos). El cuello de botella no
  desaparece: **se mueve**.
  - Primer cuello: la **intención**. Un agente construye lo que le dicen; un requisito vago se
    vuelve código incorrecto muy rápido. La intención clara (analistas y product owners) pasa a ser
    uno de los pasos más lentos y valiosos.
  - Segundo cuello: la **verificación**. Alguien tiene que comprobar que el cambio es correcto,
    seguro y lo que se pidió (QA y code owners).
- El curso cita dos fuentes: el playbook de SDLC nativo de IA de Anthropic (con una sección sobre
  que el código ya no es el cuello de botella: planificación, revisión y release siguen al ritmo
  humano) y el AI-DLC de AWS (en cada paso la IA pregunta, propone un plan y espera aprobación).
- Para arquitectos es un problema de escala: la revisión línea por línea no acompaña a los
  agentes. Respuesta: que los chequeos escalen con los agentes, con tests automatizados, reglas y
  gates.
- Por rol: analistas y POs → la intención clara es el primer cuello; devs → deciden cómo van a
  verificar antes de pedirle al agente que construya; arquitectos → diseñan las reglas que todo
  agente debe seguir; managers → el ritmo lo marca la capacidad de revisión, no la de codificar.

<a id="l4-scrum"></a>
## Lección 4. Cómo trabaja hoy un equipo ágil y qué se rompe

- Equipo Scrum típico: PO, Scrum Master y developers, más especialistas (analista, QA, DevOps) y
  un arquitecto que se suma cuando hay que decidir diseño. Sprints de dos semanas con planning,
  daily, review y retro.
- El proceso clásico se diseñó para cuando construir el código llevaba la mayor parte del tiempo,
  y el trabajo pasa entre roles con documentos, tickets y aprobaciones (handoffs).
- Con agentes, el bloque de construcción se achica a horas, pero planificación, revisión y release
  siguen al ritmo humano. Un sprint de dos semanas ya no encaja con el trabajo, y **el handoff se
  vuelve la mayor demora**: antes un día de espera entre roles era poco al lado de semanas de
  código; ahora es más largo que el trabajo mismo.
- La pregunta real no es qué herramienta comprar sino qué equipo armar: quién decide y quién
  verifica, y cuántas personas hacen falta (más gente, más handoffs).

<a id="l5-tiny-teams"></a>
## Lección 5. Tiny teams: equipos de 4 o 5 personas

- Gartner (según el curso): en 2026, 15% de las organizaciones ya usa equipos de software chicos
  a escala ("tiny teams"); predice 60% para 2029. Suelen tener 4 o 5 personas (algunos 2 o 3),
  cada persona cubre varios trabajos, y hay un agente al lado de cada persona.
- Funciona porque el trabajo se divide distinto: los agentes hacen lo rutinario (código, tests,
  borradores de documentos, tickets) y las personas lo que requiere criterio (qué construir y por
  qué, el diseño, aprobar el resultado), porque solo ellas tienen el contexto de negocio y la
  responsabilidad.
- Fred Brooks: cada par de personas es un canal de comunicación; 5 personas tienen 10 canales, 9
  personas tienen 36.
- Un tiny team se apoya en un **equipo de plataforma**: pipelines estándar ya automatizados,
  herramientas de IA en autoservicio y las reglas compartidas para los agentes.
- No es un recorte de costos: Gartner lo describe como una reestructuración y espera más demanda
  de ingenieros, no menos. Y advierte que cortar los roles junior debilita la cantera: sin
  juniors hoy no hay seniors mañana.

<a id="l6-roles"></a>
## Lección 6. Los roles nuevos

- **Ingeniero nativo de IA:** primero aprueba el plan del cambio (qué archivos, en qué orden, con
  qué tests) y lo corrige antes de que se escriba código; después dirige varias sesiones de
  agentes en paralelo y es dueño del resultado. Su habilidad principal ya no es tipear rápido sino
  planificar bien y juzgar el resultado.
- **Diseñador de UX y de experiencia de agentes (AX):** AX es la experiencia que tienen los
  agentes al usar un producto o plataforma (término de Mathias Biilmann). Ejemplo: el asistente de
  un cliente busca y compra en la tienda, así que la tienda necesita APIs y documentación que un
  agente pueda leer. Lo mismo vale para los agentes de código internos.
- **Equipo de plataforma:** entornos y pipelines listos, y es dueño del **harness** compartido y de
  los permisos de los agentes. Harness = todo lo que rodea a los agentes y hace seguro su trabajo:
  reglas compartidas, chequeos, límites de lo que pueden tocar. Los permisos son configuraciones
  que un ingeniero solo no puede desactivar, sandboxes y la lista de herramientas permitidas.
- **Tech lead con trabajo extra en el harness:** escribe la **política de revisión** del equipo (qué
  debe chequear cada revisión: bugs, seguridad, coincidencia con la spec), que usan por igual
  personas y agentes revisores. Cuando vuelve el mismo error, en vez de corregir la salida otra
  vez, cambia las reglas y los chequeos. Birgitta Böckeler lo llama "steering loop"; otro autor lo
  llama estar "on the loop" (la transcripción dice Keith Morris; verificar).
- **Mapa de dueños:** intención y spec → dueño el PO (las escriben el analista con un agente y QA
  con criterios de aceptación); plan → el ingeniero nativo de IA (el tech lead aprueba si el
  riesgo es alto); harness → el tech lead; release → el release manager. Escribir no es lo mismo
  que ser dueño, y cada artefacto tiene exactamente un dueño.

<a id="l7-analista-po-qa"></a>
## Lección 7. Cómo cambian analista, PO y QA

- **Analista:** de documentos largos de requisitos que casi nadie lee a una intención corta y clara
  con criterios de aceptación. El agente no puede ir a preguntar: llena cada hueco con una
  suposición. Por eso cada oración tiene que ser clara y concreta. También revisa las historias
  que redacta el agente.
- **PO:** acepta la intención y firma la spec (un agente redacta la spec desde la intención; el PO
  la revisa sin escribirla). Es dueño de dos gates humanos: el **gate de intención** y el **gate de
  spec**. Si el trabajo es de alto riesgo suma al tech lead; si toca una política, al dueño de esa
  política.
- **QA:** el cambio más grande. Ya no se puede testear a mano todo lo que producen los agentes.
  QA pasa a ser dueño de los chequeos automáticos que corren antes de que una persona mire el
  cambio: **sensores** (tests y otros chequeos que corren después de que actúa el agente) y
  **evals** (tests que puntúan el trabajo de un agente contra un objetivo).
- Habilidades nuevas: intención clara (palabras simples, ejemplos concretos, criterios de
  aceptación verificables; "el cliente ve el precio total antes del checkout" sí, "el checkout
  debería ser amigable" no) y verificación (juzgar qué cambio es riesgoso y comprobar que hace lo
  que pedía la intención). Ambas son humanas.
- Pierden peso: el test manual repetitivo y los documentos largos de requisitos, reemplazados por
  archivos de intención y spec cortos, versionados junto al código y revisados como código.

<a id="l8-dev-arq-ops"></a>
## Lección 8. Cómo cambian dev, arquitecto, DevOps y manager

- **Developer → ingeniero nativo de IA:** planifica con un agente, reparte el trabajo en varias
  sesiones y verifica lo que vuelve. Menos tipear, más planificar, dirigir y chequear.
- **Arquitecto:** ya no da abasto revisando código a mano. Pasa a diseñar los **guardrails** en
  los que trabajan los agentes: reglas que dicen cómo construir y chequeos que avisan cuando se
  rompe el diseño. Böckeler señala que los límites claros entre módulos hacen mucho más fácil
  escribir esos chequeos: un sistema bien estructurado es más fácil de delegar a agentes.
- **DevOps, plataforma y SRE:** los agentes trabajan dentro del pipeline y en guardias (encuentran
  por qué falló un build, leen logs cuando salta una alerta y traen evidencia), pero actúan solo
  hasta el gate de producción: una persona aprueba el release y cada corrección.
- **Engineering manager:** la velocidad del sprint medía capacidad de codificar. Ahora planifica
  ciclos cortos de horas o días (AWS los llama "bolts") y mide resultados: cuán rápido llega un
  cambio al cliente y con qué frecuencia falla, no cuánto código producen los agentes.

<a id="l9-diseno-eshop"></a>
## Lección 9. Diseñar el tiny team de eShop

- A la manera vieja, la tienda nueva serían unos 2 equipos Scrum (15 a 20 personas), mayoría devs.
  A la manera nativa de IA, los agentes escriben casi todo el código y alcanzan 2 ingenieros; la
  gente se pone donde ahora espera el trabajo: la intención y la verificación.
- Equipo de 6: PO (acepta intención, firma spec), analista (escribe intención y criterios con un
  agente), 2 ingenieros nativos de IA (uno también tech lead), QA (dueño de chequeos y evals) y
  DevOps (entorno, pipeline y despliegue). Un solo equipo dueño de toda la tienda, de punta a
  punta, sin traspasar trabajo a otro equipo.
- Ley de Conway: un sistema copia la estructura de comunicación del equipo que lo construye; si
  se separa front y back, cada feature queda partida con un handoff en el medio.
- Por qué 2 ingenieros: cada uno lleva 2 o 3 sesiones de agentes en paralelo (el playbook de
  Anthropic lo llama un comienzo sensato y dice sumar sesiones solo mientras la revisión
  acompañe). Y **separación de funciones**: quien escribe un cambio (persona o agente) nunca lo
  aprueba; con un solo ingeniero nadie podría aprobar sus pull requests.
- Recorrido de una feature (checkout) por los gates:
  1. **Intención:** el analista la escribe con un agente; el PO la acepta (gate de intención).
  2. **Spec:** un agente la redacta, el analista la corrige, QA agrega cómo se verifica cada parte;
     el PO la firma y los dueños de políticas firman lo suyo (arquitectura, seguridad) (gate de spec).
  3. **Plan:** el ingeniero planifica con un agente (archivos, orden, tests); como cambia un
     contrato entre servicios es de alto riesgo y el tech lead lo aprueba (gate de plan).
  4. **Build:** varias sesiones en paralelo; los chequeos corren automáticamente y el agente
     corrige sus propios errores primero. Por eso no hay gate entre build y revisión.
  5. **Revisión:** el agente revisor chequea el PR contra la política de revisión; el tech lead lo
     aprueba como code owner.
  6. **Release:** el pipeline despliega a test; el release manager aprueba en el gate de producción.
  7. **Operación:** quien está de guardia hace el triage; un hallazgo (por ejemplo, dos pedidos por
     un checkout) se vuelve trabajo nuevo y reinicia el ciclo. Un delivery lead mide cuán rápido
     llega un cambio al cliente y cuántas veces falla.
- Los agentes pueden proponer y preparar, pero ninguno aprueba nada.
- En las herramientas: un canal único del equipo; roles en el tracker que definen quién crea,
  aprueba y mueve trabajo; licencias business o enterprise de agentes de código; y los gates
  escritos en las herramientas para que no se puedan saltear (en GitHub, un archivo CODEOWNERS
  más una regla que exige su aprobación antes del merge; el autor no puede aprobar su propio PR;
  y un entorno de producción puede exigir un revisor con nombre).
