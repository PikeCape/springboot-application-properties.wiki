# Spring Boot and Application Properties

Application properties are an old concept that can be used conveniently for changing run-time and test configurations of your Java application.

In traditional Java applications using the application properties were bit complicated, but Spring Boot makes it really easy.

## Storing Application Properties

Application properties are stored either into **application.properties** or **application.yml** files that are stored under the resources folder. The actual folder is located either to **src/main/resources** or **src/test/resources** depending on are the application properties used at run-time or for testing.

These two file types work bit differently. Following two examples show how the message text property is documented in both of them.

**application.properties**
```
message.text=Hello World
```

**application.yml**
```
message:
     text: "Hello World
```
These two file types behave also bit differently when selecting the specific set of application properties.

## Accessing the Application Properties

In Spring Boot the values of individual application properties are accessed using the `@Value` annotation together with the variable where the value is assigned. The name of the application property is assigned as a `value` argument for the annotation.

**Example**
```
@Value("${message.text}")
private String messageText;
```
## Example Application

The example application in this repository implements a use case where a simple Spring Boot component prints a message on screen. The actual message text is stored as an application property.

Testing of the example application uses a different value for the message text, and actually it needs to use several different values for different test cases.

The message text at run-time is in English, but testing is performed in Finnish, Swedish, German and Italian.

The class that prints the message on screen is called **Messenger** and it has the following implementation.
```
@Component
public class Messenger {
     @Value("${message.text}"
     private String messageText;

     public void writeMessage() {
          System.out.println("MESSAGE: " + messageText);
     }
}
```
The **Messenger** class must have the `@Component` annotation that the component scanner of the Spring Boot application is able to find it.

For the annotations to work correctly the **Messenger** class must be used in context of The Spring Boot application.

```
@SpringBootApplication
public class SpringBootPropertiesApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootRunnerApplication.class, args);
    }
}
```

The Spring Boot application class as such is not capable of executing the **writeMessage()** method of the **Messenger**, but a **CommandLineRunner** is required for that.

```
@Component
public class MessageRunner implements CommandLineRunner
{
    @Autowired
    private Messenger messenger;
    
    @Override
    public void run(String[] args) throws Exception
    {
        this.messenger.writeMessage();
    }
}
```

The detailed implementation of all the classes can be found from the repository.