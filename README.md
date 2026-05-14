# Talleres PICTOS.net

Repositorio de la segunda fase empírica del estudio doctoral *De la intención comunicativa al pictograma accesible: diseño de herramientas generativas para la práctica profesional de la CAA*, conducido por Herbert Spencer González en Auckland University of Technology (AUT, Nueva Zelanda), código ético AUTEC 25/44.

Esta carpeta concentra el material operativo de los talleres que se realizan en Chile entre mayo y julio de 2026, así como los documentos de difusión pública y la trazabilidad del trabajo con cada participante.

## Estructura del repositorio

```mermaid
flowchart TB
    R["talleres-pictos/"]
    R --> P["protocolo/"]
    R --> M["materiales-participantes/"]
    R --> G["guion-facilitador/"]
    R --> S["sesiones/"]
    R --> RM["roadmap/"]
    R --> Web["index.html<br/>(presentación pública)"]
    R --> Tut["tutorial-caa-chile.md<br/>(tutorial de uso)"]
    P --> P1["protocolo-talleres.md"]
    M --> M1["hoja-informativa.md"]
    M --> M2["formulario-consentimiento.md"]
    G --> G1["guion-taller.md"]
    S --> S1["registro-talleres.md"]
    S --> Sn["taller-NN/<br/>(notas, librerías,<br/>transcripción)"]
    RM --> RM1["plantilla-entrada.md"]
    RM --> RMn["entrada-NN.md"]
```

### Documentos principales

- **`protocolo/protocolo-talleres.md`**: documento que describe el estudio en castellano con un registro accesible para participantes. Es la fuente de verdad metodológica de la fase 2.

- **`materiales-participantes/hoja-informativa.md`** y **`formulario-consentimiento.md`**: documentos que reciben las personas invitadas a participar antes de cada taller.

- **`guion-facilitador/guion-taller.md`**: documento operativo del investigador-facilitador. No se reparte a participantes; ordena la conducción de cada encuentro.

- **`sesiones/`**: una subcarpeta por taller realizado, con sus notas, librerías de trabajo, transcripciones y materiales asociados. El archivo `registro-talleres.md` lleva el índice de los talleres realizados.

- **`roadmap/`**: una entrada por taller con las modificaciones acordadas, los ítems para iteraciones futuras y los ítems descartados. Es el componente público y exegético del estudio.

- **`index.html`** y `tutorial-caa-chile.md`: materiales de difusión pública del proyecto, accesibles en `https://talleres.pictos.net`.

## Cómo se usa este repositorio

Para participantes potenciales: la página pública en `https://talleres.pictos.net` introduce el proyecto y conduce a un formulario de inscripción. Una vez confirmada la participación, se envía por correo la hoja informativa y el formulario de consentimiento.

Para investigadores e investigadoras que quieran conocer la metodología: el documento de partida es `protocolo/protocolo-talleres.md`. Si interesa el detalle operativo de cada encuentro, el documento es `guion-facilitador/guion-taller.md`.

Para colaboradores del proyecto PICTOS.net: las entradas en `roadmap/` documentan, taller a taller, qué modificaciones de la herramienta surgieron del trabajo con profesionales y cuál es su estado de implementación. Estas entradas se reflejan en los issues y commits del repositorio principal del provotipo, en `https://github.com/hspencer/pictos-net`.

## Sobre el provotipo

PICTOS.net es la herramienta generativa de pictogramas que sirve simultáneamente como objeto de estudio y como material de los talleres. Está públicamente disponible en `https://pictos.net` (versión productiva, rama `main` del repositorio) y `https://next.pictos.net` (versión de desarrollo, rama `dev`). Los cambios sugeridos en los talleres se implementan primero en `dev` y, una vez estabilizados, se integran a producción.

## Contacto

Herbert Spencer González — `hspencer@ead.cl`

Sitio del estudio: `https://talleres.pictos.net`

Comité de ética: AUTEC (Auckland University of Technology), código 25/44.
