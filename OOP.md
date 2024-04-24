# Polymorphysm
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

# S.O.L.I.D
SOLID are 5 principles of object oriented programin that makes software development easier by making them maintainable and extendable.

### Single Responsibility Principle
A class must have one and only one reason to change. That means that classes must be specialized in a single subject and have only one responsability inside the software. We should stray away from GOD classes (classes that have a lot of responsabilities). The SRP does not only apply to classes, but also to methods and functions.

Problems caused by Single Responsibility Principle violation:
* Lack of cohesion: A class should not have responsabilities that are not theirs.
* High coupling: More responsibilities creates more dependencies making the system hard to modify.
* Difficult for automated testing: Hard to mock.
* Difficult to reuse code.

GOD Class ❌
```
class Order {
    public function calculateTotalSum(){/*...*/};
    public function getItems(){/*...*/};
    public function getItemCount(){/*...*/};
    public function addItem(){/*...*/};
    public function deleteItem(){/*...*/};

    public function printOrder(){/*...*/};
    public function showOrder(){/*...*/};

    public function load(){/*...*/};
    public function save(){/*...*/};
    public function update(){/*...*/};
    public function delete(){/*...*/};
}
```

SRP ✅
```
class Order {
    public function calculateTotalSum(){/*...*/};
    public function getItems(){/*...*/};
    public function getItemCount(){/*...*/};
    public function addItem(){/*...*/};
    public function deleteItem(){/*...*/};
}

class OrderRepository {
    public function load(){/*...*/};
    public function save(){/*...*/};
    public function update(){/*...*/};
    public function delete(){/*...*/};
}

class OrderViewer {
    public function printOrder(){/*...*/};
    public function showOrder(){/*...*/};
}
```

### Open-Closed Principle
Classes or entities should be open for extension but closed for modification. That means that when new behaviour is added to code, we should extend and not alter the original code.

To add new behaviour without changing the original code we should separate extensible behaviour behind an interface, and flip the dependencies.

Wrong implementation ❌
```
class CLT {
    public function salary(){/*...*/};
}

class Intern {
    public function scholarship(){/*...*/};
}

class Payment {
    private total;

    public function calculate(Object employee){
        if(employee.instanceOf(CLT)){
            total = employee.salary();
        } else if (employee.instanceOf(Intern) {
            total = employee.scholarship();
        }
    }
}
```

OCP ✅
```
interface Payable{
    public function payment();
}

class CLT implements Payable {
    public function payment(){/*...*/};
}

class Intern implements Payable {
    public function payment(){/*...*/};
}

class Payment{
    private total;

    public function calculate(Payable employee){
        total = employee.payment();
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