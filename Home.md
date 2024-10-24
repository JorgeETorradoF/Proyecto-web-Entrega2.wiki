# Proyecto: ArriendaTuFinca

## Introduccion

La presente documentación corresponde a la segunda entrega del proyecto de desarrollo de una aplicación para la gestión de arrendamientos de propiedades. Este proyecto está diseñado para facilitar la interacción entre dos tipos de usuarios principales: el Usuario Arrendatario, encargado de la gestión de propiedades, y el Usuario Arrendador, enfocado en la búsqueda y arrendamiento de fincas.

El objetivo principal de esta segunda entrega es demostrar la integración efectiva entre el backend, desarrollado con JPA, y el frontend, implementado con Angular. En esta fase del proyecto, se han creado y configurado los componentes principales y transversales, se ha establecido la navegación de rutas dentro de la aplicación y se ha asegurado la comunicación con el backend para cumplir con las historias de usuario solicitadas.

Aunque aún no se ha implementado un sistema de autenticación, esta entrega se ha centrado en garantizar que las funcionalidades operen correctamente para un usuario ficticio, manteniendo una arquitectura escalable y flexible. La documentación que sigue describe la estructura de la aplicación, los componentes clave, los modelos de datos, los servicios, así como las pruebas realizadas para verificar que cada historia de usuario funcione según lo esperado.

Esta entrega sienta las bases para futuras implementaciones, incluyendo las pruebas de carga, la autenticación mediante JWT, y el manejo avanzado de seguridad y errores que se abordarán en la tercera fase del proyecto.

## Componentes

1. Componente Principal (AppComponent)
Este es el componente raíz de la aplicación. Todos los demás componentes son cargados dentro de este. Contiene el "esqueleto" principal de la aplicación, como el menú y las rutas hacia otras vistas.
Selector: <app-root> (Invocado una vez, en el archivo index.html)

2. Componentes de Gestión de Propiedades
PropiedadesArrendadorComponent: Gestiona la vista en la que el Usuario Arrendatario administra sus propiedades. Aquí puede ver, crear, editar o eliminar propiedades.
CrearPropiedadComponent: Se utiliza específicamente para que el Usuario Arrendatario cree una nueva propiedad.
DetallePropiedadComponent: Muestra los detalles específicos de una propiedad seleccionada.
EditarPropiedadComponent: Facilita la edición de las propiedades existentes.

3. Componentes de Contratos
ContratosArrendadorComponent y ContratosArrendatarioComponent: Estos componentes manejan las vistas en las que los usuarios arrendadores y arrendatarios pueden ver y gestionar sus contratos de arrendamiento. Permiten aceptar o rechazar solicitudes y administrar los contratos actuales.

4. Componentes de Vistas Principales
PrincipalArrendadorComponent y PrincipalArrendatarioComponent: Estos son los "paneles de control" de cada tipo de usuario, donde pueden acceder rápidamente a sus acciones principales, como gestionar propiedades o ver contratos.

5. Componente de Autenticación
LoginRegisterComponent: Maneja la autenticación (login y registro) de los usuarios, aunque en esta fase de la entrega aún no se implementó la autenticación completa.

6. Componente Menú
MenuComponent: Representa el menú de navegación de la aplicación. Este componente se muestra en todas las vistas para permitir la navegación entre las diferentes secciones.

## Rutas(Routes)

### Descripción General
La configuración de rutas es un elemento esencial en la aplicación Angular, ya que permite la navegación entre las diferentes vistas de la aplicación. Se define mediante el RouterModule y se utilizan en combinación con los componentes para mostrar las diferentes páginas disponibles para los usuarios. La aplicación gestiona dos tipos principales de usuarios, el Usuario Arrendador y el Usuario Arrendatario, y cada uno tiene su propio conjunto de rutas que le permiten acceder a las funcionalidades específicas.

### Configuración de las Rutas
La configuración de rutas se encuentra en el archivo app-routing.module.ts, que centraliza todas las rutas de la aplicación. 




