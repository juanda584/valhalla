# Vortiq Systems

### Landing Page | Prueba Técnica Frontend

## Información del proyecto

- **Proyecto:** Vortiq Systems
- **Desarrollador:** Juan David Moreno David
- **Clan:** van rossum
- **Cohorte:** C8 PLUS
- **Tipo:** Prueba técnica Frontend

## Descripción

Vortiq Systems es una landing page diseñada para presentar los servicios de auditoría de calidad y seguridad de software.

El proyecto busca ofrecer una experiencia visual moderna, accesible y adaptable a diferentes dispositivos, utilizando HTML5 y CSS3.

## Tecnologías utilizadas

- HTML5: estructura semántica.
- CSS3: estilos y diseño responsive.
- Bootstrap 5.3.3: construcción de la sección de precios.
- Google Fonts: tipografía Inter.
- Git: control de versiones.
- GitHub: alojamiento del repositorio y publicación.

## Enlaces del proyecto

- **Repositorio:** [https://github.com/juanda584/valhalla.git]
- **Sitio web:** [https://juanda584.github.io/valhalla/]

## Capturas de pantalla

### Versión móvil (375px)

![alt text](assets/img/mobil.png)

### Versión escritorio (1440px)

![alt text](assets/img/image-1.png)

### Validación W3C

![alt text](assets/img/image-2.png)

## Decisiones técnicas

### 1. HTML semántico

Se utilizaron etiquetas semánticas como header, nav, main, section y footer para organizar correctamente el contenido y mejorar la accesibilidad.

### 2. Organización del diseño

Se utilizaron propiedades CSS como Flexbox y Grid para organizar los elementos de la interfaz, manteniendo una estructura flexible y adaptable.

### 3. Diseño responsive

Se implementó un enfoque mobile-first para garantizar que la página funcione correctamente en dispositivos móviles, tabletas y computadores.

## Plus realizados

- **Bootstrap 5.3.3:** [Describir la implementación de la sección de precios].
- **Inteligencia artificial:** la utilize para conocimiento en general o cosas que no recordaba, tambien en el apartado promt adjunte lo que especificamente le pedi con problemas reales que tenia a la hora de realizar la pagina.

## Uso de inteligencia artificial

Se utilizó inteligencia artificial como herramienta de apoyo durante el desarrollo para resolver dudas técnicas y comprender conceptos de HTML y CSS.

Los prompts utilizados, las respuestas obtenidas y las decisiones tomadas se documentan en el archivo PROMPTS.md.

## Retos encontrados

## Problemas encontrados y soluciones

Durante el desarrollo de la página web de Vortiq Systems se presentaron algunos inconvenientes relacionados con la estructura HTML, los estilos CSS y la adaptación del diseño a diferentes dispositivos. A continuación, se describen los principales problemas y sus respectivas soluciones.

### 1. Conflictos y duplicación de estilos CSS

**Problema:** Durante la construcción de las diferentes secciones se fueron agregando reglas CSS que, en algunos casos, estaban repetidas o se contradecían entre sí. Esto provocaba que ciertos estilos no se visualizaran como se esperaba.

**Solución:** Se reorganizó el archivo `styles.css`, agrupando los estilos por secciones y eliminando declaraciones duplicadas. También se implementaron variables CSS para centralizar colores, tipografías y otros valores del diseño.

### 2. Adaptación del diseño a diferentes dispositivos

**Problema:** Algunos elementos de la página no se distribuían correctamente al visualizarse en pantallas más pequeñas, especialmente las tarjetas, los formularios y las secciones con dos columnas.

**Solución:** Se implementaron media queries en CSS para adaptar la distribución de los elementos según el ancho de pantalla. Se utilizaron CSS Grid y Flexbox para mejorar la organización y mantener una interfaz responsiva.

### 3. Implementación del menú de navegación en dispositivos móviles

**Problema:** El menú de navegación horizontal ocupaba demasiado espacio en pantallas pequeñas, afectando la presentación del encabezado.

**Solución:** Se implementó un menú hamburguesa utilizando HTML y CSS, mediante un checkbox y el selector `:checked`, evitando la necesidad de utilizar JavaScript.

### 4. Implementación de preguntas frecuentes desplegables

**Problema:** Se necesitaba permitir que los usuarios pudieran consultar las respuestas de las preguntas frecuentes sin recargar la página ni utilizar JavaScript.

**Solución:** Se utilizaron las etiquetas HTML `<details>` y `<summary>`, acompañadas de estilos CSS para controlar la apariencia de las preguntas y sus respuestas.

### 5. Consistencia visual entre las secciones

**Problema:** Al desarrollar las diferentes secciones, algunos colores, bordes y tamaños podían variar, dificultando mantener una identidad visual uniforme.

**Solución:** Se definieron variables CSS dentro de `:root` para reutilizar los colores de la marca, los pesos tipográficos y los bordes redondeados. Esto permitió mantener una apariencia coherente en toda la página.

### 6. Organización y mantenimiento del código

**Problema:** A medida que el proyecto crecía, el archivo CSS se volvía más extenso y difícil de mantener, debido a la cantidad de secciones y reglas agregadas.

**Solución:** Se reorganizó el código mediante comentarios y bloques separados para cada sección: estilos generales, encabezado, Hero, Nosotros, Servicios, Preguntas frecuentes, Boletín, Testimonios y diseño responsivo. Esto facilita encontrar, modificar y mantener los estilos.

### Conclusión

Los inconvenientes encontrados durante el desarrollo permitieron mejorar la organización del código, fortalecer el manejo de HTML y CSS y comprender la importancia del diseño responsivo. Las soluciones implementadas contribuyeron a construir una página más organizada, consistente y adaptable a diferentes tamaños de pantalla.

## Cumplimiento ISO-7Q

## Cumplimiento ISO-7Q

Durante el desarrollo de Vortiq Systems se tuvieron en cuenta los requisitos establecidos para el proyecto, verificando aspectos relacionados con la estructura, organización del código, diseño y funcionamiento de la interfaz.

### Requisitos verificados

| Requisito | Descripción | Estado |
|---|---|---|
| Organización del código | El HTML y CSS se encuentran separados en archivos independientes. | Cumplido |
| Estructura HTML | Se utilizan etiquetas HTML para organizar correctamente el contenido de la página. | Cumplido |
| Diseño responsivo | Se implementaron media queries para adaptar la interfaz a diferentes tamaños de pantalla. | Cumplido |
| Consistencia visual | Se utilizaron variables CSS para mantener una identidad visual uniforme. | Cumplido |
| Navegación | Se implementaron enlaces para facilitar el desplazamiento entre las secciones de la página. | Cumplido |
| Accesibilidad básica | Se utilizaron etiquetas semánticas y elementos HTML nativos para mejorar la comprensión y navegación del contenido. | Cumplido |
| Mantenibilidad | Se organizaron los estilos CSS por secciones y se eliminaron reglas duplicadas. | Cumplido |

### Observaciones

El cumplimiento de estos requisitos se verificó mediante la revisión de la estructura HTML, los estilos CSS y la visualización de la página en diferentes tamaños de pantalla.

Este apartado documenta las características implementadas y verificadas durante el desarrollo. No representa una certificación oficial de cumplimiento ISO.