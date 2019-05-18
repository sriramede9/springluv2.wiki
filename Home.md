Welcome to the springluv2 wiki!

# Spring container primary function

### create and manage objects[Inversion of control]

### Inject object dependencies [Dependency injection]

## configuring spring container has 3 steps

* xml configuration
* Java annotations
* Java source code.

1. for xml --> Configure your spring beans <bean id="myId" class="packagename.classname"></bean>.
2. create spring container --> has 3 ways 1) ClassPathXmlApplicationContext 2) annotation configuration application context 3) generic web app context.

Using  ClassPathXmlApplicationContext ---> ClassPathXmlApplicationContext context=new ClassPathXmlApplicationContext("beansfilename.xml");

3) Retrieve beans from the container:

Object-type objectname= context.getBean("myId","Interfacename".class);

