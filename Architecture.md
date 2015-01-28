The Vascan architecture is a quite simple multilayered architecture. This architecture allows us to minimize the impact of a change on the entire system. It's also easier to reuse or change an entire layer.

![Vascan layered architecture](https://raw.githubusercontent.com/Canadensys/vascan/master/doc/vascan-layered-architecture.png)
## Controller
This layer is responsible to handle http requests and to prepare http responses. The URL mapping is handle at that level.
## ViewResolver
The [ViewResolver](http://static.springsource.org/spring/docs/3.2.x/spring-framework-reference/html/mvc.html#mvc-viewresolver) is a component of Spring allowing to resolve views by name. By doing so, the technology used to generate the view (e.g. Freemarker) is hidden from the controller. The ViewResolver will also deal with i18n.
## Service
The service layer contains the business logic and transaction management. 
## DAO
The DAO (Data Access Object) layer is responsible to offer CRUD (Create,Retreive,Update,Delete) operations on data while hiding the details about the specific storage technology. Models with persistent storage are also kept at that level. This whole layer is managed in the [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access) project.