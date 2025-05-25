# Introducción

Bienvenido al manual de usuario de **GreenMetrics**, una herramienta diseñada para automatizar la generación de informes relacionados con la sostenibilidad ambiental en las universidades, específicamente para cumplir con los requisitos del **UI GreenMetric World University Ranking.**
GreenMetrics facilita y optimiza el proceso de recopilación y análisis de datos, permitiendo a los usuarios generar informes sobre indicadores clave de sostenibilidad de manera rápida y eficiente. Esta aplicación está destinada a usuarios de las universidades que necesitan preparar informes para evaluar su nivel de compromiso con la sostenibilidad, ahorrando tiempo y reduciendo errores al automatizar tareas que anteriormente se realizaban de forma manual.

Este manual proporciona una guía paso a paso para utilizar **GreenMetrics**, desde la selección del informe hasta la visualización de los resultados. Encontrarás instrucciones detalladas para ingresar los parámetros necesarios, generar informes y explorar las funcionalidades avanzadas de la aplicación. 

Si lo prefiere puede ver el videotutorial en el siguiente [enlace.](https://youtu.be/wxutHaGzC84)

Si  prefiere una explicación más extensa, consulte el videotutorial en el siguiente [enlace.](https://youtu.be/cm8XQjadDGE)
## Índice:
- [Login](#login)
- [Registrarse](#registrarse)
- [Página principal](#p%C3%A1gina-principal)
  * [Barra de navegación](#barra-de-navegaci%C3%B3n)
    * [Perfil](#perfil)
      * [Perfil de administrador](#perfil-de-administrador)
      * [Perfil de usuario](#perfil-de-usuario)
      * [Perfil visitante](#perfil-visitante)
    * [Ajustes](#ajustes)
    * [Manual](#manual)
    * [Cerrar sesión](#cerrar-sesi%C3%B3n)
  * [Informes](#informes)
    * [Annual Operation Maintenance Percentage (1_19)](#annual-operation-maintenance-percentage-(1_19))
    * [Number of Courses on Environment and Sustainability (6_1)](#number-of-courses-on-environment-and-sustainability-(6_1))
      * [Realizar una búsqueda](#realizar-una-búsqueda)
      * [Descargar datos nuevos](#descargar-datos-nuevos)
      * [Descargar informe](#descargar-informe)
    * [Total number of courses or modules offered (6_2)](#total-number-of-courses-or-modules-offered-(6_2))
    * [Ratio of sustainability courses to total courses/subjects (6_3)](#ratio-of-sustainability-courses-to-total-courses/subjects-(6_3))
    * [Total Research Funds Dedicated to Sustainability Research (in US Dollars) (6_4)](#total-research-funds-dedicated-to-sustainability-research-(in-us-dollars)-(6_4))
    * [Number of Scholarly Publications on Sustainability (6_7)](#number-of-scholarly-publications-on-sustainability-(6_7))
    * [Number of Events on Environment and Sustainability(6_8)](#number-of-events-on-environment-and-sustainability-(6_8))
  * [Tipos de interfaces](#tipos-de-interfaces)
    * [Datos de la API](#datos-de-la-api)
    * [Página que solicita años](#p%C3%A1gina-que-solicita-a%C3%B1os)
    * [Página que solicita un rango de años](#p%C3%A1gina-que-solicita-un-rango-de-a%C3%B1os)
    
***


# Login
En esta ventana, el usuario debe introducir sus credenciales para acceder a la aplicación. Existen dos opciones para iniciar sesión:

1. **Iniciar sesión con Google**: Se puede seleccionar la opción "Iniciar sesión con Google", lo que permitirá autenticar al usuario mediante su cuenta de Google.

2. **Iniciar sesión con credenciales propias**: Si el usuario se ha registrado previamente, puede acceder introduciendo su correo electrónico y contraseña. En caso de que alguno de los datos sea incorrecto, se mostrará una notificación informando que datos son incorrectos. Si las credenciales son correctas nos llevará a la página principal.

Si el usuario aún no está registrado, puede hacerlo seleccionando la opción "[Crear una cuenta aquí](#Registrarse)".

Además, se ofrece la posibilidad de continuar sin iniciar sesión, mediante la opción "Continuar sin iniciar sesión".

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/login.jpg]] | [[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/error_login.jpg]] |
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
|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/register.jpg]] | [[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/error_register.jpg]] |
|:--:|:--:|
| **Página de registro** | **Mensaje de error** |

# Página principal
En la parte superior de la página se encuentra la [barra de navegación](#barra-de-navegaci%C3%B3n), que es común a todas las interfaces de la aplicación. Esta barra permite al usuario acceder fácilmente a las distintas secciones del sistema.

Los [informes](#informes) disponibles están organizados en función de su categoría, y al pasar el cursor sobre cada una de ellas, se despliega un listado con todos los informes asociados. Los informes que ya han sido implementados se destacan visualmente mediante el uso de **negrita**, lo que permite al usuario identificar rápidamente cuáles están disponibles para su consulta y cuáles aún no han sido implementados.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/pagina_principal.jpg]]|
|:--:|
| **Página principal** | 

## Barra de navegación

En la barra de navegación se encuentra un menú desplegable representado por el icono "≡", que ofrece las siguientes opciones:

* [**Perfil**](#perfil): Muestra los datos del usuario, como el nombre de usuario y la dirección de correo electrónico. También permite al usuario cambiar su contraseña. Además, las opciones disponibles en esta sección pueden variar según el rol asignado al usuario.
* [**Ajustes**](#ajustes): Ofrece la posibilidad de modificar el idioma de la aplicación, ajustar el tamaño de la letra y activar el modo de daltonismo para facilitar la accesibilidad.
* [**Manual**](#manual): Redirige al usuario al manual correspondiente de la interfaz actual, proporcionando documentación adicional sobre el uso de la aplicación.
* [**Cerrar sesión**](#cerrar-sesi%C3%B3n): Permite al usuario finalizar su sesión y salir de la aplicación de manera segura.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/barra_navegacion.jpg]]|
|:--:|
| **Barra de navegación** | 


### Perfil
Esta interfaz tiene distintos parámetros en funcion del rol del usuario:
* Administrador
* Usuario
* Visitante

Tanto la interfaz de perfil del administrador como la del usuario, tienen en común que permiten modificar el nombre de usuario, el correo electrónico y la contraseña. 


|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/perfil_administrador.jpg]] | [[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/perfil_usuario.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/perfil_visitante.jpg]] |
|:--:|:--:|:--:|
| **Perfil administrador** | **Perfil usuario** |**Perfil visitante** |

#### Perfil administrador 
Además de permitir la modificación de los datos de la cuenta, la funcionalidad de gestión de perfiles ofrece las siguientes opciones:

* **Añadir nuevos administradores**: Los administradores tienen la capacidad de añadir nuevos usuarios con permisos de administración, permitiendo la expansión controlada de roles administrativos.
* **Eliminar administradores**: Esta opción permite cambiar el rol de un administrador a usuario regular. Sin embargo, esta acción está restringida exclusivamente al superadministrador, con el objetivo de evitar que se elimine al **superadministrador** y para prevenir que otros administradores degraden indiscriminadamente el rol de otros administradores.

Para llevar a cabo estos cambios, es necesario poner el correo electrónico del usuario cuyo rol se desea modificar, así como designar el nuevo rol correspondiente. En caso de que un administrador intente cambiar el rol de otro administrador sin ser superadministrador, el sistema mostrará un mensaje de error, asegurando la integridad y el control de los permisos.

Para que los cambios se guarden es necesario pulsar el botón "Cambiar rol", en caso de dar al botón "Cancelar" los cambios no se guardarán.

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/perfil_administrador.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/cambiar_rol.jpg]]|
|:--:|:--:|
| **Perfil administrador**|**Página de cambio de rol** | 

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/mensaje_actualizado_rol.jpg]]|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/mensaje_error_rol.jpg]]|
|:--:|:--:|
|**Mensaje rol actualizado** |**Mensaje permiso denegado**||  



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

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/perfil_usuario.jpg]] |
|:--:|
| **Perfil usuario** |


#### Perfil visitante
En este caso, como el usuario no ha iniciado sesión, el usuario puede iniciar sesión o crear una cuenta.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/perfil_visitante.jpg]] |
|:--:|
|**Perfil visitante** |


### Ajustes
El usuario tiene la posibilidad de modificar diversos parámetros de la interfaz a través de la sección de **Ajustes**. Entre las opciones disponibles se incluyen:

* **Idioma**: El usuario puede seleccionar entre **inglés** o **español** como idioma de la aplicación, adaptando la interfaz según su preferencia.
* **Tamaño de letra**: Se puede ajustar el tamaño de la letra, permitiendo hacerla más grande o más pequeña según las necesidades del usuario.
* **Modo Daltonismo**: La aplicación ofrece una opción para cambiar los colores de la interfaz, adaptándolos a un esquema que facilita la visualización para personas con dificultades de percepción cromática.

Cuando el usuario realiza los ajustes deseados, puede hacer clic en el botón "**Guardar cambios**" para que las modificaciones se apliquen. En caso de no desear guardar los cambios, puede seleccionar el botón "**Volver atrás**", lo que descartará las modificaciones y regresará a la [página principal](#p%C3%A1gina-principal) sin efectuar ningún cambio.


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/ajustes.jpg]]|
|:--:|
| **Página de ajustes** | 

### Manual
Si se selecciona se redirige al usuario automáticamente a la sección del manual correspondiente a la interfaz en la que se encuentra. De esta manera, se facilita el acceso a la documentación específica de cada sección de la aplicación, mejorando la experiencia del usuario y optimizando el tiempo de navegación.

### Cerrar sesión
Cierra la sesión actual y redirige a la página de [login](#login). Una vez en la página de login, nos muestra un mensaje indicando que la sesión se cerró de manera correcta.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/cerrar_sesion.jpg]]|
|:--:|
| **Mensaje de sesión cerrada** | 

## Informes
A continuación se contará en detalle las diferentes páginas que se muestran para los distintos informes.

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/pagina_principal.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/buscar_informes.jpg]]|
|:--:|:--:|
| **Página principal**| **Ejemplo de búsqueda de informes** | 


### Annual Operation Maintenance Percentage (1_19)
Este informe recoge y organiza información sobre las **actividades de mantenimiento realizadas en los edificios de la Universidad de Burgos (UBU)**, obtenida automáticamente a partir de las licitaciones publicadas en su portal de contratación. El sistema analiza cada anuncio, extrae los datos clave —como el tipo de contrato, el tipo de mantenimiento, el número de expediente y el enlace a la fuente original— y los presenta en un documento estructurado en formato Word y PDF.

> _Para generar este informe,  el usuario debe pulsar el botón "**Descargar informe**". A continuación,  se mostrará una nueva página destinada a la [configuración de la API](#datos-de-la-api), donde deberá introducir los datos necesarios para completar el proceso de generación del informe._

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/informe_1_19.jpg]] | 
|:--:|
| **Informe Annual Operation Maintenance Percentage**| 

### Number of Courses on Environment and Sustainability (6_1)
Este informe tiene como objetivo evaluar la **sostenibilidad de las guías docentes de la Universidad de Burgos (UBU)**. Se realiza un análisis de las guías docentes, identificando aquellas que incluyen contenidos, enfoques o actividades relacionados con la sostenibilidad ambiental, social y económica, y aquellas que no presentan tales elementos.
[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/informe_6_1.jpg]] | 
|:--:|
| **Number of Courses on Environment and Sustainability**| 

La página de este informe presenta tres opciones, las cuáles se desglosan a continuación:

#### Realizar una búsqueda
Esta página permite realizar consultas a la base de datos que contiene la información de las guías docentes que han sido descargadas y procesadas previamente.

> Lo primero que debe hacerse es seleccionar el año para el cual se desea realizar la consulta. Si el año no aparece en la lista, significa que no se han descargado datos para ese período, por lo que será necesario proceder a la descarga de los mismos. Esta operación está detallada en el apartado [Descargar datos nuevos](#descargar-datos-nuevos). 

> Una vez seleccionado el año, aparecerán varias opciones de filtrado:
> * **Código asignatura**: Permite realizar una búsqueda por el código de la asignatura, ya sea introduciendo el código completo o una parte del mismo.
> * **Tipo de programa**: Facilita el filtrado por grados o másteres.
> * **Modalidad**: Permite seleccionar entre modalidad online o presencial.

> Si se desea visualizar todas las asignaturas disponibles para el año seleccionado, es suficiente con dejar los campos de filtrado en blanco. Para aplicar filtros específicos, el usuario debe introducir los valores deseados y hacer clic en el botón "Filtrar". A continuación, se mostrará una tabla con los datos correspondientes al filtro aplicado.

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/busqueda_1.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/busqueda_2.jpg]]|
|:--:|:--:|
| **Paso 1**| **Paso 2** | 


El contenido y las funcionalidades de la tabla varían en función del rol del usuario:
* Usuarios con rol de administrador: disponen de opciones adicionales que les permiten modificar o eliminar registros de la base de datos. Para ello, deben seleccionar la acción deseada en la fila correspondiente.

  * Al editar una fila, se habilita la modificación de los campos pertinentes. Una vez realizados los cambios, el administrador debe pulsar "Guardar cambios" para que estos se apliquen. Si se pulsa "Cancelar", las modificaciones no se guardarán.

  * Para eliminar una fila, se debe hacer clic en el botón "Eliminar". A continuación, se mostrará una ventana de confirmación. Si el usuario confirma la acción, el registro se eliminará permanentemente; en caso contrario, la operación se cancelará.

* Usuarios con rol estándar o visitante: pueden visualizar los datos, pero no tienen permisos para realizar modificaciones ni eliminaciones.

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/busqueda_3_admin.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/busqueda_3_usuario.jpg]]|
|:--:|:--:|
| **Tabla administrador**| **Tabla usuario/visitante** | 


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/busqueda_editar.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/busqueda_eliminar.jpg]]|
|:--:|:--:|
| **Editar fila** | **Eliminar fila** | 

> En caso de que se quiera modificar las columnas visibles, se debe hacer clic en el botón "Seleccionar columnas". Esto abrirá un listado en el que se podrán elegir las columnas que se desean mostrar, y luego hacer clic en "Aceptar". De manera predeterminada, siempre se mostrarán las columnas de "Año", "Código de asignatura", "Sostenibilidad" y "Nombre del archivo".


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/busqueda_sel_columnas.jpg]] | 
|:--:|
| **Seleccionar columnas**| 

#### Descargar datos nuevos
Esta página permite descargar datos nuevos. Lo primero que se nos pedirá será introducir un año y seleccionar si deseamos obtener los datos para máster, grado o ambos.

> Al pulsar el botón **"Aceptar"**, comenzará el proceso de descarga, cuyo progreso se mostrará en una ventana emergente.

> Una vez finalizada la descarga, será necesario introducir los datos de configuración de la API (ver  [configuración de la API](#datos-de-la-api)).

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/descargar_datos_1.jpg]] | 
|:--:|
| **Descargar datos nuevos**| 

#### Descargar informe
Esta página permite generar un informe a partir de los datos que hayan sido previamente descargados (ver el apartado [Descargar datos nuevos](#descargar-datos-nuevos)). 

> Al acceder, se mostrará una página donde se deberá seleccionar un rango de años (ver [Página que solicita años](#p%C3%A1gina-que-solicita-a%C3%B1os). Una vez seleccionados los años deseados, al hacer clic en el botón **"Descargar informe"**, se generará automáticamente el informe correspondiente a ese período.


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/descargar_informe.jpg]] | 
|:--:|
| **Descargar informe**| 

### Total number of courses or modules offered (6_2)
Este informe recoge automáticamente el **número total de asignaturas o cursos ofertados por la Universidad de Burgos (UBU) en un año determinado**, tanto de grados como de másteres oficiales. Los datos se extraen de una base de datos generada previamente a partir de las [guías docentes](#descargar-datos-nuevos) disponibles en la web oficial de la UBU. **En caso de que falte información** para alguno de los programas, **el sistema  descargará automáticamente las guías necesarias** antes de generar el informe.

> _Para generar este informe,  el usuario debe pulsar el botón "**Descargar informe**". A continuación,  se mostrará una nueva página donde deberá seleccionar el curso académico del que desea generar el informe y pulsar el botón "**Descargar informe**". En el caso de que no este disponible el año del cuál se desea generar el informe, será necesario descargar los datos previamente; como se indica en el apartado [Descargar datos nuevos](#descargar-datos-nuevos)._

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/informe_6_2.jpg]] | 
|:--:|
| **Total number of courses or modules offered**| 

### Ratio of sustainability courses to total courses/subjects (6_3)
Este informe calcula automáticamente el **ratio de asignaturas sostenibles frente al total de cursos ofertados por la Universidad de Burgos (UBU) en un año determinado**, tanto de grados como de másteres oficiales. Los datos se extraen de una base de datos generada previamente a partir de las [guías docentes](#descargar-datos-nuevos) disponibles en la web oficial de la UBU.

El sistema calcula el porcentaje de asignaturas sostenibles en relación con el total de asignaturas ofertadas para los programas de grado y máster, y presenta esta información en un informe detallado. 

**En caso de que falten datos** para alguno de los programas académicos, el sistema **descargará y procesará automáticamente los datos que faltan** antes de continuar con la generación del informe. Todo el proceso está diseñado para ser lo más autónomo posible, facilitando así la actualización anual del informe con un mínimo de intervención manual.

> _Para generar este informe,  el usuario debe pulsar el botón "**Descargar informe**". A continuación,  se mostrará una nueva página donde deberá seleccionar el curso académico del que desea generar el informe y pulsar el botón "**Descargar informe**". En el caso de que no este disponible el año del cuál se desea generar el informe, será necesario descargar los datos previamente; como se indica en el apartado [Descargar datos nuevos](#descargar-datos-nuevos)._


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/informe_6_3.jpg]] | 
|:--:|
| **Ratio of sustainability courses to total courses/subjects**| 

### Total Research Funds Dedicated to Sustainability Research (in US Dollars) (6_4)
Este informe **calcula automáticamente los fondos destinados a investigación sostenible por la Universidad de Burgos (UBU)**. Los datos necesarios para este cálculo se extraen de un archivo Excel que contiene información sobre las asignaciones económicas para proyectos de investigación. El sistema identifica las partidas correspondientes a proyectos sostenibles y calcula el total de fondos en dólares estadounidenses (US dollars) destinados a dichos proyectos.

> _Para generar este informe, el usuario debe cargar el archivo Excel que contiene la información sobre las asignaciones económicas destinadas a proyectos de investigación. Para ello, debe hacer clic en el botón "Subir su fichero Excel". En la siguiente página, se mostrará el nombre del archivo que se va a cargar, permitiendo al usuario modificarlo en caso de que no haya seleccionado el archivo correcto. Al hacer clic en el botón "Aceptar", el sistema redirigirá al usuario a la página [de configuración de la API](#datos-de-la-api) para continuar con el proceso._

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/informe_6_4.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/informe_6_4_2.jpg]]|
|:--:|:--:|
|**Paso 1** | **Paso 2** | 

### Number of Scholarly Publications on Sustainability (6_7)
Este informe calcula automáticamente el **número de publicaciones académicas relacionadas con la sostenibilidad realizadas por la Universidad de Burgos (UBU)**. Los datos necesarios para este cálculo se extraen de una consulta automatizada realizada a Google Scholar. 

> _Para generar este informe,  el usuario debe pulsar el botón "**Descargar informe**". A continuación de escribir un rango de tres años (como se detalla en el [apartado](#p%C3%A1gina-que-solicita-un-rango-de-a%C3%B1os)).

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/informe_6_7.jpg]] | 
|:--:|
| **Number of Scholarly Publications on Sustainability**| 

### Number of Events on Environment and Sustainability(6_8)
Este informe calcula automáticamente el **número de eventos relacionados con la sostenibilidad organizados por la Universidad de Burgos (UBU)**. Los datos necesarios para este cálculo se extraen de documentos de Word (.docx) que contienen información sobre actividades académicas, como conferencias, talleres y entrenamientos prácticos. 

> _Para generar este informe, el usuario debe pulsar el botón "**Descargar informe**".  A continuación de escribir un rango de tres años (como se detalla en el [apartado](#p%C3%A1gina-que-solicita-un-rango-de-a%C3%B1os)). Al hacer clic en el botón "Descargar informe", el sistema redirigirá al usuario a la página [de configuración de la API](#datos-de-la-api) para continuar con el proceso._

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/informe_6_8.jpg]] | 
|:--:|
| **Number of Events on Environment and Sustainability**|

### Datos de la API
En esta ventana se solicitan los datos necesarios para la configuración de la API que se desea utilizar. Esta funcionalidad permite al usuario emplear su propia API personalizada. En caso de no disponer de una API propia o de no desear modificar la configuración predeterminada, se utilizará automáticamente una API preconfigurada por el sistema. Para ello, es suficiente con dejar todos los campos vacíos.

Si el usuario desea configurar una API distinta, deberá proporcionar los siguientes parámetros:

* **Base URL**: dirección base del servicio API.
* **API Key**: clave de autenticación para acceder a la API.
* **Modelo**: nombre o identificador del modelo que se desea utilizar dentro del servicio.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/datos_ia.jpg]]|
|:--:|
| **Página de configuración API** | 


### Página que solicita años
En este caso, se muestra una página que incluye un menú desplegable con los años disponibles en la base de datos. El usuario debe seleccionar el año correspondiente para generar el informe. En caso de que el año deseado no figure en el listado del desplegable, será necesario descargar previamente los datos asociados a ese año para poder utilizarlo en el informe.


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/descargar_informe.jpg]]|
|:--:|
| **Página que solicita un curso académico** | 

### Página que solicita un rango de años
En este caso, se muestra una página en la que el usuario debe introducir un rango de años, siguiendo el formato especificado por la interfaz. 

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/descargar_informe_2.jpg]]|
|:--:|
| **Página que solicita un rango de años** | 













