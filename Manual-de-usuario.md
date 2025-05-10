# Introducción

Bienvenido al manual de usuario de **GreenMetrics**, una herramienta diseñada para automatizar la generación de informes relacionados con la sostenibilidad ambiental en las universidades, específicamente para cumplir con los requisitos del **UI GreenMetric World University Ranking.**
GreenMetrics facilita y optimiza el proceso de recopilación y análisis de datos, permitiendo a los usuarios generar informes sobre indicadores clave de sostenibilidad de manera rápida y eficiente. Esta aplicación está destinada a usuarios de las universidades que necesitan preparar informes para evaluar su nivel de compromiso con la sostenibilidad, ahorrando tiempo y reduciendo errores al automatizar tareas que anteriormente se realizaban de forma manual.

Este manual proporciona una guía paso a paso para utilizar **GreenMetrics**, desde la selección del informe hasta la visualización de los resultados. Encontrarás instrucciones detalladas para ingresar los parámetros necesarios, generar informes y explorar las funcionalidades avanzadas de la aplicación. 

## Índice:
- [Login](Login)
- [Registrarse](Registrarse)
- [Página principal](Página-principal)
  * [Barra de navegación](Barra-de-navegación)
    * [Perfil](Perfil)
      * [Perfil de administrador](Perfil-de-administrador)
      * [Perfil de usuario](Perfil-de-usuario)
      * [Perfil visitante](Perfil-visitante)
    * [Ajustes](Ajustes)
    * [Manual](Manual)
    * [Cerrar sesión](Cerrar-sesión)
  * [Informes](Informes)
    * [Informe Annual Operation Maintenance Percentage (1_19)](Informe-Annual-Operation-Maintenance-Percentage-(1_19))
    * [Number of Courses on Environment and Sustainability (6_1)](Number-of-Courses-on-Environment-and-Sustainability-(6_1))
      * [Realizar una búsqueda](Realizar-una-búsqueda)
      * [Descargar datos nuevos](Descargar-datos-nuevos)
      * [Descargar informe](Descargar-informe)
    * [Total number of courses or modules offered (6_2)](Total-number-of-courses-or-modules-offered-(6_2))
    * [Ratio of sustainability courses to total courses/subjects (6_3)](Ratio-of-sustainability-courses-to-total-courses/subjects-(6_3))
    * [Total Research Funds Dedicated to Sustainability Research (in US Dollars) (6_4)](Total-Research-Funds-Dedicated-to-Sustainability-Research-(in-US-Dollars)-(6_4))
    * [Number of Scholarly Publications on Sustainability (6_7)](Number-of-Scholarly-Publications-on-Sustainability-(6_7))
    * [Number of Events on Environment and Sustainability(6_8)](Number-of-Events-on-Environment-and-Sustainability-(6_8))
  * [Tipos de interfaces](Tipos-de-interfaces)
    * [Datos de la API](Datos-de-la-API)
    * [Página que solicita años](Página-que-solicita-años)
    * [Página que solicita un rango de años](Página-que-solicita-un-rango-de-años)
    
***

# Login
En esta ventana, el usuario debe introducir sus credenciales para acceder a la aplicación. Existen dos opciones para iniciar sesión:

1. **Iniciar sesión con Google**: Se puede seleccionar la opción "Iniciar sesión con Google", lo que permitirá autenticar al usuario mediante su cuenta de Google.

2. **Iniciar sesión con credenciales propias**: Si el usuario se ha registrado previamente, puede acceder introduciendo su correo electrónico y contraseña. En caso de que alguno de los datos ingresados sea incorrecto, se mostrará una notificación genérica informando que los datos son incorrectos. Si las credenciales son correctas nos llevará a la página principal.

Si el usuario aún no está registrado, puede hacerlo seleccionando la opción "[Crear una cuenta aquí](#Registrarse)".

Además, se ofrece la posibilidad de continuar sin iniciar sesión, mediante la opción "Continuar sin iniciar sesión".

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/login.jpg]] | [[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/error_login.jpg]] |
|:--:|:--:|
| **Página de inicio de sesión** | **Error al iniciar sesión** |



# Registrarse

Después de seleccionar la opción "Crear una cuenta aquí", se mostrará una ventana de registro en la que el usuario debe completar los siguientes campos:
* Nombre de usuario
* Correo electrónico
* Contraseña
* Repetir la contraseña

Para garantizar un nivel adecuado de seguridad, la contraseña debe cumplir con los siguientes requisitos:

* Contener al menos una letra mayúscula
* Contener al menos una letra minúscula
* Incluir al menos un número
* Tener una **longitud mínima de ocho caracteres**

La contraseña debe introducirse dos veces para verificar que ha sido escrita correctamente y coincide con la intención del usuario.

Si todos los campos del formulario se completan de forma válida, el sistema redirigirá automáticamente a la ventana de **inicio de sesión [Login](#Login)**. En caso de que alguno de los valores sea incorrecto o no cumpla los requisitos, se mostrarán mensajes de error informativos indicando el problema.
|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/register.jpg]] | [[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/error_register.jpg]] |
|:--:|:--:|
| **Página de registro** | **Mensaje de error** |

# Página principal
En la parte superior de la página se encuentra la [barra de navegación](##Barra-de-navegación), que es común a todas las interfaces de la aplicación. Esta barra permite al usuario acceder fácilmente a las distintas secciones del sistema.

Los [informes](##informes) disponibles están organizados en función de su categoría, y al pasar el cursor sobre cada una de ellas, se despliega un listado con todos los informes asociados. Los informes que ya han sido implementados se destacan visualmente mediante el uso de **negrita**, lo que permite al usuario identificar rápidamente cuáles están disponibles para su consulta y cuáles aún no han sido implementados.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/pagina_principal.jpg]]|
|:--:|
| **Página principal** | 

## Barra de navegación

En la barra de navegación se encuentra un menú desplegable representado por el icono "≡", que ofrece las siguientes opciones:

* [**Perfil**](###Perfil): Muestra los datos del usuario, como el nombre de usuario y la dirección de correo electrónico. También permite al usuario cambiar su contraseña. Además, las opciones disponibles en esta sección pueden variar según el rol asignado al usuario.
* [**Ajustes**](###Ajustes): Ofrece la posibilidad de modificar el idioma de la aplicación, ajustar el tamaño de la letra y activar el modo de daltonismo para facilitar la accesibilidad.
* [**Manual**](###Manual): Redirige al usuario al manual correspondiente de la interfaz actual, proporcionando documentación adicional sobre el uso de la aplicación.
* [**Cerrar sesión**](###Cerrar-sesión): Permite al usuario finalizar su sesión y salir de la aplicación de manera segura.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/barra_navegacion.jpg]]|
|:--:|
| **Barra de navegación** | 


### Perfil
Esta interfaz tiene distintos parámetros en funcion del rol del usuario:
* Administrador
* Usuario
* Visitante

Tanto la interfaz de perfil del administrador como la del usuario, tienen en común que permiten modificar el nombre de usuario, el correo electrónico y la contraseña. 

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/perfil_administrador.jpg]] | [[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/error_register.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/error_register.jpg]] |
|:--:|:--:|:--:|
| **Perfil administrador** | **Perfil usuario** |**Perfil visitante** |

#### Perfil administrador 
Además de permitir la modificación de los datos de la cuenta, la funcionalidad de gestión de perfiles ofrece las siguientes opciones:

* **Añadir nuevos administradores**: Los administradores tienen la capacidad de añadir nuevos usuarios con permisos de administración, permitiendo la expansión controlada de roles administrativos.
* **Eliminar administradores**: Esta opción permite cambiar el rol de un administrador a usuario regular. Sin embargo, esta acción está restringida exclusivamente al superadministrador, con el objetivo de evitar que se elimine al **superadministrador** y para prevenir que otros administradores degraden indiscriminadamente el rol de otros administradores.

Para llevar a cabo estos cambios, es necesario ingresar el correo electrónico del usuario cuyo rol se desea modificar, así como designar el nuevo rol correspondiente. En caso de que un administrador intente cambiar el rol de otro administrador sin ser superadministrador, el sistema mostrará un mensaje de error, asegurando la integridad y el control de los permisos.

Para que los cambios se guarden es necesario pulsar el botón "Cambiar rol", en caso de dar al botón "Cancelar" los cambios no se guardarán.


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/cambiar_rol.jpg]]|
|:--:|
| **Página de cambio de rol** | 

#### Perfil usuario
Permite la modificación de los datos de la cuenta:
* Nombre de usuario
* Correo electrónico
* Contraseña

La contraseña debe cumplir con los siguientes requisitos:
* Contener al menos una letra mayúscula
* Contener al menos una letra minúscula
* Incluir al menos un número
* Tener una **longitud mínima de ocho caracteres**

La contraseña debe introducirse dos veces para verificar que ha sido escrita correctamente y coincide con la intención del usuario.

Para que los cambios se guarden es necesario pulsar el botón "Actualizar perfil", en caso de dar al botón "Cancelar" los cambios no se guardarán.

#### Perfil visitante
En este caso, como el usuario no ha iniciado sesión, el usuario puede iniciar sesión o crear una cuenta.

### Ajustes
El usuario tiene la posibilidad de modificar diversos parámetros de la interfaz a través de la sección de **Ajustes**. Entre las opciones disponibles se incluyen:

* **Idioma**: El usuario puede seleccionar entre **inglés** o **español** como idioma de la aplicación, adaptando la interfaz según su preferencia.
* **Tamaño de letra**: Se puede ajustar el tamaño de la letra, permitiendo hacerla más grande o más pequeña según las necesidades del usuario.
* **Modo Daltonismo**: La aplicación ofrece una opción para cambiar los colores de la interfaz, adaptándolos a un esquema que facilita la visualización para personas con dificultades de percepción cromática.

Cuando el usuario realiza los ajustes deseados, puede hacer clic en el botón "**Guardar cambios**" para que las modificaciones se apliquen. En caso de no desear guardar los cambios, puede seleccionar el botón "**Volver atrás**", lo que descartará las modificaciones y regresará a la [página principal](#Página-principal) sin efectuar ningún cambio.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/ajustes.jpg]]|
|:--:|
| **Página de ajustes** | 

### Manual
Si se selecciona se redirige al usuario automáticamente a la sección del manual correspondiente a la interfaz en la que se encuentra. De esta manera, se facilita el acceso a la documentación específica de cada sección de la aplicación, mejorando la experiencia del usuario y optimizando el tiempo de navegación.

### Cerrar sesión
Cierra la sesión actual y redirige a la página de [login](#login). Una vez en la página de login, nos muestra un mensaje indicando que la sesión se cerró de manera correcta.

## Informes
A continuación se contará en detalle las diferentes páginas que se muestran para los distintos informes.

### Informe Annual Operation Maintenance Percentage (1_19)
Este informe recoge y organiza información sobre las **actividades de mantenimiento realizadas en los edificios de la Universidad de Burgos (UBU)**, obtenida automáticamente a partir de las licitaciones publicadas en su portal de contratación. El sistema analiza cada anuncio, extrae los datos clave —como el tipo de contrato, el tipo de mantenimiento, el número de expediente y el enlace a la fuente original— y los presenta en un documento estructurado en formato Word y PDF.

> _Para generar este informe,  el usuario debe pulsar el botón "**Descargar informe**". A continuación,  se mostrará una nueva página destinada a la [configuración de la API](###Datos-de-la-API), donde deberá introducir los datos necesarios para completar el proceso de generación del informe._

### Number of Courses on Environment and Sustainability (6_1)
Este informe tiene como objetivo evaluar la **sostenibilidad de las guías docentes de la Universidad de Burgos (UBU)**. Se realiza un análisis de las guías docentes, identificando aquellas que incluyen contenidos, enfoques o actividades relacionados con la sostenibilidad ambiental, social y económica, y aquellas que no presentan tales elementos.

La página de este informe presenta tres opciones, las cuáles se desglosan a continuación:

#### Realizar una búsqueda
Esta página permite realizar consultas a la base de datos que contiene la información de las guías docentes que han sido descargadas y procesadas previamente.

> Lo primero que debe hacerse es seleccionar el año para el cual se desea realizar la consulta. Si el año no aparece en la lista, significa que no se han descargado datos para ese período, por lo que será necesario proceder a la descarga de los mismos. Esta operación está detallada en el apartado [Descargar datos nuevos](####Descargar-datos-nuevos). 

> Una vez seleccionado el año, aparecerán varias opciones de filtrado:
> * **Código asignatura**: Permite realizar una búsqueda por el código de la asignatura, ya sea introduciendo el código completo o una parte del mismo.
> * **Tipo de programa**: Facilita el filtrado por grados o másteres.
> * **Modalidad**: Permite seleccionar entre modalidad online o presencial.

> Si se desea ver todas las asignaturas disponibles para el año seleccionado, simplemente se deben dejar los campos de filtrado en blanco. Para aplicar los filtros seleccionados, basta con hacer clic en "Filtrar", y se mostrará una tabla con los datos correspondientes.

> En caso de que se quiera modificar las columnas visibles, se debe hacer clic en el botón "Seleccionar columnas". Esto abrirá un listado en el que se podrán elegir las columnas que se desean mostrar, y luego hacer clic en "Aceptar". De manera predeterminada, siempre se mostrarán las columnas de "Año", "Código de asignatura", "Sostenibilidad" y "Nombre del archivo".

#### Descargar datos nuevos
Esta página permite descargar datos nuevos. Lo primero que se nos pedirá será introducir un año y seleccionar si deseamos obtener los datos para máster, grado o ambos.

> Al pulsar el botón **"Aceptar"**, comenzará el proceso de descarga, cuyo progreso se mostrará en una ventana emergente.

> Una vez finalizada la descarga, será necesario introducir los datos de configuración de la API (ver  [configuración de la API](###Datos-de-la-API)).

#### Descargar informe
Esta página permite generar un informe a partir de los datos que hayan sido previamente descargados (ver el apartado [Descargar datos nuevos](####Descargar-datos-nuevos)). 

> Al acceder, se mostrará una página donde se deberá seleccionar un rango de años (ver [Página que solicita años](###Página-que-solicita-años). Una vez seleccionados los años deseados, al hacer clic en el botón **"Descargar informe"**, se generará automáticamente el informe correspondiente a ese período.


### Total number of courses or modules offered (6_2)
Este informe recoge automáticamente el **número total de asignaturas o cursos ofertados por la Universidad de Burgos (UBU) en un año determinado**, tanto de grados como de másteres oficiales. Los datos se extraen de una base de datos generada previamente a partir de las [guías docentes](####Descargar-datos-nuevos) disponibles en la web oficial de la UBU. **En caso de que falte información** para alguno de los programas, **el sistema  descargará automáticamente las guías necesarias** antes de generar el informe.

> _Para generar este informe,  el usuario debe pulsar el botón "**Descargar informe**". A continuación,  se mostrará una nueva página donde deberá seleccionar el curso académico del que desea generar el informe y pulsar el botón "**Descargar informe**". En el caso de que no este disponible el año del cuál se desea generar el informe, será necesario descargar los datos previamente; como se indica en el apartado [Descargar datos nuevos](####Descargar-datos-nuevos)._


### Ratio of sustainability courses to total courses/subjects (6_3)
Este informe calcula automáticamente el **ratio de asignaturas sostenibles frente al total de cursos ofertados por la Universidad de Burgos (UBU) en un año determinado**, tanto de grados como de másteres oficiales. Los datos se extraen de una base de datos generada previamente a partir de las [guías docentes](https://github.com/Lorenah2022/GreenMetrics/wiki/Manual-de-usuario/_edit####Descargar-datos-nuevos) disponibles en la web oficial de la UBU.

El sistema calcula el porcentaje de asignaturas sostenibles en relación con el total de asignaturas ofertadas para los programas de grado y máster, y presenta esta información en un informe detallado. 

**En caso de que falten datos** para alguno de los programas académicos, el sistema **descargará y procesará automáticamente los datos faltantes** correspondientes antes de continuar con la generación del informe. Todo el proceso está diseñado para ser lo más autónomo posible, facilitando así la actualización anual del informe con un mínimo de intervención manual.

> _Para generar este informe,  el usuario debe pulsar el botón "**Descargar informe**". A continuación,  se mostrará una nueva página donde deberá seleccionar el curso académico del que desea generar el informe y pulsar el botón "**Descargar informe**". En el caso de que no este disponible el año del cuál se desea generar el informe, será necesario descargar los datos previamente; como se indica en el apartado [Descargar datos nuevos](####Descargar-datos-nuevos)._

### Total Research Funds Dedicated to Sustainability Research (in US Dollars) (6_4)
Este informe **calcula automáticamente los fondos destinados a investigación sostenible por la Universidad de Burgos (UBU)**. Los datos necesarios para este cálculo se extraen de un archivo Excel que contiene información sobre las asignaciones económicas para proyectos de investigación. El sistema identifica las partidas correspondientes a proyectos sostenibles y calcula el total de fondos en dólares estadounidenses (US dollars) destinados a dichos proyectos.

> _Para generar este informe, el usuario debe cargar el archivo Excel que contiene la información sobre las asignaciones económicas destinadas a proyectos de investigación. Para ello, debe hacer clic en el botón "Subir su fichero Excel". En la siguiente página, se mostrará el nombre del archivo que se va a cargar, permitiendo al usuario modificarlo en caso de que no haya seleccionado el archivo correcto. Al hacer clic en el botón "Aceptar", el sistema redirigirá al usuario a la página [de configuración de la API](###Datos de la API) para continuar con el proceso._

### Number of Scholarly Publications on Sustainability (6_7)
Este informe calcula automáticamente el **número de publicaciones académicas relacionadas con la sostenibilidad realizadas por la Universidad de Burgos (UBU)**. Los datos necesarios para este cálculo se extraen de una consulta automatizada realizada a Google Scholar. 

> _Para generar este informe,  el usuario debe pulsar el botón "**Descargar informe**". A continuación de escribir un rango de tres años (como se detalla en el [apartado](###Página-que-solicita-un-rango-de-años)).


### Number of Events on Environment and Sustainability(6_8)
Este informe calcula automáticamente el **número de eventos relacionados con la sostenibilidad organizados por la Universidad de Burgos (UBU)**. Los datos necesarios para este cálculo se extraen de documentos de Word (.docx) que contienen información sobre actividades académicas, como conferencias, talleres y entrenamientos prácticos. 

> _Para generar este informe, el usuario debe pulsar el botón "**Descargar informe**".  A continuación de escribir un rango de tres años (como se detalla en el [apartado](###Página-que-solicita-un-rango-de-años)). Al hacer clic en el botón "Descargar informe", el sistema redirigirá al usuario a la página [de configuración de la API](###Datos de la API) para continuar con el proceso._

### Datos de la API
En esta ventana se solicitan los datos necesarios para la configuración de la API que se desea utilizar. Esta funcionalidad permite al usuario emplear su propia API personalizada. En caso de no disponer de una API propia o de no desear modificar la configuración predeterminada, se utilizará automáticamente una API preconfigurada por el sistema. Para ello, es suficiente con dejar todos los campos vacíos.

Si el usuario desea configurar una API distinta, deberá proporcionar los siguientes parámetros:

* **Base URL**: dirección base del servicio API.
* **API Key**: clave de autenticación para acceder a la API.
* **Modelo**: nombre o identificador del modelo que se desea utilizar dentro del servicio.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/datos_ia.jpg]]|
|:--:|
| **Página de configuración API** | 


### Página que solicita años
En este caso, se muestra una página que incluye un menú desplegable con los años disponibles en la base de datos. El usuario debe seleccionar el año correspondiente para generar el informe. En caso de que el año deseado no figure en el listado del desplegable, será necesario descargar previamente los datos asociados a ese año para poder utilizarlo en el informe.


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/descargar_informe.jpg]]|
|:--:|
| **Página que solicita un curso académico** | 

### Página que solicita un rango de años
En este caso, se muestra una página en la que el usuario debe introducir un rango de años, siguiendo el formato especificado por la interfaz. 

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/descargar_informe2.jpg]]|
|:--:|
| **Página que solicita un rango de años** | 













