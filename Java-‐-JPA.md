## Typed query

```Java
String jpql = "SELECT e FROM Employee e WHERE e.department = :dept";

TypedQuery<Employee> query = entityManager.createQuery(jpql, Employee.class);
query.setParameter("dept", "IT");

List<Employee> results = query.getResultList();
```

## `JpaRepository` vs `CrudRepository`

* `CrudRepository` - Provides basic crud operations
* `JpaRepository` - Extends the functionality of `CrudRepository` and provides additional functionalities like custom queries

example:
```Java
public interface ProductRepository extends JpaRepository<Product, Long> {
    List<Product> findByPriceGreaterThan(double price);
    
    @Query("SELECT p FROM Product p WHERE p.name LIKE %?1%")
    List<Product> findByNameContaining(String keyword);
}
```

## Named Query

Named query is a pre-defined query that is given a name and can be used in multiple places in an application

```Java
@Entity
@NamedQuery(
    name = "Product.findByPriceGreaterThan",
    query = "SELECT p FROM Product p WHERE p.price > :price"
)
public class Product {
    // ...
}
```

we can then retrieve it using EntityManager's createNamedQuery() method
```Java
TypedQuery<Product> query = entityManager.createNamedQuery("Product.findByPriceGreaterThan", Product.class);
query.setParameter("price", 10.0);
List<Product> products = query.getResultList();
```