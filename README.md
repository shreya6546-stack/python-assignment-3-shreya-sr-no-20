(a) Method overriding: happens when a subclass provides a specific implementation of a method that is already defined. The method in the subclass muct have the same name, parameters,and return type as the method in superclass.
Example: class animal:                              #superclass
           def make_sound(self):
           print ("generic animal sound")
        class dog(animal):                           #subclass
           def make_sound(self):
           print("woof!") 
        Animal=animal()
        Animal.make_sound()                           #output:generic
        Animal sound
        Dog=dog()
        Dog.make_sound()                              #output:woof!
Method overloading: happens when you have multiple methods in the same class with same name but different parameters.
Example: class calculator:
             def add(self,a,b,c=0)
             return a+b+c
(b) Role of constructors:-
Initialization: the primary role is to initialize the objects attributes with appropriate values.
Setting uo the object: constructors set the initial state of ab object. this might involve assigning values to attributes, setting up resources or performing any other actions needed to get the object ready for use.
Types of constructor:-
Default constructor: if a constructor is not defined in class, pyhton provides a default constructor. this constructor doesnt take any arguments(except self).
Example: class myclass:
             pass                           #no constructor is defined
         obj=myclass()                       #uses default constructor
Parameterized constructor: it is defined when we want to initialize an objects attributes with specific values when the object is created.
Example: class person:
            def__init__(self,name,age):                      #parameterized constructor
              self.n=name
              self.a=age
            def display_info(self):
              print(f"name:{self.n}, age:{self.a}")
            person=person("alice", 30)
            person.display_info()                              #output: name:alice, age:30
            

