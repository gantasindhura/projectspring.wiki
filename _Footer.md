@SpringBootApplication  -
#1, @Component -  it treats whatever the class annotated with this annotation as a spring java class and it initialise the same
#2, @ComponentScan -  scans all classes inside same package where your class annotated with same and including subpackage classes. And if we added arguments with package values then it also scans those classes as well.
#3, @EnableAutoConfiguration -  
Venkata Narayana Padamati8:42 PM
This is the main annotation in springboot where it identifies the minimal configuration based on starter dependencies added in pom 
*identifies and added/autoconfigure
Venkata Narayana Padamati8:43 PM
How to start springboot application -> main () class @springbootapp annotation


SpringApplication.run() - is responsible for starting springboot application with embedded server while referring your application.properties including initialising spring context to maintain all java bean dependency management  
