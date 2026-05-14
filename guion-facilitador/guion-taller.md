---
title: "Guion de facilitación de los talleres PICTOS.net"
proyecto: "De la intención comunicativa al pictograma accesible"
investigador: Herbert Spencer González
uso: documento operativo del investigador-facilitador, no se reparte a participantes
version: 1.0
fecha: mayo 2026
---

# Guion de facilitación de los talleres PICTOS.net

Documento operativo para uso del investigador en cada taller. Acompaña al protocolo del estudio (`/protocolo/protocolo-talleres.md`) y a los materiales para participantes (`/materiales-participantes/`). No se entrega a las personas asistentes; sirve para preparar, conducir y cerrar cada encuentro con consistencia.

## 1. Antes del taller

### 1.1. Checklist anticipada (una semana antes)

Conviene revisar y confirmar estos puntos al menos siete días antes del taller, para no resolver cosas operativas a última hora.

| Ítem | Acción |
|------|--------|
| Personas confirmadas | Verificar nombre, rol, institución, formato (presencial o en línea). Si es grupal, confirmar que no hay duplicados de roles muy idénticos para enriquecer la conversación. |
| Formato y locación | Si es presencial, confirmar sala, proyector, cable o adaptador, conexión a internet, asientos. Si es en línea, generar el enlace de la videollamada y enviarlo con confirmación de recepción. |
| Materiales para participantes | Enviar por correo, al menos cinco días antes, la hoja informativa (`/materiales-participantes/hoja-informativa.md`) y el formulario de consentimiento (`/materiales-participantes/formulario-consentimiento.md`). |
| Estado de PICTOS.net | Verificar que la versión productiva en `https://pictos.net` está estable. Revisar que las modificaciones pendientes de la sesión anterior, si las hubo, ya estén integradas o explícitamente diferidas en el roadmap. |
| Cuenta del investigador | Tener la sesión iniciada en PICTOS.net con una librería específica para el taller, con nombre claro (por ejemplo, `taller-04-corp-altavida-2026-06-12`) y los créditos completados. |
| Grabación | Verificar grabador de audio o, si es por videoconferencia, función de grabación de sólo audio activada y probada. |
| Cuaderno de notas | Cuaderno o documento abierto con el guion a la vista y espacio para registrar observaciones por dimensión evaluativa. |

### 1.2. Preparación inmediata (treinta minutos antes)

Llegar al lugar (o conectarse) treinta minutos antes. En presencial, encender el proyector, abrir PICTOS.net en pantalla compartida, dejar una pestaña con el roadmap del proyecto, y silenciar notificaciones del computador. En línea, abrir la sala de videoconferencia, probar audio y video, abrir PICTOS.net y verificar que el compartir pantalla funcione. Dejar el cuaderno o documento de notas a la mano. Tomar un par de minutos de silencio para entrar en disposición de escucha.

## 2. El arco del taller en cinco momentos

Tiempos orientativos para un taller de sesenta minutos.

```mermaid
flowchart LR
    O["Apertura<br/>5 min"] --> R["Relato<br/>15 min"]
    R --> E["Especulativa<br/>20 min"]
    E --> L["Librería<br/>15 min"]
    L --> C["Cierre<br/>5–7 min"]
```

### 2.1. Apertura (5 minutos)

Objetivo: establecer el marco, confirmar el consentimiento, ajustar expectativas.

Lo que el facilitador hace:

- Saluda y agradece, una sola vez y brevemente.
- Recuerda el propósito del encuentro (esto es una sesión de diseño participativo sobre PICTOS.net; lo importante es lo que las y los profesionales saben y aportan).
- Confirma en voz alta el consentimiento. Si hay material firmado pendiente, lo recoge ahora. Si es en línea, confirma el envío.
- Anuncia el inicio de la grabación de audio.
- En talleres grupales, lee la declaración de confidencialidad del grupo y pide confirmación verbal de cada participante, uno por uno.
- Verifica que cada participante tenga su librería de PICTOS.net cargada y el toggle de *Registrar modificaciones* en el estado que cada quien prefiera. Si alguien no ha usado la herramienta hace días, ofrece una orientación de un minuto sobre lo que cambió desde la última vez.

Texto sugerido para la declaración de confidencialidad grupal: *"Lo que compartamos hoy sobre casos concretos de nuestra práctica profesional no sale de este grupo. Vamos a referirnos a personas usuarias, a familias y a instituciones por su rol y no por su nombre. Si por costumbre se nos escapa un nombre, yo lo cambio luego en la transcripción. ¿Están de acuerdo con esto?"*

### 2.2. Relato (15 minutos)

Objetivo: anclar la conversación en experiencias concretas, escuchar más de hablar.

Prompt inicial sugerido: *"Quisiera empezar pidiéndoles que cada quien comparta una o dos situaciones recientes en su trabajo donde usaron PICTOS.net y pasó algo que no se esperaba: un resultado que les sorprendió bien, uno que les frustró, uno que les hizo pensar. No hace falta que sea espectacular; lo concreto es lo que sirve."*

Orientaciones para el facilitador:

- En grupo, dar entre tres y cuatro minutos por persona; no interrumpir, pero sí mover suavemente si alguien se extiende demasiado.
- En individual, dar el tiempo completo y dejar que la persona conduzca; intervenir solamente para profundizar (*"¿qué hiciste cuando pasó eso?", "¿cómo se veía el pictograma final?", "¿la familia notó algo?"*).
- Anotar palabras o frases que aparecen repetidas o cargadas; serán útiles en la fase siguiente.
- No introducir aún las dimensiones evaluativas; este momento es relato puro.

Qué se evita en esta fase: no se proponen mejoras todavía, no se compara la herramienta con otras, no se discuten generalidades sobre la CAA. Si la conversación se va para ese lado, redirigir con suavidad: *"vamos a tener veinte minutos para eso después; ahora cuéntame qué pasó en esa sesión específica"*.

### 2.3. Discusión especulativa (20 minutos)

Objetivo: recorrer los tres puntos de control del pipeline (Comprender, Componer, Producir) y la capa transversal de preferencias, articulando dónde y cómo cada profesional intervendría.

```mermaid
flowchart LR
    subgraph d1["Idea comunicativa"]
        a1["¿Captura<br/>lo que quiero decir?"]
    end
    subgraph d2["Pragmáticas"]
        a2["¿Encaja en el<br/>contexto real?"]
    end
    subgraph d3["Respuesta esperada"]
        a3["¿Cumple su propósito<br/>con la persona usuaria?"]
    end
    d1 --> d2 --> d3
```

Estructura sugerida (orientativa; se puede recorrer en orden distinto si la conversación lo pide):

1. **Comprender (5 minutos).** Tomar una de las situaciones relatadas y volver a generarla en vivo. Abrir Comprender, mostrar el análisis. Preguntar: *"¿esto captura lo que querían comunicar? ¿qué le agregarían, qué le quitarían? ¿qué tendría que poder cambiar?"* Dimensión central: idea comunicativa.

2. **Componer (5 minutos).** Mostrar el árbol de elementos y el prompt de composición. Preguntar: *"¿están todos los elementos que importan? ¿en el orden adecuado? ¿el prompt dice lo que ustedes dirían?"* Dimensión central: idea comunicativa y pragmáticas.

3. **Producir (5 minutos).** Mostrar el pictograma generado. Preguntar: *"¿encaja en el contexto donde lo van a usar? ¿qué le falta para que funcione con la persona usuaria? si tuvieran que cambiar algo, ¿lo cambiarían acá o más atrás en el flujo?"* Dimensión central: pragmáticas y respuesta esperada.

4. **Preferencias de librería (5 minutos).** Abrir Ajustes. Mostrar estilo visual, contexto geográfico, modelo, idioma. Preguntar: *"¿qué de esto cambiarían si esta librería fuera para tal escuela, para tal hogar, para tal persona? ¿qué les gustaría poder declarar antes de generar y que aquí no se puede declarar todavía?"* Dimensión: idea comunicativa, a nivel de encuadre.

Cuando aparezca una propuesta concreta de intervención, ejecutarla en PICTOS.net inmediatamente, si es factible. Si no es factible en este momento, anotarla literalmente para el roadmap.

Qué se evita en esta fase: no se trata de defender el diseño actual. Si alguien señala una limitación, recogerla y profundizar en el porqué; no justificar la herramienta.

### 2.4. Revisión de librería completa (15 minutos)

Objetivo: pasar del pictograma suelto a la librería como conjunto.

Elegir la librería a revisar al inicio de esta fase, según lo que el taller haya producido:

- Si en la fase anterior se construyó algo sustantivo, revisar esa librería en construcción.
- Si alguna persona trajo una librería de su práctica, ofrecer revisarla (con su consentimiento explícito ante el grupo).
- Si es taller individual, la librería propia de la persona.

Prompt sugerido: *"Miremos esta librería como conjunto. ¿Qué se nota viéndola así, en vez de mirar pictogramas sueltos? ¿Qué le falta? ¿Qué les sobra? ¿Qué tendría que cambiar para que pudieran usarla mañana en su contexto real?"*

Estructura sugerida:

- Recorrer rápidamente la librería completa, 2 a 3 minutos.
- Revisar contra la dimensión 1 (idea comunicativa, mirando coherencia interna y la capa de preferencias).
- Revisar contra la dimensión 2 (pragmáticas, mirando si encaja con el contexto que la persona describe).
- Revisar contra la dimensión 3 (respuesta esperada, proyectando hacia el uso).

Si en el recorrido aparece una intervención, se ejecuta en vivo. Si la persona quiere compartir la librería para el corpus de análisis, recoger la exportación al final.

### 2.5. Cierre y acuerdos (5 a 7 minutos)

Objetivo: cerrar la conversación con un resumen explícito y validado.

Prompt sugerido: *"Antes de cerrar, voy a tratar de resumir lo que me llevo de este taller. Ustedes me corrigen, agregan, quitan. Después esto va al roadmap público."*

Estructura sugerida del resumen:

- Dos a tres implicaciones de diseño concretas: cosas que parece claro que hay que modificar en la herramienta. Decirlas en una frase cada una.
- Una a dos preguntas abiertas que el taller dejó pendientes y que ameritan otra conversación.
- Un ítem (si lo hubo) que se descarta explícitamente, para no acumular ruido en el roadmap.

Verificar verbalmente que cada participante está de acuerdo o quiere matizar. Anotar las correcciones en vivo. Cerrar la grabación. Despedirse cálidamente, recordar dónde aparecerá la entrada del roadmap.

## 3. Después del taller

### 3.1. Inmediatamente después (la misma tarde o noche)

- Detener la grabación, guardarla con nombre estándar: `YYYY-MM-DD_taller-NN_formato.mp3` (por ejemplo, `2026-06-12_taller-03_presencial-altavida.mp3`).
- Subir el audio a la carpeta cifrada de OneDrive de AUT.
- Si se ejecutaron intervenciones en alguna librería del investigador, exportarla y guardarla en `/sesiones/taller-NN/librería-trabajo.json`.
- Si alguien compartió una librería propia, archivar en `/sesiones/taller-NN/libreria-compartida-{codigo-participante}.json`.
- Volcar las notas a mano en una versión digital, en `/sesiones/taller-NN/notas-investigador.md`.

### 3.2. En los siguientes días (idealmente dentro de una semana)

- Generar la transcripción del audio (Transkriptor u otro), revisarla y corregir identificadores que se hayan colado.
- Redactar la entrada del roadmap para el taller. Plantilla sugerida:

```markdown
## Taller NN — YYYY-MM-DD (formato, N participantes)

### Modificaciones acordadas
- [ ] Ajuste X — pendiente
- [x] Ajuste Y — implementado en v2.4
- [ ] Ajuste Z — pendiente, programado para v2.5

### Identificadas para iteraciones futuras
- Posibilidad de hacer A en el flujo de Componer
- Necesidad de B a nivel de preferencias de librería

### Descartadas
- C — descartado tras conversación; fuera de alcance del estudio
```

- Publicar la entrada en `/roadmap/` del repositorio, con commit descriptivo.
- Actualizar el archivo `/sesiones/registro-talleres.md` con la fila correspondiente a este encuentro.
- Si hubo modificaciones técnicas concretas, abrir issues o branches en el repositorio del provotipo según corresponda; las implementaciones pasan primero por `dev` (publicado en `https://next.pictos.net`) antes de mergear a `main` (publicado en `https://pictos.net`).

### 3.3. Trazabilidad

Cada taller queda documentado por al menos: el audio, la transcripción, las notas, una entrada de roadmap, y eventualmente una librería de trabajo y librerías compartidas. La estructura de carpetas del repositorio (ver `/README.md`) garantiza que cada taller tiene su propio espacio y que el material es ubicable años después.

## 4. Manejo de situaciones específicas

### 4.1. Si alguien se incomoda o pide pausar la grabación

Detener la grabación inmediatamente, sin pedir explicaciones. Ofrecer continuar la conversación sin registro, o cerrar el taller anticipadamente, según lo que la persona prefiera. Si el taller continúa sin registro, lo que se conversó fuera de grabación no entra al corpus analítico.

### 4.2. Si la conversación deriva hacia un caso muy específico de una persona usuaria

Recordar suavemente la indicación de anonimizar. Si el material es muy sensible, redirigir la conversación a la dimensión profesional general (*"¿qué te muestra ese caso sobre cómo la herramienta debería funcionar?"*).

### 4.3. Si hay desacuerdo fuerte entre participantes en un grupo

Acoger el desacuerdo como material valioso. La función del facilitador no es resolver el debate, sino ayudar a articular las dos posiciones con claridad. Una herramienta útil: *"escuché que tú dices A por la razón X; tú dices B por la razón Y. ¿Es así? ¿Qué les muestra esto sobre lo que la herramienta tendría que poder hacer para que las dos posiciones quepan?"*.

### 4.4. Si alguien se sale del foco para hablar de otras herramientas o de la CAA en general

Recoger brevemente y volver a anclar: *"interesante punto, lo dejamos anotado. Volvamos a lo que pasó cuando usaste PICTOS.net acá"*.

### 4.5. Si una propuesta es técnicamente compleja o no se puede implementar

Anotarla con la misma seriedad que cualquier otra. No descartar al vuelo. Llevar al roadmap como ítem identificado para iteraciones futuras; en la entrada explicar brevemente la razón por la que requiere más trabajo.

## 5. Recordatorio sobre el rol del facilitador

El facilitador no demuestra la herramienta, no la defiende, no la enseña. Su tarea es escuchar, mediar entre participantes, traducir entre el lenguaje de la práctica clínica y el lenguaje del diseño cuando hace falta, y operar PICTOS.net como instrumento al servicio de la conversación. La pericia que importa en el taller es la de las y los participantes, no la del facilitador. Si en algún momento el facilitador habla más que cualquiera de las personas presentes, algo está fuera de lugar.
