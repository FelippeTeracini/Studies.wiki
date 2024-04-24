# Polymorphism
Polymorphism occurs when we have many classes that are related to each other by inheritance. Inheritance lets classes inherit attributes and methods from another class. Polymorphism uses those methods to perform different tasks. This allows classes to perform a single action in multiple ways.

```
class Animal {
    public void makeSound(){
        System.out.println("The animal makes a sound");
    }
}

class Pig extends Animal{
    public void makeSound(){
        System.out.println("Oinc Oinc!");
    }
}

class Dog extends Animal {
    public void makeSound(){
        System.out.println("Woof Woof!");
    }
}

class Main {
    public static void main(String[] args){
        Animal animal = new Animal();
        Animal pig = new Animal();
        Animal dog = new Animal();

        animal.makeSound(); // This will print "The animal makes a sound"
        pig.makeSound(); // This will print "Oinc Oinc!"
        dog.makeSound(); // This will print "Woof Woof!"
    }
}
```

# Abstract Class vs Interface
### Abstract Class
* Abstract classes are used as a base class to be inherited by concrete subclasses.
* It can have both abstract and non-abstract methods.
* A class can only inherit from one abstract class.
* Abstract Classes can hava public, private and protected access modifiers.

### Interface
* Interfaces are used to define a set of methods a class must implement.
* It can only have abstract methods.
* A class can implement multiple interfaces.
* Interfaces can only have public access.