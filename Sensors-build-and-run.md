**Requirements:**

Apache Maven 3.1 or above

Java 1.7 or above

**Building:**

To build sensor application execute following command in sensors directory (where pom.xml file is placed):

`mvn clean install`

**Running:**

To run sensor application execute following command in sensors directory (where pom.xml file is placed):

`mvn exec:java -Dexec.mainClass="io.github.monitool.sensors.App"`