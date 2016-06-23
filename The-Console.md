### The Console (WIP)
An R-styled console that incorporates the DataDisplay graphical windows and basic math/variable functionality.


**Variable Assignment**

Variables names must contain only lower case letters and numbers. They also may not start with a number.
i.e.:
```java
>>> a=5
>>> apple = 5.0
>>> b2 = apple
>>> list = [1,2.0,4]
>>> list[1]
    2.0
```

**Basic Arithmetic**
```java
>>> a=5.0
>>> b=3.0
>>> a+b
    8.0
>>> a==b
    false
>>> l=[1.0,2.0]
>>> l+1
    [2.0,3.0]
```

**Plotting**

NOTE: below 'title="..." -f -m' are all optional arguments
      * `-f` - fullscreen
      * `-m` - opens minimized
      * `title="..." - sets title of bar chart
```java
>>> barchart [2,3,5,7,9,11,13,17,19] title="Primes to 19" -f -m
```

