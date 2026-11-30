# 🌈 Las Cinco
Sitio homenaje de divulgación e investigación actual sobre el colectivo artístico sueco conformado por cinco mujeres artistas **De Fem**. Liderado por Hilma af Klint a finales del siglo XIX y principios del XX.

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
- Estructura: HTML semántico
- Estilos: CSS / Framework CSS: Bootstrap v6 (https://getbootstrap.com/)
- Esquematización: Canva (https://www.canva.com/)
- Lógica e interactividad: JavaScript
- Librería JavaScript: VenoBox (https://veno.es/venobox/)

---
## 🔥 Principales Funcionalidades
### Galería interactiva 🖼️
Nuestra galería interactiva recorre algunas de las series más completas e influyentes de la carrera de Hilma af Klint. Permite filtrar entre dichas series, las cuales son: Serie El Cisne, Serie Dibujos Espirituales / De Fem, Serie Retablos, Serie Los Diez Mayores, Serie Evolución, Serie Caos Primordial; también permite  recorrer las piezas, consultar su información/descripción y abrirlas en vista ampliada mediante VenoBox. 

### Formulario de contacto con validación 📋
Intercepta el envío (submit) del formulario y valida los campos antes de dar por válido el envío:
- Nombre: obligatorio.
- Correo electrónico: obligatorio y verificado con expresión (expresionEmail) para asegurar que el formato sea válido.
- Comentarios: controla la longitud máxima permitida (MAX_COMENTARIOS = 1000 caracteres).
- Mensajes de error y éxito: limpia estados anteriores antes de validar, marca los campos con clase de error (campo-error), muestra mensajes específicos por campo y un aviso general de error o de éxito cuando todo está correcto.

### Funcionalidad adicional ✅
La funcionalidad elegida fue el filtrado de las pinturas según las series, dividiendo entre las 6 series a partir de un archivo datos_obras.js, que separa los datos por serie, y que luego sería importado a galeria.js para procesarlos. Esta funcionalidad se controla dentro de este último archivo mencionado, a partir de una función activarFiltros y actualizarObras.

---
## 🤖 Declaración de IA
La concepción del proyecto, las decisiones estéticas y visuales, la arquitectura general, la selección y curaduría de contenidos, así como la integración final y las pruebas del código fueron realizadas y validadas de forma autónoma (y/o en trabajo colaborativo con el equipo), asumiendo plena responsabilidad académica sobre el resultado entregado. No se delegó a la IA la autoría conceptual ni la toma de decisiones creativas del trabajo. 
Para saber a profundidad cómo fue utilizada para el proyecto, dirigirse a la Documentación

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
