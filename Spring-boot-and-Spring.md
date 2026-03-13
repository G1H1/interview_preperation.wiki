### Architecture of SpringBoot 

<img width="1222" height="614" alt="image" src="https://github.com/user-attachments/assets/5d75d2ec-f6c4-4f88-8689-358f56c4b16f" />



### 1. What is DispatcherServlet and where it is written ?
The DispatcherServlet is the front controller in Spring web applications. It's used to create web applications and REST services in Spring MVC. In a traditional Spring web application, this servlet is defined in the web.xml file.

we'll migrate code from a web.xml file to DispatcherServlet in a Spring Boot application. Also, we'll map Filter, Servlet, and Listener classes from web.xml to the Spring Boot application.

### 2. What is the difference between @RestController and @Controller 

|    @Controller    |    @RestController    |
|-------------------|-----------------------|
|mark classes as Spring MVC Controller    |    In RESTful Web services, it’s the combination of @Controller and @ResponseBody annotation    |
|we need to use @ResponseBody on every handler method| In @RestController, we don’t need to use @ResponseBody on every handler method.|
|added to Spring 2.5 version.|added to Spring 4.0 version.|

### 3. Difference between @Componenet, @Service and @Repository 
* @Component is a generic stereotype for any Spring-managed component {application to mark the beans as Spring's managed components}.
* @Service annotates classes at the service layer{Business logic}.
* @Repository annotates classes at the persistence layer, which will act as a database repository.
Note: @Service and @Repository are special cases of @Component. They are technically the same, but we use them for the different purposes.

### 4. What is @ComponentScan does?
we use the @ComponentScan annotation along with the @Configuration annotation to specify the packages that we want to be scanned. @ComponentScan without arguments tells Spring to scan the current package and all of its sub-packages.
Example @ComponentScan(basePackages = "com.baeldung.componentscan.springapp.animals")

### 5. @SpringBootApplication consist of ?
it's a combination of three annotations
* @Configuration
* @EnableAutoConfiguration
* @ComponentScan

### 6. What is the difference between @Configuration and @EnableAutoConfiguration
* @EnableAutoConfiguration: enable Spring Boot’s auto-configuration mechanism{jar dependencies}
* @Configuration: allow to register extra beans in the context or import additional configuration classes

