# Diagramas del sistema


## Diagrama de Componentes y Conectores

![](https://github.com/MarcosCifuentes/MakeMyMeeting-Web/blob/master/images/Diagrama%20de%20CYC.png)

En este diagrama se muestra el sistema dividido en tres capas:

* Web Tier: En esta capa se encuentran los métodos encargados de testear el sistema.
* EJB Tier: Contiene la lógica de negocios. Al ejecutarse los tests, esta capa realiza consultas a la base de datos, y retornar los resultados obtenidos.
* Back End: Se encuentra la base de datos. 

## Diagrama de Base de Datos

![](https://github.com/MarcosCifuentes/MakeMyMeeting-Web/blob/master/images/bdd.png)

En este diagrama se pueden observar las tablas de la base de datos utilizada por el sistema, junto a sus respectivas relaciones.

## Diagrama de Deployment

![](https://github.com/MarcosCifuentes/MakeMyMeeting-Web/blob/master/images/Diagrama%20de%20Deployment.png)

Este diagrama contiene dos nodos:
* MMM-W Server(Make My Meeting Web Server): 
    * Software: 
        * SO: Windows 7 Enterprise.
        * Navegador: Google Chrome.
        * Hibernate: Mapeador utilizado para poder modelar la base de datos, en base a las entidades.
        * Jersey: Utilizado en el desarrollo de interfaces REST y en la implementación de los casos de test.
        * Apache Tomcat: Encargado del despliegue de la aplicación en un servidor web.
        * TestNG: Librería que ejecuta los casos de test.
        * Java: IDE utilizado para el desarrollo del sistema.

    * Hardware:
        * SSD: Sata 1Tb.
        * Motherboard: GIGABYTE GA-Z170XP-SLI DDR4 ATX.
        * Placa de Video: Nvidia GTX 1080 TI.
    
* MMM-W DB(Make My Meeting Web Data Base): 
     * Hardware:
        * SSD: Sata 1Tb.
        * Motherboard: GIGABYTE GA-Z170XP-SLI DDR4 ATX.
        * Placa de Video: Nvidia GTX 1080 TI.

     * Software: 
        * MySQL JDBC: Controlador para realizar conexiones a una base de datos MySQL desde Java.
        * SO: Windows 7 Enterprise.
        * Navegador: Google Chrome.