## Introduction 


PeptideShaker Online is a web, backend-based application, which means that although its user interface is shown to the user via web browser, the vast majority of its operations are executed and served to the frontend from a remote backend (in this case, running a java Servlet container). Actually, heaviest calculations required to execute analysis and prepare the graphical components may also be done separately in the same or another different server running a Galaxy instance (see more details below).

In this way, user interface is completely detached from the internal data management, and it may be structured using different architectures which adapt to every lab necessities.

----

## Backend architecture
 

[[/images/backend_infrastructure.png|Backend architecture]]


----

## Java & Servlet container


PeptideShaker Online is a Java web application based on the [Vaadin framework](https://vaadin.com/) version 7.7. It internally uses Java Servlet version 3.0, so, in order to run, it requires a [Java Runtime Environment](https://en.wikipedia.org/wiki/Java_virtual_machine) properly configured and a [Servlet container](https://en.wikipedia.org/wiki/Web_container) compatible with Java Servlets 3.0 specification.

Specifically, PeptideShaker Online backend has been tested using JRE 8 and [Apache Tomcat](https://tomcat.apache.org/) 8.0 and 9.0, although it will work with more recent JRE and other Servlet containers which meet Servlet 3.0 specifications. 
Please note that, as Apache Tomcat requires a Java SE Development Kit (JDK), which also includes the JRE, it is easier to just install JDK 8 or higher in order to satisfy Apache Tomcat and PeptideShaker Online Java requirements. 

JREs and JDKs may be downloaded and installed from [Oracle](https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html) or from the open source project
[OpenJDK](https://openjdk.java.net/install/), and many Linux distributions include precompiled packages ready to be downloaded and installed (these last ones are usually the easiest to install).

### Configuring Apache Tomcat

Apache foundation provides a guide with all different tomcat versions and their specifications in order to better clarify Java required versions, Servlet supported specifications and others:

[Apache Tomcat versions](https://tomcat.apache.org/whichversion.html)

However, [last available](https://tomcat.apache.org/download-90.cgi) Apache Tomcat (stable) versions are always recommended.

You must notice that, [depending on your OS](https://tomcat.apache.org/tomcat-9.0-doc/setup.html) (ie: Microsoft Windows, or Linux/MacOs), you must follow different steps and download different packages of Apache Tomcat, and many Linux distributions provide precompiled, fully supported Tomcat binaries ready to be installed: as far as they meet PeptideShaker Online requirements, they should be preferred over any other sources.

Once Apache Tomcat is properly running on the target server, it is time to deploy PeptideShaker Online on it.
It can be done manually by copying PeptideShaker Online WAR file to Tomcat's _webapps_ folder. Depending on Tomcat configuration, it will automatically detect the war file and deploy it, or it may require to restart tomcat in order to deploy this file.

This manual procedure is the most secure but it may not be practical. Tomcat provides an independent package called _tomcat-admin_ (or similar, depending on the OS and distribution) which, when installed, provides a graphical manager application (easily accessible via the relative url _/manager_) which greatly facilitates remote uploading of new applications to tomcat. In order to use and secure it you have to edit the _tomcat-users.xml_ file, adding to it one user with _manager-gui_ and _admin-gui_ roles properly associated and enabled.

Note that the graphical manager has a default limit of 50mb for uploading WAR files. As PeptideShaker Online WAR file is bigger than 50mb, it is necessary to increase this limit modifying the manager's web.xml file, located at

`<tomcat-root-folder>/webapps/manager/WEB-INF/web.xml`

Editing this file, you must look for the _multipart-config_ element and change the value of its _max-file-size_ and _max-request-size_ subelements to a bigger size than PeptideShaker Online WAR file size. 
Restart Tomcat after saving the changes to make them available.


----

## PeptideShaker Online DataBase


PeptideShaker Online requires a [MySQL](https://www.mysql.com/) or [MariaDB](https://mariadb.org/) (its open source counterpart) database in order to run. Using last available versions of them both (MySQL 8 and MariaDB 10) is always recommendable, although MySQL 5.7 and MariaDB 5.5 have been successfully tested too.

As it happens with Tomcat, depending on your OS (ie: [Microsoft Windows](https://dev.mysql.com/doc/refman/8.0/en/windows-installation.html), or [Linux](https://dev.mysql.com/doc/refman/8.0/en/binary-installation.html)/[MacOs](https://dev.mysql.com/doc/mysql-osx-excerpt/8.0/en/osx-installation.html) ), you must follow different steps and download different packages, and many Linux distributions provide precompiled, fully supported [binaries](https://dev.mysql.com/doc/refman/8.0/en/linux-installation.html) ready to be installed. So, as far as they meet PeptideShaker Online requirements, they should be preferred over any other sources.


----

## Galaxy instance

As its developers claim in the main [Galaxy web portal](https://galaxyproject.org/admin/get-galaxy/):

> Galaxy is an open source, web-based platform for data intensive biomedical research.

Galaxy's main contribution has been to establish a common framework in which different applications (called "Galaxy tools" in Galaxy context, which may be written in different programming languages, with different dependencies and requirements) can work together transparently to the user. 

PeptideShaker Online use this ability coordinating different Galaxy tools in order to process complex user's data giving the results back to the frontend in order to be shown to the user in the best possible way independently of Galaxy's own interface.


### Galaxy basic configuration

In order to process the user's data we need to 

1. have a properly configured and running Galaxy instance.
2. install the Galaxy tools required by PeptideShaker Online.


#### Installing Galaxy

Although Galaxy manages by itself its dependencies when being installed and most OS already include the most basic Galaxy dependencies, before trying to install Galaxy it is convenient to check that our server already has installed the following components:

* python 3.6 or higher and its development packages (usually called python3-dev)
* virtualenv

The Galaxy team has created a great step-by-step guide to install and configure a Galaxy instance into a local server:

[Get Galaxy](https://galaxyproject.org/admin/get-galaxy/)

Although the procedure recommends to install the last Galaxy version, all tools required by PeptideShaker Online are able to work on any Galaxy version **19.05** or higher.

So, if you already have such a Galaxy instance running, you can safely reuse it to execute the entire PeptideShaker Online workflow.

Please note that if your OS is later than 2019 and you experience any error related to python packages when running run.sh, it may be caused by some missing python2 package on your system. It would be then recommendable to install python2 and pip2 and trying again. Python2 is deprecated but some components may still use it.

#### Being a Galaxy admin user

In order to comprehensively manage the installed Galaxy instance it is necessary to create an admin user. It is simple but requires some steps:

1. Access to your instance login page and click on _Don't have an account? Register here_ link.
2. Fill in all the information and click on _Create_. Keep specially in mind the email and password used for the registration.

Now there is a new user available in the Galaxy instance, but it just has standard user privileges. In order to manage the instance it is necessary to register it as an admin user: 

3. We have to do it into _galaxy.yml.sample_ file (it is located into <galaxy_root_folder>/config/galaxy.yml.sample), but the recommended procedure is always to keep a copy of all _.sample_ files, so just duplicate _galaxy.yml.sample_ in another file named _galaxy.yml_ which will be the modified one. 
Opening this last file,  look for a key (probably commented, you will need to uncomment it) like:

`admin_users: `

and add there the email of your admin user.

4. Save the changes and restart the Galaxy instance to make the changes available. To verify that your changes were successful, login with your user name/email and password: you have to see in the top menu an _Admin_ menu available.

#### Installing the required Galaxy tools

PeptideShaker Online requires a set of Galaxy tools installed into the Galaxy instance in order to execute its calculations. These tools are:

* Thermo Raw File Converter (official Galaxy tool name: _thermo_raw_file_converter_)
* PeptideShaker (officially _peptideshaker_)
* SearchGUI (included into PeptideShaker Galaxy tool package)
* moFF (officially _proteomics_moff_)
* Convert delimiters to TAB (officialy _convert_characters_)

TODO: REMEMBER TO STICK TO SPECIFIC VERSIONS WHEN THE FINAL WORKFLOW IS STABLISHED. DIFFERENT INSTALLED GALAXY TOOLS VERSIONS THAN EXPECTED BY THE WORKFLOW MAY CAUSE NOT TO WORK AT ALL.
All of them are publicly available in the [Galaxy Tool Shed](https://galaxyproject.org/toolshed/). The recommended versions to be used are always the latest available.

The procedure to install them, searching for their official Galaxy tool names (listed previously) in the main Galaxy Tool Shed, is fully described in the official Galaxy documentation here:

[Get Galaxy Tools](https://galaxyproject.org/admin/tools/add-tool-from-toolshed-tutorial/)

Remember to be logged into your Galaxy instance as an admin user in order to be able to access to this privileged operation.

----

### Galaxy environment - optional steps

#### Galaxy custom listening port

Galaxy default listening port is 8080. If this port is already in use by another application into the same server (as it may happen if Galaxy is installed on the same server than tomcat, whose default listening port is 8080 too), it is necessary to change the port used by the first application or by Galaxy itself.

Changing Galaxy's default listening port requires to look for _galaxy.yml.sample_ file. It is located into <galaxy_root_folder>/config/galaxy.yml.sample . The recommended procedure is always to keep a copy of all _.sample_ files, so just duplicate _galaxy.yml.sample_ in another file named _galaxy.yml_ which will be modified. 
Opening this last file, you will find something similar to

`http: 127.0.0.1:8080`

into _uwsgi_ area. It is the correct place to introduce the port you are interested on.

After saving the file with the modification, it is required to restart Galaxy in order to enable the changes.
TODO: LOOK INTO GALAXY 18 VERSION SPECIFIC DETAILS

#### Using server full resources

By default, Galaxy tools use just one local core to be executed. PeptideShaker Online-related tools may take advantage of multiple CPUs (and many other features supported by Galaxy) but, in order to be used, it is required to do some extra configuration steps.

The procedure mostly depends on your backend architecture, so it is recommendable to follow the official documentation carefully in order to choose the configuration that fits best to your necessities.

* Main document about job configuration:
[Jobs configuration](https://docs.galaxyproject.org/en/latest/admin/jobs.html)

* Details about number of cores used:
[Galaxy slots](https://galaxyproject.org/admin/config/galaxy_slots/)

* Cluster configurations:
[Cluster configuration](https://docs.galaxyproject.org/en/latest/admin/cluster.html)

It must be highlighted that PeptideShaker Online-related Galaxy tools names must be used (listed above) when doing reference to PeptideShaker Online-related processes.

----

### Connecting PeptideShaker Online to Galaxy

In order to use your Galaxy instance, PeptideShaker Online needs some basic information of it.

1. Galaxy URL

PeptideShaker Online application needs to know Galaxy's URL in order to connect to it.
To fulfil this, it is necessary to access to PeptideShaker Online application folder into Tomcat server and look for the **web.xml** file into the WEB-INF folder. 
The path greatly depends on each OS although the last part should be similar to:

`.../apache-tomcat-9/webapps/web-peptide-shaker-1.0/WEB-INF/web.xml`

Editing this file you have to look for the <context-param> element with <param-name> value **galaxyServerUrl** , and change the <param-value> value to your Galaxy URL.
After saving this change, you have to restart Tomcat in order to enable it.

2. Galaxy user key

Although PeptideShaker Online allows you to execute tasks anonymously, your data would be shared and mixed with any other person using the application. So, apart from testing purposes, before running tasks it is highly recommendable to use a specific user in order to have your own data history and be able to manage it and execute tasks associated only to your user. 

Once you have registered your user using the _register user form_ of your Galaxy GUI instance, you will have to generate an API key for it. API keys allow to use your Galaxy user account programatically without sharing your private password to anyone. This can be done easily when logged with your user, accessing to your user preferences and clicking over "Manage API Key" - "Create a new Key".

Please keep this key in a safe place and now access with your browser to your PeptideShaker Online website.
Once the initial PeptideShaker Online page is shown, you will see that the bottom-right button is "Galaxy Login". After clicking on it you have to introduce the previously generated Api Key in the pop-up window, and once you click on "Login" button you will be returned to the initial PeptideShaker Online page logged with your Galaxy user ready to use all its functionalities.



