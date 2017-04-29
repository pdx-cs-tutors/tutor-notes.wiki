Upcasting and downcasting
---
Let's say you have a class hierarchy like the one below.

- The **base** class is `Person`
- The **derived** class is `Employee`

That is, an `Employee` _is a_ `Person`

```cpp
// Base class
class Person {
  public:
    // Constructor:
    Person(char* first, char* last);
    // Prints a short greeting:
    virtual void say_hello() const; // Note this is virtual!
    // Prints a goodbye:
    void say_goodbye() const; // Not virtual!

  protected:
    char* first_name;
    char* last_name;
};

// Derived class
class Employee : public Person {
  public:
    // Constructor:
    Employee(char* first, char* last, char* title);
    // This function implements the virtual say_hello from Person:
    void say_hello() const;
    // This function hides the say_goodbye in Person:
    void say_goodbye() const;
    // This is a new function that Person doesn't have:
    void work() const;

  protected:
    char* job_title;
};
```

In visual terms, our hierarchy looks like this:
```
+-----------+      
|           |      | downcasting
|  Person   |      | goes down the
|           |      | hierarchy
+-----+-----+      v
      ^              
      |              
 is a |     
      |              
+-----+------+     ^
|            |     | upcasting
|  Employee  |     | goes up the
|            |     | hierarchy
+------------+
```

### Upcasting

Upcasting is when you create a base class pointer or reference from a derived class pointer or reference (derived to base).

Here's an example of upcasting a pointer:

```cpp
// A pointer to an employee object:
Employee* jane = new Employee("Jane", "Eyre", "governess");
// Point a base class pointer at the derived class object:
Person* p = (Person*)jane;
```
Here both `p` and `jane` point to the same object, but `p` is a Person pointer and `jane` is an Employee pointer. We have upcasted the employee pointer.

Here's an example of upcasting a reference:
```cpp
// An employee object:
Employee jane("Jane", "Eyre", "governess");
// Point a base class pointer at the derived class object:
Person* p = &jane;
```
Here we have made a base class pointer (a pointer that points to `Person` objects) point to a derived `Employee` object. We have upcasted the employee reference.


#### What are the implications?
If you have upcasted a derived class object...
- You cannot call a derived class method on it.
    - In our example, `p->work()` would fail, because `work()` is an employee function, and even though our object is an `Employee`, our pointer is a `Person` pointer. In other words, C++ is looking at the pointer type to determine what methods can be called.
- You can call a base class method on it, but...
    - If the function is **virtual**, the derived class version will still be called (if it exists).
        - In our example, `p->say_hello()` would call the `say_hello` function from the Employee class.
    - If the function is **not virtual** (i.e. the base version is hidden), the base class version will be called.
        - In our example, `p->say_goodbye()` would call the `say_goodbye` function from the Person class.

### Downcasting
**Downcasting** is when you create a derived class pointer or reference from a base class pointer or reference (base to derived).

Here's an example of downcasting a pointer:
```cpp
// A pointer to a Person object:
Person* rochester = new Person("Edward", "Rochester");
// Point a derived class pointer at the base class object:
Employee* e = (Employee*)rochester;
```

Downcasting a reference looks a little different from the upcast version:
```cpp
// A Person object:
Person rochester("Edward", "Rochester");
// Point a derived class pointer at the base class reference:
Employee* e = (Employee*)&rochester;
```
We can't simply assign an Employee pointer to a Person object, because a Person _is not_ an Employee (that's not the direction the hierarchy goes). To make this work, we need to do an explicit cast as shown here.


#### What are the implications?
Downcasting is more dangerous than upcasting. If you have downclassed a base class object...
- You can call a derived class method on it, but you may get  unexpected behavior.
    - In our example, we are allowed to call `e->work()`, but `work()` is an Employee function, and we're calling it on a Person object. If the `work()` function tries to access any variables specific to Employee objects, for example, we'll get a segfault.
- You may call a base class method on it, and...
    - If the function is **not virtual** (i.e. the base version is hidden), the derived class version will be called (that is, C++ chooses the function based on the pointer type)! This can also result in undexpected behavior.
        - In our example, when we call `e->say_goodbye()`, the program uses the `say_goodbye` function from the Employee class. If Employee's `say_goodbye()` function tries to access any variables specific to Employee objects, for example, we'll get a segfault.
    - If the function is **virtual**, the base class version will be called.
        - In our example, `e->say_hello()` will call the `say_hello` function from the Employee class.

