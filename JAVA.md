# JAVA 8
### Lambda Expressions
* A lambda is an anonymous function. It does not have a name, return type and access modifiers.

Without Lambda:

```
Public void multiply(int a, int b){
    System.out.println(a*b);
}
```

With Lambda:
```
(int a, int b) -> System.out.println(a*b);
```