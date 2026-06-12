\# Producer Consumer Problem in Java



This project demonstrates the Producer-Consumer problem using Java multithreading.



\## Description



The Producer-Consumer problem is a classic synchronization problem in Operating Systems. In this project, one producer thread produces items and one consumer thread consumes them using a shared resource.



The project uses synchronized methods, wait(), and notify() to control communication between producer and consumer threads.



\## Technologies Used



\- Java

\- Eclipse IDE

\- Multithreading

\- Synchronization

\- wait() and notify()



\## Project Structure



ProducerConsumerProject/

└── src/

&#x20;   └── com.company/

&#x20;       ├── Company.java

&#x20;       ├── Producer.java

&#x20;       ├── Consumer.java

&#x20;       └── MainClass.java



\## How to Run



1\. Open the project in Eclipse.

2\. Open MainClass.java.

3\. Right-click and select Run As → Java Application.

4\. The output will show produced and consumed items.



\## Output Example



Produced:1

Consumed:1

Produced:2

Consumed:2



\## Conclusion



This project shows how producer and consumer threads can communicate safely using synchronization in Java.



