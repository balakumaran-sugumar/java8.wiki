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

# Default and Static Method in interfaces

   `compareNumberList.forEach(System.out::println);`

   Wondered where the "forEach" method came from ? It is not possible to add it to the existing Iterable<E> interface. All the other classes in the Collection framework using the iterable interface need to override the method. In Java 8, interfaces can have a default method having a default behaviour, which is not required to be overriden by the implementing class.

    ** Implementation of the Iterable interface in Java 8  **

    public interface Iterable<E> {

       ...  //usual methods

       default void forEach(Consumer<E> consumer){
 
             for(E e: this){
                
                  consumer.accept(e);

            }

       }
    }

Default methods allows changes to the old interface without breaking the existing implementation.

*** Static methods are allowed in Java 8 
  
    
 