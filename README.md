## TecnoFix - Taller de Servicio Técnico

Sitio web estático de 5 vistas para TecnoFix, un taller de servicio técnico de Popayán (Cauca) que repara computadores, portátiles y celulares, y vende accesorios.

Proyecto de la Evidencia final Frontend 1 - Examen HTML5 y CSS3 (Análisis y Desarrollo de Software, SENA).

## Enlaces

- Repositorio: https://github.com/svalencia90/examen-frontend.git 

## Tecnologías

- HTML5 con etiquetas semánticas (header, nav, main, section, article, aside, footer, figure, address)
- CSS3 puro con Flexbox, Grid y @media para diseño responsivo
- Sin JavaScript ni frameworks
- Publicado con GitHub Pages

## Estructura del proyecto

tecnofix-examen/
├── index.html        Inicio:banner, destacados y video
├── servicios.html    Tabla de servicios y precios (5 servicios)
├── productos.html    Tarjetas de productos (6 tarjetas)
├── nosotros.html     Quiénes somos, misión y visión
├── contacto.html     Datos del taller y formulario
├── css/
│   └── estilos.css   Única hoja de estilos
├── assets/
│   ├── panoramica.jpg          Panorámica banner
│   ├── productos.jpg           Imagen de productos tecnológicos
│   ├── realidad-virtual.jpg    Imagen de gafas de Realidad Virtual
│   └── sonido.jpg              Imagen de audífonos
└── readme.md

## Vistas

| Vista    | Archivo          | Contenido                                          |
|----------|------------------|----------------------------------------------------|
| Inicio   | index.html     | Banner, video con controles y servicios destacados   |
| Servicios| servicios.html | Tabla con tipo de equipo, tiempo y precio            |
| Productos| productos.html | 6 productos en tarjetas con botón "Pedir"            |
| Nosotros | nosotros.html  | Quiénes somos, misión y visión                       |
| Contacto | contacto.html  | address y formulario con validaciones HTML5          |

     
Todas las vistas comparten header, nav estático, main y footer. La vista actual se resalta en el menú.


## Paleta de colores

Definida como variables en :root, siempre en hexadecimal.

| Variable       | Color     | Uso                                  |
|----------------|-----------|--------------------------------------|
|--primario:     | #0D47A1 |Header y footer
|--navbar:       | #0B1F3A |Fondo del navbar
|--secundario:   | #1E88E5 |Botones y banners
|--azul-hover:   | #1565C0 |Color hover botones
|--fondo:        | #F5F7FA |Fondo general 
|--blanco:       | #FFFFFF |Texto fondos oscuros
|--texto:        | #212121 |Texto fondos claros
|--acento:       | #ffff00 |Acento
|--gris:         | #6B7280 |Texto secundario


## Cumplimiento de requisitos

- *RF01 a RF06:* las 5 vistas y la navegación entre ellas
- *RNF01 y RNF02:* solo HTML5 y CSS3, con colores en hexadecimal
- *RNF03 y RNF04:* estructura común con navbar position: static
- *RNF05:* etiquetas semánticas
- *RNF06:* video con controls y texto alternativo
- *RNF07:* diseño responsivo con @media
- *RNF08:* publicado en GitHub Pages
- *RNF09:* código indentado, comentado por secciones y organizado en carpetas

## Autor

Santiago Valencia Agredo
ADSO 3408813
SENA - Cauca
Diciembre 2026