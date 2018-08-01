### Installing WordPress

WordPress is well-known for its ease of installation. Under most circumstances, installing WordPress is a very simple process and takes less than five minutes to complete. Many web hosts now offer tools (e.g. Fantastico) to automatically install WordPress for you. However, if you wish to install WordPress yourself, the following guide will help. Now with Automatic Upgrade, upgrading is even easier.
Things to Know Before Installing WordPress
Before you begin the install, there are a few things you need to have and do.
These are:
	Access to your web server (via FTP or shell)
	Ability to create MySQL databases
	A text editor
	An FTP Client
	Your web browser of choice

### ## Things You Need to Do to Install WordPress
Begin your installation by:
1.	Checking to ensure that you and your web host have the minimum requirements to run WordPress.
2.	Downloading the most current version of WordPress.
3.	Unzipping the downloaded file to a folder on your hard drive.
4.	Creating a secure password for your Secret Key
5.	Keeping this webpage open so you have it handy during the installation.

### Famous 5-Minute Installation
Here's the quick version of the instructions for those who are already comfortable with performing such installations. More detailed instructions follow.
If you are not comfortable with renaming files, step 3 is optional and you can skip it as the install program will create the wp-config.php file for you.
1.	Download and unzip the WordPress package if you haven't already.
2.	Create a database for WordPress on your web server, as well as a MySQL (or MariaDB) user who has all privileges for accessing and modifying it.
3.	(Optional) Find and rename wp-config-sample.php to wp-config.php, then edit the file (see Editing wp-config.php) and add your database information.
4.	Upload the WordPress files to the desired location on your web server:
	If you want to integrate WordPress into the root of your domain (e.g. http://example.com/), move or upload all contents of the unzipped WordPress directory (excluding the WordPress directory itself) into the root directory of your web server.
	If you want to have your WordPress installation in its own subdirectory on your website (e.g. http://example.com/blog/), create the blog directory on your server and upload the contents of the unzipped WordPress package to the directory via FTP.
	Note: If your FTP client has an option to convert file names to lower case, make sure it's disabled.
5.	Run the WordPress installation script by accessing the URL in a web browser. This should be the URL where you uploaded the WordPress files.
	If you installed WordPress in the root directory, you should visit: http://example.com/
	If you installed WordPress in its own subdirectory called blog, for example, you should visit: http://example.com/blog/
That's it! WordPress should now be installed.
Detailed Instructions

### Step 1: Download and Extract
Download and unzip the WordPress package from https://wordpress.org/download/.
	If you will be uploading WordPress to a remote web server, download the WordPress package to your computer with a web browser and unzip the package.
	If you will be using FTP, skip Step 2 and go to the next step - uploading files is covered later.
	If you have shell access to your web server, and are comfortable using console-based tools, you may wish to download WordPress directly to your web server using wget (or lynx or another console-based web browser) if you want to avoid FTPing:
	wget https://wordpress.org/latest.tar.gz
	Then unzip the package using: 
tar -xzvf latest.tar.gz 
The WordPress package will extract into a folder called wordpress in the same directory that you downloaded latest.tar.gz.
### Step 2: Create the Database and a User
If you are using a hosting provider, you may already have a WordPress database set up for you, or there may be an automated setup solution to do so. Check your hosting provider's support pages or your control panel for clues about whether or not you'll need to create one manually.
If you determine that you'll need to create one manually, follow the instructions for accessing phpMyAdmin on various servers, or follow the instructions for Using Plesk, Using cPanel or Using phpMyAdmin below.
If you are installing WordPress on your own web server, follow the Using phpMyAdmin or Using the MySQL Client instructions below to create your WordPress username and database.
If you have only one database and it is already in use, you can install WordPress in it - just make sure to have a distinctive prefix for your tables to avoid over-writing any existing database tables.

### Step 3: Set up wp-config.php
You can either create and edit the wp-config.php file yourself, or you can skip this step and let WordPress try to do this itself when you run the installation script (step 5) (you’ll still need to tell WordPress your database information).
(For more extensive details, and step by step instructions for creating the configuration file and your secret key for password security, please see Editing wp-config.php.)
Return to where you extracted the WordPress package in Step 1, rename the file wp-config-sample.php to wp-config.php, and open it in a text editor.
Enter your database information under the section labeled
 // ** MySQL settings - You can get this info from your web host ** //
DB_NAME 
The name of the database you created for WordPress in Step 2.
DB_USER 
The username you created for WordPress in Step 2.
DB_PASSWORD 
The password you chose for the WordPress username in Step 2.
DB_HOST 
The hostname you determined in Step 2 (usually localhost, but not always; see some possible DB_HOST values). If a port, socket, or pipe is necessary, append a colon (:) and then the relevant information to the hostname.
DB_CHARSET 
The database character set, normally should not be changed (see Editing wp-config.php).
DB_COLLATE 
The database collation should normally be left blank (see Editing wp-config.php).
Enter your secret key values under the section labeled
  * Authentication Unique Keys.
Save the wp-config.php file.
### ### Step 4: Upload the files
Now you will need to decide where on your domain you'd like your WordPress-powered site to appear:
	In the root directory of your website. (For example, http://example.com/)
	In a subdirectory of your website. (For example, http://example.com/blog/)
Note: The location of your root web directory in the filesystem on your web server will vary across hosting providers and operating systems. Check with your hosting provider or system administrator if you do not know where this is.
In the Root Directory
	If you need to upload your files to your web server, use an FTP client to upload all the contents of the wordpress directory (but not the directory itself) into the root directory of your website.
	If your files are already on your web server, and you are using shell access to install WordPress, move all of the contents of the wordpress directory (but not the directory itself) into the root directory of your website.
In a Subdirectory
	If you need to upload your files to your web server, rename the wordpress directory to your desired name, then use an FTP client to upload the directory to your desired location within the root directory of your website.
	If your files are already on your web server, and you are using shell access to install WordPress, move the wordpress directory to your desired location within the root directory of your website, and rename the directory to your desired name.
Note: If your FTP client has an option to convert file names to lower case, make sure it's disabled.
### Step 5: Run the Install Script
Point a web browser to start the installation script.
	If you placed the WordPress files in the root directory, you should visit: http://example.com/wp-admin/install.php
	If you placed the WordPress files in a subdirectory called blog, for example, you should visit: http://example.com/blog/wp-admin/install.php

### Instalación del  tema — Knowlegde plataform 
Configurar Knowledge Plataform en una nueva instalación de WordPress. Necesitas un sitio WordPress en blanco con la última versión de WordPress y el tema Knowledge Plataform.

### -Modificación de la configuración
Dado que el tema viene con complementos, el tamaño del tema es mayor que el de un tema normal de WordPress.

Le sugerimos que modifique el archivo wp-config.php en su instalación de WordPress para un proceso de carga más suave y más tarde en el funcionamiento del sitio web.

Para modificar el archivo wp-config en su configuración WP, siga los pasos a continuación:

Localice el directorio raíz de WordPress en su servidor Busque el archivo wp-config.php

Añada el siguiente código después de la línea ('DB_COLLATE', ''); Define ('WP_MEMORY_LIMIT', '128M');
Guardar.
Preparación de archivos

Primero debes descomprimir el paquete y localizar el archivo Knowledge Plataform.zip y usar solo este archivo para cargarlo en la sección de temas de WordPress Appearance.

### Carga y activación
Una vez que su instalación de WordPress esté lista y tenga el archivo adecuado para cargar, simplemente tiene que cargar el tema de Knowledge Plataform en la sección Temas de Apariencia.
Subiendo el — Tema Knowledge Plataform

•	Descomprima el tema knowledgeplattaform.
•	Inicie sesión en el panel de administración en su sitio de WordPress.
•	Vaya a la sección Apariencia en el panel de administración de WordPress.
•	Vaya a la sección Temas en Apariencia.
•	Haga clic en el botón Añadir Nuevo.
•	Haga clic en el enlace subir.
•	Haga clic en el botón Elegir archivo y seleccione knowlegde.zip
•	Haga clic en Instalar ahora.
### Instalación de complementos
## WPLMS
WPLMS is not just a theme, it is built as an LMS (Learning management system) which means it has a lot of features for any eLearning setup. Running such a system has its own requirements in terms of memory and space.

Upload 
How To Install WPLMS via WordPress
Step 1 – Navigate to WordPress Dashboard > Appearance > Themes.
Step 2 – Click the ‘Add New’ button on top of the page, then the ‘Upload Theme’ button.
Step 3 – Click ‘Choose File’ and find the theme files you’ve just downloaded. If you’ve downloaded the installable WordPress file, then you do not need to unzip the file. If you’ve downloaded the Full Theme Package, you have to unzip the WPLMS_Package.zip file, and then unzip the wplms.zip file which will give a wplms folder this is the one you select to install.
Step 4 – Once the file has uploaded, we recommend our users to install a child theme for WPLMS.In the WPLMS_Package folder you will see a wplms.zip file and a child themes folder. You must first install wplms.zip file because that is the parent theme. Once that’s done, you can then install the child theme which follows the exact process of installing the parent theme. Choose to install the theme zip files via WP upload or via FTP upload.
Step 5 – To activate WPLMS go to WordPress Dashboard > Appearance > Themes and click the Activate button for the theme you wish to activate.Once you activate the theme, you will be redirected to our setup wizard.


### WPLMS Features
LMS
WPLMS is a Learning Management System for WordPress . It is not just a WordPress education theme but a complete eLearning suite. It is suitable for Educational Training Centres, Corporate trainings, Coaching centres, Course tutors, College, Academy, University, School and Massive Open Online Course(MOOC) Platform. It is an e Learning WordPress theme for course management, instructor and student management using which you can create and sell your courses online. Create your own eLearning academy or online business like Lynda.com, Udemy.com, Coursera.com with WPLMS. WPLMS is a flexible, scalable and robust platform.
Plugins
After the theme is installed and activated, you'll get notification to install plugins. Some of these plugins are required and some are recommended. Here is a list of plugins and their functions :

BuddyPress : The main plugin required for theme to function as LMS. Need of Buddypress in wplms
BBPress : Recommended plugin to enhance LMS experience. Need of bbPress in wplms
Vibe Course Module : The main plugin required for LMS to connect with BuddyPress. Contains all the necessary features of LMS.
Vibe Custom Types : This is a Required plugin which is the backbone of LMS.
Vibe Shortcodes : The Optional plugin is recommended if you want to use inbuilt shortcodes LMS.
WPLMS Events : The Optional plugin is recommended if you want to use inbuilt Events in LMS. An Event supports physical location (Map), date, time and can be connected to a course. A Course can have its own events calendar.
WPLMS Assignments : The Optional plugin is recommended if you want to use assignments functionality in your theme. An Assignment is like a question which allows students to upload their files and has time duration in hours/days. Assignments can be connected to a Unit or an Event and can be included in course evaluation. So when course percentage is calculated it takes into account, the assignment marks along with quiz marks.



