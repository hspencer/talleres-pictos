# Sesiones PICTOS.net

Presentación de las sesiones de diseño participativo con [PICTOS.net](https://pictos.net) (AUTEC 25/44, Etapa 2). Se publica en [talleres.pictos.net](https://talleres.pictos.net).

- Sesión 1: lunes 21 de diciembre de 2026, 17:00 a 19:30
- Sesión 2: viernes 15 de enero de 2027

## Qué hay aquí

| Archivo | Qué es |
|---|---|
| `index.html` | La presentación (reveal.js, cargado desde CDN). Todo el texto y los estilos están en este archivo. |
| `pictos-logo.svg` | Logo de la portada y el cierre. |
| `img/` | Pantallazos de PICTOS.net que usa el recorrido. |
| `CNAME` | Dominio de GitHub Pages. |

Para verla en el computador basta abrir `index.html` en el navegador. Flechas para avanzar, `F` para pantalla completa, `Esc` para ver todas las láminas.

## Estructura

**Parte 1 · Conocer la herramienta.** Portada, acuerdos, de qué se trata la sesión, el caso, el plan, el esquema de los cinco puntos de control, un recorrido con un pantallazo por punto, la demostración en vivo, la persona inventada, el encargo y las tres preguntas guía.

**Pausa.**

**Parte 2 · Conversación.** Apertura, relatos, una pregunta por cada punto de control, la pregunta de cierre, la revisión de una librería, la activación y el cierre.

Los cinco puntos de control llevan el mismo número y color en el esquema, en el recorrido y en las preguntas de la Parte 2:

1. La librería · contexto de uso
2. La librería · estilo gráfico
3. Cada pictograma · comprender
4. Cada pictograma · componer
5. Cada pictograma · producir

## Pantallazos

| Archivo | Lámina | Estado |
|---|---|---|
| `img/01-contexto-de-uso.webp` | La librería (puntos 1 y 2): configuración con el contexto de uso y el estilo | listo |
| `img/03-comprender.png` | Punto 3 · Comprender | listo |
| `img/04-componer.png` | Punto 4 · Componer | listo |
| `img/05-producir.png` | Punto 5 · Producir | **pendiente** |

El que falta, `img/05-producir.png`, debe mostrar el pictograma ya vectorizado y abierto en el editor, con una parte seleccionada, y los botones de volver a generar y de vectorizar. Mientras no exista, la lámina muestra una nota de "pantallazo pendiente"; basta guardarlo en `img/` con ese nombre exacto y la nota desaparece sola.

El marco del pantallazo es de proporción 4:3 y la imagen se ajusta completa adentro. Para reemplazar uno, se guarda el archivo nuevo con el mismo nombre.

Frase de la demostración: «Antes de cruzar la calle mira para ambos lados para asegurarte que no vengan vehículos».

## Una frase, cuatro estilos

Después de la lámina de la librería hay una que muestra la frase de la demostración en cuatro estilos (`img/estilo-1-color-plano.jpg`, `img/estilo-2-senaletica.webp`, `img/estilo-3-acuarela.webp`, `img/estilo-4-fotografico.webp`). Cada avance (flecha derecha, espacio o control remoto) cambia el estilo; al cuarto, el siguiente avance pasa a la lámina que sigue. Para agregar o quitar un estilo basta copiar o borrar un `<figure class="fragment">` en esa lámina.
