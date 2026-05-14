---
title: "Talleres PICTOS.net: protocolo del estudio"
proyecto: "De la intención comunicativa al pictograma accesible: diseño de herramientas generativas para la práctica profesional de la CAA"
investigador: Herbert Spencer González
institucion: Auckland University of Technology (Nueva Zelanda) en cooperación con la Pontificia Universidad Católica de Valparaíso
contacto: hspencer@ead.cl
fecha: mayo 2026
version: 1.0
audiencia: profesionales participantes y centros colaboradores
---

# Talleres PICTOS.net: protocolo del estudio

Este documento presenta, en castellano y con un registro accesible, el diseño del estudio doctoral del que forman parte los talleres de PICTOS.net que se realizarán en Chile entre mayo y junio de 2026. Está pensado para que las y los profesionales invitados a participar, así como las instituciones colaboradoras, comprendan con claridad qué es lo que se está estudiando, por qué su participación es relevante, qué ocurre en cada taller, cómo se cuida la información que comparten, y qué obtienen ellas y ellos a cambio del tiempo que dedican.

El proyecto doctoral del que estos talleres son la segunda fase empírica está registrado en Auckland University of Technology (AUT, Nueva Zelanda) bajo el título *Making Pictogram Construction Visible: Designing Generative Tools for Professional AAC Practice*. La traducción interpretativa que damos al título en castellano es *De la intención comunicativa al pictograma accesible: diseño de herramientas generativas para la práctica profesional de la CAA*. Las dos versiones nombran un mismo estudio.

## 1. La pregunta del estudio

El estudio se pregunta cómo deberían diseñarse las herramientas generativas, basadas en inteligencia artificial, que producen pictogramas para la práctica profesional de la Comunicación Aumentativa y Alternativa (CAA). La pregunta nace de una observación previa: en la actualidad, quien diseña pictogramas hace un trabajo invisible y artesanal de adaptar, recombinar y crear vocabulario visual, sostenido por su criterio clínico, pedagógico y estético, y muchas veces a contracorriente de los repositorios genéricos disponibles. La aparición de modelos generativos ha cambiado las condiciones de esa práctica: ahora es posible producir pictogramas a la medida en segundos, pero queda abierta una pregunta de fondo sobre dónde queda la autoridad profesional cuando una máquina propone, y dónde queda la persona usuaria de la CAA cuando ese pictograma le llega.

La inquietud se concreta en una herramienta: PICTOS.net, accesible en `https://pictos.net`. Se trata de un instrumento generativo de pictogramas para uso profesional, en desarrollo público abierto, que sirve simultáneamente como objeto de estudio y como material de los talleres. La herramienta no se evalúa en cuanto a su rendimiento técnico, sino en cuanto a las decisiones profesionales que hace visibles, las preguntas que abre, y las modificaciones que las y los profesionales le proponen al usarla en contextos reales.

## 2. Arquitectura del estudio

El estudio se desarrolla en dos fases empíricas sucesivas y complementarias.

```mermaid
flowchart LR
    F1["Fase 1 (completada)<br/>Entrevistas individuales<br/>mayo 2025 – febrero 2026"]
    F2["Fase 2 (planificada)<br/>Talleres de diseño participativo<br/>mayo – julio 2026"]
    F1 -->|"Análisis temático reflexivo"| T["Temas sobre la práctica<br/>profesional de la CAA"]
    F2 -->|"Portafolios anotados<br/>+ análisis temático"| A["Implicaciones de diseño<br/>materializadas en artefactos"]
    T --> I["Interpretación integrada<br/>(lente de teoría de la actividad)"]
    A --> I
```

La primera fase, ya concluida, consistió en entrevistas semiestructuradas individuales con ocho profesionales de la CAA en Chile y España, realizadas entre mayo de 2025 y febrero de 2026, mayoritariamente en español, en formato presencial o por videoconferencia. De ese trabajo emergió un libro de códigos con cincuenta y cuatro conceptos organizados en cinco temas que describen las tensiones, contradicciones y juicios prácticos que atraviesan la profesión hoy. Los cinco temas resumidos son: la concepción del pictograma y los niveles de abstracción; la crisis de generalización frente a las necesidades de vocabulario específico; la adaptación artesanal y el diseño situado; las paradojas transaccionales en torno a la autodeterminación de la persona usuaria; y el horizonte generativo abierto por la inteligencia artificial.

La segunda fase, que se inicia con estos talleres, retoma a la misma comunidad profesional para poner ahora a PICTOS.net como material concreto de la conversación. Está prevista la realización de hasta cinco talleres con un máximo de diez profesionales únicos, en distintos formatos (individuales, en grupo pequeño, presenciales y en línea). El propósito es articular, junto con las y los profesionales, qué cambios necesita la herramienta para acompañar su trabajo, y registrar esas articulaciones como material analítico.

## 3. Sobre la palabra "taller"

Una aclaración terminológica pertinente. En la tradición anglosajona del diseño participativo se distinguen dos linajes que en castellano tienden a confundirse. El linaje *co-design* o codiseño, que desciende de Sanders y Stappers[^sanders2008], centra la participación en actividades de externalización material con kits, post-its y prototipos físicos. El linaje del diseño participativo escandinavo, que desciende del proyecto UTOPIA[^bodker1987] y de la obra de Pelle Ehn[^ehn1988], centra la participación en el ejercicio de la pericia profesional y en el derecho democrático de quien trabaja a influir en las herramientas de su propia práctica. Este estudio se inscribe en el segundo linaje. Las y los profesionales participan en cuanto son expertos en su oficio, no en cuanto representan a las personas usuarias de la CAA.

Hemos elegido conservar la palabra *taller*, por su arraigo en castellano y por su uso en la convocatoria pública, pero conviene saber que en este caso *taller* no significa una actividad constructivista con materiales físicos, sino una sesión conversacional en la que la pericia profesional se articula verbalmente y se traduce en propuestas concretas para la herramienta. Quien lee la literatura especializada en inglés encontrará este formato descrito como *participatory design session*[^naming]. Las y los participantes operan PICTOS.net, hablan sobre lo que ocurre, proponen cambios y los discuten entre pares y con el investigador.

## 4. La herramienta como provotipo

PICTOS.net no es un prototipo en el sentido habitual, esto es, una versión preliminar que se valida para llegar a un producto terminado. Es un *provotipo*, en el sentido que Boer y Donovan le dan al término[^boer2012]. Un provotipo es un artefacto funcional que se diseña para hacer visibles los supuestos y tensiones que un campo deja implícitos, más que para confirmar una solución. PICTOS.net funciona en producción, está públicamente disponible, y al usarla cada profesional descubre que la herramienta ofrece opciones, expone su análisis interno, y permite intervenir en cada paso del proceso. Esas intervenciones son las que el estudio se propone observar y analizar.

La herramienta se desarrolla en dos ramas. La versión que las y los profesionales usan en cualquier momento dado es la que está publicada en `https://pictos.net` (rama `main` del repositorio público en GitHub[^repo]). Los cambios sugeridos en los talleres se incorporan primero a una rama de desarrollo (`dev`, publicada en `https://next.pictos.net`) y, una vez estabilizados, se integran a la versión productiva. Cada taller encuentra, por tanto, una herramienta que ha avanzado respecto del taller anterior. La trazabilidad de esos cambios se hace pública en el roadmap del proyecto, como se detalla más adelante.

### 4.1. El pipeline de tres etapas hasta el pictograma

PICTOS.net produce pictogramas en tres etapas automáticas que se ejecutan en cascada, partiendo de una frase escrita por la o el profesional. El producto que interesa a los talleres es el pictograma terminado, en formato de imagen (bitmap), tal como se entrega al final de las tres etapas. La herramienta dispone además de dos etapas opcionales de postprocesamiento (vectorización y estructuración del SVG) que extienden la edición al plano gráfico; esas etapas no son objeto de los talleres con profesionales de la CAA y se trabajarán en una fase posterior con diseñadores gráficos especializados[^vectorial].

```mermaid
flowchart LR
    U["Frase (utterance)<br/>'cruzar la calle con cuidado'"]
    C["Comprender<br/>(análisis semántico)"]
    K["Componer<br/>(elementos visuales<br/>+ prompt espacial)"]
    P["Producir<br/>(generación del bitmap)"]
    B["Pictograma terminado"]
    U --> C --> K --> P --> B
```

La etapa **Comprender** analiza la frase de entrada y produce un análisis estructurado del sentido comunicativo: qué tipo de acto del habla es, qué actores y objetos están en juego, qué intención pragmática hay detrás, qué se espera como respuesta. Este análisis es editable por la o el profesional.

La etapa **Componer** toma ese análisis y propone, por un lado, el conjunto de elementos visuales que debieran aparecer en el pictograma (un árbol jerárquico de objetos, personas, acciones, contextos) y, por otro, una descripción de cómo se ordenan en el espacio (un prompt de composición). Ambos resultados son editables.

La etapa **Producir** combina lo anterior con las preferencias visuales de la librería (estilo gráfico, idioma, contexto geográfico, modelo de imagen, proporción) y solicita al modelo generativo el bitmap del pictograma. Este bitmap es el producto principal que interesa a los talleres: si comunica con claridad lo que la o el profesional necesitaba comunicar, el ciclo está cumplido; si no, hay que volver a alguna de las etapas anteriores y modificarla.

Las y los profesionales pueden, en cualquier punto, intervenir manualmente sobre las representaciones editables (la frase, el análisis, los elementos, el prompt). Cada edición invalida las etapas posteriores y la o el profesional decide cuándo regenerarlas. Esta cascada de invalidación está pensada para hacer visible cómo una decisión en un nivel se propaga a los niveles siguientes, y para que cada profesional ejerza control explícito sobre el momento en que el modelo vuelve a actuar.

### 4.2. Preferencias transversales de la librería

Toda librería en PICTOS.net se configura, antes o durante el trabajo, con un conjunto de preferencias que afectan a todas las etapas y que viajan con la librería cuando ésta se exporta. Estas preferencias incluyen el idioma de análisis, el contexto geográfico y cultural de referencia, el estilo visual deseado, el modelo de imagen a utilizar, la relación de aspecto, y los créditos de autoría. Cumplen el rol de un encuadre profesional explícito: declaran, antes de generar nada, en qué marco se inscribe el trabajo.

### 4.3. El registro de intervenciones

La herramienta dispone de una funcionalidad de registro de intervenciones que documenta los cambios deliberados que la o el profesional introduce sobre las representaciones editables del pipeline. Cada vez que se modifica una frase, un análisis, un árbol de elementos o un prompt, la herramienta guarda en la propia librería el estado anterior y el estado posterior del cambio, junto con un sello de tiempo y el contexto inmediato (idioma, modelo usado).

El registro está concebido como una capa de *preferencias explícitas* del trabajo profesional. No registra clics ni movimientos del cursor; registra solamente las decisiones que la persona ha consolidado, esto es, los cambios que ha decidido conservar. La unidad de atribución es la librería completa, no la intervención individual: si una librería se comparte con el investigador para análisis, sus créditos viajan con ella; las intervenciones no llevan identificador personal por separado.

Este registro es controlado por la o el profesional en todo momento. Una opción global, *Registrar modificaciones*, está activada por omisión y se puede desactivar cuando se desee. Un panel por pictograma permite revisar el registro, editarlo en bruto, copiarlo al portapapeles, o borrarlo. La decisión de compartir una librería con su registro de intervenciones, o sin él, corresponde íntegramente a la o el profesional.

### 4.4. Las librerías de ejemplo

PICTOS.net contiene actualmente algunas librerías de ejemplo, construidas por el investigador para ilustrar la herramienta en distintos escenarios clínicos y educativos. Esas librerías sirven a las y los profesionales como material de referencia para reconocer rápidamente las capacidades del sistema, pero no forman parte del corpus de análisis del estudio. Lo que entra en el análisis son las librerías que las y los participantes deciden voluntariamente compartir con el investigador, generadas a partir de su uso profesional real.

## 5. Los talleres: estructura y propósito

### 5.1. Composición y formato

Cada taller dura aproximadamente una hora, con una tolerancia de más o menos veinte minutos. Las modalidades posibles van desde encuentros individuales hasta grupos pequeños de hasta cuatro personas. Algunos talleres son presenciales en sedes de Santiago, Viña del Mar, Quilpué u otras instituciones que se sumen; otros son en línea por videoconferencia. La estructura del encuentro es la misma en todas las modalidades, con adaptaciones explícitas según el formato.

Las y los participantes son profesionales que ya conocen PICTOS.net, sea porque se registraron como usuarios y la han usado en su práctica, sea porque participaron en la fase previa de entrevistas, sea porque llegaron por recomendación de colegas. No se requiere preparación previa, salvo idealmente haber utilizado la herramienta en al menos una situación profesional real, lo que facilita la conversación.

### 5.2. El rol del investigador

El investigador (Herbert Spencer) facilita cada taller en solitario, sin co-facilitador. Su rol es guiar la conversación a lo largo de un arco estructurado, mediar la articulación de ideas, y operar la herramienta cuando el formato lo requiere. En los talleres presenciales en grupo, PICTOS.net se proyecta en una pantalla compartida y el investigador la opera; en los talleres en línea cada participante opera la herramienta en su propio equipo. El instrumento central del taller es la conversación; PICTOS.net es el material que se discute.

### 5.3. Las cinco partes de cada taller

Cada taller se organiza en cinco momentos. Las duraciones son orientativas y se ajustan según el formato y la dinámica del grupo.

```mermaid
flowchart LR
    O["1. Apertura<br/>~5 min"] --> P1["2. Relato<br/>~15 min"]
    P1 --> P2["3. Discusión<br/>especulativa<br/>~20 min"]
    P2 --> P3["4. Revisión<br/>de librería<br/>~15 min"]
    P3 --> C["5. Cierre y<br/>acuerdos<br/>~5–7 min"]
```

#### 5.3.1. Apertura (aproximadamente 5 minutos)

El taller comienza con una breve bienvenida, una recapitulación del propósito del encuentro, la confirmación del consentimiento informado y de la grabación de audio, y una verificación del estado del registro de intervenciones de PICTOS.net que cada participante controla en su propia librería. Si alguna persona no ha usado la herramienta recientemente, hay una orientación de un minuto sobre el estado actual de la interfaz; no hay entrenamiento formal.

#### 5.3.2. Relato (aproximadamente 15 minutos)

Es una ronda en la que cada participante comparte, brevemente, una o dos situaciones concretas de su práctica profesional reciente en las que el uso de PICTOS.net produjo un resultado inesperado, sea exitoso, frustrante o instructivo. La invitación es a aterrizar la conversación en episodios específicos en lugar de generalizar.

Esta sección se inspira en la técnica del incidente crítico[^cit], pero aquí se usa solo como recurso para anclar la conversación en experiencia situada, no como método de análisis. En talleres con varias personas, cada quien dispone de tres o cuatro minutos. En talleres individuales, la persona dispone del tiempo completo.

No se generan artefactos en esta parte. El material que se produce es el audio (que se transcribirá para análisis) y las notas del investigador.

#### 5.3.3. Discusión especulativa sobre los puntos de control (aproximadamente 20 minutos)

Es el corazón del taller. La conversación recorre los tres puntos de control del pipeline de PICTOS.net (Comprender, Componer, Producir) y la capa transversal de preferencias de la librería. En cada punto, se invita a las y los participantes a articular verbalmente cómo intervendrían para mejorar, ampliar o refinar el comportamiento de la herramienta.

La discusión está organizada por tres dimensiones evaluativas, que anclan la mirada en momentos distintos del flujo:

```mermaid
flowchart LR
    subgraph d1["Idea comunicativa"]
        A1["¿La frase, el análisis<br/>y las preferencias capturan<br/>lo que quiero comunicar?"]
    end
    subgraph d2["Pragmáticas del uso"]
        B1["¿El pictograma generado<br/>encaja en el contexto real<br/>donde se va a usar?"]
    end
    subgraph d3["Respuesta esperada"]
        C1["¿El pictograma cumple<br/>su propósito comunicativo<br/>con la persona usuaria?"]
    end
    d1 -->|"mirada hacia el origen"| d2
    d2 -->|"mirada hacia el destino"| d3
```

La primera dimensión, *idea comunicativa*, pregunta si las representaciones aguas arriba (la frase de entrada, el análisis semántico y las preferencias de librería) capturan fielmente lo que la o el profesional quiere comunicar.

La segunda dimensión, *pragmáticas del uso*, pregunta si el pictograma generado se ajusta al contexto real donde se desplegará: el aula multigrado, el hogar, la sesión clínica, el programa de transición a la vida adulta.

La tercera dimensión, *respuesta esperada*, proyecta hacia el momento de uso y pregunta si el pictograma cumpliría su propósito comunicativo con la persona usuaria a la que se dirige.

Cuando la conversación produce propuestas concretas de intervención, éstas se operacionalizan en vivo dentro de PICTOS.net (sea por el investigador en una pantalla compartida, sea por cada participante en su equipo en talleres en línea). Estas intervenciones quedan registradas, si la o el profesional ha decidido conservar el registro de su librería.

#### 5.3.4. Revisión de una librería completa (aproximadamente 15 minutos)

La cuarta parte mira una librería entera, no pictogramas sueltos. La librería que se revisa depende de lo que el taller haya producido o traído: puede ser una librería construida colaborativamente durante la sesión anterior, una que algún participante haya traído de su práctica, o, en talleres individuales, la librería propia de la persona.

La revisión se estructura según las mismas tres dimensiones evaluativas, ahora aplicadas al conjunto: dónde la librería como un todo capturó la intención profesional y dónde falló; dónde encaja en sus contextos previstos y dónde no; dónde lograría su propósito comunicativo con sus usuarias y usuarios y dónde no. Se busca articular explícitamente qué falta, qué sobra y qué tendría que cambiar para que esa librería sea desplegable.

#### 5.3.5. Cierre y acuerdos (aproximadamente 5 a 7 minutos)

El taller cierra con una breve síntesis verbal del investigador: las implicaciones de diseño, las propuestas de intervención, los ítems candidatos a entrar al roadmap público. Las y los participantes confirman, corrigen, añaden o retiran ítems en vivo. El cierre de los acuerdos se alcanza dentro del taller; no se posterga a comunicaciones posteriores. No hay votación formal ni acta firmada; el material queda en el audio y en las notas del investigador, que luego se publican como entrada en el roadmap.

### 5.4. Iteración entre talleres

El protocolo de cada taller es deliberadamente iterativo. Lo que se aprende en una sesión informa la siguiente. Tanto la herramienta como la conducción del taller se ajustan entre encuentros: las modificaciones técnicas pasan primero por la rama de desarrollo y luego a producción; los énfasis y prompts del facilitador se afinan según lo que surgió antes. Lo que permanece estable es la estructura de los datos que se recogen, que es la que sostiene el análisis posterior.

### 5.5. Qué produce cada taller

De cada taller se obtienen cuatro materiales. Tres son corpus de análisis: el audio completo del encuentro, que se transcribe; las librerías y pictogramas generados o discutidos, con los registros de intervención que las y los participantes hayan decidido conservar y compartir; y las notas del investigador, que funcionan como memorandos para el análisis. El cuarto material es la entrada del roadmap público, que es un artefacto metodológico de transparencia, no parte del corpus.

## 6. Estrategia analítica

El análisis es doble e integrado. Los materiales verbales (transcripciones de las entrevistas previas y de los talleres) se analizan con análisis temático reflexivo[^braun2021]. Los materiales materiales (las librerías compartidas con sus registros de intervención y su configuración) se analizan con portafolios anotados[^gaver2012]. Las dos vías se integran a través de una mirada de teoría de la actividad[^engestrom2015].

```mermaid
flowchart TD
    V["Material verbal:<br/>transcripciones de<br/>entrevistas y talleres"] -->|"Análisis temático<br/>reflexivo"| TV["Temas sobre<br/>la práctica profesional"]
    A["Material gráfico:<br/>librerías, pictogramas,<br/>registros de intervención"] -->|"Portafolios anotados"| TA["Anotaciones sobre<br/>la lógica de diseño<br/>materializada en artefactos"]
    TV --> I["Interpretación integrada<br/>con lente de teoría<br/>de la actividad"]
    TA --> I
    I --> Q["Implicaciones de diseño<br/>para PICTOS.net"]
```

### 6.1. Análisis temático reflexivo

El análisis temático reflexivo, en la formulación de Braun y Clarke, trata los temas como construcciones del investigador en diálogo sostenido con los datos, no como categorías que existen previamente en la conversación a la espera de ser descubiertas. El trabajo es recursivo: familiarización, codificación, generación de temas, revisión y refinamiento. La subjetividad del investigador es parte del aparato analítico, no un contaminante. El libro de códigos de la fase 1 (cincuenta y cuatro conceptos, cinco temas) opera como referencia abierta al recibir el material de los talleres, no como esquema cerrado.

### 6.2. Portafolios anotados

Los portafolios anotados, en la formulación de Gaver y Bowers, tratan la colección de artefactos como unidad principal de análisis, y las anotaciones del investigador como articulaciones explícitas de las lógicas de diseño que la colección manifiesta. El corpus para este análisis lo constituyen las librerías que las y los participantes deciden compartir, con su configuración a nivel de librería y los registros de intervención que cada persona haya elegido conservar.

El análisis se ordena en cinco horizontes de anotación: comparaciones entre profesionales que abordaron necesidades similares; trayectorias iterativas dentro de una misma librería; relación entre los artefactos y los contextos reales de uso; espacios negativos (necesidades verbalizadas que no encontraron operacionalización en la herramienta); y anotaciones desde la teoría de la actividad.

### 6.3. Teoría de la actividad como lente integradora

La teoría de la actividad cumple aquí el rol de puente entre los dos análisis, no el de un tercer método autónomo. Los temas del análisis temático describen al sujeto de la actividad (la o el profesional), las reglas, la comunidad y la división del trabajo. Las anotaciones de portafolios describen la mediación instrumental: cómo la herramienta y el objeto (el pictograma adecuado) se constituyen mutuamente en el uso. Las dos descripciones convergen en una pregunta común: qué hace posible y qué obstruye este sistema de actividad, en función de cómo las y los profesionales piensan, hablan y producen.

### 6.4. Asimetría en el estado de los dos análisis

Al momento de redactar este protocolo, el análisis temático ya está aplicado al corpus de entrevistas (de ahí los cinco temas mencionados en la sección 2). El análisis de portafolios anotados está especificado pero su aplicación empírica está pendiente, y comienza cuando las y los participantes empiecen a compartir librerías con el investigador. Esta asimetría se declara abiertamente; no es una debilidad, es el estado de un estudio en curso.

## 7. El roadmap público

Después de cada taller, el investigador publica una entrada en el roadmap público del proyecto, donde quedan trazables las modificaciones a la herramienta sugeridas en el encuentro, su estado de implementación, y los ítems descartados o aplazados. El roadmap es parte de la práctica investigativa, no parte del corpus analítico. Cumple una doble función: hace público el trabajo, y deja a las y los participantes una constancia visible del efecto concreto de su contribución sobre la herramienta.

Las entradas se redactan a un nivel de generalidad que no identifica a personas individuales ni a casos clínicos o educativos específicos discutidos durante el taller. La unidad de atribución de cada entrada es el taller como un todo (fecha, modalidad, número aproximado de participantes), no la contribución individual. Si alguien desea que una contribución se le atribuya explícitamente, esto se hace solamente con su consentimiento.

El roadmap se aloja en el repositorio público del proyecto, en `https://github.com/hspencer/pictos-net`, dentro de la carpeta dedicada a las sesiones. La estructura típica de una entrada se ejemplifica en el documento de guion del facilitador (ver `/guion-facilitador/`).

Las y los participantes pueden, en cualquier momento y sin trámite formal, solicitar la edición o eliminación de entradas que les afecten. Cabe advertir, sin embargo, que el repositorio público mantiene una historia inmutable de versiones (es la propiedad técnica de Git), de modo que estados anteriores quedan registrados aunque la versión actual del archivo se modifique. Esta característica se comunica explícitamente como parte del consentimiento.

## 8. Resguardos éticos

El estudio cuenta con la aprobación del comité de ética de AUT (AUTEC), bajo la enmienda de la aprobación 25/44, que cubre tanto la fase de entrevistas ya concluida como esta fase de talleres y la incorporación voluntaria de librerías al corpus de análisis. Para el contexto chileno, los resguardos se enmarcan en las disposiciones de la Ley 21.545 sobre los derechos de las personas con trastorno del espectro autista[^ley], en lo que respecta al carácter del trabajo profesional acompañado y al manejo de información sensible.

### 8.1. Participación voluntaria y retiro

La participación es enteramente voluntaria. No hay incentivo monetario; el reconocimiento es la posibilidad de incidir en una herramienta que sigue desarrollándose. Quien quiera retirarse del estudio puede hacerlo en cualquier momento, sin justificar la decisión, escribiendo al investigador.

En talleres individuales y en el material de entrevistas previas, el retiro es directo: el material asociado a la persona se elimina del corpus analítico. En talleres grupales, dada la naturaleza continua del audio del encuentro, las contribuciones de la persona se anonimizan en la transcripción al nivel que impida la reidentificación, y se elimina cualquier material que sea atribuible exclusivamente a ella. El audio del taller como conjunto se conserva mientras otras u otros participantes del mismo taller no retiren también su consentimiento.

### 8.2. Confidencialidad en talleres grupales

Cuando un taller reúne a varias personas, los casos clínicos o educativos relatados durante el encuentro pueden quedar expuestos ante colegas. El protocolo gestiona esto con varias capas: una declaración inicial de confidencialidad del grupo, leída en voz alta y confirmada verbalmente por cada participante; instrucciones explícitas para anonimizar los casos al relatarlos (referirse a la persona usuaria, a su familia o a la institución por rol y no por nombre); y la práctica de transcripción del investigador, que reemplaza nombres por rótulos genéricos antes de que el material entre al análisis.

La grabación original de audio se conserva cifrada y de acceso restringido al investigador y sus supervisoras y supervisores en AUT.

### 8.3. Custodia y almacenamiento de los datos

Los audios, transcripciones y notas se almacenan en una unidad cifrada de OneDrive administrada por AUT, accesible solamente al investigador y a su equipo supervisor (Dr. Marcos Mortensen Steagall como supervisor principal, Dra. Ivana Nakarada-Kordic como supervisora secundaria). Las librerías compartidas voluntariamente se almacenan en la misma unidad, y se procesan localmente para el análisis. Los datos no se comparten con terceros ni con instituciones externas, excepto las publicaciones agregadas y anonimizadas que deriven del estudio.

### 8.4. Gobernanza del registro de intervenciones

Como se detalla en la sección 4.3, el registro de intervenciones de PICTOS.net es controlado por la o el participante. La aceptación de participar en el estudio no implica automáticamente compartir el registro; cada decisión de compartir una librería es explícita. Si la persona desea compartir una librería sin su registro de intervenciones, basta con borrar el registro antes de exportar. El investigador no accede ni procesa registros que no le hayan sido compartidos explícitamente.

### 8.5. Permanencia y destrucción

El audio se conserva durante el desarrollo del doctorado y por el período posterior que la política de AUT establece para datos de investigación. Al final de ese período, el audio se destruye o se anonimiza para conservación de largo plazo, según corresponda. Las transcripciones y los libros de códigos, ya anonimizados, pueden conservarse más allá de la destrucción del audio.

## 9. Lo que se espera de cada participante y lo que se ofrece a cambio

De cada participante se espera, idealmente, que haya usado PICTOS.net en al menos una situación profesional real antes del taller, lo que facilita anclar la conversación. No se requiere preparación formal: ni leer documentos, ni preparar materiales. La disposición a relatar casos concretos, a opinar con franqueza sobre la herramienta y a proponer modificaciones es lo único que el taller necesita.

A cambio del tiempo dedicado, las y los participantes obtienen: acceso continuado a una herramienta en desarrollo activo que se construye con su retroalimentación; una constancia pública en el roadmap del proyecto sobre cómo su contribución incidió en la herramienta; y la posibilidad de ser citadas o citados, si así lo desean, en las publicaciones derivadas del estudio. Las y los participantes que sean autoras o autores intelectuales de aportes significativos en términos de diseño pueden, si lo solicitan, figurar con atribución explícita en las librerías que generen.

## 10. Cronograma indicativo

El plan de talleres se concentra en el periodo mayo a julio de 2026. Las fechas exactas se acuerdan caso a caso con cada centro o cada participante. La planificación operativa se desarrolla en el documento de guion del facilitador y en la carpeta `sesiones/` del repositorio.

```mermaid
gantt
    title Talleres PICTOS.net 2026
    dateFormat YYYY-MM-DD
    axisFormat %b
    section Talleres
    Convocatoria y agendamiento     :2026-05-01, 2026-05-20
    Taller 1                        :2026-05-22, 2026-05-28
    Taller 2                        :2026-06-01, 2026-06-07
    Taller 3                        :2026-06-10, 2026-06-17
    Taller 4                        :2026-06-22, 2026-06-28
    Taller 5                        :2026-07-01, 2026-07-08
    section Análisis
    Transcripción y codificación    :2026-05-25, 2026-07-31
    Portafolios anotados            :2026-06-15, 2026-08-31
```

## 11. Cómo contactar

Para preguntas, manifestaciones de interés, propuestas de colaboración institucional, comentarios sobre la herramienta o solicitudes de retiro:

- Correo del investigador: `hspencer@ead.cl`
- Sitio del estudio: `https://talleres.pictos.net`
- Repositorio público: `https://github.com/hspencer/pictos-net`
- Comité de ética de referencia: AUTEC, Auckland University of Technology (ethics@aut.ac.nz, código del estudio 25/44)

[^sanders2008]: Sanders, E. B.-N., & Stappers, P. J. (2008). Co-creation and the new landscapes of design. *CoDesign*, 4(1), 5–18.

[^bodker1987]: Bødker, S., Ehn, P., Kammersgaard, J., Kyng, M., & Sundblad, Y. (1987). A UTOPIA experience: On design of powerful computer-based tools for skilled graphic workers. En G. Bjerknes, P. Ehn y M. Kyng (Eds.), *Computers and democracy: A Scandinavian challenge* (pp. 251–278). Avebury.

[^ehn1988]: Ehn, P. (1988). *Work-oriented design of computer artifacts*. Arbetslivscentrum.

[^naming]: La decisión terminológica es metodológicamente consecuente. En la literatura especializada en inglés se usa *participatory design session* para referirse a encuentros de carácter conversacional con profesionales expertos, distinguiéndolos de *co-design workshops* de carácter constructivista. En castellano, *taller* funciona como término de uso general, sin la fuerte connotación constructivista del *workshop* anglosajón, por lo que conservar la palabra no introduce confusión grave siempre que se haga explícita esta nota.

[^boer2012]: Boer, L., & Donovan, J. (2012). Provotypes for participatory innovation. En *Proceedings of the Designing Interactive Systems Conference* (pp. 388–397). ACM.

[^repo]: El repositorio en `https://github.com/hspencer/pictos-net` aloja el código fuente, las trazas de desarrollo y la documentación pública del provotipo. Su uso público es voluntario y no requiere acción por parte de las y los participantes del estudio.

[^vectorial]: Las etapas de Vectorizar y Estructurar transforman el bitmap en un archivo SVG editable y enriquecido con metadatos de accesibilidad. Permiten una manipulación gráfica fina (operaciones booleanas, simplificación, edición por capas) y producen un artefacto que puede contener toda la trazabilidad semántica del pictograma. Esa parte del pipeline será trabajada en una fase posterior con diseñadoras y diseñadores gráficos especializados, donde el SVG estructurado funciona como fuente de verdad para producción y distribución; queda fuera del alcance de estos talleres con profesionales de la CAA.

[^cit]: La técnica del incidente crítico fue formulada por John Flanagan en 1954 como método para identificar comportamientos efectivos y poco efectivos a partir del relato de episodios concretos. Su uso aquí es como recurso de elicitación, no como procedimiento analítico: las transcripciones de los relatos entran al análisis temático ordinario.

[^braun2021]: Braun, V., & Clarke, V. (2021). *Thematic analysis: A practical guide*. Sage.

[^gaver2012]: Gaver, W., & Bowers, J. (2012). Annotated portfolios. *Interactions*, 19(4), 40–49.

[^engestrom2015]: Engeström, Y. (2015). *Learning by expanding: An activity-theoretical approach to developmental research* (2.ª ed.). Cambridge University Press.

[^ley]: Ley 21.545 de Chile, *Establece la promoción de la inclusión, la atención integral, y la protección de los derechos de las personas con trastorno del espectro autista en el ámbito social, de salud y educación*, promulgada en marzo de 2023. El artículo 7 reconoce el derecho a la comunicación y a contar con apoyos para ejercerla.
