## Introduction 

PeptideShaker Online is a user-friendly web-based application with an intuitive easy-to-use interface. This makes it possible for users to perform data analysis without the need for advanced programming skills or the use of command lines. The frontend supports a coordinated interactive visualization for mass spectrometry-based proteomics data, combined with dividing the data into three separate levels (Dataset Overview, Protein Overview, and Peptide-Spectrum Matches). 
 
## Frontend design 

[[/images/classoverview.png|Frontend design ]]

The frontend design includes five main classes: (i) GalaxyFacade.class - interacting with the Galaxy server platform using the Galaxy API service; (ii) UserHandler.class - user data handling including updating user datasets files; (iii) WorkflowHandler.class - data search and analysis; (iv) SelectionManager.class - dataset/protein/peptide selections and filtering; and (v) UIManager.class - coordinating and updating the interactive visualizations.

## Implementation and libraries

The frontend was developed using [Vaadin 7.26](https://vaadin.com) and [Java 8](https://www.oracle.com/java/technologies/java-se-glance.html). The demo is deployed on [Tomcat server version 9](https://tomcat.apache.org) as a Java servlet container.
The system uses [compomics-utilities v5.0.15](http://compomics.github.io/projects/compomics-utilities) to produce the main spectrum charts. 

It also relies on the following libraries: [biojava-core-5.4.0](https://biojava.org), [commons-codec-1.10](https://commons.apache.org/proper/commons-codec), [javax.ws.rs-ap 2.1.1](https://docs.oracle.com/javaee/7/api/javax/ws/rs/package-summary.html), [javax.servlet-api 4.0.1](https://javaee.github.io/servlet-spec), [jersey (client,jersey-hk2,jersey-common,jersey-media-multipart)2.34](https://eclipse-ee4j.github.io/jersey), [jersey-container-servlet-core 2.6](https://eclipse-ee4j.github.io/jersey.github.io/project-info/2.32/jersey/project/jersey-container-servlet-core/dependencies.html), [jettison 1.4.1](https://github.com/jettison-json/jettison), [jfreesvg 3.3](https://www.jfree.org/jfreesvg), [jsclipboard 1.0.12](https://vaadin.com/directory/component/jsclipboard-add-on), [jung (graph-impl and visualization) 2.0.1](http://jung.sourceforge.net), [mysql-connector-java 8.0.16](https://www.mysql.com/products/connector), [plupload-vaadin 2.1.0](https://vaadin.com/directory/component/plupload-vaadin-extension), [simplefiledownloader 1.0.4](https://vaadin.com/directory/component/simplefiledownloader]), [sizereporter 0.1.4](https://vaadin.com/directory/component/sizereporter), [tableexport-for-vaadin 1.6.2](https://github.com/jnash67/tableexport-for-vaadin) and [vertx-core 3.5.4](https://vertx.io/docs/vertx-core/java).

See the source code for additional details.

----
