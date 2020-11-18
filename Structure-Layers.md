# Aproach
![](https://github.com/rsanto27/seed-java-springboot/blob/master/src/main/resources/Layers.png)

***

## Structure
1. ***Rest Controller***. Its possible to find in this layer the methods that will be exposed like an API. This layer may receive a domain object from client, but it's preferred that receive a DTO object.
2. ***Service Layer***. This layer can receive a domain object or a DTO. It's responsible to make the business rule or validations.