A partir del prototipo navegable realizado en Figma y del 

| Criterio     | Categoría                          | Guía                                           | Observación |
|--------------|------------------------------------|------------------------------------------------|-------------|
| 1. Perceptible | 1.1 Alternativas textuales         | 1.1.1 Contenido no textual                     | La página principal muestra íconos e imágenes. De igual forma se incluyen textos que describen la función (ej. "Buscar", "Unise ahora") |
|              | 1.2 Medios basados en el tiempo     | 1.2.1 Contenido en audio y video (pregrabado)  | La página principal no contiene videos o audios pregrabados. Por lo que no aplica. |
|              |                                    | 1.2.2 Subtítulos                               | La página principal no contiene videos o audios pregrabados. Por lo que no aplica.|
|              |                                    | 1.2.3 Descripción de audio o medio alternativo | La página principal no contiene videos o audios pregrabados. Por lo que no aplica. |
|              |                                    | 1.2.4 Subtítulos en vivo                       |La página principal no contiene videos o audios pregrabados. Por lo que no aplica.|
|              |                                    | 1.2.5 Descripción del audio                    |La página principal no contiene videos o audios pregrabados. Por lo que no aplica.|
|              | 1.3 Adaptable                      | 1.3.1 Información y relaciones                 | Los encabezados, descripciones, y detalle (autor) siguen una jerarquía semántica y se deben marcar con etiquetas `h1`, `h2`, `p` entre otros para garantizar la jerarquía semantica |
|              |                                    | 1.3.2 Secuencia con significado                |La página principal aplica un orden visual adecuado. En el que las secciones cuentan con titulo, subtitulo o descripcion. Como ocurre con la sección de eventos destacados. De igual forma, las secciones contribuyen a la facilidad visual del usuario siguiendo un orden con proposito. |
|              |                                    | 1.3.3 Características sensoriales              |Los botones implementaron texto y color. Permitiendo, el refuerzo con textos, color y en algunos con íconos. |
|              |                                    | 1.3.4 Orientación                              | La página principal no tiene restricciones de orientación. |
|              |                                    | 1.3.5 Identificar el propósito de la entrada   | El campo “🔍 Buscar” debe tener etiqueta programática (ej: label).  |
|              | 1.4 Distinguible                   | 1.4.1 Uso de color                             | No depende unicamente del colorñ los botones implementan color, texto y en algunos casos iconos. |
|              |                                    | 1.4.2 Control de audio                         |La página principal no contiene videos o audios pregrabados. Por lo que no aplica.|
|              |                                    | 1.4.3 Contraste mínimo                         |De acuerdo con contrast checker, la pagina web cumple con los requisitos WCAG AA y AAA en terminos de contraste adecuado entre #823C20 y #FFFFFF con una relacion de contraste de 8.02:1 |
|              |                                    | 1.4.4 Ajuste del tamaño del texto              | La página principal se debe poder ampliar al 200% sin perder funcionalidad. Actualmente, aumentar el zoom no afecta su funcionamiento. |
|              |                                    | 1.4.5 Imágenes de texto                        | La página principal implementa textos reales, exepto las portadas de los libros que con contenido (imágenes). |
|              |                                    | 1.4.10 Scrolling                               |El diseño de la página principal se adaptara a 320px sin scroll horizontal. |
|              |                                    | 1.4.11 Contraste para no texto                 | La página principal implementa un constraste adecuado validado para los colores #4E2B1B y #823C20 contra el blanco #FFFFFF. |
|              |                                    | 1.4.12 Espaciado del texto                     | La página principal soporta los ajustes de line-height y espaciado sin romper el diseño y funcionalidad.  |
|              |                                    | 1.4.13 Contenido en “Hover” o en foco          | La barra superior (barra de navegación -navbar) muestra cambios visibles al foco (negrilla). |
| 2. Operable  | 2.1 Teclado accesible              | 2.1.1 Teclado                                  | La página principal es accesible mediante teclado, lo que se cumplimira en etapas avanzadas del prototipo.  |
|              |                                    | 2.1.2 Sin trampas de teclado                   | No se observan riesgos. |
|              |                                    | 2.1.4 Atajos de teclado                        |No aplica por defecto.|
|              | 2.2 Tiempo suficiente              | 2.2.1 Tiempo ajustable                         | La página principal no aplica animaciones, ni límite de tiempo. |
|              |                                    | 2.2.2 Pausar, parar, ocultar                   | La página principal no tiene animaciones o límite de tiempo. |
|              | 2.3 Convulsiones y reacciones físicas | 2.3.1 Tres parpadeos o menos                 | La página principal no tiene animaciones |
|              | 2.4 Navegable                      | 2.4 Navegable                                  | La página principal es navegable y permite interactuar con el resto de bloques de contenido. De igual forma, mediante la barra de navegacion y el Footer se logra interactuar entre los diferentes componentes de la misma.  |
|              |                                    | 2.4.1 Obviar bloques de contenido              | La página principal es navegable y permite interactuar con el resto de bloques de contenido. |
|              |                                    | 2.4.2 Títulos de páginas                       |La página principal cuenta con situlos en las subsecciones. Se recomienda un titulo principal con relacion a Lectorium. |
|              |                                    | 2.4.3 Orden del foco                           | La página principal mantiene un orden lógico: pestañas, posibles libros, avance de lectura de libros seleccionados por el usuario y eventos destacados.  |
|              |                                    | 2.4.4 Propósito del link                       |La página principal cuenta con nombres adecuados que permiten describir hacia donde se dirige el link (ej.: barra de navegación). |
|              |                                    | 2.4.5 Múltiples vías                           | La página principal tiene barra de navegación superior, lateral derecho, footer y buscador. |
|              |                                    | 2.4.6 Encabezados y etiquetas                  | La página principal presenta una organización semántica entre encabezados y etiquetas adecuado. |
|              |                                    | 2.4.7 Foco visible                             | La página principal debera implementar bordes o resaltados en los botones y elementos interactivos. |
|              | 2.5 Modalidades de entrada         | 2.5.1 Gestos del puntero                       | La página principal no presenta gestos complejos. |
|              |                                    | 2.5.2 Cancelación del puntero                  |La página principal debera incluir una opción para cancela la unión a un evento destacado. |
|              |                                    | 2.5.3 Etiquetas en el nombre                   |             |
|              |                                    | 2.5.4 Actuación con movimiento                 |             |
| 3. Entendible | 3.1 Leíble                         | 3.1.1 Idioma de la página                      |             |
|              |                                    | 3.1.2 Idioma de las partes                     |             |
|              | 3.2 Predecible                     | 3.2.1 Al recibir el foco                       |             |
|              |                                    | 3.2.2 Al recibir una entrada                   |             |
|              |                                    | 3.2.3 Navegación consistente                   |             |
|              |                                    | 3.2.4 Identificación consistente               |             |
|              | 3.3 Asistencia de entrada          | 3.3.1 Identificación del error                 |             |
|              |                                    | 3.3.2 Etiquetas o instrucciones                |             |
|              |                                    | 3.3.3 Sugerencia de errores                    |             |
|              |                                    | 3.3.4 Prevención de errores                    |             |
| 4. Robusto   | 4.1 Compatible                     | 4.1.1 Parsing                                  |             |
|              |                                    | 4.1.2 Nombre, rol, valor                       |             |
|              |                                    | 4.1.3 Mensajes de estado                       |             |

