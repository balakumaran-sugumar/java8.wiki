# Predefined Functional Interface 

There are 4 categories of functional interface introduced by Java in Java 8 in package java.util.function:

  * Supplier - returns an object, does not take any argument <>
  * Consumer - consumes an object but doesnt return anything <T t>
  * BiConsumer - consumer two objects which can be different <T t, U u>
  * Predicate - take object and returns boolean <T t>
  * BiPredicate - takes two objects and returns boolean <T t, U u>
  * Function - takes one function and returns a function <T t, R r>
  * BiFunction - take two function and returns a function <T t, U u, R r>