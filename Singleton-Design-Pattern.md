# AIM: 
create only 1 instance of a class and allow this instance to be used in the entire program cycle

# Problems: 
against Single Responsibility Principle (SOLID), because solves 2 problems: 1. avoid multiple instances 2. provide global access point to that instance 

# Implementation:
1. private constructor for class --> Also delete copy const, assign oper for class 
2. private static data member (instance) for class
3. public static method of class (getInstance) --> check if (instance == null) new Instance(); else return same instance;

Problem with multiple threads if they call getInstance, then different copies of instance will be created for them
4. Thread safe singleton --> std::lock_guard<std::mutex> lock(mutex_); just after entering getInstance() and then do instance check and creation

