# Discovery en vivo: notas de estudio

Notas para el track "Discovery en vivo" del radar. Son resúmenes propios (no texto de las fuentes),
armados a partir de:
- Rob Fitzpatrick, *The Mom Test* (2013): reglas para hacer preguntas que den información honesta.
  Resumen: https://mtlynch.io/book-reports/the-mom-test/
- Teresa Torres, entrevistas basadas en historias (Product Talk, *Continuous Discovery Habits*):
  https://www.producttalk.org/story-based-customer-interviews/
- Chris Voss, *Never Split the Difference* (2016): empatía táctica, espejo, etiquetas y preguntas
  calibradas. Resumen: https://www.masterclass.com/articles/chris-voss-quotes
- Donald Gause y Gerald Weinberg, *Exploring Requirements: Quality Before Design* (1989): preguntas
  libres de contexto y metapreguntas. Resumen: https://ics.uci.edu/~alspaugh/cls/shr/quickStart.html
- El método del Digital Worker y los playbooks de discovery y elaboración de requisitos de Martín
  (hechos, suposiciones, preguntas abiertas; dimensiones técnicas de la SPEC).

Contexto: Martín es Forward Deployed Engineer en Digibee. Su trabajo es entender al cliente, casi
siempre en reuniones en vivo, y convertir lo que escucha en una SPEC de integración. Lo que no está
en estas notas no se debe presentar como dato de las fuentes.

<a id="d1-preparacion"></a>
## Lección 1. Prepararse para no ponerse nervioso

**Los nervios bajan con estructura, no con memoria.** No hace falta recordar todas las preguntas.
Hace falta saber para qué es la reunión, cómo se abre y cómo se cierra. El medio se puede improvisar
si el principio y el final están claros.

**Antes de la reunión, tres cosas por escrito:**
1. El objetivo de la reunión en una frase: qué tenés que saber al salir (por ejemplo, "entender qué
   se quiere resolver y quién decide").
2. Las tres preguntas más importantes, las que si no se responden la reunión no sirvió. Fitzpatrick
   recomienda tenerlas definidas antes de cada conversación.
3. Tus hipótesis: qué creés que pasa. Así te das cuenta cuando la respuesta te sorprende.

**La apertura, preparada palabra por palabra.** Presentarte, decir para qué es la reunión y cuánto
dura, y pedir permiso para preguntar mucho: "Voy a hacer muchas preguntas, algunas pueden parecer
obvias; es para no suponer nada." Eso baja la presión de los dos lados.

**Roles.** Si pueden, que una persona conduzca y otra tome notas. Si estás solo, avisá que vas a
anotar y grabá si el cliente lo permite. Con el Digital Worker, la grabación y la transcripción
pueden ser insumo del discovery.

**Metapreguntas que te salvan (Gause y Weinberg).** "¿Te estoy haciendo demasiadas preguntas?",
"¿Son relevantes?", "¿Sos la persona indicada para responder esto?", "¿Hay algo que debería estar
preguntando y no pregunté?". Sirven para recuperar el control cuando te perdés.

**Ejercicio sugerido:** escribir la apertura y el cierre de la próxima reunión real.

<a id="d2-su-mundo"></a>
## Lección 2. Hablar de su mundo, no de la solución

**La primera regla de The Mom Test: hablar de la vida del cliente, no de tu idea.** Cuando
mencionás la solución, el otro empieza a opinar sobre ella y deja de contar su problema. Fitzpatrick
dice que solo con evitar hablar de tu idea ya preguntás mejor.

**En el trabajo de FDE.** La tentación es decir "esto lo resolvemos con un pipeline que escucha el
tópico y…". En la primera fase, la solución espera. Primero: qué pasa hoy, quién lo hace, dónde se
traba.

**Los elogios son una mala señal.** "Qué buena idea" o "eso nos encantaría" no son información.
Fitzpatrick lo llama fluff: genérico, hipotético o a futuro. Cuando aparece, se vuelve a lo concreto:
"¿Cómo lo hacen hoy?", "¿Cuándo fue la última vez que pasó?".

**La pregunta de costo.** Para saber si un problema es urgente o un lindo-de-tener, preguntá cuánto
cuesta hoy: horas del equipo, reprocesos, reclamos, multas, oportunidades perdidas.

**Cuando el cliente pide una solución concreta.** "Queremos una API que…" Preguntá "¿para qué?" y
"¿qué te permitiría hacer que hoy no podés?". Detrás del pedido está el objetivo real.

**Preguntas útiles de Fitzpatrick para el final:** "¿Con quién más debería hablar?" y "¿Hay algo que
debería haber preguntado?".

<a id="d3-historias"></a>
## Lección 3. Pedir historias reales, no opiniones

**La segunda regla de The Mom Test: preguntar por cosas específicas del pasado, no por opiniones
genéricas o sobre el futuro.** Las personas responden sobre el futuro según lo que creen que
deberían hacer, no según lo que hacen.

**Teresa Torres: entrevistas basadas en historias.** En vez de "¿cómo manejan los pedidos?",
preguntar "contame la última vez que llegó un pedido de este tipo". La historia trae el contexto: el
cuándo, el dónde, el quién y el porqué.

**Excavar la historia.** La primera respuesta siempre es corta. El trabajo es ayudar a reconstruirla
con preguntas de línea de tiempo: "¿Y qué pasó antes?", "¿Qué hiciste después?", "¿Quién más
intervino?", "¿Dónde se trabó?". Torres insiste en hacerlo con suavidad, como quien ayuda a recordar.

**Preguntas abiertas de verdad.** Torres advierte que una pregunta cerrada no es solo la de sí o no:
es cualquier pregunta diseñada para una respuesta limitada. "¿Usan Kafka o REST?" es cerrada.
"¿Cómo llega hoy esta información al otro sistema?" es abierta.

**En integraciones.** Las mejores historias son las de fallas: "contame la última vez que esta
integración falló: qué pasó, quién se enteró, cómo se arregló". De ahí salen los requisitos de
errores, reintentos y monitoreo, con ejemplos reales.

<a id="d4-objetivo"></a>
## Lección 4. Del caso al objetivo: por qué, qué pasa si no, y para cuándo

**Tus preguntas base están bien.** ¿Cuál es el caso? ¿Cuál es el objetivo? ¿Qué se quiere resolver?
¿Qué pasa si no se hace? ¿Hay fecha límite? Esta lección es sobre cómo sacarles jugo.

**Separar caso, problema y objetivo.**
- Caso: lo que hay que integrar ("enviar los pagos de Pix al sistema de riesgo").
- Problema: lo que duele hoy ("el riesgo se calcula con datos de ayer").
- Objetivo: el resultado medible ("calcular el riesgo con datos de menos de cinco minutos").
Si solo tenés el caso, todavía no entendiste.

**Preguntar por qué varias veces.** Cada "¿por qué es importante?" sube un nivel, desde la tarea
hasta el negocio. Se para cuando aparece algo medible o una obligación (regulatoria, contractual).

**"¿Qué pasa si no?"** Separa lo urgente de lo deseable y te da el argumento para priorizar. Si la
respuesta es "nada grave", el caso no debería ser el piloto.

**La fecha límite y su origen.** No alcanza con la fecha: preguntá de dónde sale. Una fecha
regulatoria no se mueve; una fecha de planificación interna sí. Y preguntá qué se necesita sí o sí
para esa fecha y qué puede venir después.

**Criterios de éxito.** "¿Cómo vamos a saber que salió bien?" Si nadie puede responderlo, anotalo
como pregunta abierta con dueño.

**Preguntas libres de contexto (Gause y Weinberg).** Sirven para cualquier proyecto: quién es el
cliente de la solución, qué problema resuelve, cuánto tiempo hay, cuál es el equilibrio entre tiempo
y valor del resultado, y si se puede reusar algo que ya existe.

<a id="d5-escucha"></a>
## Lección 5. Escuchar de verdad: espejo, etiqueta, silencio y resumen

**La tercera regla de The Mom Test: hablar menos y escuchar más.** Si hablaste la mitad de la
reunión, probablemente aprendiste la mitad.

**Técnicas de Chris Voss (ex negociador del FBI), útiles fuera de una negociación:**
- **Espejo:** repetir las últimas dos o tres palabras del otro, con tono de pregunta. "¿…se cae los
  viernes?" La persona sigue hablando y aclara sin que tengas que formular una pregunta. Voss dice
  que el espejo hace que el otro se sienta escuchado.
- **Etiqueta:** nombrar lo que percibís, como observación. "Parece que esto les genera mucho
  retrabajo." Si es así, la persona confirma y amplía; si no, corrige.
- **Preguntas calibradas:** abiertas, empiezan con "qué" o "cómo". "¿Qué es lo más difícil de este
  proceso?", "¿Cómo se enteran cuando algo falla?". Ponen al otro a pensar y a contar.
- **Empatía táctica:** entender con precisión la perspectiva del otro. No es estar de acuerdo.

**El silencio.** Después de preguntar, esperá. Los nervios empujan a llenar el silencio con otra
pregunta o con una sugerencia. Muchas veces lo más valioso llega después de una pausa.

**El resumen.** Cada tanto: "Te resumo lo que entendí… ¿es así?". Voss busca que el otro diga "así
es" (that's right): señal de que se sintió entendido. Además, el resumen corrige errores en el
momento, no en la SPEC.

<a id="d6-tecnicas"></a>
## Lección 6. Las preguntas técnicas sin sonar a formulario

**El riesgo.** Tener la lista de categorías (sistemas, camino feliz, volumetría, errores,
resiliencia, seguridad, monitoreo) y leerla en orden convierte la reunión en un interrogatorio. La
lista es para chequear al final, no para conducir.

**Empezar por el camino feliz, contado como historia.** "Contame paso a paso qué pasa desde que se
crea un pedido hasta que llega al otro sistema." Mientras lo cuentan, van apareciendo sistemas,
datos, formatos y responsables. Anotá y no interrumpas.

**Después, las variaciones.** Sobre esa misma historia: "¿Y si el otro sistema no responde?", "¿Y si
llega dos veces el mismo pedido?", "¿Y si falta un dato?". Así las preguntas de errores, reintentos
e idempotencia salen del ejemplo del cliente, no de una lista.

**Volumetría con referencias concretas.** En vez de "¿cuál es la volumetría?", preguntar "¿cuántos
pedidos hubo ayer?", "¿y en el peor día del año?", "¿a qué hora se concentran?". Los números
concretos del pasado son más confiables que los promedios.

**Categorías a cubrir antes de cerrar** (las de la SPEC del Digital Worker): sistemas y contratos,
camino feliz, variaciones y reglas de negocio, volumetría y picos, errores y reintentos, idempotencia
y duplicados, seguridad y datos sensibles, monitoreo y alertas. Lo que no se cubre queda como
pregunta abierta con dueño.

**Cuando no saben.** "No sé" es una respuesta válida. Preguntá quién sabe y anotá la suposición
explícita: "por ahora asumimos reintento tres veces; a confirmar con operaciones".

<a id="d7-registro-cierre"></a>
## Lección 7. Hechos, suposiciones y pendientes: registrar y cerrar

**Tres columnas mentales.** Todo lo que escuchás cae en una de tres:
- **Hecho:** alguien con autoridad lo confirmó ("el ERP acepta como máximo 100 pedidos por minuto").
- **Suposición:** lo estás infiriendo o alguien lo dijo sin certeza ("creo que son unos mil por día").
- **Pregunta abierta:** nadie lo sabe todavía; necesita un dueño y una fecha.
Es la misma separación que usa el Digital Worker. Si la hacés en la reunión, la SPEC sale más limpia.

**Anotar las palabras del cliente.** Las palabras exactas ("el cierre", "el lote de la noche")
evitan malentendidos y después sirven para el glosario.

**Cerrar bien (los últimos diez minutos).**
1. Resumir lo entendido en voz alta y pedir corrección.
2. Leer las preguntas abiertas y asignar dueño a cada una.
3. Acordar el próximo paso concreto: quién, qué y cuándo.
4. Preguntar: "¿Hay algo que debería haber preguntado?" y "¿Con quién más debería hablar?".

**Señales de que la reunión no sirvió (adaptado de Fitzpatrick):** no hay notas, no cambió nada de
lo que pensabas, no hiciste ninguna pregunta incómoda, no sabés qué pasa después, o "salió bien"
pero no hay un compromiso concreto.

**Después de la reunión, el mismo día.** Pasar las notas, enviar el resumen con hechos, suposiciones
y pendientes, y cargar lo que corresponda en el Digital Worker.

<a id="d8-dificiles"></a>
## Lección 8. Momentos difíciles en la reunión

**El cliente que ya trae la solución.** "Necesitamos un pipeline que haga X." No discutas la
solución: preguntá para qué y qué pasaría si no existiera. A veces la solución es buena; igual
necesitás el objetivo para validarla.

**El que habla de más o se va de tema.** Etiquetá y redirigí: "Parece que esto es importante;
anotémoslo para verlo aparte. Para el caso de hoy, ¿cómo…?".

**Cuando no sabés la respuesta.** "No lo sé; lo verifico y te respondo el jueves." Decir que no sabés
da más confianza que improvisar. Anotalo como pendiente propio.

**Cuando dos personas del cliente se contradicen.** No elijas un lado. Registrá las dos versiones
como suposiciones y preguntá quién decide. La contradicción es un hallazgo valioso.

**Cuando te ponés nervioso o te perdés.** Volvé a la estructura: "Déjenme resumir lo que tengo hasta
ahora." El resumen te da tiempo, ordena la conversación y muestra que estás escuchando. Una
metapregunta también sirve: "¿Vamos bien o estoy preguntando cosas que no aportan?".

**Cuando el cliente se pone a la defensiva.** Etiquetar la emoción baja la tensión (Voss): "Parece
que esto ya se discutió muchas veces." Después, volver a una pregunta calibrada.

**Cómo mejorar con cada reunión.** Cinco minutos después: qué pregunta funcionó, cuál no, qué te
sorprendió, qué preguntarías distinto. Es el mismo ciclo de aprender que usamos con el Digital Worker.
