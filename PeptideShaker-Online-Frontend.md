## Introduction 


PeptideShaker Online frontend is a user-friendly web-based application with an intuitive easy-to-use interface. This makes it possible for users to perform data analysis without the need for advanced programming skills or the use of command lines. The front end supports a coordinated interactive visualization for mass spectrometry-based proteomics data, combined with dividing the data into three separate levels (Dataset, Protein, and Peptide-Spectrum Matches). 


 
## Frontend design 
[[/images/classoverview.png|Frontend design ]]
The front-end design includes five main classes: (i) GalaxyFacade.class that is responsible for interaction with the Galaxy server platform using the Galaxy API service; (ii) UserHandler.class responsible for user data handling including updating user datasets files; (iii) WorkflowHandler.class handler responsible for the data search and analysis process; (iv) SelectionManager.class responsible for dataset/protein/peptide selections and filtering; and (v) UIManager.class responsible for coordinating and updating the different interactive visualizations.



## Implementation and libraries

The front-end was developed using [Vaadin 7.26](https://vaadin.com/) and [Java 8](https://www.oracle.com/java/technologies/java-se-glance.html). The demo is deployed on [Tomcat server version 9](https://tomcat.apache.org/) as a Java servlet container.
The system uses [compomics-utility v5.0.15](http://compomics.github.io/projects/compomics-utilities1) to produce the main spectrum charts, in addition to the following libraries: 
 1. [biojava-core-5.4.0](https://biojava.org).
 2. [commons-codec-1.10](https://commons.apache.org/proper/commons-codec).
 3. [javax.ws.rs-ap 2.1.1](https://docs.oracle.com/javaee/7/api/javax/ws/rs/package-summary.html).
 4. [javax.servlet-api 4.0.1](https://javaee.github.io/servlet-spec).
 5. [jersey (client,jersey-hk2,jersey-common,jersey-media-multipart)2.34](https://eclipse-ee4j.github.io/jersey) 
 6. [jersey-container-servlet-core 2.6](https://eclipse-ee4j.github.io/jersey.github.io/project-info/2.32/jersey/project/jersey-container-servlet-core/dependencies.html).
 7. [jettison 1.4.1](https://github.com/jettison-json/jettison)
 8. [jfreesvg 3.3](https://www.jfree.org/jfreesvg)
 9. [jsclipboard 1.0.12](https://vaadin.com/directory/component/jsclipboard-add-on)
10. [jung (graph-impl and visualization) 2.0.1](http://jung.sourceforge.net)
11. [mysql-connector-java 8.0.16](https://www.mysql.com/products/connector)
12. [plupload-vaadin 2.1.0](https://vaadin.com/directory/component/plupload-vaadin-extension)
13. [simplefiledownloader 1.0.4](https://vaadin.com/directory/component/simplefiledownloader])
14. [sizereporter 0.1.4](https://vaadin.com/directory/component/sizereporter)
15. [tableexport-for-vaadin 1.6.2](https://github.com/jnash67/tableexport-for-vaadin).
16. [vertx-core 3.5.4](https://vertx.io/docs/vertx-core/java).

The source code in addition to additional documentation is available at https://github.com/barsnes-group/peptide-shaker-online.



----
