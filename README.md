# 🌈 Las Cinco
Sitio homenaje de divulgación e investigación actual sobre el colectivo artístico sueco conformado por cinco mujeres artistas, liderado por Hilma af Klint a finales del siglo XIX y principios del XX.

## 👥 Sobre Nosotrxs
Somos estudiantes de la Licenciatura en Artes Multimediales de la UNA y presentamos este proyecto en el marco del Trabajo Práctico N°2 para la asignatura Informática General (Cátedra Drelichman).
- [Marcolini, Marcela](https://github.com/Marce-Marcolini)
- [Fernandez Rolon, Clara](https://github.com/clarafernandezr)
- [Cárdenas, Fabrizio](https://github.com/fleocar02)

`Enviamos agradecimientos a nuestros profesores: Valeria Drelichman, Pedro Paleo, Leonardo Nadel y Norma Morales.`

---
## 🔗 Enlace al Sitio
Click [aquí](https://fleocar02.github.io/IG2026-TP2/index.html) para entrar al sitio. 

---
## 👨‍💻 Tecnologías Utilizadas
Estructura: HTML semántico
Estilos: CSS / Framework CSS: Bootstrap v6.0
Esquematización: Canva (https://www.canva.com/)
Lógica e interactividad: JavaScript
Librería JavaScript: VenoBox (Documentación: https://veno.es/venobox/)

---
## 🔥 Principales Funcionalidades
#### Galería interactiva (JavaScript)
Nuestra galería interactiva recorre algunas de las series más completas e influyentes de la carrera de Hilma af Klint. Permite filtrar entre dichas series, las cuales son: Serie El Cisne, Serie Dibujos Espirituales / De Fem, Serie Retablos, Serie Los Diez Mayores, Serie Evolución, Serie Caos Primordial; también permite  recorrer las piezas, consultar su información/descripción y abrirlas en vista ampliada mediante VenoBox. 

#### Formulario de contacto con validación (JavaScript)
Intercepta el envío (submit) del formulario y valida los campos antes de dar por válido el envío:
###### Nombre
Obligatorio.
###### Correo electrónico
Obligatorio y verificado con expresión (expresionEmail) para asegurar que el formato sea válido.
###### Comentarios
Controla la longitud máxima permitida (MAX_COMENTARIOS = 1000 caracteres).
###### Mensajes de error y éxito
Limpia estados anteriores antes de validar, marca los campos con clase de error (campo-error), muestra mensajes específicos por campo y un aviso general de error o de éxito cuando todo está correcto.

#### Funcionalidad adicional (JavaScript)
La funcionalidad elegida fue aquella de filtrar las pinturas de Hilma según las series, dividiendo entre las 6 series a partir de un archivo datos_obras.js, que separa los datos por serie, y que luego sería importado a galeria.js para procesarlos. Esta funcionalidad se controla dentro de este último archivo mencionado, a partir de una función activarFiltros y actualizarObras.

---
## 🤖 Declaración de IA
Algunos de los casos en los que utilizamos la IA (a profundidad en la documentación)
Mandé el código de validación a Gemini, sugirió en comentarios agregar un mínimo (y un máximo que sí implementé) de caracteres en los comentarios, pero eso en las páginas que vi con la opción de enviar comentarios (y de las cuales tomé inspiración para incluir esa característica), ninguna contaba con ese límite y me pareció innecesario.

También me ayudó en el uso del VenoBox, a pesar de que es bastante sencilla de usar junto con la documentación, me indicó, por ejemplo, agregar esta línea extra de validación if (typeof VenoBox !== "function") return;

###### Etapa de investigación
Usamos Gemini en esta etapa inicial. El uso de la IA fue indispensable para identificar fotografías del Siglo XIX, identificar y buscar las fotografías de cada una de las integrantes. Identificar los espacios de divulgación serios sin abordar bibliotecas superficiales. Se trabajó la clasificación de las pinturas por series, identificando año y tamaño de los cuadros, comparando con información publicada en la Fundación Hilma af Klimt, para el armado de la Galería.

---
## 📄 Documentacion del Proyecto
Click [aquí](https://docs.google.com/document/d/11cmYmd3JgKK525waImPXYeYcwjLJ9krxWxP0wpn7aY4/edit?usp=sharing) para ir a la **Documentación del Proyecto**

---
## 📝 Etiquetas de Commits
Para mantener un historial de cambios ordenado, todos los mensajes de commit deben comenzar con alguna de las siguientes etiquetas:
- ✨ **`feat:`** Nuevas características o funcionalidades. _Ejemplo:_ `feat: agrego sistema de puntuación para el juego de cartas`
- 🎨 **`style:`** Cambios en el diseño visual o estilos (CSS). _Ejemplo:_ `style: hago responsivo el menú de navegación con flexbox`
- 📝 **`docs:`** Modificaciones o adiciones en la documentación. _Ejemplo:_ `docs: actualizo la sección de uso de ia en el readme`
- ⚙️ **`refactor:`** Limpieza y orden del código para que sea más fácil de leer, sin cambiar cómo funciona el sitio. _Ejemplo:_ `refactor: ordeno las funciones del juego para que no estén duplicadas`
