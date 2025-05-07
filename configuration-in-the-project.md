Welcome To Project

***

**Enter file application.properties and edite it is:**

`spring.database.url=jdbc:postgresql://localhost:5432/ss_demo_1`

`spring.datasource.username=postgres`

`spring.datasource.password=Postgres`

**Verify that the popm.xml file contains this:**

`<depends/>`

 `<groupld>org.postgresql</groupld>`
 
 `<version>42.2.24</version>`

`</dependency>`

**The .WAR file is then built.**

This command generates the .war file in the target/ folder:

`mvn clean package`

`target/Geocitizen_Projectlab.war`

then it is deployed in tomcat

`sudo cp target/`

`Geocitizen_projectlab.war/var/lib/tomcat9/webapps/`

`sudo systemctl restart tomcat9`

`sudo systemctl start tomcat9`

`sudo systemctl start postgresql`











