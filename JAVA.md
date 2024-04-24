# JAVA 8
### Lambda Expressions
* Anonymous function that does not have a name, a return type and access modifiers.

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