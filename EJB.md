# EJB 3.2

Enterprise service components. 

**Enterprise JavaBeans are used for developing scalable, distributed, server-side components and typically encapsulate the business logic of the application.**

EJB managed beans are Thread Safe, transactional, bandwisth-throttled,(has pooling capability),  monitored (on EE server console we can check running EJB, avg response time, number of request handled etc)

POJON + Annotations.

- Component Types- (similar to scopes in CDI)

**@Singleton** executed once per application.

**@Stateless** - single state per application and shared between methods

**@Stateful** - multiple instances maintained and one state assigned to each EJB client.

@Remote

@Local

**@MessageDriven** - for receiving JMS messages.



-Services

@Transnational

Create interface and mark it with @Remote/@Local
Create impl class implementing this interface and put @stateless/@stateful/@Singleton on it
In client class declare ejb with @EJB on it.



## Creating a Stateful EJB-

**A Stateful Session Bean maintains the conversational state (both within and between transactions) with the client it is communicating.**

**Each client creates a new instance of Stateful Bean and is not shared with other clients.**

So, Stateful session beans can maintain state with multiple clients, and the task is not shared among clients

**When the communication between the client and bean ends, the Session Bean also terminates.**

Note: Stateful Session beans cannot use instance pooling because a bean instance is tied to a client for the life of the bean's service to the client.
For efficient resource management, most EJB containers imlement the passivation mechanism when dealing wit stateful beans.

It is a 2 step process: passivation and activation


Can be used to solve producer-consumer type problems

**@Stateful**
public class StatefulEJB {
 
    public String name;
 
}

**public class EJBClient1 {**
 
    @EJB
    public StatefulEJB statefulEJB;
 
}


**public class EJBClient2 {**
 
    @EJB
    public StatefulEJB statefulEJB;
 
}

       ** ejbClient1.statefulEJB.name = "Client 1";**
        **ejbClient2.statefulEJB.name = "Client 2";**
        **assertNotEquals(ejbClient1.statefulEJB.name, ejbClient2.statefulEJB.name);**
        **assertEquals("Client 1", ejbClient1.statefulEJB.name);**
        **assertEquals("Client 2", ejbClient2.statefulEJB.name);**





## Creating a StateLESS EJB-

A stateless session bean is a type of enterprise bean which is commonly used to do independent operations. It does not have any associated client state, but it may preserve its instance state.

**A Stateless Session Bean doesn't maintain any conversational state with the client. The bean contains the state specific to the client only till the duration of method invocation.**
**Consecutive method invocations are independent unlike with the Stateful Session Bean.**


_**The container maintains a pool of Stateless Beans and these instances can be shared between multiple clients.**_


**Stateless session beans maintain no state with the client. For this reason, they can be used to create a pool of objects which interact with multiple clients**

Since stateless beans don't have any state per client, they are better performance wise

They can handle multiple requests from multiple clients in parallel and

**Can be used for retrieving objects from databases**

https://stackoverflow.com/questions/26309050/how-is-state-of-instance-variables-of-a-stateless-bean-preserved-for-next-invoca

## Singleton Session Beans

A Singleton Session Bean **maintains the state of the bean for the complete lifecycle of the application.**

Singleton Session Beans are similar to Stateless Session Beans but only **one instance of the Singleton Session Bean is created in the whole application and does not terminates until the application is shut down**.

The **single instance of the bean is shared between multiple clients and can be concurrently accessed**.

https://stackoverflow.com/questions/14464823/difference-between-stateless-and-singleton







@Lock- for concurrency control in EJB. Using @Local means the bean is accessed within the same applicatio

@Remote-  allows us to call the EJB remotely.

@Startup- to inform the EJB container to initialize the bean at the startup. This is called eager initialization. If we don't use @Startup, the EJB container determines when to initialize the bean.


@DependsOn- to define our bean's dependency on other Session Beans and using this we can define multiple Session Beans to initialize the data and load the beans in the specific order.



@Singleton
@Startup
@DependsOn({"DependentBean1", "DependentBean2"}) 
public class CountryStateCacheBean implements CountryState { 
    ...
}


@PostConstruct-  makes a lifecycle callback method.  it'll be called by the container upon instantiation of the bean:




## concurrency management of Singleton Session Bean





@Asynchronous

@Schedule

both below are security annotations

@RolesAllowed

@RunAs


