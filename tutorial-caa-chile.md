# Tutorial PICTOS.net para profesionales chilenos de la CAA

Una guía paso a paso para profesores diferenciales, fonoaudiólogas y fonoaudiólogos, psicólogas y psicólogos que acompañan a personas autistas y a otras personas con necesidades comunicativas complejas.

## Antes de comenzar

PICTOS.net es una herramienta para generar pictogramas a la medida del trabajo clínico y educativo, sin instalar nada. Funciona dentro del navegador, conserva la información del trabajo en el mismo computador donde se usa, y deja siempre la última palabra en manos del profesional. En el marco de la Ley 21.545[^ley], dar acceso a una comunicación que tenga sentido para cada persona es una obligación práctica: este tutorial busca dejar la herramienta lista para usarse en la sesión de mañana, no para la próxima conferencia.

Todo lo que sigue se hace en un navegador moderno (Chrome, Safari o Firefox actualizados) entrando a `https://pictos.net`. No hace falta crear una cuenta, ni descargar ni instalar nada. Si esta es la primera vez que ingresas, conviene leer este tutorial al lado de la pestaña abierta para ir probando cada paso.

## Qué hace PICTOS.net en una frase

PICTOS.net convierte una frase escrita en un pictograma visual. La frase puede ser una palabra (“agua”), una oración corta (“quiero ir al baño”), o una indicación más completa como la que usaremos de ejemplo durante todo el tutorial:

> **Antes de cruzar la calle debes asegurarte de que no vienen autos, mira hacia ambos lados.**

La herramienta entiende la frase, propone un pictograma y lo guarda en una librería personal. Quien la usa decide si lo acepta, lo edita o lo descarta. La inteligencia artificial está al servicio del criterio profesional, no al revés.

```mermaid
flowchart LR
    A[Frase escrita por el o la profesional] --> B[PICTOS comprende el sentido]
    B --> C[PICTOS compone una escena]
    C --> D[PICTOS produce una imagen]
    D --> E[El o la profesional revisa, ajusta y guarda]
    E --> F[Pictograma listo para la sesión]
```

El ejemplo de cruzar la calle se eligió a propósito: contiene una secuencia (antes, mira, asegúrate), una acción cotidiana, y una intención educativa de autonomía. Verás que PICTOS no genera “una imagen genérica de calle”, sino que intenta capturar la situación completa.

## Recorrido general de la interfaz

Al entrar al sitio aparece una pantalla con tres zonas principales[^layout]:

```mermaid
flowchart TB
    H[Barra superior: logotipo + buscador + menus] --> M[Zona central de trabajo]
    M --> P[Pie de pagina con enlace de retroalimentacion]
```

La barra superior contiene, de izquierda a derecha:

- El logotipo de PICTOS.net, que siempre lleva al inicio.
- Un buscador donde se escriben las frases. Si la frase ya existe en la librería, la encuentra; si no existe, ofrece crearla.
- Un selector de idioma.
- Un botón rotulado **Librería** con un menú desplegable para importar, exportar y borrar.
- Un botón **Ajustes** (un engranaje) que abre la configuración del espacio de trabajo.
- Un botón **Consola** para usuarios avanzados que quieran ver mensajes técnicos.

La zona central cambia de aspecto según el momento. Al entrar por primera vez muestra una página de inicio con bibliotecas de ejemplo. Una vez que hay pictogramas creados, esa zona se transforma en una lista de filas, una por cada frase.

![Captura sugerida: pantalla de inicio con la barra superior y las bibliotecas de ejemplo](img/01-pantalla-inicio.png)

## Paso 1. Crear el primer pictograma

Este es el flujo mínimo. Tres movimientos del ratón y una frase escrita.

1. Hacer clic en el buscador de la barra superior, donde dice *buscar o crear nuevo*.
2. Escribir la frase de ejemplo: `Antes de cruzar la calle debes asegurarte de que no vienen autos, mira hacia ambos lados`
3. Presionar la tecla Enter.

A partir de ese momento, PICTOS.net inicia automáticamente tres etapas. Aparecen como tres pequeños indicadores en la fila recién creada[^badges]:

- **Comprender.** PICTOS analiza el sentido de la frase: quién hace qué, en qué contexto, con qué intención comunicativa. Esta fase suele tomar unos pocos segundos.
- **Componer.** Con ese análisis decide qué elementos visuales deben aparecer (la persona, la calle, los autos, la mirada hacia ambos lados, el orden en que se ven).
- **Producir.** Solicita la imagen al modelo gráfico y la entrega al recuadro de la fila.

Cuando los tres indicadores quedan en verde, el pictograma está listo. La miniatura aparece a la derecha de la fila. Al hacer clic sobre ella se abre una vista ampliada.

![Captura sugerida: fila con los tres indicadores Comprender, Componer y Producir](img/02-fila-pictograma-listo.png)

Si el resultado no convence, hay tres caminos:

- Volver a ejecutar solo la última etapa (Producir) para obtener otra imagen con el mismo análisis.
- Editar el análisis o los elementos de composición y regenerar desde ese punto.
- Reescribir la frase de otra manera y regenerar la cascada completa.

La regla práctica es que **nada se sobreescribe por sí solo**. Cada cambio se hace de forma intencional. Esto importa cuando se trabaja con familias o equipos: el material visual de una sesión se mantiene estable entre encuentros.

## Paso 2. Configurar el espacio de trabajo

Antes de generar muchos pictogramas conviene preparar el espacio. Se hace una sola vez por proyecto. Para abrirlo, clic en el botón **Ajustes** (el engranaje) de la barra superior. Aparece un panel dividido en dos columnas[^settings].

En la columna izquierda se completa la identidad del espacio:

- **Nombre del espacio.** Cómo se llamará esta librería. Por ejemplo: `Aula multigrado escuela Pucalán` o `Sesiones María, agosto 2026`. Este nombre aparece como título en la página de inicio.
- **Créditos.** Personas o institución responsables. Aparece al exportar la librería, para que la atribución viaje con el archivo. Ejemplo: `Carolina Pérez — Equipo CAA, Hospital de Niños`.
- **Licencia.** Cómo se comparte el trabajo derivado. La opción **CC BY 4.0** (atribución) suele ser razonable para material clínico y educativo; significa que otra persona puede usarlo siempre que cite la fuente. Si se prefiere reservar todos los derechos, está la opción de copyright.
- **Contexto geográfico.** Idioma de procesamiento y región de referencia. Por defecto viene `es` (español) y Santiago de Chile. Cambiar a `Valdivia`, `Antofagasta` o el lugar real ayuda a que ciertas decisiones culturales sean más pertinentes (por ejemplo, qué tipo de calle se representa en nuestra frase de ejemplo).

En la columna derecha se decide el estilo visual de toda la librería:

- **Estilo visual.** Una descripción libre del aspecto que tendrán todos los pictogramas. Más abajo, en el Paso 3, hay cuatro estilos sugeridos que se pueden copiar y pegar.
- **Relación de aspecto.** Cuadrado (1:1) es lo más versátil para tableros impresos y aplicaciones de comunicación. Vertical (3:4) sirve para tarjetas. Panorámico (16:9) sirve para diapositivas.
- **Modelo de imagen.** Hay dos opciones: NanoBanana (Flash) es más rápido y se recomienda para empezar; NanoBanana Pro tarda más pero da resultados con más detalle.
- **Editor de estilos.** Un botón que abre el editor avanzado de colores y trazos del SVG, útil para ajustar contraste o adaptar a un sistema de color institucional.

![Captura sugerida: panel de Ajustes abierto, con sus dos columnas](img/03-ajustes-panel.png)

Lo importante de este paso: una vez configurado el espacio, **todos los pictogramas que se generen heredan ese estilo**. Si la primera frase queda con un estilo, la décima frase quedará consistente con la primera. Esto facilita armar tableros o secuencias visuales que se sientan parte de un mismo sistema.

## Paso 3. Elegir un estilo visual

PICTOS.net no impone una sola estética. La herramienta se puede afinar para producir pictogramas en distintos registros visuales según el tipo de uso, la edad de la persona, o las preferencias del equipo. Estos son cuatro estilos sugeridos, descritos en términos cotidianos. Cada uno es un texto que se pega en el campo **Estilo visual** dentro de Ajustes.

### Estilo 1. Ilustración moderna

Línea limpia y colores planos, similar a los pictogramas ARASAAC pero con un trazo más suave. Sirve como punto de partida neutro para la mayoría de los usos en aula y consulta.

```
Ilustración vectorial moderna, líneas limpias, colores planos, fondo blanco, sin sombras complejas, figuras claras y simples.
```

![Captura sugerida: pictograma de cruzar la calle en estilo ilustración moderna](img/04a-estilo-moderna.png)

### Estilo 2. A mano

Trazo a lápiz o pluma, sensación de dibujo hecho por una persona. Útil cuando se busca calidez, para vínculos terapéuticos cercanos, o para mostrar que el material fue pensado para una persona en particular.

```
Dibujo a mano alzada, trazo de lápiz suave, ligeramente irregular, sobre papel blanco, sin colores saturados, expresivo y cálido.
```

![Captura sugerida: pictograma de cruzar la calle en estilo a mano](img/04b-estilo-a-mano.png)

### Estilo 3. Fotográfica

Apariencia de fotografía con buena iluminación. Útil cuando se necesita una representación muy concreta de un objeto o lugar real (por ejemplo, una calle específica que la persona conoce).

```
Fotografía realista, iluminación natural, enfoque nítido, fondo neutro, sin texto sobre la imagen, composición clara y centrada.
```

![Captura sugerida: pictograma de cruzar la calle en estilo fotográfico](img/04c-estilo-fotografico.png)

### Estilo 4. Señalética

Inspirado en la señalética de espacios públicos: figuras blancas sobre fondo de color, alto contraste, formas simples. Útil para reglas, advertencias o instrucciones secuenciales.

```
Estilo señalética pública, figuras blancas sobre fondo de color sólido, alto contraste, formas simples y geométricas, sin detalles superfluos.
```

![Captura sugerida: pictograma de cruzar la calle en estilo señalética](img/04d-estilo-senaletica.png)

La página de inicio de PICTOS.net incluye bibliotecas de ejemplo en estos cuatro estilos (y otros). Se puede hacer clic sobre cualquiera de ellas para abrirla y explorar cómo quedan las mismas frases en distintos estilos. Esto es especialmente útil para mostrar a colegas las opciones antes de tomar una decisión.

## Paso 4. Trabajar con la librería completa

Cuando ya hay varias frases, la zona central se vuelve una lista. Cada fila contiene una frase, los tres indicadores de etapa, una miniatura del pictograma y un control para reproducir o detener el proceso. Hacer clic sobre una fila la despliega para mostrar los detalles internos.

El menú **Librería** de la barra superior ofrece cuatro acciones:

- **Importar.** Cargar un archivo `.json` con una librería que se haya recibido por correo.
- **Exportar.** Guardar la librería completa como un archivo `.json` que puede archivarse, compartirse con un colega, o enviarse al investigador (ver más abajo).
- **Exportar SVG.** Descargar todos los pictogramas como archivos vectoriales individuales, listos para imprimir o insertar en otros documentos sin perder calidad.
- **Borrar todo.** Reiniciar el espacio. Hay confirmación antes de proceder.

Una librería exportada es un archivo único. Es la forma más directa de mover una librería entre dispositivos: exportar en uno, importar en otro.

```mermaid
flowchart LR
    A[Trabajo en el aula] --> B[Exportar librería como .json]
    B --> C[Enviar por correo]
    C --> D[Importar en casa o en consulta]
    D --> E[Continuar el trabajo]
```

## Paso 5. Privacidad y control

Hay dos aspectos a tener presentes cada vez que se usa PICTOS.net con material sensible.

**Los datos viven en el navegador.** Todo lo que se escribe y todos los pictogramas generados se guardan en el computador donde se está trabajando, dentro del propio navegador. No se suben a un servidor de PICTOS.net (no existe tal servidor para el contenido del trabajo). Si se cierra la pestaña y se vuelve a abrir días después, todo sigue ahí. Si se cambia de computador, hay que **exportar la librería** desde el primero e **importarla** en el segundo. La contraparte de esta privacidad es la responsabilidad de hacer copias de respaldo: borrar los datos del navegador o cambiar de equipo sin exportar borra el trabajo.

**El criterio profesional decide siempre.** El pictograma que propone PICTOS es una propuesta, nunca una indicación. La herramienta puede equivocarse en el tono cultural, en el detalle clínico, o en la representación de una situación. Por eso cada pictograma se puede regenerar, editar, descartar o reemplazar. Para conversaciones con familias, registros clínicos, o material que se queda en un tablero permanente, es buena práctica revisar el pictograma con calma antes de adoptarlo. La inteligencia artificial sugiere; la persona que conoce a la o el paciente decide.

Estas dos ideas, vistas en conjunto, son lo que se quiere transmitir: nadie ajeno al equipo profesional ve el trabajo, y nadie ajeno al criterio profesional define qué es un buen pictograma para una persona concreta.

## Una invitación de colega a colega

Hasta aquí va lo operativo. Lo que sigue es una nota personal.

Soy Herbert Spencer, diseñador de interacción, investigador doctoral en accesibilidad cognitiva (AUT University en Nueva Zelanda, vinculado a la Pontificia Universidad Católica de Valparaíso). PICTOS.net es parte de mi investigación sobre cómo la inteligencia artificial puede servir al trabajo de las y los profesionales que están en contacto cotidiano con personas autistas y otras personas con necesidades comunicativas complejas, sin reemplazarlos ni quitarles autoridad sobre su propio oficio. Esta es una herramienta hecha con la intención explícita de ser revisada, criticada y reescrita por su gremio.

Me interesa mucho saber cómo les fue. Qué frases funcionan, qué frases se atascan, qué estilo se siente más adecuado para tal o cual contexto, qué les hizo desconfiar, qué les gustaría que la herramienta haga y todavía no hace. La forma escandinava de decirlo es **diseño participativo**: el material lo conoce mejor quien lo usa todos los días.

Hay dos formas concretas de colaborar:

- En el pie de página de `https://pictos.net` hay un enlace a un formulario breve para enviar comentarios y observaciones. Se puede usar de forma anónima o con nombre, según se prefiera.
- También se puede escribirme directamente a `hspencer@ead.cl`. Respondo todos los correos. Si es útil compartir una librería completa, basta con adjuntar el archivo `.json` exportado desde el menú Librería. Sirve para entender mejor qué casos y vocabularios están emergiendo en el trabajo real, y para ajustar la herramienta a esas necesidades.

Si en algún momento les interesa armar una conversación de equipo, una pequeña capacitación, o una sesión de trabajo conjunta sobre vocabulario específico, también es posible coordinarlo por correo.

Gracias por leer hasta aquí y por considerar incluir PICTOS.net en su práctica.

## Capturas pendientes de tomar

Esta lista resume las imágenes referenciadas en el texto. Conviene tomarlas con la interfaz en español y con la librería de ejemplo `pictos_net` cargada, salvo cuando se indique lo contrario.

1. `docs/img/01-pantalla-inicio.png` — Pantalla de inicio completa, barra superior visible, grid de bibliotecas de ejemplo en la zona central.
2. `docs/img/02-fila-pictograma-listo.png` — Una fila de la librería con la frase “Antes de cruzar la calle…”, los tres indicadores Comprender, Componer y Producir en verde, y la miniatura del pictograma a la derecha.
3. `docs/img/03-ajustes-panel.png` — Panel de Ajustes abierto, mostrando ambas columnas (identidad del espacio y estilo visual). Idealmente con el campo Nombre del espacio rellenado con algo concreto como “Aula multigrado escuela Pucalán”.
4. `docs/img/04a-estilo-moderna.png` — Pictograma de la frase de ejemplo en estilo ilustración moderna.
5. `docs/img/04b-estilo-a-mano.png` — Mismo pictograma en estilo a mano alzada.
6. `docs/img/04c-estilo-fotografico.png` — Mismo pictograma en estilo fotográfico.
7. `docs/img/04d-estilo-senaletica.png` — Mismo pictograma en estilo señalética. Para producir las cuatro versiones de la misma frase basta generar la misma frase en cuatro espacios distintos con cada prompt de estilo, o regenerar el bitmap cambiando el prompt entre cada generación.

[^ley]: Ley 21.545 de Chile, “Establece la promoción de la inclusión, la atención integral, y la protección de los derechos de las personas con trastorno del espectro autista en el ámbito social, de salud y educación”, promulgada en marzo de 2023. El artículo 7 reconoce el derecho a la comunicación y a contar con apoyos para ejercerla.

[^layout]: Los nombres de las zonas y botones que aparecen en este tutorial corresponden a la interfaz en español latinoamericano (es-419). Si la barra superior aparece en inglés, se puede cambiar con el selector de idioma a la derecha del buscador.

[^badges]: Internamente, PICTOS llama a estas etapas “pipeline de tres fases visibles”. La cuarta fase (formatear y ajustar, que produce la versión vectorial editable) es opcional y se inicia manualmente desde dentro de cada fila. Para el uso clínico cotidiano no es indispensable.

[^settings]: El nombre interno de este panel es “Ajustes de Grafo”. La palabra grafo aparece porque cada librería se representa como una red de frases relacionadas; en este tutorial se usa el término más cotidiano “espacio de trabajo” o simplemente “librería”.
