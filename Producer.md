Autowire `AnarProducer` and call `produce()`

```java

@Autowired
private AnarProducer<Myclass> anarProducer;

// produce MyClass object to myTopic queue

anarProducer.produce(myTopic, myClassObject);

```