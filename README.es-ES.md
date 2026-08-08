

# Recursos para el examen 70-486 <!-- omit in toc -->
Objetivos y recursos del examen 70-486

- [1. Diseñar la arquitectura de la aplicación](#1-Design-the-application-architecture)
  - [Planificar las capas de la aplicación](#Plan-the-application-layers)
  - [Diseñar una aplicación distribuida](#Design-a-distributed-application)
  - [Diseñar e implementar el ciclo de vida de Azure Web Apps](#Design-and-implement-the-Azure-Web-Apps-life-cycle)
  - [Configurar la gestión de estado](#Configure-state-management)
  - [Diseñar una estrategia de caché](#Design-a-caching-strategy)
  - [Diseñar e implementar una estrategia de WebSockets](#Design-and-implement-a-Web-Socket-strategy)
  - [Diseñar una solución de gestión de configuración](#Design-a-configuration-management-solution)
  - [Interactuar con el entorno de alojamiento](#Interact-with-the-host-environment)
  - [Componer una aplicación usando la canalización del marco de trabajo](#Compose-an-application-by-using-the-framework-pipeline)
- [2. Diseñar la arquitectura de compilación y despliegue](#2-Design-the-build-and-deployment-architecture)
  - [Diseñar una estrategia de compilación de artefactos para navegador](#Design-a-browser-artifact-build-strategy)
  - [Diseñar una estrategia de compilación para servidor](#Design-a-server-build-strategy)
  - [Diseñar una estrategia de publicación](#Design-a-publishing-strategy)
  - [Implementar una estrategia de despliegue en Azure](#Implement-an-Azure-deployment-strategy)
  - [Implementar una estrategia de despliegue en locales](#Implement-a-on-premises-deployment-strategy)
- [3. Diseñar la experiencia de usuario](#3-Design-the-User-Experience)
  - [Crear elementos de la interfaz de usuario para una aplicación web](#Create-elements-of-the-user-interface-for-a-web-application)
  - [Diseñar e implementar el comportamiento de la IU](#Design-and-implement-UI-behavior)
  - [Diseñar la maquetación de la IU de una aplicación](#Design-the-UI-layout-of-an-application)
  - [Planificar un diseño de IU responsivo](#Plan-a-responsive-UI-layout)
  - [Planificar estrategia de IU móvil](#Plan-mobile-UI-strategy)
- [4. Desarrollar la experiencia de usuario](#4-Develop-the-User-Experience)
  - [Planificar la optimización para motores de búsqueda y la accesibilidad](#Plan-for-search-engine-optimization-and-accessibility)
  - [Planificar e implementar globalización y localización](#Plan-and-implement-globalization-and-localization)
  - [Diseñar e implementar controladores y acciones de MVC](#Design-and-implement-MVC-controllers-and-actions)
  - [Diseñar e implementar rutas](#Design-and-implement-routes)
  - [Controlar el comportamiento de la aplicación usando puntos de extensibilidad de MVC](#Control-application-behavior-by-using-MVC-extensibility-points)
  - [Diseñar e implementar serialización y enlazado de modelos](#Design-and-implement-serialization-and-model-binding)
- [5. Solucionar problemas y depurar aplicaciones web](#5-Troubleshoot-and-Debug-Web-Applications)
  - [Prevenir y solucionar problemas de tiempo de ejecución](#Prevent-and-troubleshoot-runtime-issues)
  - [Diseñar una estrategia de manejo de excepciones](#Design-an-exception-handling-strategy)
  - [Probar una aplicación web](#Test-a-web-application)
  - [Depurar una aplicación de Azure](#Debug-an-Azure-application)
- [6. Diseñar e implementar seguridad](#6-Design-and-Implement-Security)
  - [Configurar autenticación](#Configure-authentication)
  - [Configurar y aplicar autorización](#Configure-and-apply-authorization)
  - [Diseñar e implementar autenticación basada en reclamaciones](#Design-and-implement-claims-based-authentication)
  - [Gestionar la integridad de los datos](#Manage-data-integrity)
  - [Implementar un sitio seguro](#Implement-a-secure-site)

# 1. Diseñar la arquitectura de la aplicación

**Peso: 15-20%**

## Planificar las capas de la aplicación

**Objetivos:**
- Planificar el acceso a datos
- planificar la separación de responsabilidades, el uso adecuado de modelos, vistas, controladores, componentes e inyección de dependencia de servicios
- elegir entre procesamiento del lado del cliente y del servidor
- diseñar para escalabilidad
- elegir entre ASP.NET Core y ASP.NET
- elegir cuándo usar bibliotecas estándar de .NET

**Referencias:**
- [Elegir entre ASP.NET 4.x y ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/choose-aspnet-framework?view=aspnetcore-2.2)

## Diseñar una aplicación distribuida

**Objetivos:**
- Diseñar una aplicación híbrida
- planificar la gestión de sesiones en un entorno distribuido
- planificar granjas web
- ejecutar servicios de Microsoft Azure en locales con Azure Pack
- habilitar el procesamiento diferido mediante funciones de Azure que incluyen colas, trabajos programados y bajo demanda, Azure Functions y Azure Web Jobs

**Referencias:**
- [Caché distribuida en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/distributed?view=aspnetcore-2.2) 

## Diseñar e implementar el ciclo de vida de Azure Web Apps

**Objetivos:**
- Identificar e implementar los eventos Start, Run y Stop
- programar eventos de aplicación en las aplicaciones
- configurar tareas de inicio, incluida la configuración de IIS, el grupo de aplicaciones y herramientas de terceros

**Referencias:**
- [Cómo configurar y ejecutar tareas de inicio para un servicio en la nube](https://docs.microsoft.com/en-us/azure/cloud-services/cloud-services-startup-tasks)
- [Tareas de inicio comunes de servicios en la nube](https://docs.microsoft.com/en-us/azure/cloud-services/cloud-services-startup-tasks-common)
- [Tareas de inicio de Windows Azure Parte 1](https://blogs.msdn.microsoft.com/cclayton/2012/05/17/windows-azure-start-up-tasks-part-1/)
- [Método RoleEntryPoint.OnStart](https://docs.microsoft.com/en-us/previous-versions/azure/reference/ee772851(v=azure.100))

## Configurar la gestión de estado

**Objetivos:**
- Elegir un mecanismo de gestión de estado, incluida la gestión de estado intraproceso, extraproceso y basada en Redis
- planificar la escalabilidad
- usar cookies o almacenamiento local para mantener el estado
- aplicar configuraciones en archivos web.config
- implementar estado sin sesiones, incluidas cadenas de consulta
- configurar middleware para habilitar el estado de sesión y de la aplicación en ASP.NET Core

**Referencias:**
- [Estado de sesión y de la aplicación en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/app-state?view=aspnetcore-2.2)
- 

## Diseñar una estrategia de caché

**Objetivos:**
- Implementar caché de salida de página y caché de datos
- crear perfiles de caché
- implementar caché HTTP
- implementar caché de Azure Redis
- planificar una estrategia de red de entrega de contenido (CDN), por ejemplo, Azure CDN

**Referencias:**
- [Caché de respuesta en ASP.NET Core](https://docs.microsoft.com/nb-no/aspnet/core/performance/caching/response?view=aspnetcore-2.2)
- [Comparar características de los productos de Azure CDN](https://docs.microsoft.com/en-us/azure/cdn/cdn-features)

## Diseñar e implementar una estrategia de WebSockets

**Objetivos:**
- Leer y escribir datos de cadena y binarios de forma asíncrona
- elegir una estrategia para la pérdida de conexión
- decidir cuándo usar WebSockets
- implementar SignalR
- habilitar funciones de WebSockets en una instancia de Azure Web App

**Referencias:**
- [WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
- [Introducción a ASP.NET Core SignalR](https://docs.microsoft.com/en-us/aspnet/core/signalr/introduction?view=aspnetcore-2.2)
- [Soporte de WebSockets en ASP.NET Core](https://docs.microsoft.com/nb-no/aspnet/core/fundamentals/websockets?view=aspnetcore-2.2)

## Diseñar una solución de gestión de configuración

**Objetivos:**
- Gestionar fuentes de configuración, incluidos archivos XML, JSON e INI
- gestionar variables de entorno
- implementar objetos Option
- implementar múltiples entornos mediante archivos y estructura jerárquica
- gestionar configuración sensible
- reaccionar a cambios de configuración en tiempo de ejecución
- implementar una fuente de configuración personalizada
- proteger la configuración mediante Azure Key Vault
- usar la herramienta Secret Manager durante el desarrollo para mantener los secretos fuera del código para los valores de configuración

**Referencias:**
- [Tutorial: Usar Azure Key Vault con una aplicación web de Azure en .NET](https://docs.microsoft.com/nb-no/azure/key-vault/tutorial-net-create-vault-azure-web-app)
- [Agregar Key Vault a su aplicación web usando Servicios conectados de Visual Studio](https://docs.microsoft.com/en-us/azure/key-vault/vs-key-vault-add-connected-service)
- [Almacenamiento seguro de secretos de la aplicación durante el desarrollo en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-2.2&tabs=windows)

## Interactuar con el entorno de alojamiento

**Objetivos:**
- Trabajar con el sistema de archivos usando proveedores de archivos
- trabajar con variables de entorno
- determinar las capacidades del entorno de alojamiento
- implementar componentes nativos, incluidos PInvoke y dependencias nativas para hosts que incluyen Linux y Windows
- usar alojamiento de ASP.NET en un servidor basado en Open Web Interface for .NET (OWIN)

**Referencias:**
- [Open Web Interface for .NET (OWIN) con ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/owin?view=aspnetcore-2.2)
- [Interoperabilidad nativa](https://docs.microsoft.com/nb-no/dotnet/standard/native-interop/index)
- [Proveedores de archivos en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/file-providers?view=aspnetcore-2.2)

## Componer una aplicación usando la canalización del marco de trabajo

**Objetivos:**
- Agregar módulos de procesamiento de solicitudes personalizados a la canalización
- agregar, eliminar y configurar servicios utilizados en la aplicación
- diseñar e implementar middleware
- diseñar para Kestrel, servidor web Http.sys e IIS
- diseñar e implementar filtros de inicio

**Referencias:**
- [Middleware en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-2.2)
- [Inicio de la aplicación en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup?view=aspnetcore-2.2)
- [Resolver la clase Startup de ASP.NET Core desde el contenedor DI](https://www.strathweb.com/2017/06/resolving-asp-net-core-startup-class-from-the-di-container/)

# 2. Diseñar la arquitectura de compilación y despliegue

**Peso: 10-15%**

## Diseñar una estrategia de compilación de artefactos para navegador

**Objetivos:**
- Diseñar una canalización de compilación de JavaScript usando Gulp, Grunt, npm y Bower
- diseñar una estrategia de compilación de artefactos usando Less, Sass y Font Awesome
- diseñar e implementar una estrategia de empaquetado y minificación para artefactos de navegador, incluidos JavaScript, CSS e imágenes

## Diseñar una estrategia de compilación para servidor

**Objetivos:**
- Gestionar dependencias de NuGet
- dirigir tiempos de ejecución, incluido .NET Framework completo, .NET Core y .NET Standard
- gestionar configuraciones de depuración y versión, incluidas opciones de compilación y optimización
- incluir o excluir archivos de la compilación
- gestionar fuentes de compilación, incluido contenido, recursos y archivos compartidos
- implementar metadatos para proyectos, incluida versión, notas de versión y descripciones
- definir otras opciones de compilación, incluidas xmlDoc y warningsAsErrors
- trabajar con archivos estáticos en ASP.NET Core

**Referencias:**
- [dotnet build](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-build)
- [Adiciones al formato csproj para .NET Core](https://docs.microsoft.com/en-us/dotnet/core/tools/csproj) 
- [Cómo generar documentación XML para CSPROJ con varios objetivos](https://stackoverflow.com/questions/47115877/how-to-generate-xml-documentation-for-csproj-with-multiple-targets)
- [Un mapa entre las propiedades de project.json y csproj](https://docs.microsoft.com/en-us/dotnet/core/tools/project-json-to-csproj)

## Diseñar una estrategia de publicación

**Objetivos:**
- Implementar la publicación de aplicaciones usando dotnet.exe
- gestionar opciones de publicación en csproj
- implementar herramientas adicionales
- implementar scripts prepublicación y postpublicación
- implementar compilación nativa
- publicar en una imagen de contenedor Docker

## Implementar una estrategia de despliegue en Azure

**Objetivos:**
- Desplegar Azure Web App usando modelos de despliegue admitidos que incluyen FTP, Kudu, Web Deploy y Asistente para publicar de Visual Studio
- aprovisionar recursos basados en ARM durante el despliegue de aplicaciones
- implementar entornos de despliegue, incluidos dev, test y prod en Azure
- usar slots de despliegue para sitios de ensayo
- desplegar en Azure Stack

**Referencias:**
- [Configurar entornos de ensayo en Azure App Service](https://docs.microsoft.com/nb-no/azure/app-service/deploy-staging-slots)

## Implementar una estrategia de despliegue en locales

**Objetivos:**
- Desplegar la aplicación en IIS usando Web Deploy, xcopy y Asistente para publicar de Visual Studio
- desplegar la aplicación en Windows Nano Server, desplegar la aplicación en IIS Hosted Web Core, desplegar la aplicación en el servidor web HTTP.sys
- desplegar la aplicación en Kestrel en Windows y Linux
- implementar proxy inverso a Kestrel usando IIS y Nginx

**Referencias:**
- [Implementación del servidor web HTTP.sys en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/httpsys?view=aspnetcore-2.2)
- [Implementación del servidor web Kestrel en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel?view=aspnetcore-2.2)
- [Alojar y desplegar ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/index?view=aspnetcore-2.2)
- [Alojar ASP.NET Core en Windows con IIS](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/?view=aspnetcore-2.2)
- [Alojar ASP.NET Core en Linux con Nginx](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/?view=aspnetcore-2.2)

# 3. Diseñar la experiencia de usuario

**Peso: 15-20%**

## Crear elementos de la interfaz de usuario para una aplicación web

**Objetivos:**
- Crear y aplicar estilos usando CSS
- estructurar y maquetar la interfaz de usuario usando HTML
- implementar contenido dinámico de página basado en un diseño

**Referencias:**
- [Pseudo-clases](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
- [Combinadores y listas de selectores](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Combinators_and_multiple_selectors)
- [¿Cuál es la diferencia entre :first-child y :first-of-type?](https://stackoverflow.com/questions/24657555/what-is-the-difference-between-first-child-and-first-of-type)

## Diseñar e implementar el comportamiento de la IU

**Objetivos:**
- Implementar validación del lado del cliente
- usar JavaScript para manipular el DOM
- extender objetos usando herencia prototípica
- usar AJAX para realizar actualizaciones parciales de página

**Referencias:**
- [Herencia en JavaScript](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Inheritance)
- [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
- [Ajax](https://api.jquery.com/category/ajax/)
- [¿Qué es JSONP y por qué se creó](https://stackoverflow.com/questions/2067472/what-is-jsonp-and-why-was-it-created)

## Diseñar la maquetación de la IU de una aplicación

**Objetivos:**
- Implementar vistas parciales y componentes de vista para reutilizar en diferentes áreas de la aplicación
- diseñar e implementar páginas usando Razor Pages
- diseñar e implementar diseños para proporcionar estructura visual
- definir y representar secciones de página opcionales y obligatorias
- crear y usar ayudantes de etiqueta y HTML para simplificar el marcado

**Referencias:**
- [Vistas en ASP.NET Core MVC](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/overview?view=aspnetcore-2.2)
- [Vistas parciales en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/partial?view=aspnetcore-2.2)
- [Ayudantes de etiqueta integrados en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/built-in/?view=aspnetcore-2.2)

## Planificar un diseño de IU responsivo

**Objetivos:**
- Planificar para aplicaciones que se ejecutan en múltiples dispositivos y resoluciones de pantalla
- usar consultas de medios y la cuadrícula responsiva de Bootstrap
- detectar características y capacidades del navegador
- crear una aplicación web que se ejecute en múltiples navegadores y dispositivos móviles
- habilitar experiencias consistentes entre navegadores con polyfills

**Referencias:**
- [Usar la etiqueta meta viewport para controlar el diseño en navegadores móviles](https://developer.mozilla.org/en-US/docs/Mozilla/Mobile/Viewport_meta_tag)
- [@media](https://developer.mozilla.org/en-US/docs/Web/CSS/@media)
- [Usar consultas de medios](https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries)
- [Atributo media de HTML <link>](https://www.w3schools.com/tags/att_link_media.asp)

## Planificar estrategia de IU móvil

**Objetivos:**
- Implementar elementos de IU específicos para móviles como entrada táctil, situaciones de ancho de banda bajo y cambios de orientación del dispositivo
- definir e implementar una estrategia para trabajar con navegadores móviles

**Referencias:**
- 

# 4. Desarrollar la experiencia de usuario

**Peso: 15-20%**

## Planificar la optimización para motores de búsqueda y la accesibilidad

**Objetivos:**
- Usar herramientas de análisis para analizar HTML
- proporcionar un sitemap XML y un archivo robots.txt para mejorar la indexación
- escribir marcado semántico para accesibilidad, por ejemplo, lectores de pantalla
- usar fragmentos enriquecidos para aumentar la visibilidad del contenido

**Referencias:**
- [Accesibilidad](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)

## Planificar e implementar globalización y localización

**Objetivos:**
- Planificar una estrategia de localización
- crear y aplicar recursos a la IU, incluidos recursos de JavaScript
- establecer culturas
- implementar localización y globalización del lado del servidor

**Referencias:**
- [Globalización y localización en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/localization?view=aspnetcore-2.2)
- [Globalización y localización en ASP.NET](https://docs.microsoft.com/en-us/previous-versions/c6zyy3s9%28v%3dvs.140%29)
- [Vista general de recursos de páginas web ASP.NET](https://docs.microsoft.com/en-us/previous-versions/ms227427(v=vs.140))
- [Cómo: Recopilar valores de recursos programáticamente](https://docs.microsoft.com/en-us/previous-versions/ms227982(v=vs.140))

## Diseñar e implementar controladores y acciones de MVC

**Objetivos:**
- Aplicar atributos de autorización, filtros que incluyen globales, de autenticación y anulables
- elegir e implementar códigos y respuestas de estado HTTP personalizados
- implementar resultados de acción
- implementar áreas de MVC
- implementar inyección de dependencias para servicios en controladores

**Referencias:**
- [Filtros en ASP.NET Core](https://docs.microsoft.com/nb-no/aspnet/core/mvc/controllers/filters?view=aspnetcore-2.2)
- [Formatear datos de respuesta en API web de ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/web-api/advanced/formatting?view=aspnetcore-2.2)
- [Tipos de valor devuelto de acción del controlador en API web de ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/web-api/action-return-types?view=aspnetcore-2.2)
- [Inyección de dependencias en controladores en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/dependency-injection?view=aspnetcore-2.2)

## Diseñar e implementar rutas

**Objetivos:**
- Definir una ruta para manejar un patrón de URL
- aplicar restricciones de ruta
- ignorar patrones de URL
- agregar parámetros de ruta personalizados
- definir áreas
- definir rutas que interoperan con marcos de aplicaciones de una sola página como Angular

**Referencias:**
- [Enrutamiento en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-2.2)
- [Enrutamiento a acciones de controlador en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/routing?view=aspnetcore-2.2)

## Controlar el comportamiento de la aplicación usando puntos de extensibilidad de MVC

**Objetivos:**
- Crear middleware personalizado e inyectarlo en la canalización
- implementar filtros de MVC y fábricas de controladores
- controlar el comportamiento de la aplicación usando resultados de acción, enlazadores de modelos y controladores de ruta
- inyectar servicios en una vista

**Referencias:**
- [Escribir middleware personalizado de ASP.NET Core](https://docs.microsoft.com/nb-no/aspnet/core/fundamentals/middleware/write?view=aspnetcore-2.2)
- [Ejemplo de middleware personalizado de ASP.NET Core](https://devblogs.microsoft.com/dotnet/custom-asp-net-core-middleware-example/) 
- [Inyección de dependencias en vistas en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/dependency-injection?view=aspnetcore-2.2)
- [Filtros en ASP.NET Core](https://docs.microsoft.com/nb-no/aspnet/core/mvc/controllers/filters?view=aspnetcore-2.2)

## Diseñar e implementar serialización y enlazado de modelos

**Objetivos:**
- Serializar modelos y datos usando formatos de serialización admitidos, incluidos JSON, XML, protobuf y WCF/SOAP
- implementar enlazado de modelos y propiedades, incluido enlazado personalizado y validación de modelos
- implementar comunicación WebSockets en MVC
- implementar carga de archivos y datos multipart
- usar AutoRest para construir clientes

**Referencias:**
- [Clase SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute?view=netcore-2.2)
- [Serialización XML y SOAP](https://docs.microsoft.com/en-us/dotnet/standard/serialization/xml-and-soap-serialization?view=netframework-4.8)
- [Enlazado de modelos en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/mvc/models/model-binding?view=aspnetcore-2.2)
- [Soporte de WebSockets en ASP.NET Core](https://docs.microsoft.com/nb-no/aspnet/core/fundamentals/websockets?view=aspnetcore-2.2)

# 5. Solucionar problemas y depurar aplicaciones web

**Peso: 20-25%**

## Prevenir y solucionar problemas de tiempo de ejecución

**Objetivos:**
- Solucionar problemas de rendimiento, seguridad y errores
- implementar seguimiento, registro y depuración, incluido IntelliTrace
- habilitar y configurar el monitoreo de estado, incluido el Monitor de rendimiento
- configurar y usar telemetría de tiempo de ejecución de App Insights

**Referencias:**
- [Rastrear el flujo de una aplicación de servicios en la nube con Azure Diagnostics](https://docs.microsoft.com/en-us/azure/cloud-services/cloud-services-dotnet-diagnostics-trace-flow)
- 

## Diseñar una estrategia de manejo de excepciones

**Objetivos:**
- Manejar excepciones a través de múltiples capas
- usar middleware de MVC para configurar el manejo de errores
- usar diferentes estrategias de manejo de excepciones para diferentes entornos
- crear y mostrar páginas de error personalizadas
- configurar una canalización personalizada para el manejo de errores
- manejar excepciones de primera oportunidad
- configurar y usar App Insights
- registrar excepciones de la aplicación

## Probar una aplicación web

**Objetivos:**
- Crear y ejecutar pruebas unitarias, por ejemplo, usar la clase Assert, crear simulacros (mocks) y stubs
- crear y ejecutar pruebas web, incluido el uso de Browser Link
- depurar una aplicación web en múltiples navegadores y emuladores móviles
- usar Azure DevTest Labs
- usar Visual Studio Team Services

**Referencias:**
- [Usar Azure DevTest Labs para entornos de prueba de VM y PaaS](https://docs.microsoft.com/en-us/azure/lab-services/devtest-lab-test-env)
- [Pruebas unitarias de C# en .NET Core usando dotnet test y xUnit](https://docs.microsoft.com/nb-no/dotnet/core/testing/unit-testing-with-dotnet-test?toc=%2Faspnet%2Fcore%2Ftoc.json&bc=%2Faspnet%2Fcore%2Fbreadcrumb%2Ftoc.json&view=aspnetcore-2.2)

## Depurar una aplicación de Azure

**Objetivos:**
- Recopilar información diagnóstica usando Azure App Insights
- elegir tipos de registro, por ejemplo, registros de eventos, contadores de rendimiento y volcados de memoria
- transmitir registros directamente a Visual Studio desde un sitio desplegado
- depurar una aplicación de Azure usando Visual Studio y depuración remota
- interactuar directamente con sitios web remotos de Azure usando Explorador de servidores

**Referencias:**
- [Solucionar problemas de una aplicación en Azure App Service usando Visual Studio](https://docs.microsoft.com/nb-no/azure/app-service/troubleshoot-dotnet-visual-studio)
- [Enumeración LogLevel](https://docs.microsoft.com/en-us/previous-versions/azure/reference/ee773154(v=azure.100))
- [Esquema de configuración de Azure Diagnostics 1.3 y posteriores](https://docs.microsoft.com/nb-no/azure/azure-monitor/platform/diagnostics-extension-schema-1dot3)
- 

# 6. Diseñar e implementar seguridad

**Peso: 15-20%**

## Configurar autenticación

**Objetivos:**
- Autenticar usuarios
- hacer cumplir la configuración de autenticación
- implementar ASP.NET Core Identity
- habilitar Facebook, Google y otros proveedores externos
- implementar confirmación de cuenta, recuperación de contraseña y autenticación multifactor
- realizar autenticación usando Azure Active Directory, Azure AD B2C, Azure AD B2B y Microsoft Identity; gestionar la sesión del usuario usando cookies
- obtener tokens de acceso usando Microsoft Authentication Library (MSAL)

**Referencias:**
- [Introducción a Identity en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-2.2&tabs=visual-studio)
- [Configurar ASP.NET Core Identity](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity-configuration?view=aspnetcore-2.2)
- [Autenticación de Facebook, Google y proveedores externos en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/social/?view=aspnetcore-2.2&tabs=visual-studio)
- [Confirmación de cuenta y recuperación de contraseña en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/accconfirm?view=aspnetcore-2.2&tabs=visual-studio)
- [Azure Active Directory con ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/azure-active-directory/?view=aspnetcore-2.2)
- [Tutorial: Habilitar que sus aplicaciones web inicien sesión de usuarios y llamen a APIs con la plataforma de identidad de Microsoft para desarrolladores](https://azure.microsoft.com/en-us/resources/samples/active-directory-aspnetcore-webapp-openidconnect-v2/)
- [Azure AD con ASP.NET Core 2.0](https://www.c-sharpcorner.com/article/azure-ad-with-asp-net-core-2-0/)
- [Autenticación de Azure AD en APIs de ASP.NET Core parte 1: Configuración básica, comprobación de ámbitos, creación de un cliente de prueba](https://joonasw.net/view/azure-ad-authentication-aspnet-core-api-part-1)
- 

## Configurar y aplicar autorización

**Objetivos:**
- Crear roles
- autorizar roles programáticamente
- configurar y trabajar con UserStores personalizados usando middleware
- configurar controladores y acciones para participar en la autorización

**Referencias:**
- [Convenciones de autorización de Razor Pages en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/razor-pages-authorization?view=aspnetcore-2.2)
- [Autorización simple en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/simple?view=aspnetcore-2.2)
- [Autorización basada en roles en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/roles?view=aspnetcore-2.2)

## Diseñar e implementar autenticación basada en reclamaciones

**Objetivos:**
- Realizar autenticación y autorización usando tokens que incluyen OpenID, OAuth, JWT, SAML, tokens portadores, etc.

**Referencias:**
- [Autorización basada en reclamaciones en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/claims?view=aspnetcore-2.2)
- [Autorización basada en políticas en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/policies?view=aspnetcore-2.2)

## Gestionar la integridad de los datos

**Objetivos:**
- Aplicar cifrado a los datos de la aplicación
- aplicar cifrado a las secciones de configuración de una aplicación
- firmar datos de la aplicación para evitar modificaciones
- proteger datos usando Azure Key Vault
- implementar cifrado para la protección de datos usando las APIs de protección de datos en tránsito y en reposo

**Referencias:**
- [Tutorial: Usar Azure Key Vault con una aplicación web de Azure en .NET](https://docs.microsoft.com/nb-no/azure/key-vault/tutorial-net-create-vault-azure-web-app)
- [Introducción a las APIs de protección de datos en ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/data-protection/using-data-protection?view=aspnetcore-2.2)

## Implementar un sitio seguro

**Objetivos:**
- Asegurar la comunicación aplicando certificados SSL
- requerir SSL para todas las solicitudes
- habilitar alojamiento SSL en el entorno de desarrollo
- implementar SSL usando equilibradores de carga de Azure
- salarear y hashear contraseñas para almacenamiento
- usar codificación HTML para prevenir ataques de secuencias de comandos entre sitios (Biblioteca ANTI-XSS)
- implementar validación diferida y manejar solicitudes no validadas, por ejemplo, formularios, cadenas de consulta y URL
- prevenir ataques de inyección de SQL parametrizando consultas
- prevenir falsificaciones de solicitud entre sitios (XSRF)
- usar Azure Security Center para supervisar recursos de Azure
- implementar Cross Origin Resource Sharing (CORS)
- implementar protección contra ataques de redirección abierta

**Referencias:**
- [Método HttpServerUtility.HtmlEncode](https://docs.microsoft.com/en-us/dotnet/api/system.web.httpserverutility.htmlencode?view=netframework-4.8&viewFallbackFrom=netcore-2.2)
- [Prevenir secuencias de comandos entre sitios (XSS) en ASP.NET Core](https://docs.microsoft.com/nb-no/aspnet/core/security/cross-site-scripting?view=aspnetcore-2.2)
- [Habilitar solicitudes entre orígenes (CORS) en ASP.NET Core](https://docs.microsoft.com/nb-no/aspnet/core/security/cors?view=aspnetcore-2.2)
