POLYMORPHISM : 
Polymorphism in java is an idea by which we can perform a single movement by several ways. Polymorphism is gotten from 2 greek words: poly and morphs. "Poly" mean large and "morphs" means frames. So polymorphism mean numerous structures. 

There are two sorts of polymorphism in java: order time polymorphism and runtime polymorphism. We can perform polymorphism in java by strategy over-loading and technique overriding. 

On the off chance that you over-burden static strategy in java, it is the sample of order time polymorphism. Here, we will concentrate on runtime polymorphism in java.

Runtime polymophism in java:

Runtime polymorphism or Dynamic Method Dispatch is a procedure in which a call to an overridden system is determined at runtime instead of gather time. 

In this procedure, an overridden system is called through the reference variable of a superclass. The strategy's determination to be called depends on the article being alluded to by the reference variable.

class A{}  
class B extends A{}  
A a=new B();//upcasting  

Example of runtime polymorphism :+1: 

In this example, we are making two classes Bike and Motorbike. Motorbike class develops Bike class and overrides its run() technique. We are calling the run action by the reference variable of Parent class. Since it refer to the subclass article and subclass system overrides the Parent class plannig, subclass technique is requested at runtime. 
 it is known as runtime polymorphism

class Bike{  
  void run()
            {
              System.out.println("running");
            }  
}  
class Motorbike extends Bike{  
  void run()
            {
              System.out.println("running safely with 40km");
            }  
  
  public static void main(String args[]){  
    Bike b = new Motorbike();//upcasting  
    b.run();  
  }  
}  