# Proyecto: ArriendaTuFinca
***



## Introduccion

La presente documentación corresponde a la segunda entrega del proyecto de desarrollo de una aplicación para la gestión de arrendamientos de propiedades. Este proyecto está diseñado para facilitar la interacción entre dos tipos de usuarios principales: el Usuario Arrendatario, encargado de la gestión de propiedades, y el Usuario Arrendador, enfocado en la búsqueda y arrendamiento de fincas.

El objetivo principal de esta segunda entrega es demostrar la integración efectiva entre el backend, desarrollado con JPA, y el frontend, implementado con Angular. En esta fase del proyecto, se han creado y configurado los componentes principales y transversales, se ha establecido la navegación de rutas dentro de la aplicación y se ha asegurado la comunicación con el backend para cumplir con las historias de usuario solicitadas.

Aunque aún no se ha implementado un sistema de autenticación, esta entrega se ha centrado en garantizar que las funcionalidades operen correctamente para un usuario ficticio, manteniendo una arquitectura escalable y flexible. La documentación que sigue describe la estructura de la aplicación, los componentes clave, los modelos de datos, los servicios, así como las pruebas realizadas para verificar que cada historia de usuario funcione según lo esperado.

Esta entrega sienta las bases para futuras implementaciones, incluyendo las pruebas de carga, la autenticación mediante JWT, y el manejo avanzado de seguridad y errores que se abordarán en la tercera fase del proyecto.

***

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

***

## Rutas(Routes)

La configuración de rutas es un elemento esencial en la aplicación Angular, ya que permite la navegación entre las diferentes vistas de la aplicación. Se define mediante el RouterModule y se utilizan en combinación con los componentes para mostrar las diferentes páginas disponibles para los usuarios. La aplicación gestiona dos tipos principales de usuarios, el Usuario Arrendador y el Usuario Arrendatario, y cada uno tiene su propio conjunto de rutas que le permiten acceder a las funcionalidades específicas.

### Sección de Routes (Enrutamiento) en el Frontend

La configuración de rutas se encuentra en el archivo app-routing.module.ts, que centraliza todas las rutas de la aplicación. El archivo app-routing.module.ts incluye las siguientes secciones:

Importaciones: Se importan los módulos necesarios para el enrutamiento (RouterModule y Routes de @angular/router), así como los componentes que se usarán en las rutas.
Constante routes: Define un arreglo de rutas con el formato { path: 'url', component: Componente }, donde path es la URL y component es el componente a cargar. También permite la navegación con parámetros dinámicos.
Módulo AppRoutingModule: Este módulo importa RouterModule.forRoot(routes) para habilitar el enrutamiento y exporta RouterModule para que esté disponible en toda la aplicación.
Rutas principales de la aplicación
A continuación se detallan las rutas principales de la aplicación y el propósito de cada una:

1. #### **Ruta principal (Home)**

Path: ''
Componente: PaginaPrincipalComponent
Descripción: Esta ruta carga la página principal de la aplicación. Se activa cuando el usuario accede a la raíz del sitio (es decir, /).

2. #### **Ruta de Login**
Path: 'login'
Componente: LoginRegisterComponent
Descripción: Carga el componente de login y registro, donde los usuarios pueden autenticarse.

3. #### **Rutas para el Arrendador**

Contratos del arrendador:

Path: 'arrendador/:idArrendador/contratos'
Componente: ContratosArrendadorComponent
Descripción: Permite al arrendador ver los contratos asociados a su cuenta, identificado por idArrendador.
Página principal del arrendador:

Path: 'arrendador/:idArrendador'
Componente: PrincipalArrendadorComponent
Descripción: Carga la vista principal para el arrendador.
Gestión de propiedades del arrendador:

Path: 'arrendador/:idArrendador/propiedades'

Componente: PropiedadesArrendadorComponent

Descripción: Muestra todas las propiedades del arrendador.

Crear propiedad:

Path: 'arrendador/:idArrendador/propiedades/crear-propiedad'
Componente: CrearPropiedadComponent
Descripción: Permite al arrendador crear una nueva propiedad.
Detalle de propiedad:

Path: 'arrendador/:idArrendador/propiedades/detalle-propiedad/:idPropiedad'
Componente: DetallePropiedadComponent
Descripción: Muestra los detalles de una propiedad específica.
Editar propiedad:

Path: 'arrendador/:idArrendador/propiedades/editar-propiedad/:idPropiedad'
Componente: EditarPropiedadComponent
Descripción: Permite al arrendador editar una propiedad existente.
Calificar arrendatario:

Path: 'arrendador/:idArrendador/calificar'
Componente: CalificarArrendatarioComponent
Descripción: Permite al arrendador calificar a un arrendatario.

4. #### **Rutas para el Arrendatario**

Contratos del arrendatario:

Path: 'arrendatario/:idArrendatario/contratos'
Componente: ContratosArrendatarioComponent
Descripción: Permite al arrendatario ver los contratos que tiene activos.
Página principal del arrendatario:

Path: 'arrendatario/:idArrendatario'
Componente: PrincipalArrendatarioComponent
Descripción: Carga la vista principal para el arrendatario.
Solicitar arriendo:

Path: 'solicitar-arriendo/:id'
Componente (Carga diferida): SolicitarArriendoComponent
Descripción: Permite al arrendatario solicitar el arriendo de una propiedad específica.
Calificar arrendador:

Path: 'arrendatario/:idArrendatario/calificar'
Componente: CalificarArrendadorComponent
Descripción: Permite al arrendatario calificar al arrendador después de la finalización del contrato.

5. #### **Carga diferida (Lazy Loading)**
Una de las rutas utiliza lazy loading, lo cual permite cargar componentes solo cuando son necesarios:

Ruta: 'solicitar-arriendo/:id'
Componente: SolicitarArriendoComponent
Método: loadComponent: () => import('./arrendatario/solicitar-arriendo/solicitar-arriendo.component').then(m => m.SolicitarArriendoComponent)
Descripción: Esto optimiza el rendimiento de la aplicación, cargando el componente solo cuando el usuario accede a esta ruta.

### Sección de Routes (Enrutamiento) en el BackEnd

* #### ControladorArrendador.java

* POST /api/arrendador/{id}/registrar-propiedad:

1. Funcionalidad: Permite al arrendador registrar una nueva propiedad. Los detalles de la propiedad (como nombre, ubicación, características) se envían en un PropiedadDTO, junto con una imagen opcional que se almacena en el servidor.
2. Descripción: Registra una propiedad para el arrendador con el ID especificado y guarda una imagen asociada en el servidor.
3. Request: Multipart form-data con PropiedadDTO y imagen.
4. Response: JSON con la información de la propiedad registrada.
  
* GET /api/arrendador/{id}/imagenes/{nombreImagen}:

1. Funcionalidad: Devuelve la imagen de una propiedad registrada.
2. Descripción: Busca la imagen en el servidor y la devuelve como un array de bytes.
3. Response: Array de bytes que representa la imagen.
 
* GET /api/arrendador/{id}/propiedades:

1. Funcionalidad: Devuelve todas las propiedades asociadas al arrendador.
2. Descripción: Recupera las propiedades de un arrendador específico.
3. Response: Lista de propiedades en formato JSON.
  
* PUT /api/arrendador/{id}/modificar-propiedad/{propId}:

1. Funcionalidad: Modifica los detalles de una propiedad existente.
2. Descripción: Permite actualizar los datos de una propiedad previamente registrada por el arrendador.
3. Request: JSON con los detalles de la propiedad.
4. Response: JSON con la información actualizada de la propiedad.
  
* GET /api/arrendador/{id}/propiedad/{propiedadId}:

1. Funcionalidad: Muestra el detalle de una propiedad específica.
2. Descripción: Devuelve la información detallada de una propiedad.
3. Response: Detalles de la propiedad en JSON.
  
* GET /api/arrendador/{id}/mis-contratos:

1. Funcionalidad: Devuelve todos los contratos del arrendador.
2. Descripción: Muestra los contratos asociados al arrendador.
3. Response: Lista de contratos en JSON.
  
* PUT /api/arrendador/{id}/aceptar-contrato/{contratoId}:

1. Funcionalidad: Acepta un contrato de arriendo.
2. Descripción: Permite al arrendador aceptar un contrato que estaba pendiente.
3. Response: Detalles del contrato aceptado.
  
* PUT /api/arrendador/{id}/rechazar-contrato/{contratoId}:

1. Funcionalidad: Rechaza un contrato de arriendo.
2. Descripción: Permite al arrendador rechazar un contrato.
3. Response: Detalles del contrato rechazado.
  
* #### ControladorArrendatario.java

* POST /api/arrendatario/{id}/solicitar-arriendo/{idPropiedad}:

1. Funcionalidad: Permite al arrendatario solicitar el arriendo de una propiedad.
2. Descripción: El arrendatario puede solicitar el arriendo de una propiedad mediante un ContratoDTO.
3. Request: JSON con los detalles del contrato.
4. Response: JSON con la información del contrato registrado.

* GET /api/arrendatario/{id}/mis-contratos:

1. Funcionalidad: Devuelve todos los contratos del arrendatario.
2. Descripción: Muestra los contratos que el arrendatario tiene asociados.
3. Response: Lista de contratos en formato JSON.

* #### ControladorCalificacion.java

* POST /api/calificaciones/arrendador/{id}:

1. Funcionalidad: Permite calificar a un arrendador.
2. Descripción: El usuario puede calificar a un arrendador con una puntuación numérica.
3. Request: Calificación en formato Double.
4. Response: JSON con el resultado de la calificación.

* POST /api/calificaciones/arrendatario/{id}:

1. Funcionalidad: Permite calificar a un arrendatario.
2. Descripción: El usuario puede calificar a un arrendatario con una puntuación numérica.
3. Request: Calificación en formato Float.
4. Response: JSON con el resultado de la calificación.
* #### ControladorGetAll.java

* GET /api/get-propiedades:

1. Funcionalidad: Devuelve todas las propiedades registradas en la plataforma.
2. Descripción: Recupera todas las propiedades disponibles sin filtrar por usuario.
3. Response: Lista de propiedades en JSON.

* #### GET /api/get-arrendadores:

1. Funcionalidad: Devuelve todos los arrendadores registrados.
2. Descripción: Recupera la lista completa de arrendadores en la plataforma.
3. Response: Lista de arrendadores en JSON.

* GET /api/get-arrendatarios:

1. Funcionalidad: Devuelve todos los arrendatarios registrados.
2. Descripción: Recupera la lista completa de arrendatarios en la plataforma.
3. Response: Lista de arrendatarios en JSON.

*#### ControladorLogin.java

* POST /api/iniciar-sesion:

1. Funcionalidad: Inicia sesión para un usuario arrendador o arrendatario.
2. Descripción: Verifica las credenciales del usuario y redirige a la ruta adecuada según su tipo (arrendador o arrendatario).
3. Request: JSON con las credenciales de inicio de sesión (LoginDTO).
4. Response: URL de redirección al perfil del usuario.

* #### ControladorRegistro.java

* POST /api/crear-cuenta:

1. Funcionalidad: Registra un nuevo usuario.
2. Descripción: Crea un nuevo usuario en la plataforma, verificando si el correo ya está registrado.
3. Request: JSON con los detalles del nuevo usuario (RegistroDTO).
4. Response: JSON con los detalles del usuario registrado o un mensaje de error.


