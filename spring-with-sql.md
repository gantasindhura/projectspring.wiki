step #1, Connect to DB from springboot application ::: 
in pom.xml two dependencies need to add,
#1, for jpa to perform DB related ops from springboot app
#2, for driver software like oracle, mysql, Db2 etc...


<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<dependency>
      <groupId>mysql</groupId>
      <artifactId>mysql-connector-java</artifactId>
</dependency>

Step #2,
update jpa configs or db connect d
Venkata Narayana Padamati8:31 PM

Step #2,
update jpa configs or db connect details in application.properties file
spring.datasource.url=jdbc:mysql://localhost:3306/test
spring.datasource.username=venkat
spring.datasource.password=xxxxxx
spring.jpa.hibernate.ddl-auto=update  --------optional
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL5InnoDBDialect --------optional
Step #3, installed mysql, created schema(test) , created table (test_table) and inserted 2 entries..

Step #4, create TestTable (entity class with jpa mappings)..

Step #5, create TestTableRepository  by extending JpaRepository

Step #6, Autowire repository where-ever your are using that table query ..
@Autowired
TestTableRepository testTableRepo;

Step #7, call .findAll(); method using  testTableRepo 

Step #8, test with rest urls -> http://localhost:8080/hi
