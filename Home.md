### ActiveMQ Integration Library for Anar Framework

#### Usage Guide

```
		<dependency>
	               <groupId>af.gov.anar.lib</groupId>
	                <artifactId>anar-lib-activemq</artifactId>
                        <version>${project.version}</version>
		</dependency>

```


add following to `application.properties`

```properties
anar.activemq.broker-url=tcp://localhost:61616
anar.activemq.broker-username=admin
anar.activemq.broker-password=admin
```