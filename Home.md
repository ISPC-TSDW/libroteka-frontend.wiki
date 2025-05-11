## Introducción al Proyecto - Libroteka Frontend 🌐

Este repositorio contiene el código fuente del frontend web del proyecto **Libroteka**, una SPA desarrollada en **Angular** que permite a los usuarios explorar, buscar y adquirir libros de forma intuitiva. Esta aplicación interactúa con una API REST proporcionada por el backend en Django.

El frontend está diseñado con enfoque en la experiencia del usuario (UX) y sigue buenas prácticas de desarrollo modular. Ofrece componentes reutilizables, formularios reactivos, rutas protegidas, sistema de login con JWT y gestión del carrito de compras.

Este repositorio tiene como objetivo documentar todas las vistas, servicios, rutas y componentes del sistema, así como su integración con el backend y la configuración necesaria para ejecutarlo localmente o en producción.

## Infraestructura 🏭

### Producción
- La aplicación frontend se consume desde el navegador y utiliza los servicios REST desplegados en **Koyeb**.
- Requiere una conexión activa al backend y puede experimentar errores temporales si el backend se encuentra en suspensión por inactividad.

### Desarrollo
- Se trabaja con `npm start` en entorno local.
- Se comunica con el backend local o remoto dependiendo de la configuración de las variables de entorno.
