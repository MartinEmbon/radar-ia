# Curso: Design how developers and architects work with AI · Liderar la transformación

Notas de estudio de Martín sobre la sección "Leading Transformation" del curso de Udemy de Mehmet
Ozkaya, armadas a partir de la transcripción automática. Es un resumen propio, no la
transcripción. La sección pasa de un equipo a todo el departamento de IT, siguiendo el caso
"eShop".

La transcripción tiene errores. Los que se detectaron y se corrigieron por contexto (conviene
verificarlos antes de citarlos): "cloud code" y "codecs" serían Claude Code y Codex; "boats" serían
bots; "awhile pass rate" serían las evals; "logging signals" serían lagging signals (señales
rezagadas); "instruction blot" sería instruction bloat; "government delivery" sería governed
delivery (entrega con gobierno); "cloud tech at Jira" no se pudo identificar.

<a id="l10-gobernanza-metricas"></a>
## Lección 10. Gobernanza y métricas para todo el departamento

**Gobernanza en una lección.** Cuando un equipo usa agentes, el equipo los puede mirar; un
departamento necesita un solo conjunto de controles para todos los agentes. Parte de dos riesgos
nuevos, que vienen de lo que los agentes leen y de lo que instalan:

- **Flujo tóxico (toxic flow):** un mismo agente que (1) lee datos privados, (2) lee texto de
  afuera y (3) puede enviar o cambiar algo. Si el texto de afuera esconde una instrucción, el
  agente puede seguirla y filtrar o cambiar datos: es la inyección de prompt, que se vuelve
  peligrosa cuando las tres partes se juntan. Ejemplo: un agente de código que arregla un bug a
  partir del reporte de un cliente, mientras lee el código privado y tiene salida a internet.
  Regla: como máximo dos de las tres partes por sesión; si el trabajo necesita las tres, una
  persona aprueba la acción que envía o cambia algo. El equipo de seguridad de Meta lo llama la
  "regla de dos".
- **Paquete alucinado:** el agente escribe el nombre de un paquete que no existe porque suena
  bien; atacantes publican paquetes maliciosos con esos nombres, y el agente que lo instala corre
  código del atacante dentro del build.

Los controles que ya existían: cada agente corre en un **sandbox** que solo llega a sitios
permitidos, con **identidad propia** y llaves de corta duración para un solo trabajo, y cada acción
queda registrada bajo esa identidad (auditoría). Eso es **zero trust para agentes**: ningún agente
es confiable por defecto, cada llamada prueba quién es y recibe solo lo que su trabajo necesita. El
sandbox también corta el flujo tóxico, porque quita la vía de salida.

Lo nuevo para el departamento:
- **Configuración administrada (managed settings):** reglas que el equipo de plataforma define una
  vez para todos los agentes en todas las máquinas; ningún ingeniero, archivo de proyecto ni
  comando las puede desactivar.
- **Lista aprobada:** parte de esas reglas; nombra los paquetes, servidores MCP y skills que los
  agentes pueden usar. El paquete inventado queda frenado en la puerta. Para arquitectos: los
  agentes instalan solo desde un espejo interno del registro de paquetes, que revisa plataforma.
- Cada equipo sigue siendo dueño de sus propios hooks en el repositorio; plataforma es dueña de las
  reglas de arriba.

**IA en la sombra (shadow AI):** herramientas y agentes que la gente usa o arma fuera de las reglas,
casi siempre para trabajar más rápido, no para romper reglas (una llave personal, un flujo de
agentes en una planilla, una skill copiada de internet). Cada uno puede ser un flujo tóxico que
nadie revisó. Respuesta: la lista aprobada más un **espacio de experimentación** monitoreado para
probar herramientas nuevas; lo que se usa mucho ahí pasa a la lista. Y una **política de uso de IA**
corta y fácil de encontrar (qué herramientas, con qué datos, dónde probar), que cada persona nueva
lee el primer día. Según el curso, la investigación de DORA (Google) encontró que una postura clara
y bien comunicada sobre IA ayuda a los equipos, diga lo que diga la política.

**Medir lo que importa.** Dejar de contar producción: líneas de código, porcentaje escrito por IA,
pull requests por persona. Con agentes suben todas las semanas aunque no llegue nada mejor al
cliente; cuando a la gente la miden por un número, cambia el número y no el trabajo; y más código
significa más revisión.

En su lugar, las cinco métricas de entrega de DORA:
- Velocidad: tiempo de entrega del cambio (del commit a producción), frecuencia de despliegue y
  tiempo de recuperación de un despliegue fallido.
- Estabilidad: tasa de cambios fallidos (despliegues que necesitan rollback o arreglo rápido) y
  **tasa de retrabajo** (despliegues que son arreglos no planificados después de un incidente). La
  de retrabajo suele subir primero cuando los agentes escriben más código del que el equipo puede
  revisar.
- Para arquitectos: medir cada servicio por separado con datos que el pipeline ya tiene. Las
  métricas son para que el equipo aprenda, nunca para rankear personas o equipos.

Medir el trabajo con agentes:
- **Aceptación a la primera (first pass acceptance):** qué parte del trabajo del agente el equipo
  usa con poco o ningún retrabajo (por ejemplo, PRs del agente que se mergean después de la primera
  revisión). Thoughtworks la recomienda junto con los ciclos de iteración, en lugar de contar
  código.
- **Ciclos de iteración:** cuántas idas y vueltas necesita una tarea hasta aceptarse. Muchas vueltas
  muestran dónde le falta algo al agente (una spec poco clara, una regla que falta): el arreglo suele
  estar en el harness, no en el agente. Cada vuelta además cuesta, así que el costo se lee junto al
  trabajo aceptado.

Un tablero con dos lados:
- **Señales adelantadas** (se mueven primero, salen del trabajo semanal): tiempo de la idea a una
  intención confirmada, aceptación a la primera, **tiempo de espera en cada gate** (lo primero que
  debería medir un manager) y tasa de aprobación de las evals.
- **Señales rezagadas** (muestran el resultado semanas después): tiempo de entrega, tasa de cambios
  fallidos, tasa de retrabajo e incidentes repetidos. Un incidente repetido significa que una
  lección no llegó al harness.
- Si una señal adelantada va mal, se actúa esa semana, no a fin de trimestre.

**La curva J:** la mayoría de los equipos se pone un poco más lento antes de ser más rápido. Tres
razones según el informe de DORA sobre el retorno de la inversión en IA: la gente necesita tiempo
para aprender, los agentes producen mucho más código para revisar, y tests y aprobaciones tienen que
alcanzar la nueva velocidad. Qué hacer: medir la línea de base antes de empezar, planificar tiempo
de aprendizaje en cada ciclo (no es tiempo perdido) y leer las señales adelantadas durante la caída.
DORA advierte que muchos líderes frenan un buen cambio en medio de la caída porque la leen como un
fracaso.

<a id="l11-madurez-hoja-de-ruta"></a>
## Lección 11. Modelo de madurez y hoja de ruta de adopción

**Dos escalas distintas.** Los niveles de autonomía (de la lección 1) miden cuánto hace un agente
para una persona, del autocompletado a la "fábrica oscura". Un departamento son muchos equipos con
reglas, plataforma y métricas compartidas, así que necesita una segunda escala: el **modelo de
madurez**, con cinco niveles. Incluso en el nivel más alto el departamento trabaja en el nivel 4 de
autonomía, con personas en cada gate: la fábrica oscura sigue en observación.

Los cinco niveles, con práctica, riesgo, roles y criterio de salida:

1. **Pruebas de herramientas.** Licencias personales; cada uno promptea solo. Riesgo: IA en la
   sombra (nadie sabe qué herramientas se usan). Roles: no cambian. Sale cuando se publica la
   política de uso de IA.
2. **Prácticas de equipo.** Cada repositorio tiene un archivo compartido de instrucciones para los
   agentes y los agentes escriben un plan antes del código. Riesgo: instrucciones infladas (el
   archivo crece hasta que los agentes pierden sus reglas). Roles: cada ingeniero dirige un agente;
   el tech lead es dueño de las instrucciones compartidas. Sale cuando cada repositorio tiene
   instrucciones compartidas y se mide la aceptación a la primera.
3. **Entrega con gobierno.** El equipo escribe archivos de intención y spec, pasa los cinco gates y
   corre un harness básico de chequeos. Riesgo: aprobar sin leer (firmar un gate sin abrir la
   evidencia). Roles: un dueño firma en cada gate; QA es dueño de los chequeos en lugar de testear a
   mano. Sale cuando cada cambio pasa los gates con sus archivos versionados y las métricas de DORA
   tienen línea de base.
4. **En paralelo y siempre encendido.** Carriles en paralelo, agentes en la nube y bots que trabajan
   todo el día; las evals corren como chequeo obligatorio ante cada cambio a la configuración de los
   agentes. Riesgo: un agente con las tres partes de un flujo tóxico (acá los controles importan más
   que nunca). Roles: los ingenieros dirigen muchos agentes a la vez; DevOps opera los bots. Sale
   cuando el tiempo de entrega baja sin que empeore la estabilidad, y cada agente tiene dueño,
   identidad y registro.
5. **Departamento nativo de IA.** Tiny teams sobre una plataforma compartida, un grupo de
   conducción que mejora el harness y medición de resultados. Roles: un equipo de plataforma atiende
   a todos los tiny teams; delivery leads planifican ciclos cortos y miden resultados; los juniors
   crecen con un camino de aprendizaje al lado de un senior. Es el techo: el departamento revisa el
   modelo una vez por año.

Los criterios siguen el modelo de capacidades de IA de DORA (lo que hace que la IA rinda: postura
clara sobre IA, buen control de versiones, lotes chicos, plataforma interna de calidad). Ningún
nivel pide cambiar todo de una vez.

**eShop en el modelo:** antes del piloto, todo el departamento estaba en el nivel 1 (licencias para
todos y la misma forma de trabajar), que es un punto de partida normal, no un fracaso. El equipo
piloto llegó al nivel 4. Los dos ingenieros que mantienen el sistema actual están en el nivel 2
(agentes con instrucciones compartidas, sin specs ni gates). Un departamento casi nunca está en un
solo nivel: se evalúa equipo por equipo.

Herramientas por nivel (según el curso): niveles 1 y 2, asistentes como GitHub Copilot o Cursor y
después agentes de código como Claude Code, Codex o Copilot CLI; nivel 3, herramientas de spec como
Spec Kit, Kiro u OpenSpec, con Jira y Confluence vinculados al repositorio para que el tracker y los
archivos cuenten la misma historia; niveles 4 y 5, bots y agentes en la nube que toman issues.

**Por qué la adopción de abajo hacia arriba se estanca.** Cada persona o equipo arranca solo y gana
velocidad local, pero todos mandan su trabajo a las mismas revisiones, entornos de prueba y
aprobaciones: el código más rápido solo espera más en la misma fila. Es el cuello de botella que se
mueve, ahora a nivel departamento. Por eso el departamento pone las condiciones que ningún equipo
puede poner solo: política clara, plataforma compartida y una forma estándar de trabajar, que sale
de un equipo que ya la probó. DORA encontró que una plataforma interna de calidad es lo que permite
que la ganancia individual llegue a toda la organización.

**Hoja de ruta en tres fases**, con una revisión de control entre fases (no es uno de los cinco
gates):
1. **Piloto:** un tiny team prueba la nueva forma de trabajar; los errores son baratos porque
   cambió un solo equipo, y el liderazgo planifica la curva J. Revisión: ¿se sostienen las métricas
   (sube la velocidad y la estabilidad se mantiene)?
2. **Estandarizar:** la forma de trabajar del piloto se escribe como el estándar (plantillas,
   harness compartido, reglas de gates, política de uso y lista aprobada), y la plataforma pasa a
   ser un equipo. Revisión: ¿un equipo nuevo llega al nivel 3 solo con el estándar?
3. **Escalar:** los nuevos tiny teams arrancan desde el estándar, ya en el nivel 3, sin repetir el
   piloto.

**Gestión del cambio primero:** una hoja de ruta falla cuando la gente le tiene miedo. Los líderes
hablan antes de que llegue la primera herramienta: qué cambia para cada rol y que no se corta a
nadie (en eShop las seis personas tuvieron un trabajo nuevo). Cada rol recibe un camino de
aprendizaje, con tiempo planificado en cada ciclo; y los juniors también, al lado de un senior,
porque sin juniors hoy no hay seniors mañana.

**Los 90 días de eShop:** días 1 a 30, escribir el estándar a partir del piloto (plantillas de
intención, spec y plan; harness y reglas de gates; política de uso y lista aprobada). Días 31 a 60,
la plataforma se vuelve un equipo chico y se forma el segundo tiny team con los dos ingenieros del
sistema actual. Días 61 a 90, ese equipo trabaja con el estándar, se comparan las métricas con la
línea de base y la revisión pregunta si llegó al nivel 3 solo con el estándar.

**Cierre del curso:** eShop no compró mejores herramientas: cambió juntos el equipo (de 9 a un tiny
team de 6 con plataforma), el trabajo (tres ciclos anidados con archivos versionados y cinco gates
humanos) y lo que mide (DORA y aceptación a la primera en lugar de estimaciones y velocidad). Los
tres ciclos: el de ciclo de vida (una feature de la intención a producción, con gates), el de unidad
(una unidad de trabajo de la spec al merge, que termina con una lección) y el de sesión (una tarea
con un agente, que corrige hasta que pasan los chequeos); alrededor, el ciclo de conducción: cuando
un agente repite un error, se mejora el harness. En observación, sin adoptar: equipos de agentes con
roles (Thoughtworks sugiere explorar equipos chicos y cautela con los enjambres) y la fábrica oscura
(según Dan Shapiro, solo un puñado de equipos chicos trabaja así). La lección para arquitectos: lo
que funciona en esos experimentos son specs detalladas y suites de tests completas; la señal a mirar
no es una herramienta nueva sino qué tan completas son las specs y qué tan fuertes los chequeos.
