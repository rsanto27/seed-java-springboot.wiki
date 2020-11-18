# Aproach
![](https://github.com/rsanto27/seed-java-springboot/blob/master/src/main/resources/Layers.png)

***

## Structure
1. ***Rest Controller***. Its possible to find in this layer the methods that will be exposed like an API. This layer may receive a domain object from client, but it's preferred that receive a DTO object.
2. ***Service Layer***. This layer can receive a domain object or a DTO. It's responsible to make the business rule or validations.
3. ***Data Access Layer***. This layer only receive a domain object for now. It's used to store, find, delete or update data.
4. ***Domain Layer***. Represents an abstraction of data model and relationship connections from database.