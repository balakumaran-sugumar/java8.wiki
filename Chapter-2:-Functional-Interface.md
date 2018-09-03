# Predefined Functional Interface 

There are 4 categories of functional interface introduced by Java in Java 8 in package java.util.function:

  * Supplier - returns an object, does not take any argument <>
  * Consumer - consumes an object but doesnt return anything <T t>
  * BiConsumer - consumer two objects which can be different <T t, U u>
  * Predicate - take object and returns boolean <T t>
  * BiPredicate - takes two objects and returns boolean <T t, U u>
  * Function - takes one function and returns a function <T t, R r>
  * BiFunction - take two function and returns a function <T t, U u, R r>

## Method Reference

    Consumer<Integer> consume = System.out::println;
 
    consume.accept(10);

  
  Is Similar to :
`System.out.println(10)`

  Another way of printing the object in a for loop
  
 `compareNumberList.forEach(System.out::println);`

  ###  Example 2 ::

    Comparator<Integer> compareNumbers = Integer::compare;
       
    List<Integer> compareNumberList = Arrays.asList(1,100,400,10,20);
        
    compareNumberList.sort(compareNumbers);  

    
 