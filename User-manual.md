# Introduction

Welcome to the user manual for **GreenMetrics**, a tool designed to automate the generation of reports related to environmental sustainability in universities, specifically to meet the requirements of the **UI GreenMetric World University Ranking.**
GreenMetrics facilitates and streamlines the process of data collection and analysis, allowing users to generate reports on key sustainability indicators quickly and efficiently. This application is intended for university users who need to prepare reports to assess their level of commitment to sustainability, saving time and reducing errors by automating tasks that were previously performed manually.

This manual provides a step-by-step guide to using **GreenMetrics**, from selecting the report to viewing the results. You will find detailed instructions for entering the required parameters, generating reports and exploring the advanced functionalities of the application. 

If you prefer you can watch a videotutorial on the following [link](https://youtu.be/_aeeaMorgvk).
## Index:

- [Login](#login)
- [Register](#register)
- [Main page](#home-page)
  * [Navigation-bar](#navigation-bar)
    * [Profile](#profile)
      * [Administrator-profile](#administrator-profile)
      * [User-Profile](#user-profile)
      * [Visitor-Profile](#visitor-profile)
    * [Settings](#settings)
    * [Manual](#manual)
    * [Logout](#logout) 
  * [Reports](#reports)
    * [Annual Operation Maintenance Percentage (1_19)](#annual-operation-maintenance-percentage-(1_19))
    * [Number of Courses on Environment and Sustainability (6_1)](#number-of-courses-on-environment-and-sustainability-6_1)
      * [Conduct a search](#conduct-a-search)
      * [Download-new-data](#download-new-data)
      * [Download report](#download-report)
    * [Total number of courses or modules offered (6_2)](#otal-number-of-courses-or-modules-offered-(6_2))
    * [Ratio of sustainability courses to total courses/subjects (6_3)](#ratio-of-sustainability-courses-to-total-courses/subjects-(6_3))
    * [Total Research Funds Dedicated to Sustainability Research (in US Dollars) (6_4)](#total-research-funds-dedicated-to-sustainability-research-(in-us-dollars)-(6_4))
    * [Number of Scholarly Publications on Sustainability (6_7)](#number-of-scholarly-publications-on-sustainability-(6_7))
    * [Number of Events on Environment and Sustainability(6_8)](#number-of-events-on-environment-and-sustainability-(6_8))
  * [Interface Types](#interface-Types)
    * [API Data](#api-Data)
    * [Page requesting years](#page-requesting-years)
    * [Page requesting a range of years](#page-requesting-a-range-of-years)


***
# Login

In this window, the user must enter his or her credentials to access the application. There are two options for logging in:

1. **Sign in with Google**: The option "Sign in with Google" can be selected, which will allow the user to authenticate using his Google account.

2. **Sign in with own credentials**: If the user has previously registered, they can log in by entering their email address and password. If any of the data entered is incorrect, a generic notification will be displayed informing that the data is incorrect. If the credentials are correct, you will be taken to the home page.

If the user is not yet registered, he/she can do so by selecting the option "[Create an account here](#register)".

In addition, there is the possibility to continue without logging in, by selecting the option "Continue without logging in".


|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/login.jpg]] | [[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/error_login.jpg]] |
|:--:|:--:|
| **Sign in page** | **Sign in error** |


# Register

After selecting the option ‘Create an account here’, a registration window will be displayed in which the user must complete the following fields:

* Username
* Email address
* Password
* Repeat password

To ensure an adequate level of security, the password must meet the following requirements:

* Contain at least one upper case letter
* Contain at least one lower-case letter
* Contain at least one number
* Have a **minimum length of at least eight characters** * The password must be entered twice in order to be valid.

The password must be entered twice to verify that it has been entered correctly and matches the user's intent.

If all the fields in the form are completed validly, the system will automatically redirect to the **[Login window](#login)**. In case any of the values are incorrect or do not meet the requirements, informative error messages will be displayed indicating the problem.

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/register.jpg]] | [[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/error_register.jpg]] |
|:--:|:--:|
| **Registration Page** | **Error Message** |

# Home page

At the top of the page is the [navigation bar](#navigation-bar), which is common to all interfaces of the application. This bar allows the user to easily access the different sections of the system.

The available [reports](#reports) are organised according to their category, and hovering the cursor over each of them displays a list of all the associated reports. Reports that have already been implemented are visually highlighted using **bold**, allowing the user to quickly identify which are available for consultation and which have not yet been implemented.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/pagina_principal.jpg]]|
|:--:|
| **Home page** |


## Navigation bar

The navigation bar contains a drop-down menu represented by the "≡" icon, which offers the following options:
* [**Profile**](#profile): displays the user's details, such as username and email address. It also allows the user to change their password. In addition, the options available in this section may vary depending on the role assigned to the user.
* [**Settings**](#settings): Provides the ability to change the language of the application, adjust the font size and enable colour blindness mode to facilitate accessibility.
* [**Manual**](#manual): Redirects the user to the corresponding manual for the current interface, providing additional documentation on the use of the application.
* [**Logout**](#logout): Allows the user to end their session and safely exit the application.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/barra_navegacion.jpg]]|
|:--:|
| **Navigation bar** |


### Profile

This interface has different parameters depending on the role of the user:
* Administrator
* User
* Visitor

Both the administrator and user profile interfaces have in common that they allow you to modify the user name, email and password. 
|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/perfil_administrador.jpg]] | [[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/perfil_usuario.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/perfil_visitante.jpg]] |
|:--:|:--:|:--:|
| **Administrator profile** | **User profile** | **Visitor profile** |**Visitor profile** |


#### Administrator profile 

In addition to allowing modification of account data, the profile management functionality offers the following options:

* **Add new administrators**: Administrators have the ability to add new users with administration permissions, allowing controlled expansion of administrative roles.
*  **Remove administrators**: This option allows the role of an administrator to be changed to a regular user. However, this action is restricted to the super administrator only, in order to prevent the **super administrator** from being removed and to prevent other administrators from indiscriminately downgrading the role of other administrators.

To carry out these changes, it is necessary to enter the email address of the user whose role you wish to change, as well as designate the corresponding new role. In the event that an administrator attempts to change the role of another administrator without being a super administrator, the system will display an error message, ensuring the integrity and control of permissions.

In order for the changes to be saved, it is necessary to press the "Change role" button, in case of pressing the "Cancel" button, the changes will not be saved.

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/perfil_administrador.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/cambiar_rol.jpg]]|
|:--:|:--:|
| **Administrator profile**|**Role change page** |


|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/mensaje_actualizado_rol.jpg]]|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/mensaje_error_rol.jpg]]|
|:--:|:--:|
|**Role message updated** |**Permission message denied**|

#### User profile
Allows modification of account details:
* User name
* Email address
* Password

The password must meet the following requirements:
* Contain at least one uppercase letter
* Contain at least one lower case letter
* Contain at least one number
* Have a **minimum length of eight characters**.

The password must be entered twice to verify that it has been entered correctly and matches the user's intent.

In order for the changes to be saved, the "Update Profile" button must be clicked, if the "Cancel" button is clicked, the changes will not be saved.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/perfil_usuario.jpg]] |
|:--:|
| **User Profile** |


#### Visitor profile
In this case, as the user is not logged in, the user can log in or create an account.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/perfil_visitante.jpg]] |
|:--:|
|**Visitor profile** | 


### Settings

The user has the possibility to modify various interface parameters through the **Settings** section. Available options include:

* **Language**: The user can select between **English** or **Spanish** as the language of the application, adapting the interface according to their preference.
* **Font size**: The font size can be adjusted, allowing it to be made larger or smaller according to the user's needs.
* **Colour blindness mode**: The application offers an option to change the colours of the interface, adapting them to a scheme that facilitates visualisation for people with colour perception difficulties.

When the user makes the desired adjustments, he/she can click on the "**Save changes**" button for the modifications to be applied. If the user does not wish to save the changes, he/she can select the "**Back**" button, which will discard the modifications and return to the [main page](#main-page) without making any changes.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/ajustes.jpg]]|
|:--:|
| **Settings** | 


### Manual
If selected, the user is automatically redirected to the section of the manual corresponding to the interface they are in. In this way, access to the specific documentation for each section of the application is facilitated, improving the user experience and optimising navigation time.


### Logout
Closes the current session and redirects to the [login](#login) page. Once in the login page, it displays a message indicating that the session has been successfully closed.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/cerrar_sesion.jpg]]|
|:--:|
| **Session closed message** |


## Reports
The different pages displayed for the different reports will be counted in detail below.

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/pagina_principal.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/Castellano/buscar_informes.jpg]]|
|:--:|:--:|
| **Home page**| **Example of report search** | 

### Annual Operation Maintenance Percentage (1_19)

This report collects and organises information on **maintenance activities carried out in the buildings of the University of Burgos (UBU)**, obtained automatically from the tenders published on its procurement portal. The system analyses each announcement, extracts the key data - such as the type of contract, the type of maintenance, the file number and the link to the original source - and presents it in a structured document in Word and PDF format.
> To generate this report, the user must click on the "**Download report**" button. A new page for the [API configuration](#api-data) will then be displayed, where the user must enter the necessary data to complete the report generation process.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/informe_1_19.jpg]] | 
|:--:|
| **Annual Operation Maintenance Percentage**| 

### Number of Courses on Environment and Sustainability (6_1)
The aim of this report is to evaluate the **sustainability of the teaching guides of the University of Burgos (UBU)**. An analysis of the teaching guides is carried out, identifying those that include contents, approaches or activities related to environmental, social and economic sustainability, and those that do not present such elements.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/informe_6_1.jpg]] | 
|:--:|
| **Number of Courses on Environment and Sustainability**| 

The page of this report presents three options, which are broken down below:

#### Perform a search
This page allows queries to be made to the database containing the information of the teaching guides that have been previously downloaded and processed.

> The first thing to do is to select the year for which you wish to make the query. If the year does not appear in the list, it means that no data have been downloaded for that period, so it will be necessary to download them. This operation is detailed in the section [Download new data](#download-new-data). 

> Once the year has been selected, several filtering options will appear:
> * **Subject code**: Allows you to search by subject code, either by entering the whole code or part of it.
> * **Type of programme**: This makes it easier to filter by Bachelor's or Master's degree.
> * **Modality**: Allows you to select between online or classroom mode.

> If you wish to display all the subjects available for the selected year, simply leave the filtering fields blank. To apply specific filters, the user must enter the desired values and click on the "Filter" button. A table with the data corresponding to the filter applied will then be displayed.

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/busqueda_1.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/busqueda_2.jpg]]|
|:--:|:--:|
| **Step 1**| **Step 2** | 

The content and functionalities of the table vary depending on the user's role:
* Users with administrator role: they have additional options that allow them to modify or delete records in the database. To do this, they must select the desired action in the corresponding row.
  * When editing a row, the modification of the relevant fields is enabled. Once the changes have been made, the administrator must click ‘Save changes’ for the changes to take effect. If ‘Cancel’ is pressed, the modifications will not be saved.
  * To delete a row, the ‘Delete’ button must be clicked. A confirmation window will then be displayed. If the user confirms the action, the record will be permanently deleted, otherwise the operation will be cancelled.
* Users with standard or visitor role: they can view the data, but do not have permission to make modifications or deletions.

|[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/busqueda_3_admin.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/busqueda_3_usuario.jpg]]|
|:--:|:--:|
| **Administrator table**| **User/visitor table** |

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/busqueda_editar.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/busqueda_eliminar.jpg]]|
|:--:|:--:|
| **Edit row** | **Delete row** |

> In case you want to modify the visible columns, click on the ‘Select columns’ button. This will open a list in which you can choose the columns you want to display, and then click ‘OK’. By default, the ‘Year’, ‘Subject code’, “Sustainability” and ‘File name’ columns will always be displayed.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/busqueda_sel_columnas.jpg]] | 
|:--:|
| **Select Columns**|


#### Download new data

This page allows you to download new data. The first thing you will be asked to do is to enter a year and select whether you wish to obtain the data for the master's degree, bachelor's degree or both.

> When you click on the **"Accept "** button, the download process will start, the progress of which will be shown in a pop-up window.
> Once the download is finished, it will be necessary to enter the API configuration data (see [API configuration](#api-data)).

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/descargar_datos_1.jpg]] | 
|:--:|
| **Download new data**|

#### Download report

This page allows to generate a report from the data that have been previously downloaded (see section [Download new data](#download-new-data)).

> When accessing, a page will be displayed where a range of years must be selected (see [Page requesting years](#page-requesting-years). Once the desired years have been selected, clicking on the **"Download report "** button will automatically generate the report for that period.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/descargar_informe.jpg]] | 
|:--:|
| **Download report**|

### Total number of courses or modules offered (6_2)

This report automatically compiles the **total number of courses or modules offered by the University of Burgos (UBU) in a given year**, both for bachelor's degrees and official master's degrees. The data is extracted from a database previously generated from the [teaching guides](#download-new-data) available on the official website of the UBU. **In case of missing information** for any of the programmes, **the system will automatically download the necessary guides** before generating the report.

> To generate this report, the user must click on the "**Download report**" button. Then, a new page will be displayed where the user must select the academic year for which he/she wants to generate the report and click on the "**Download report**" button. If the year for which you wish to generate the report is not available, you will need to download the data beforehand, as indicated in the section [Download new data](#download-new-data).

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/informe_6_2.jpg]] | 
|:--:|
| **Total number of courses or modules offered**||

### Ratio of sustainability courses to total courses/subjects (6_3)

This report automatically calculates the **ratio of sustainable courses to total courses offered by the University of Burgos (UBU) in a given year**, for both bachelor's and master's degrees. The data is extracted from a database previously generated from the [teaching guides](#descargar-datos-nuevos) available on the official website of the UBU.

The system calculates the percentage of sustainable subjects in relation to the total number of subjects offered for the Bachelor's and Master's degree programmes, and presents this information in a detailed report. 

**In case of missing data** for any of the academic programmes, the system will **download and automatically process the corresponding missing data** before continuing with the generation of the report. The whole process is designed to be as autonomous as possible, thus facilitating the annual update of the report with a minimum of manual intervention.

> To generate this report, the user must click on the ‘**Download report**’ button. Then, a new page will be displayed where the user must select the academic year for which he/she wants to generate the report and click on the button ‘**Download report**’. In the event that the year for which the report is to be generated is not available, it will be necessary to download the data previously; as indicated in the section [Download new data](#download-new-data).

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/informe_6_3.jpg]] | 
|:--:|
| **Ratio of sustainability courses to total courses/subjects**| 

### Total Research Funds Dedicated to Sustainability Research (in US Dollars) (6_4)

This report **automatically calculates the funds dedicated to sustainable research by the University of Burgos (UBU)**. The data required for this calculation is extracted from an Excel file containing information on financial allocations for research projects. The system identifies the items corresponding to sustainable projects and calculates the total funds in US dollars allocated to these projects.

> To generate this report, the user must upload the Excel file containing the information on financial allocations for research projects. To do so, click on the ‘Upload your Excel file’ button. On the next page, the name of the file to be uploaded will be displayed, allowing the user to modify it in case he/she has not selected the correct file. By clicking on the ‘OK’ button, the system will redirect the user to the [API configuration](#api-data) page to continue with the process.


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/informe_6_4.jpg]] |[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/informe_6_4_2.jpg]]|
|:--:|:--:|
| **Step 1** | **Step 2** |

### Number of Scholarly Publications on Sustainability (6_7)

This report automatically calculates the **number of scholarly publications related to sustainability by the University of Burgos (UBU)**. The data required for this calculation are extracted from an automated query made to Google Scholar. 

> To generate this report, the user must click on the ‘**Download report**’ button. Then type in a range of three years (as detailed in [section](#page-requesting-a-range-of-years)).

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/informe_6_7.jpg]] | 
|:--:|
| **Number of Scholarly Publications on Sustainability**|

 ### Number of Events on Environment and Sustainability(6_8)

This report automatically calculates the **number of events related to sustainability organised by the University of Burgos (UBU)**. The data required for this calculation are extracted from Word documents (.docx) containing information on academic activities, such as conferences, workshops and practical trainings. 

> To generate this report, the user must click on the ‘**Download report**’ button.  Then type in a range of three years (as detailed in [section](#page-requesting-a-range-of-years)). By clicking on the ‘Download report’ button, the system will redirect the user to the [API configuration](#api-data) page to continue the process.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/informe_6_8.jpg]] | 
|:--:|
| **Number of Events on Environment and Sustainability**|

### API data

This window requests the data necessary for the configuration of the API you wish to use. This functionality allows the user to use his own custom API. If you do not have your own API or if you do not wish to modify the default configuration, an API preconfigured by the system will be used automatically. To do so, it is sufficient to leave all fields empty.
If the user wishes to configure a different API, the following parameters must be provided:

*  **Base URL**: base address of the API service.
* **API Key**: authentication key to access the API.
* **Model**: name or identifier of the model to be used within the service.

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/datos_ia.jpg]]|
|:--:|
| **API Configuration Page** | 

### Page requesting years
In this case, a page is displayed that includes a drop-down menu with the years available in the database. The user must select the corresponding year to generate the report. If the desired year does not appear in the drop-down list, it will be necessary to download the data associated with that year beforehand in order to use it in the report.


[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/descargar_informe.jpg]]|
|:--:|
| **Page that requests an academic year** | 

### Page requesting a range of years
In this case, a page is displayed where the user must enter a range of years, following the format specified by the interface. 

[[https://github.com/Lorenah2022/GreenMetrics/blob/documentation/images/English/descargar_informe_2.jpg]]|
|:--:|
| **Page prompting for a range of years** | 