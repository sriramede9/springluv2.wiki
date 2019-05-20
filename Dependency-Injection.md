# Dependency Injection
### Many ways to do
1. Constructor Dependency injection
2. Setter Injection

**constructor Injection**

1) create an Interface and it's the implementation that you would like to inject.
2) Now create a constructor in the class which you have to use and get the object and store locally.
3) use a configuration bean file to inject the implemented class 

_<bean_
_id =""_
_class=""_
_bean/>_

_<bean_
_id =""_
_class="">_
_<constructor-arg ref="idname of implemented class of the dependency inteface"> <constructor-arg/>_
_bean/>_

