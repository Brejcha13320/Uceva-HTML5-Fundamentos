# Guía práctica de HTML · Programación Web 1

Material de estudio de HTML5 del curso **Programación Web 1** de la Facultad de Ingenierías de la **Unidad Central del Valle del Cauca (UCEVA)**.

Aquí encontrarás los módulos que se trabajan en clase, con el código comentado para que puedas repasarlos a tu ritmo, y el taller que debes entregar.

## Contenido

```
HTML-Practica/
├── index.html                      Página de inicio de la guía
├── Modules/
│   ├── 01-estructura-y-texto.html
│   ├── 02-listas.html
│   ├── 03-enlaces-e-imagenes.html
│   ├── 04-tablas.html
│   ├── 05-formularios.html
│   ├── 06-div-span-class-id.html
│   ├── 07-html-semantico.html
│   ├── 08-multimedia.html
│   └── img/                        Imágenes de ejemplo de los módulos
└── Tasks/
    └── taller.html                 Taller evaluable con su rúbrica
```

## Módulos

| #   | Módulo                                                        | Lo esencial                                                                                             |
| --- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 1   | [Estructura base y texto](Modules/01-estructura-y-texto.html) | `DOCTYPE`, `head`, `meta`, `h1`–`h6`, `p`, `strong`, `em`, `br`, `hr`, entidades                        |
| 2   | [Listas](Modules/02-listas.html)                              | `ul`, `ol`, `li`, listas anidadas                                                                       |
| 3   | [Enlaces e imágenes](Modules/03-enlaces-e-imagenes.html)      | Rutas relativas y absolutas, anclas, `target`, `img`, `alt`, `figure`                                   |
| 4   | [Tablas](Modules/04-tablas.html)                              | `caption`, `thead`, `tbody`, `tfoot`, `scope`, `colspan`, `rowspan`                                     |
| 5   | [Formularios](Modules/05-formularios.html)                    | `form`, `label`, `name`, tipos de `input`, `radio`, `checkbox`, `select`, `textarea`, validación nativa |
| 6   | [div, span, class e id](Modules/06-div-span-class-id.html)    | Bloque y en línea, `div`, `span`, `class`, `id`, cuándo usar cada uno                                   |
| 7   | [HTML semántico](Modules/07-html-semantico.html)              | `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `time`, `blockquote`, `details`       |
| 8   | [Multimedia](Modules/08-multimedia.html)                      | `video`, `audio`, `iframe`                                                                              |

Recorre los módulos en orden: cada uno se apoya en los anteriores.

## Cómo estudiar cada módulo

Cada módulo es un documento HTML5 válido y comentado. Los comentarios explican **por qué** se escribe cada cosa, no solo qué escribir. Al final de cada archivo hay dos apartados:

- **⚠ Errores comunes:** lo que más falla al empezar.
- **🔎 Para profundizar:** enlaces a MDN y W3Schools y temas para investigar por tu cuenta.

## Cómo usarlo

1. Clona el repositorio o descarga el ZIP.
2. Abre la carpeta `HTML-Practica` en [Visual Studio Code](https://code.visualstudio.com/).
3. Instala la extensión **Live Server**.
4. Abre cualquier módulo con clic derecho → _Open with Live Server_.
5. Pon VS Code y el navegador lado a lado: cada vez que guardes, el navegador se actualiza solo.

Un buen ejercicio de repaso: cambia algo en el código de un módulo, guarda y observa qué pasa en el navegador.

## Taller

En [`Tasks/taller.html`](Tasks/taller.html) está el taller **Mi portafolio académico**: un mini sitio de 4 páginas enlazadas.

| Página      | Archivo            | Módulos que aplica |
| ----------- | ------------------ | ------------------ |
| Inicio      | `index.html`       | 1 · 2 · 3 · 6      |
| Mi horario  | `horario.html`     | 4                  |
| Inscripción | `inscripcion.html` | 5                  |
| Blog        | `blog.html`        | 7 · 8              |

Allí encontrarás los requisitos de cada página, la forma de entrega, la rúbrica de evaluación y un reto opcional.

## Estilos

Todas las páginas enlazan [Pico CSS](https://picocss.com/) desde un CDN para verse mejor. Los módulos usan la versión **sin clases**, así que el código sigue siendo HTML puro. Pico es solo apariencia: sin conexión a internet las páginas funcionan igual, con el estilo por defecto del navegador.

Los ejemplos de audio y video del módulo 8 también necesitan internet: usan archivos de muestra públicos de MDN.

## Convenciones

- Nombres de archivos y carpetas en minúsculas, sin espacios ni tildes.
- Código indentado con 4 espacios.
- Todas las páginas pasan el [validador del W3C](https://validator.w3.org/) sin errores.

## Recursos

- [MDN Web Docs: HTML](https://developer.mozilla.org/es/docs/Web/HTML)
- [W3Schools: HTML](https://www.w3schools.com/html/)
- [HTML Reference](https://htmlreference.io/)
- [Validador del W3C](https://validator.w3.org/)
- [CodePen](https://codepen.io/)

## Autor

Jesus David Mejia Vergara · Docente de Programación Web 1 · Facultad de Ingenierías, UCEVA.

## Créditos

- Favicon: logo de HTML5 por [W3C](https://www.w3.org/html/logo/), bajo licencia [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
