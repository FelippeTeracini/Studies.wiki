# Important changes
## JAVA 8 -> 11
###  Lambda Expressions
A lambda is an anonymous function. It does not have a name, return type and access modifiers.

Without Lambda:

```
public void multiply(int a, int b){
    System.out.println(a*b);
}
```

With Lambda:
```
(int a, int b) -> System.out.println(a*b);
```

### Functional Interfaces
A function interface is a function which has only one abstract method. Java 8 provides the @FunctionalInterface annotaion which makes it so theCompiler will throw an error in case there is more than one abstract method.

### Default methods
Interfaces can have default method implementations. The default method can be overwritten in child classes, or the default method can be used. This was introduced for backwards compatibility.

```
public interface A {
    default void show(){
        System.out.println("This is A");
    }
}

public class B implements A {
    public void show(){
        System.out.println("This is B");
    }
}

public class C implements A {
}

public static void main(String[] args) {
    A b = new B();
    b.show(); // This will print “This is B”
    A c = new C();
    c.show(); // This will print "This is A"
}

```

### STREAM API
Java 8 added functional-style operations for collections. Example:
```
List<String> list = Arrays.asList("franz", "ferdinand", "fiel", "vom", "pferd");

list.stream()
    .filter(name -> name.startsWith("f"))
    .map(String::toUpperCase)
    .sorted()
    .forEach(System.out::println);
```
### Optional class
An optional class is a container object which may or may not contain a non-null value. If a value is present, isPresent() will return true and get() will return the value. The isEmpty() method will return true in case the value is not present and get() will return null.