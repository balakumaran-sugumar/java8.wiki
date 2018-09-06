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
         -> automatically processed it parallel
         -> pipelined execution to avoid intermediary computations
