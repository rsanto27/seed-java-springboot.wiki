# Aproach
![](https://github.com/rsanto27/seed-java-springboot/blob/master/src/main/resources/Model.png)

***

## JPA persistence
1. **Category** X **Product**. `@ManyToMany` with a `@JoinTable` in the middle.
2. **Product** X **OrderItem** X **Order**. `@OneToMany` in both sides of product and order, referencing the **OrderItem**. Note that, **OrderItem** has the **ItemOrderComposedPK**. The **ItemOrderComposedPK** is a composed primary key and has the **Product** and **Order** inside.
3. **Order** X **Payment**. Note that in **Order** we mapped the name of table with `@Table(name = "\"ORDER\"")` because the word "order" is a reserved word in mostly relational database. In order we mapped the `@OneToOne(cascade = CascadeType.ALL)`. In **Payment** object, we have the same id of **Order**, them we must use the `@MapsId` to keep with the same Orders'id. Other important point is **Payment** is a abstract class, Them we use `@Inheritance(strategy = InheritanceType.JOINED)` to indicate the classes who inherit from **Payment** will have his own table.
4. **Client** X **Order**. In **Order** we have `@ManyToOne`. In **Client** we have `@OneToMany`. Note that `@ElementCollection` is used to separete the phones in a weak link.
5. There are more connections, but the resume above represents the most complexity connections.