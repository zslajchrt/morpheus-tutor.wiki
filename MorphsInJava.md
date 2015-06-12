## 5. Using Morphs In Java

The ability to interoperate with Java (or other JVM languages) is a key requirement for Morpheus. In the following example we will see that this is pretty seamless.

Let's create a Java class having one static method consuming a morph consisting of `Contact` and `ContactPrinter` fragments. Although it may sound challenging to express the type of such a morph in Java, it is actually very easy. We can express it by means of a generic type with upper bound `T extends Contact & ContactPrinter`.

```java
public class ContactClient {

    public static <T extends Contact & ContactPrinter> void useContact(T contactPrinter) {
        contactPrinter.printContact();
        String fn = contactPrinter.firstName();
        String ln = contactPrinter.lastName();
    }

}
```

Having the Java class ready, we can pass the morph to the `useContact` method. 

```scala
ContactClient.useContact(contact)
```
