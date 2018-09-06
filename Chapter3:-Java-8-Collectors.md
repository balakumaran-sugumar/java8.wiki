# Map Filter Reduce    

 ## Person class and average of the age of people older then 20

    Step 1 : Mapping
        -> takes the list<person> and returns the List<Integer>
        -> Both the list are of same size
    Step 2 : Filter
        -> takes the List<Integer> and returns List<Integer>
        -> returns the List where the predicate > 20 years of the person
    Step 3: Reduce
        -> This is the reduction step, equivalent to SQL aggregation


***

What is Stream
       
       is a type in java that takes <T> any type.
       is not a collection even if it looks like a collection.

    Can process large amount of data and small amount of data

    it also efficiently process the data
         -> automatically processes in parallel
         -> pipelined execution to avoid intermediary computations

    Stream do not hold data!

    Should not change the data while processing it

    Processes the data in <<one pass>> : No need to create intermediatory Collections to hold data

***

   ## Building a stream

   List<String> stringList = Arrays.asList("Java","Spring","Hadoop","AMQ", "Kafka", "Spark");
   
   ### Creating a Stream
   
   Stream<String> stream = stringList.stream();
   
   stream.forEach(System.out::println); //this will pring the list data
     
   ### Filtering a Stream
   
   Stream<String> stream = Stream.of("One", "Two", "Three", "Four", "Five");
   
   Stream<String> filtered = stream.filter(p -> p.length()>3);
   
   filtered.forEach(System.out::println);
 
     ** the operation on a stream by another stream is known as intermediatory operation. Streams will not hold any data and they are just declarative body. They promote lazy loading
   

 
