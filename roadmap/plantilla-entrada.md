---
title: "Plantilla de entrada de roadmap"
proyecto: "Talleres PICTOS.net"
uso: plantilla copiable para redactar la entrada de roadmap correspondiente a un taller
---

# Plantilla de entrada de roadmap

Esta plantilla se copia y se renombra como `entrada-NN.md` (con NN coincidente con el número del taller) cuando se publica la síntesis pública de un encuentro.

## Encabezado sugerido

```markdown
---
taller: NN
fecha: YYYY-MM-DD
formato: presencial | en-línea | híbrido
ciudad_o_institucion: 
numero_participantes: 
version_de_pictos: vX.Y
---

# Taller NN — DD de MES de AAAA

Resumen breve del encuentro: una o dos frases sobre el tipo de profesionales reunidos, el foco que tomó la conversación, lo más destacado.
```

## Secciones obligatorias

```markdown
## Modificaciones acordadas

Cambios concretos que se acordó implementar en PICTOS.net a partir del taller. Cada ítem se redacta como una acción específica, no como una idea general, y lleva su estado de implementación.

- [x] Ajuste X — implementado en versión vX.Y (enlace al commit o issue, si aplica)
- [ ] Ajuste Y — pendiente, planificado para versión vX.Z
- [ ] Ajuste Z — pendiente, en exploración técnica

## Identificadas para iteraciones futuras

Propuestas que surgieron en el taller y que el equipo retoma en momentos posteriores, sin compromiso de implementación inmediata.

- Idea A: descripción breve de qué se propone y por qué.
- Idea B: descripción breve.

## Descartadas

Ítems que se conversaron y que, después del taller o en reflexión posterior, se decide no incorporar. Documentarlos también es importante para la trazabilidad.

- Idea C — descartada porque (razón breve).

## Observaciones del investigador

Una o dos frases sobre el carácter del encuentro, dinámicas notables, o temas que merecen volver a tratarse en próximos talleres. Esta sección es la única que no se redacta a nivel de modificación técnica.
```

## Convenciones de redacción

Las entradas se redactan a un nivel de generalidad que no identifica a personas individuales ni a casos clínicos o educativos concretos. Si en algún momento es necesario citar una contribución específica con atribución explícita, se hace solamente con consentimiento de la persona involucrada.

Las acciones se escriben en imperativo o como descripción de la acción concreta (no como objetivos generales). Por ejemplo, en lugar de *Mejorar el flujo de Comprender*, se escribe *Permitir editar el campo "intención comunicativa" sin recalcular el resto del análisis*.

## Publicación

La entrada se publica en `https://github.com/hspencer/talleres-pictos/tree/main/roadmap` y queda accesible en la web pública del proyecto. El investigador comunica a las y los participantes del taller la ubicación de la entrada y la fecha estimada de publicación.

Las y los participantes pueden, en cualquier momento, solicitar la edición o eliminación de partes de la entrada que les conciernan, escribiendo al investigador. El sistema técnico (Git) conserva las versiones previas; esta característica se comunica como parte del consentimiento.
