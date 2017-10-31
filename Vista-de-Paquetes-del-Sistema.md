# Diagrama de Paquetes

![](https://github.com/MarcosCifuentes/MakeMyMeeting-Web/blob/master/images/Diagrama%20de%20Paquetes.png)

## Paquete Entities
 Se encuentran las entidades que conforman el sistema: 
* _User_
* _Calendar_
* _Site_
* _Meeting_
* _Invitation_

Las cuales contienen atributos y funcionalidad básica.

## Paquete Services
Se encuentran los DAO (Data Access Object), los cuales son los encargados de realizar las funcionalidades de consulta y ABM del sistema:

* **DAOUser**: Contiene métodos con los cuales podemos gestionar los datos del usuario, invitar usuarios a reuniones, aceptar o declinar invitaciones, compartir calendario y brinda datos para realizar _login_.

* **DAOCalendar**: Contiene métodos con los cuales podemos gestionar los datos del calendario  y verifica si existen conflictos de superposición de horario en las reuniones del calendario.

* **DAOSite**: Contiene métodos con los cuales podemos gestionar los datos del sitio y verifica si existen conflictos de superposición de horario en las reuniones del calendario.

* **DAOMeeting**: Contiene métodos con los cuales podemos gestionar los datos de las reuniones, e implementa los métodos:
    * getMeetingsByUserAndDay: recibe id usuario y fecha, con los cuales realiza la búsqueda de reuniones y retorna una lista.
    * getMeetingsByUserBetweenDates: recibe un id usuario y dos fechas, y retorna una lista de reuniones, propias del usuario, entre dichas fechas.
    * getOverlapMeetings: recibe id usuario y dos fechas, y retorna una lista de reuniones, propias del usuario, que tengan conflicto de horario con las fechas recibidas.

* MeetingRest y CalendarRest: Estas clases son utilizadas para generar objetos JSON, consumidos por los servicios REST.  

## Paquete RESTControllers
Se generan los _endpoints_, con los cuales se realizan los servicios de consulta y ABM del sistema, consumiendo los servicios DAO. 

* CalendarRestController
* SiteRestController
* MeetingRestController
* UserRestController

## Paquete Login
Es el encargado de generar los datos de usuario el _token_ de autenticación.
Ver: [Sistema de autenticación](https://github.com/MarcosCifuentes/MakeMyMeeting-Web/wiki/Sistema-de-Autenticaci%C3%B3n)

## Paquete Test
Es el encargado de realizar los tests, que prueban las funcionalidades anteriormente nombradas:
* TestCalendars.
* TestUsers.
* TestMeetings.
* TestSites.